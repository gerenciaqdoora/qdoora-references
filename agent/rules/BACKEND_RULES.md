---
trigger: model_decision
description: Estándares de ingeniería Backend (Laravel 11), DevOps y Seguridad QdoorA
---

# ⚙️ BACKEND_RULES.md — Laravel 11 · DevOps · Seguridad

> Lee este archivo antes de escribir o revisar cualquier código del backend (`qdoora-api`), infraestructura Docker/AWS o auditorías de seguridad.

---

## 🏛️ ARQUITECTURA EN CAPAS (Sagrada e Inamovible)

| Capa | Ruta | Responsabilidad única |
|------|------|-----------------------|
| **Services** | `app/Services/` | Propietario exclusivo de la lógica de negocio. Toda acción operativa nace y muere aquí. |
| **FormRequests** | `app/Http/Requests/` | Guardianes de validación + autorización (incluyendo IDOR en `authorize()`). |
| **Controllers** | `app/Http/Controllers/` | Orquestadores ultraligeros: recibir → delegar al Service → responder. |
| **Resources** | `app/Http/Resources/` | Transformadores obligatorios de respuestas JSON. Nunca retornar modelos Eloquent crudos. |

**PROHIBICIONES ABSOLUTAS:**
- **Controladores**: TIENES PROHIBIDO escribir lógica de negocio, consultas Eloquent directas o validaciones.
- **Service Ownership**: TIENES PROHIBIDO manipular modelos de otro dominio directamente. Invoca al servicio dueño.
- **Relaciones core**: Relaciones desde `ThirdCompany` hacia submódulos deben ser explícitas en el modelo base hasta estandarización via Traits.

---

## 🔐 STATELESS & MULTI-TENANT

- **Stateless**: PROHIBIDO `session()`. Todo el estado reside exclusivamente en el JWT.
- **Multi-tenant**: FILTRA toda query por `company_id` (scope Eloquent global obligatorio en todo modelo).
- **Rutas admin**: Todos los endpoints de alta jerarquía bajo prefijo `v1/support` en `routes/api.php`.

### Derivación de tenant en servidor — nunca confiar en el payload al crear
El `company_id`/`suscriptor_id` de un recurso que se está **creando** NUNCA se acepta como valor del payload del cliente — se deriva en el Service desde `$user->getSuscriptorByRole()` (o equivalente). El `FormRequest` no debe siquiera declarar una regla `exists:` para ese campo cuando lo llena un cliente. El staff (`$user->isStaff()`) es la única excepción autorizada a indicar un tenant explícito (ej. crear un ticket a nombre de un suscriptor).

Caso descubierto: `SupportService::createTicket()` — el `CreateTicketRequest` original aceptaba `suscriptor_id` directo del body (`required|exists:suscriptor,id`, además apuntando a una tabla inexistente: la real es `subscriber`). Cualquier cliente autenticado podía crear tickets atribuidos a otro suscriptor (IDOR de creación). Fix: el campo se eliminó del `FormRequest` y `SupportService::createTicket()` resuelve el suscriptor desde el `reporter` autenticado, salvo que sea staff. Ver tabla de vectores QD más abajo (QD-04).

---

## 🛡️ AUTORIZACIÓN MULTINIVEL (3 Niveles Obligatorios)

Antes de procesar cualquier endpoint, valida en este orden:
1. **USER_ROLE** — permisos específicos del submódulo del usuario
2. **SUBSCRIBER_ROLE** — relación empresa (`company_id` ↔ `suscriptor_id`)
3. **IDOR** — propiedad del recurso específico en `authorize()` del FormRequest

### Exponer permisos al frontend: proyectar la decisión real, nunca reimplementarla (sep-2026)

`GET /v1/company/{company_id}/permissions/mine` devuelve al usuario autenticado su matriz `submódulo → {review, create, update, delete}`, para que el Portal Cliente oculte accesos que el backend igual rechazaría (skill `qdoora-guard`).

Reglas que hacen que este endpoint no sea una brecha:

- **Proyecta, no decide.** `SubscriberService::getOwnSubmodulePermissions()` llama a `User::canOperateOnSubmodule()` celda por celda — la MISMA función que evalúan los FormRequests. Prohibido consultar `users_permission_submodule` directamente para decidir: se desincroniza del `authorize()` real y reintroduce QD-04.
- **Ability `TRANSACTION`**, el default del trait. `SHOW`/`UPDATE` siguen reservados a la ficha de empresa. Un `USER_ROLE` sin `TRANSACTION` recibiría una matriz vacía de todos modos, así que el 403 es la respuesta semánticamente correcta.
- **Payload minimizado**: solo viajan los submódulos con al menos una operación concedida. No se le enumera al cliente lo que NO puede hacer.
- **Nunca dentro de un JWT.** Firmar no cifra: el payload es base64url y lo lee cualquiera, y el frontend debe poder leerlo para renderizar. Además `qdoora-security-iam-expert` veta inyectar arrays de permisos en el token (QD-09).
- **Throttle propio.** El grupo `v1/company` no trae throttle; este GET es repetible y con valor de reconocimiento, así que lleva `throttle.api:general,60,1` (QD-08).

#### El bypass del suscriptor es invariante — preguntarlo una vez

Para `SUBSCRIBER_ROLE`, `canOperateOnSubmodule()` devuelve `ownsCompany($company_id)`: no depende del submódulo ni de la operación. Evaluarlo por celda son cientos de queries para una matriz uniformemente `true`. La regla se nombra UNA vez en `User::bypassesSubmoduleChecks()`, que consultan tanto `canOperateOnSubmodule()` como el servicio de matriz. Prohibido copiar la condición `role === 'SUBSCRIBER_ROLE' && ownsCompany()` fuera de ese método.

#### `usersPermissionSubmodules()` memoiza por instancia

Ese método corre en el `authorize()` de cada request. Antes re-resolvía el suscriptor y **todos** sus módulos (`Subscriber::modules()` dispara ~3 queries) en CADA llamada. Ahora memoiza por instancia los módulos contratados, el catálogo de submódulos y la plantilla de permisos del rol; el permiso directo del usuario NO se memoiza (los endpoints de administración de permisos sí lo mutan).

Gotcha asociado: `->permisosSubmodulo()` **con paréntesis** abre un query builder nuevo e ignora el eager-load. Un `load('permisosSubmodulo')` por sí solo no arregla nada; el fast-path exige comprobar `relationLoaded()`.

### Plantillas de rol: el usuario persiste SOLO extras; la plantilla se resuelve en tiempo de ejecución (oct-2026)

El permiso efectivo de un usuario es `plantilla(role_id) OR extras`. La plantilla vive en `role_submodule_permissions` y `role_submodule_action_permissions`; los extras, en `users_permission_submodule` y `users_permission_submodule_action`, y guardan **únicamente** lo que la plantilla no concede. `User::usersPermissionSubmodules()` y `User::userHasSubmoduleAction()` ya resuelven ese `OR`, así que `AuthorizesClientRequests` y los FormRequests de dominio no cambian.

- NUNCA copiar la plantilla a las filas del usuario al asignarla, y NUNCA propagar a los usuarios al editar una plantilla (`RoleController::update` no toca filas de usuarios): borrar y reescribir destruye sus extras y deja copias que sobreviven a lo que la plantilla quite después.
- TODA escritura de permisos de usuario pasa por `UserPermissionService::syncExtras()`: calcula `extras = enviado − plantilla`, descarta lo heredado (un intento de "desmarcarlo" se ignora: la plantilla lo concede igual) y reemplaza las filas en una transacción. Prohibido insertar en `users_permission_submodule*` desde otro servicio.
- Una habilidad especial extra solo se guarda si su operación base (`requires_operation`) es efectiva (heredada o extra); con trigger `special` no exige base. Las `subscriber_only` nunca se otorgan a un `USER_ROLE`.
- TODO endpoint que reciba `user_id`, `role_id` o `company_id` desde el cliente verifica pertenencia al suscriptor con `find()` + `NotFound404Exception` en español (`SubscriberService::findTeamUser()` / `findSubscriberRole()`); nunca `findOrFail()` con un id suelto (IDOR).
- La matriz que ve el cliente la calcula el backend (`getUsuarioPermissions()`): cada celda y cada habilidad viaja como `{granted, inherited}`. `?role_id=<id>` pide la vista previa con otra plantilla y `role_id=0` ("Sin rol") devuelve la matriz en blanco, extras incluidos. El cliente no deriva lo heredado.
- Auditoría: una sola entrada por guardado (`role_from`, `role_to`, `added`, `removed`), calculada con el delta que el servicio ya tiene, sin consultas extra y sin datos personales.
- Limpieza de datos heredados del modelo anterior (copias de la plantilla en filas de usuario): comando idempotente `php artisan permissions:strip-inherited [--dry-run]`; no cambia permisos efectivos.
- `crearUsuarioTrabajo` NO normaliza permisos: el usuario de trabajo nace sin filas de submódulo ni de empresa (mínimo privilegio) y el suscriptor le asigna plantilla y extras desde su pantalla de permisos; el alta devuelve `data: {id}` para llevarlo allí. `normalizaPermisosUsuario()` (submódulos y empresas) queda solo para el dueño: provisión, empresa nueva y cambio de plan.
- TODA plantilla valida sus códigos de submódulo contra `UserPermissionService::allowedSubmoduleCodes()` (módulos activos del plan y submódulos disponibles) en el `withValidator()` de `CreateSubscriberRoleRequest` y `UpdateSubscriberRoleRequest` (trait `ValidatesSubscriberSubmoduleCodes`): código fuera de lo contratado = 422 con mensaje genérico en español que NO refleja la entrada. Nunca contra el catálogo completo.

```php
// ❌ Incorrecto — copia la plantilla y la propaga: pisa los extras
UsersPermissionSubmodule::whereIn('user_id', $userIds)->delete();
UsersPermissionSubmodule::insert($filasDeLaPlantillaPorUsuario);

// ✅ Correcto — la plantilla se hereda en tiempo de ejecución; el usuario guarda solo extras
$this->userPermissionService->syncExtras($user, $roleId, $submodules, $allowedCodes);
```

### Los endpoints de LECTURA también requieren FormRequest (caso: `VoucherController::getDetalleComprobante`)
La autorización multinivel de arriba **no es un patrón exclusivo de escritura**. Un `GET` con `Request` plano en vez de un `FormRequest` con `authorize()` es tan explotable como un `POST` sin validar: filtra el recurso completo (montos, glosas, razón social de terceros) a cualquier usuario autenticado que adivine o enumere el identificador.

Caso descubierto: `GET /company/{company_id}/voucher/show` usaba `Request` plano, y el Service (`VoucherService::getComprobante`) buscaba el comprobante por `id`+`year` **sin filtrar por `company_id`**. La combinación permitía leer el asiento contable de cualquier empresa del SaaS. El fix fue doble — nunca alcanza con uno solo de los dos:
```php
// ❌ Solo el Service filtra -> si el filtro se rompe o se omite, no hay segunda barrera
Voucher::where('id', $uuid)->where('year', $year)->first();

// ✅ FormRequest con authorize() (frontera HTTP) + filtro forzoso en el Service (frontera de datos)
public function getComprobante(string $uuid, string $year, int $company_id): VoucherResource
{
    $voucher = Voucher::where('id', $uuid)
        ->where('year', $year)
        ->where('company_id', $company_id) // filtro forzoso multi-tenant
        ->first();
    if (!$voucher) throw new GenericException('Comprobante no está disponible.');
    // ...
}
```
Regla: todo controlador que reciba `Request $request` en vez de un `FormRequest` tipado es sospechoso por defecto — revisar si el endpoint expone datos de negocio antes de asumir que "solo lee, no hace falta autorizar".

#### Catálogos compartidos entre módulos: usa `CompanyAccessRequest`, no un FormRequest con permiso de submódulo
Cuando un endpoint alimenta a **varios módulos** (selectores de cuentas, auxiliares, centros de costo, productos), exigir el permiso de un submódulo concreto rompe a los demás consumidores. Para esos casos existe ya `App\Http\Requests\CompanyAccessRequest`: valida **solo pertenencia de empresa** (`SUBSCRIBER_ROLE` → la empresa es de su suscriptor; `USER_ROLE` → `userHasCompanyPermission()`), sin tocar `usersPermissionSubmodules()`. Está en uso en 25+ endpoints de lectura.
```php
// ❌ FormRequest nuevo exigiendo COMPROBANTE:review en el selector de cuentas
// -> rompe Tesoreria y Honorarios, que consumen el MISMO endpoint

// ✅ Reutiliza el estandar existente: solo pertenencia de empresa
public function getAccountsVoucher(CompanyAccessRequest $request, int $company_id)
```
Caso: `AccountPlanController::getAccountsVoucher` (`POST /company/{company_id}/accounts/voucher/filter`) usaba `Request` plano — cualquier usuario autenticado obtenía el plan de cuentas completo de otra empresa cambiando el `company_id` de la URL. **Antes de crear un FormRequest nuevo para un endpoint de solo-lectura por empresa, verifica si `CompanyAccessRequest` ya cubre el caso.**

> Nota de comportamiento: `CompanyAccessRequest::authorize()` retorna `true` si la empresa no existe y delega el fallo a `withValidator()` → responde **422**, no 403 ni 400. Los tests de "empresa inexistente" sobre endpoints que lo usan deben esperar 422.

#### Acciones especiales de submódulo (no son CRUD genérico): `userCanPerformSubmoduleAction()`
Cuando una acción no encaja en `review/create/update/delete` (emitir Nota de Crédito, cambiar consignatario de una DIN, cierre contable anual, crear ticket de soporte), **no agregues una columna booleana nueva** a `users_permission_submodule`. Usa el catálogo de "abilities" nombradas: tabla `submodule_action` (columna `submodule` string → `submodule.code`, igual convención que `users_permission_submodule`/`role_submodule_permissions` — **nunca** `submodule_id`), con `requires_operation` (`review|create|update|delete|special`) y `subscriber_only` (bool). Grants en `users_permission_submodule_action` (usuario) y `role_submodule_action_permissions` (plantilla del rol), ambos con índice único declarado **desde la migración original** — la migración de integridad de agosto 2026 tuvo que parchear retroactivamente 3 tablas de permisos por no tenerlo desde el día uno.

Autorización vía `User::userCanPerformSubmoduleAction(int $companyId, string $submoduleCode, string $actionCode): bool`, único punto de entrada para el FormRequest:
```php
public function authorize(): bool
{
    /** @var \App\Models\User $user */
    $user = Auth::guard('api')->user();
    $companyId = (int) $this->route('company_id');

    return $user->userCanPerformSubmoduleAction($companyId, 'COMPROBANTE', 'NOTA_CREDITO');
}
```
Internamente encadena: bypass `SUBSCRIBER_ROLE` (solo valida pertenencia de empresa) → **candado `subscriber_only`** (bloquea siempre a `USER_ROLE`, sin mirar el pivote — es la defensa para operaciones irreversibles tipo cierre contable, ver HARD REJECT #6) → `userHasCompanyPermission(..., TRANSACTION)` → CRUD base vía `usersPermissionSubmodules()` (se salta si `requires_operation === 'special'`, para acciones sin prerrequisito como crear un ticket de soporte) → grant específico (con el mismo fallback a la plantilla del rol que se describe abajo).

> **Este proyecto no usa `Gate::define()`/`Gate::check()`.** Ningún FormRequest real lo hace — la autorización siempre es un método directo en `User`, llamado desde un switch/if sobre `$user->role` en `authorize()`. No introduzcas Gates de Laravel como patrón nuevo aunque la documentación de referencia de una skill los mencione.

#### `usersPermissionSubmodules()` hereda de la plantilla del rol si no hay override directo — no es solo copia al asignar
A diferencia de lo que sugiere el nombre "plantilla", `role_submodule_permissions` **sí se lee en runtime**: `User::usersPermissionSubmodules()` primero busca un grant directo en `users_permission_submodule`, y si no lo encuentra, cae a `RoleSubmodulePermission::where('role_id', $this->role_id)...`. `User::userHasSubmoduleAction()` replica exactamente esta misma doble ruta para las abilities nuevas. Cualquier refactor de estos métodos debe preservar el fallback — eliminarlo sería una regresión silenciosa para todo usuario sin overrides individuales (la mayoría).

#### CAPA 1 (contratación): `Suscriptor::modules()`/`Subscriber::modules()` retorna una `Collection`, no un Builder
```php
// ❌ Falla en runtime: Collection no tiene whereHas()
$suscriptor->modules()->whereHas('submodulos', fn ($q) => $q->where('code', $codigo))->exists();

// ✅ Collection: flatMap + contains
$suscriptor->modules()->flatMap(fn ($m) => $m->submodulos)->contains('code', $codigo);
```
Antes de este fix, ni `usersPermissionSubmodules()` ni ningún otro método validaban que el módulo siguiera contratado — un usuario conservaba acceso operativo a un módulo que su suscriptor ya había descontratado, mientras el pivote de permisos no se purgara.

#### FormRequests nuevos: usa `AuthorizesClientRequests`/`AuthorizesSupportRequests`, no repitas el switch/case

El switch/case `SUBSCRIBER_ROLE`/`USER_ROLE` de `authorize()` (bypass de suscriptor + `userHasCompanyPermission()` + `usersPermissionSubmodules()`) y el `$user->role === 'ADMIN_ROLE'` inline de Soporte están duplicados en ~150 y ~43 FormRequests respectivamente. **Ningún FormRequest existente fue migrado** — es deuda consciente, no omisión. Pero **todo FormRequest nuevo** debe centralizar esa lógica con los traits en `app/Traits/` (convención real del proyecto, no `app/Http/Concerns/`):

```php
// Portal Cliente
use App\Traits\AuthorizesClientRequests;

class CreaAlgoRequest extends FormRequest
{
    use AuthorizesClientRequests;

    public function authorize(): bool
    {
        return $this->authorizeSubmodule((int) $this->route('company_id'), 'COMPROBANTE', UserOperationSubmodule::CREATE);
        // Habilidad especial: $this->authorizeSubmodule($companyId, 'COMPROBANTE', UserOperationSubmodule::CREATE, 'NOTA_CREDITO_DEBITO');
        // Solo empresa (sin submódulo): $this->authorizeCompany($companyId);
    }
}

// Portal Soporte/Admin
use App\Traits\AuthorizesSupportRequests;

class ReviewAlgoRequest extends FormRequest
{
    use AuthorizesSupportRequests;

    public function authorize(): bool
    {
        return $this->authorizeAdmin(); // patrón dominante real: 42 de 43 FormRequests de Soporte exigen solo ADMIN_ROLE
        // return $this->authorizeSupportStaff(); // excepción — solo si el endpoint es explícitamente de bajo riesgo
    }
}
```

`authorizeSubmodule()` delega en `User::canOperateOnSubmodule()` (nuevo, `match(...) { default => false }` fail-closed desde el día uno), que a su vez delega en `userCanPerformSubmoduleAction()` cuando se pasa `$ability_code`. `User::ownsCompany()` es ahora público — es el mismo chequeo de pertenencia de empresa que antes vivía inline en `userCanPerformSubmoduleAction()`, reutilizado por ambos. No cubre los FormRequests de ficha de empresa que validan `SHOW`/`UPDATE` sin submódulo (`ShowEmpresaRequest`, `ActualizarEmpresaRequest`) — esos quedan fuera a propósito, usa `authorizeCompany()` para ese caso.

Criterio de tipado en esta API: `$operation` va tipado con `UserOperationSubmodule` (conjunto cerrado que refleja las 4 columnas de `users_permission_submodule`; antes era string validado en runtime con un `throw` 406). `$submodule_code` y `$ability_code` siguen siendo `string` porque son catálogos abiertos en BD que ya resuelven fail-closed. **No confundir `UserOperationSubmodule` con `SubmoduleActionTrigger`**: este último tiene el caso extra `SPECIAL` y aplica solo a `submodule_action.requires_operation`. El método legado `usersPermissionSubmodules($code, string $column)` conserva su firma con string — lo llaman ~150 FormRequests con `->value`, el tipado fuerte empieza en la API nueva y no se propaga hacia atrás.

> Gotcha de PHP: un enum backed (`CompanyPermissionAbility::TRANSACTION->value`) **no puede ser el valor por defecto de un parámetro** — "Constant expression contains invalid operations", incluso en PHP 8.2/8.3, porque `->value` no es una expresión constante. Si necesitas un enum como default, tipa el parámetro con el enum mismo (`CompanyPermissionAbility $ability = CompanyPermissionAbility::TRANSACTION`) y extrae `->value` dentro del método.

---

## 🛠️ PATRONES TRANSVERSALES OBLIGATORIOS

### Gestión de Errores
```php
// ❌ TERMINANTEMENTE PROHIBIDO
$record = Model::findOrFail($id);

// ✅ OBLIGATORIO — excepción controlada, mensaje en español
$record = Model::find($id);
if (!$record) {
    throw new CustomException('Registro no encontrado.');
}
```

### Try-Catch en Controladores
```php
// Todo método de controlador DEBE envolver su lógica
try {
    $result = $this->_service->execute($request->validated());
    return new DomainResource($result);
} catch (\Exception $e) {
    $this->logAndResponse($e); // trait HandlesControllerLogs
}
```

### Atomicidad
```php
// OBLIGATORIO cuando una acción afecta múltiples tablas
DB::transaction(function () {
    // operaciones atómicas
});
```

### Correlativos únicos: secuencia Postgres, nunca `count() + 1`
`Model::whereYear(...)->count() + 1` sobre una columna `unique()` es una race condition: dos requests concurrentes leen el mismo `count()` antes de que cualquiera inserte, y el segundo `INSERT` revienta con violación de unicidad. Usar una secuencia nativa de Postgres — atómica, sin locks explícitos:
```php
// Migración
DB::statement('CREATE SEQUENCE IF NOT EXISTS support_ticket_code_seq START 1');

// Generación del código
$seq = DB::selectOne("SELECT nextval('support_ticket_code_seq') AS seq")->seq;
return sprintf('TKT-%d-%05d', Carbon::now()->year, $seq);
```
Caso descubierto: `SupportService::generateTicketCode()` (módulo Soporte/Tickets, Fase 0 de saneamiento, ago-2026). Trade-off aceptado: el correlativo ya no reinicia por año (la secuencia es continua). Si el negocio exige reinicio anual, evaluar una secuencia particionada por año en vez de esta.

### Logging y Auditoría
```php
// OBLIGATORIO en toda creación, mutación o eliminación
// App\Services\Util\LoggerService — métodos: debug|info|warning|error
LoggerService::debug(LoggerOperation::CREATE, LoggerEvent::MODULE_ACTION, $data, $uri, $text, $json);
```

NUNCA se registra en el log texto libre que pueda traer datos de personas (justificaciones, motivos, glosas de cartola, archivos). `LoggerService` ya oculta contraseñas y tokens, pero no esto. En el `catch`, pasa esos campos en el último argumento: `$this->handleError->logAndResponse($e, $request, $op, $event, $user, ['justification', 'reason'])`. Modelo: `BankReconciliationController::LOG_EXCLUDED_FIELDS`.

### Reglas de negocio condicionales: si Angular las exige, el `withValidator()` también debe exigirlas
Cuando un campo es obligatorio **solo si** el registro relacionado tiene cierto atributo (ej. "el auxiliar es obligatorio solo si la cuenta `trabaja_con_auxiliar_con_rut`"), esa condición **no puede vivir solo en el frontend**. Un POST/PUT directo a la API la evade por completo.

Caso descubierto: `formulario-cuenta.component.ts::applyValidators()` exige auxiliar, centro de costo, N° operación y N° despacho según atributos de la cuenta seleccionada — `CreaCuentaVoucherRequest`/`ActualizarCuentaVoucherRequest` no validaban ninguna de esas condiciones antes de este fix.
```php
// ✅ withValidator() resuelve la cuenta acotada al plan de la empresa y replica
// la misma condición que ya aplica Angular
$cuenta = Cuenta::where('id', $accountId)->where('account_plan_id', $planId)->first();
if (($cuenta->trabaja_con_auxiliar_con_rut || $cuenta->trabaja_con_auxiliar_sin_rut) && !$this->input('auxiliary_id')) {
    $validator->errors()->add('auxiliary_id', 'La cuenta seleccionada exige indicar un auxiliar.');
}
```

#### ⚠️ Gotcha: el selector de cuentas (`ListaCuenta`) expone alias, no los nombres de columna reales
`Cuenta::toVoucherNodeArray()` / `SubCuenta` (equivalente) — el método que arma el nodo para `AccountPlanService::getAccountsVoucher()`, consumido por Angular como `ListaCuenta` — renombra columnas al armar el array:
```php
// Cuenta.php / SubCuenta.php — claves del array del selector, NO son atributos Eloquent
$node['wk_operation_number'] = $this->trabaja_con_numero_operacion; // alias
$node['wk_dispatch']         = $this->trabaja_con_numero_despacho;  // alias
```
El frontend lee `account_ctrl?.wk_operation_number` / `wk_dispatch` porque consume ese array. **Si resuelves el modelo Eloquent directamente (ej. en `withValidator()`), usa los nombres de columna reales `trabaja_con_numero_operacion` / `trabaja_con_numero_despacho` — `wk_operation_number`/`wk_dispatch` no existen como atributos del modelo.** Leerlos ahí devuelve `null` (falsy) siempre: la validación compila, pasa code review, y no hace absolutamente nada en producción.

Además, `trabaja_con_centro_costo` **no es una columna** — es un atributo derivado por `App\Traits\DerivesCostCenterRequirement` (`getTrabajaConCentroCostoAttribute()`), calculado desde `AccountRequirementService::isResultAccountCode($cuenta->code)` (código que empieza en `4` o `5`) más `CompanyCostCenterPolicy::allowsFor($cuenta->account_plan_id)` (`Company::allow_cost_center`). Se lee igual que una columna gracias al magic getter de Eloquent (`$cuenta->trabaja_con_centro_costo` funciona sin cambios), pero **no se puede fijar con `Cuenta::create(['trabaja_con_centro_costo' => true])`** en fixtures o seeders — hay que fijar `code` en rango `4xx`/`5xx` y `Company.allow_cost_center = true`.

Antes de escribir una validación que lea un atributo de `Cuenta`/`SubCuenta` copiando el nombre que usa el frontend: verificar en el modelo si ese nombre es la columna real, un alias de serialización, o un accessor derivado.

---

## 💾 PERSISTENCIA Y ALMACENAMIENTO

### Inmutabilidad Histórica
Los módulos **Contabilidad, Nómina, Aduana y Facturación** son de **solo lectura**. Para corregir un registro: genera un **registro de reversa**. NUNCA modifiques el original.

**Dónde va la guardia cuando el Service es compartido con flujos automáticos:** si el método que mutaría el registro histórico (crear/editar/eliminar) es invocado también internamente por otro dominio para centralización automática, la guardia de inmutabilidad **va en el FormRequest (frontera HTTP), nunca dentro del Service**. Ponerla en el Service bloquea también a los llamadores internos legítimos.

Caso descubierto: `VoucherService::crearCuentaComprobante()` es el método que crea líneas de un comprobante manual (`CC`) vía API — pero también es invocado internamente por `TreasuryService`, `HonorariumSlipService` y `VoucherIntegrityService` para centralizar movimientos sobre comprobantes de origen `TS`/`BH`. La regla de "solo `CC` es editable manualmente" solo aplica a la entrada HTTP:
```php
// ❌ Guardia dentro del Service -> rompe Tesorería, Honorarios e Integridad,
// que llaman a este mismo método sobre comprobantes TS/BH legítimos
public function crearCuentaComprobante(array $data, int $company_id): VoucherAccountResource
{
    if ($voucher->voucher_type !== Voucher::ORIGEN_MANUAL) { throw ...; } // NO
    // ...
}

// ✅ Guardia en el withValidator() del FormRequest — solo protege la entrada HTTP
public function withValidator($validator)
{
    $validator->after(function ($validator) {
        $voucher = Voucher::where('id', $this->input('voucher_id'))
            ->where('year', $this->input('voucher_year'))
            ->where('company_id', $company_id)
            ->first();

        if (!$voucher) {
            $validator->errors()->add('voucher_id', 'Comprobante no existe.');
        } elseif ($voucher->voucher_type !== Voucher::ORIGEN_MANUAL) {
            $validator->errors()->add('voucher_id', 'Los asientos de un comprobante generado automáticamente no se pueden modificar manualmente. Corrija el documento de origen y vuelva a centralizar.');
        }
    });
}
```
Antes de escribir una guardia de inmutabilidad por origen: `grep` el método del Service en busca de llamadores internos. Si hay más de uno y no todos comparten el mismo origen permitido, la guardia no puede vivir en el Service.

### Edición de operaciones de Tesorería: en el lugar, con bloqueo por conciliación (oct-2026)
**Excepción aprobada** a la Inmutabilidad Histórica, mientras no exista cierre de período contable. Es coherente con los comprobantes manuales (`CC`), que ya se editan hasta que algo los bloquea.

- TODA edición de una operación de tesorería conserva la cabecera del comprobante (id, folio, fecha y año) y reemplaza sus líneas, aplicaciones y medios de pago en **una sola transacción**: `TreasuryService::revertLines()` + `generateLines()`. NUNCA se implementa como "eliminar la operación y crear otra": cambia folio y fecha, deja huecos en la numeración y puede cruzar la partición del año.
- NUNCA se edita ni elimina una operación con algún medio de pago conciliado: `VoucherIntegrityService::assertTreasuryOperationEditable()` / `assertTreasuryOperationDeletable()`. `cont_bank_reconciliation_match_lines` referencia los asientos por `voucher_account_id` **sin FK**: borrarlos deja la conciliación apuntando a asientos inexistentes sin que la BD lo impida.
- NUNCA edición granular (agregar o quitar una línea por request). Con varios medios de pago no hay forma de saber cuál absorbe la diferencia, y cada clic deja un estado intermedio descuadrado. La UI arma la operación completa y la envía una sola vez.
- El modo de cada aplicación se persiste en `cont_treasury_applications.flow`: sin él, provisión, devolución y desembolso se reaplican como "manual" y escapan de sus validaciones (ej. el tope de saldo acreedor de la devolución).
- Cuando exista cierre de período, la misma guardia exigirá mes abierto; ahí se evalúa pasar a reversa con contra-asiento.

### Bloqueos de conciliación bancaria sobre comprobantes (oct-2026)
TODA vía que cree, edite, anule o elimine líneas de `cont_voucher_accounts` DEBE llamar a `VoucherIntegrityService::assertVoucherBankLocks($voucherId, $voucherYear, $incomingAccounts)` antes de escribir. Es el punto único de los dos bloqueos:
- **Nivel 1:** una línea con cruce vigente no se toca.
- **Nivel 2:** si la cuenta banco ya tiene un corte cerrado a la fecha del comprobante o después, se bloquea el comprobante completo.

`$incomingAccounts` lleva las cuentas mayores `[account_id, sub_account_id]` de las líneas nuevas o cambiadas: sin ellas, agregar una línea de banco a un comprobante de un período cerrado no se detecta. Hoy la llaman `VoucherService`, `Venta` y `Compra`, y `VoucherIntegrityService` la usa internamente.
```php
// ❌ Escribir líneas sin la guardia: se modifica el libro banco de un período cerrado
VoucherAccount::create([...]);
// ✅
$this->voucherIntegrityService->assertVoucherBankLocks($voucher->id, (int) $voucher->year, [[$account->id, $sub_account?->id]]);
```
Un flujo nuevo que escriba asientos (centralización, importación, nómina) también pasa por aquí. Sin la llamada, ningún test existente lo detecta.

### AWS S3 (Único Storage Permitido)
```php
// Almacenar — SOLO ruta relativa en BD
$path = $this->_s3FileService->upload($file); // → "companies/1/logo.png"
$model->file_path = $path;

// Responder al frontend — URL firmada temporal
$url = S3FileService::getSignedUrl($model->file_path);

// En PUT/PATCH — preservar si ya es URL
if (!str_starts_with($request->file_path, 'http')) {
    $model->file_path = $this->_s3FileService->upload($request->file('file'));
}
```
TIENES PROHIBIDO guardar archivos en el disco local del contenedor.

### Otras Reglas de Persistencia
- **`softDeletes()`**: Solo si hay trazabilidad legal requerida. No usar por defecto.
- **MailerSend**: Único proveedor para correos de alta prioridad.
- **Health Endpoint**: `/api/v1/health` — público, stateless, valida DB y Redis activamente.
- **Seeders**: Registrar todo nuevo Seeder en `DataSyncCommand.php` respetando el orden del array `$seeders` para integridad referencial en `migrate:fresh`.

---

## 🧾 SII / FACTURACIÓN ELECTRÓNICA — Patrones descubiertos (billing/emission NC/ND + trazabilidad)

### Columnas de referencia self-FK: una por dominio semántico, nunca reutilizadas
Si dos flujos distintos necesitan "apuntar a otro documento" con significados distintos (ej. RCV manual vs. emisión DTE propia), usa una **columna propia por flujo**, aunque ambas vivan en la misma tabla. Reutilizar una columna existente (`doc_reference_id`, que en `doc_sales` apunta a `core_documents` para el flujo manual RCV) para un significado nuevo (referenciar otra fila de `doc_sales` en una Nota de Crédito/Débito) crea un campo polimórfico ambiguo sin que el esquema lo refleje.
```php
// ❌ Reutilizar doc_reference_id (ya usado por el flujo RCV, apunta a core_documents)
// ✅ Columna nueva y propia, self-FK explícito
$table->foreignId('reference_venta_id')->nullable()->constrained('doc_sales', 'id')->nullOnDelete();
```

### Subqueries correlacionadas: alias SIEMPRE, incluso auto-referenciando la misma tabla
Una subquery que hace `whereColumn` contra la tabla externa, cuando ambas (externa e interna) tienen el mismo nombre sin alias, resuelve la columna contra el **scope más interno** (SQL estándar) — no contra la fila externa. El bug es silencioso: no lanza error, simplemente siempre devuelve 0.
```php
// ❌ Ambiguo: "doc_sales.id" dentro de la subquery se resuelve contra su propio FROM
->addSelect(['related_count' => Venta::selectRaw('count(*)')->whereColumn('chain_root_id', 'doc_sales.id')])

// ✅ Alias explícito en la subquery — sin ambigüedad
->addSelect(['related_count' => DB::table('doc_sales as related_docs')
    ->selectRaw('count(*)')
    ->whereColumn('related_docs.chain_root_id', 'doc_sales.id')
])
```

### Fechas expuestas por accessor en formato d/m/Y: NUNCA `Carbon::parse()` directo
Si un modelo sobreescribe un accessor de fecha para exponerla como string `d/m/Y` (ej. `Venta::getDateAttribute()`), cualquier consumidor que luego haga `Carbon::parse($model->date)` obtiene el resultado **silenciosamente invertido** cuando el día es ≤ 12: PHP/Carbon interpreta strings con `/` como `m/d/Y` (convención EE.UU.), no `d/m/Y`. Esto afectó fechas reales en el XML del DTE (`FchEmis`), no solo un campo nuevo.
```php
// ❌ Ambiguo si $date viene en formato d/m/Y (ej. accessor de Venta)
Carbon::parse($date)->format('Y-m-d');

// ✅ Parseo explícito del formato conocido antes de caer al parseo genérico
if (is_string($date) && preg_match('#^\d{1,2}/\d{1,2}/\d{4}$#', $date)) {
    Carbon::createFromFormat('d/m/Y', $date)->format('Y-m-d');
}
```

### Trazabilidad de cadena documental (`chain_root_id`)
Para reconstruir una cadena de documentos que se corrigen entre sí (ej. Factura → Nota de Débito → Nota de Crédito) sin queries recursivas: cada documento nuevo hereda `chain_root_id = referenciado.chain_root_id ?? referenciado.id` — **siempre la raíz real**, nunca el padre inmediato. Así, la cadena completa de cualquier documento se obtiene con `WHERE id = :root OR chain_root_id = :root`, una sola query indexada.

### Bloque `<Referencia>` del DTE es obligatorio para NC/ND — defensa en profundidad
La Nota de Crédito es el único documento legal para anular/disminuir una factura ya emitida (Nota de Débito para aumentarla) — nunca confíes solo en la validación del `FormRequest` para esta regla de cumplimiento tributario. El builder del XML (`DteBuilderService`) debe lanzar su propia excepción si un tributary_code 56/61 llega sin `reference_venta_id`, incluso si en teoría la capa de entrada ya lo bloqueó.

### Aislamiento de documentos de certificación: discriminador de ambiente + scope global (ago-2026)

Los documentos del Set de Pruebas del SII son **tributariamente falsos** pero viven en `doc_sales` /
`doc_purchases` igual que los reales. Se aíslan con `sii_environment` enum(`certificacion`,`produccion`)
+ un scope global `production` en `Venta` y `Compra`. Mismo patrón que ya resolvió `sii_cafs.environment`.

Se descartaron tablas réplica (`cert_doc_sales`) por una razón que manda sobre la limpieza: **el SII
certifica el software**. Si los documentos de prueba viajaran por otras tablas y otro código, se estaría
certificando un camino que no es el que corre en producción.

**El estampado es OPT-IN, jamás derivado de `company.sii_environment`.** Derivarlo parece más elegante y
es un bug grave: una empresa que todavía está certificando y registra ventas reales en Contabilidad las
vería estampadas como prueba y **desaparecerían de sus propias vistas**. Un falso positivo (datos reales
invisibles) cuesta mucho más que un falso negativo. Solo `SiiCertificationService::emitCase()` declara
`sii_environment => 'certificacion'`; todo lo demás nace `produccion` por default de columna.

**Tres trampas del scope global, todas encontradas en implementación:**

1. **Calificar la columna con el nombre de tabla** (`doc_sales.sii_environment`). Sin calificar,
   `listEmittedSales()` —que hace joins— revienta con `ambiguous column`.
2. **El scope ciega las relaciones.** `SiiCertificationCase::sale()` / `purchase()` requieren
   `->withoutGlobalScope('production')` o el asistente muestra todos los casos "sin documento vinculado".
   Y `Venta::client()` / `Compra::provider()` requieren `->withoutGlobalScope('not_certification')`, o el
   receptor de certificación se resuelve NULL y **el DTE sale con `<Receptor>` vacío** — rechazo seguro
   del SII, que ningún test detecta si no construye el XML.
3. **El scope ciega las búsquedas de unicidad.** `ThirdCompanyService::validaUnicidadPorEmpresa()` necesita
   opt-out: sin él no encuentra el receptor existente y cada emisión de prueba crea uno nuevo, rompiendo
   la idempotencia por RUT.

**Las queries crudas no heredan el scope.** La subconsulta de `related_count` en `ElectronicDocumentService`
usa `DB::table('doc_sales as related_docs')` y lleva el filtro de ambiente escrito a mano.

El receptor auto-provisionado (SII, 60803000-K) se marca con `core_third_companies.is_certification` y se
excluye de la cartera con un scope `not_certification` análogo.

Auditoría: `grep -rn "withoutGlobalScope" app/` debe devolver **exactamente 7** resultados (2 relaciones del
caso, 2 contrapartes, 1 unicidad de terceros, 2 assertLinkable). Cualquier otro es una fuga a justificar.

### Habilitación de emisión (`sii_dte_enabled`): auto-derivado, nunca manual — el gate real de negocio es el salto de ambiente
`core_companies.sii_dte_enabled` **no se setea a mano** — `SiiEnablementService::syncDteEnabledFlag()` lo recalcula (certificado activo vigente Y ≥1 CAF activo con folios disponibles) cada vez que cambia el certificado o el CAF de la empresa (enganchado al final de `CertificateService::store()`/`deactivate()` y `CafService::store()`). Este flag gatea la emisión (`EmitDteRequest`/`EmitBoletaDteRequest`) **en cualquier ambiente**, sin fricción para las pruebas en certificación.

El salto real con riesgo de negocio — `sii_environment`: certificación → producción — es la única acción que pasa por una tabla de solicitudes auditable (`sii_enablement_requests`, único pending por empresa vía unique index parcial de Postgres). `config('sii.require_production_approval')` (env `SII_REQUIRE_PRODUCTION_APPROVAL`, default `true`) decide si esa solicitud requiere aprobación humana de Soporte (`SiiAdminController::approveEnablement/rejectEnablement`, cola cross-tenant en `v1/support/sii/enablement-requests`) o se auto-aprueba en el mismo request — útil para bypasear el paso manual en contenedores de QA/staging sin tocar `deploy/`.
```php
// ❌ Gatear la emisión por el ambiente (bloquearía las pruebas en certificación)
if ($company->sii_environment === 'certificacion') { /* permitir sin más */ }

// ✅ El gate es sii_dte_enabled, independiente del ambiente
if (!$company->sii_dte_enabled) {
    $validator->errors()->add('sii_dte_enabled', 'La emisión electrónica no está habilitada...');
}
```

### `core_documents.can_emit_dte` (catálogo global) vs `sii_dte_enabled` (por empresa) — no confundir, y el seeder debe correr en cada ambiente
`can_emit_dte` (migración `2026_07_01_100900_add_dte_classification_to_core_documents`, default `false`) es un flag del **catálogo de tipos de documento** (`core_documents`, tabla global sin `company_id`), no de la empresa — indica si QdoorA emite ese tributary_code electrónicamente (vs. solo registrarlo). Lo puebla `CoreDocumentsDteSeeder` (11 códigos: 33/34/56/61/52/110/111/112/46/39/41), que **solo corre dentro de `php artisan data:sync`** (no está en `DatabaseSeeder`). Si un ambiente migró (`php artisan migrate`) pero nunca corrió `data:sync`/`db:seed --class=CoreDocumentsDteSeeder` después del `2026-07-01`, la columna queda en `false` para todas las filas: el selector de tipo de `/billing/emission` (filtro cliente `documents.filter(d => d.can_emit_dte)`) recibe una lista vacía **sin ningún error HTTP** — síntoma: pantalla en blanco bajo el header, no un 500. Diagnóstico rápido: `SELECT tributary_code, can_emit_dte FROM core_documents WHERE tributary_code IN ('33','39','52','61')` — si todas son `false`, falta correr el seeder. Esto es independiente de `sii_dte_enabled` (arriba): una empresa sin certificado/CAF igual debe VER los tipos de documento en el selector (solo falla al emitir).

### Integración con web services del SII — patrones descubiertos (benchmark vs libredte-lib-core, jul-2026)

- **Cliente SOAP centralizado (`SiiSoapClientService`)**: toda construcción de `\SoapClient` para el SII pasa por `SiiSoapClientService::client()` (antes estaba duplicada en `SiiAuthService` y `DteStatusService`). El mismo servicio expone `assertEstadoOk($xml, $context)`, que valida el header `ESTADO === '00'` de las respuestas del SII y lanza `GenericException` con la `GLOSA` real. **Regla**: nunca extraigas el dato de una respuesta del SII (SEMILLA/TOKEN/etc.) sin validar antes el `ESTADO` del header — un `ESTADO` de error con dato residual da diagnósticos engañosos.
- **Canonicalización XML-DSig unificada**: toda firma enveloped ante el SII usa `SiiSoapClientService::SIGNATURE_CANONICAL_METHOD` (`EXC_C14N`). Antes `SiiAuthService` usaba `EXC_C14N` y `DteSenderService` `C14N` sin justificación. **Pendiente de re-verificar con un envío real en certificación** — es el candidato #1 a "firma inválida (STATUS=8)" si el SII rechaza.
- **Códigos STATUS del envío DTE (`DteSenderService::STATUS_MESSAGES`)**: la recepción del sobre (`RECEPCIONDTE/STATUS`) NO es binaria. Mapea 1,2,3,5,6,7,8,9,99 a glosas concretas. Dos casos críticos por el reintento propio de QdoorA: **STATUS=5** (token expirado) → `forgetToken()` + reintento con token nuevo; **STATUS=99** ("ya recibido") → si trae `TRACKID` se recupera como éxito, NO se marca rechazado (un timeout de red en un reintento puede provocarlo aunque el SII sí tenga el documento).
- **Estado por sobre vs. por documento**: `DteStatusService::checkStatus()` (QueryEstUp) devuelve el estado del **sobre**; `checkDocumentStatus()` (QueryEstDte) el del **documento individual** y persiste en `DteEnvioItem.individual_status`. Ojo: esa columna es un ENUM de solo 3 valores en BD (`PENDING/ACCEPTED/REJECTED`), así que `mapEstadoDocumento()` no puede persistir `PROCESSING`/`SENT`/etc.
- **RCV — dos servicios distintos, no confundir**: `RcvService` = extracción/reconciliación masiva por período (endpoint interno de portal `www4.sii.cl/consdcvinternetui`, NO API formal — frágil). `RcvActionService` = acciones puntuales por documento contra el web service SOAP **oficial** `registroreclamodteservice` (hosts propios `ws1.sii.cl`/`ws2.sii.cl`, distintos de maullin/palena, vía `SiiEnvironment::rcvActionWsdlUrl()`): `ingresarAceptacionReclamoDoc` (ERM/ACD/RCD/RFP/RFT), `listarEventosHistDoc`, `consultarDocDteCedible`, `consultarFechaRecepcionSii`. Los nombres de función/args están copiados 1:1 de libredte (fuente de verdad funcional). Cada acción de aceptación/reclamo se traza en `sii_rcv_actions` (SENT/FAILED, nunca propaga excepción hacia arriba). No existe WSDL local para este servicio → en tests, mockear el método protegido `callRegistroReclamoDte()`.

### Libro de Ventas / Libro de Compras de certificación (`LibroVentasCertificationService` / `LibroComprasCertificationService`) — ago-2026

Ambos construyen y firman el XML `LibroCompraVenta` (`TipoOperacion` VENTA/COMPRA) que exige el Set de Pruebas del SII (SET LIBRO DE VENTAS y SET LIBRO DE COMPRAS). **Son exclusivos de certificación — NUNCA se emiten en producción.** No son el Libro de Compra-Venta mensual que exige la ley: ese es un módulo productivo distinto, fuera de alcance, a diseñar aparte si se decide construirlo.

- **Fuente de datos, distinta entre los dos**: `LibroVentasCertificationService` deriva de `sii_certification_cases` (documentos que la propia empresa ya emitió) — sin persistencia propia. `LibroComprasCertificationService` deriva de una tabla nueva, `sii_certification_purchase_lines`, cargada a mano desde el asistente: sus documentos son de **proveedores ficticios** que el SII entrega en papel (no existen ni pueden existir como compras reales en `doc_purchases`).
- **Transporte y firma compartidos**: ambos reutilizan `LibroVentasSenderService::send()` para el envío (mismo endpoint `SiiEnvironment::uploadUrl()` — el `cgi_dte/UPL/DTEUpload` ya verificado con `EPR` real del SII para DTE — bajo la hipótesis, confirmada empíricamente, de que el SII despacha por la etiqueta raíz del XML) y el trait `App\Traits\SignsXmlForSii` para la firma XML-DSig. No dupliques esta lógica en un tercer "Libro" si aparece un caso nuevo del Set de Pruebas: extiende el patrón, no lo reinventes.
- **REGLA DURA con doble cierre, verificada con tests de regresión**: cada `SupportSendLibro{Ventas,Compras}Request` valida `sii_environment === CERTIFICACION` en `withValidator()`, y cada servicio (`buildSignedXml()`) repite la misma guarda antes de construir nada — por si se invoca fuera del endpoint. El primer intento del Libro de Ventas NO tenía esta guarda (solo la tenía `emitCase`/`resendCase`) y su `resolutionDate()` tenía una rama de producción funcional: una empresa ya en producción podía haber despachado a `palena` un libro armado con documentos de certificación. Si agregas un tercer "Libro", replica el doble cierre desde el principio.

```php
// ✅ Patrón obligatorio en todo servicio de Libro de certificación
if ($env !== SiiEnvironment::CERTIFICACION) {
    throw new GenericException('... es exclusivo del Set de Pruebas de certificación y no puede emitirse en producción.', 422);
}
```

- **`LibroCV_v10.xsd` es `xs:sequence` estricto — ya rechazó un envío real** (`cvc-complex-type.2.4.a`, mismo código de error que las firmas mal armadas de DTE):
  - `TotMntExe`/`TotMntNeto`/`TotMntIVA`/`TotMntTotal` son **obligatorios en `<TotalesPeriodo>` aunque valgan 0** (sin `minOccurs="0"` en el esquema) — omitirlos cuando la suma es cero rompe el esquema. Fue exactamente lo que rechazó el primer envío real del Libro de Ventas.
  - En `<Detalle>`, `<MntTotal>` va **al final** de la secuencia (después de `IVANoRec`/`IVAUsoComun`/`OtrosImp`/`IVARetTotal`), no junto a `MntIVA`.
  - `<FctProp>` y `<TotCredIVAUsoComun>` viven en `<TotalesPeriodo>`, no en `<Detalle>`.
  - La raíz del XML es `<LibroCompraVenta>`, con `<EnvioLibro ID="...">` anidado adentro — mismo patrón que `<EnvioDTE>`/`<SetDTE>`, no al revés.
  - Los XSD para `schemaValidate()` en tests están empaquetados en `qdoora-api/tests/fixtures/schemas/sii/` (`LibroCV_v10.xsd` + 4 dependencias de `import`/`include`) porque `libredte-lib-core` **no está montado dentro del contenedor de la app** — un test que apunte a esa ruta pasa en el host y falla con "Invalid Schema" en `docker exec`.
- **Semántica del IVA por naturaleza de línea de compra** (`App\Enums\Sii\PurchaseLineNature`), verificada contra `libredte-lib-core/tests/fixtures/books/libro_compras.php` (no hay manual IECV del SII disponible localmente — esa librería es la fuente de verdad de facto):

  | Naturaleza | Dónde va el IVA |
  |---|---|
  | `normal` | `MntIVA` |
  | `iva_uso_comun` | `MntIVA`=0 · `IVAUsoComun` (+ `FctProp`/`TotCredIVAUsoComun` en totales) |
  | `entrega_gratuita` | `MntIVA`=0 · `IVANoRec` código 4 |
  | `retencion_total` | `MntIVA` **(NO cero)** · además `OtrosImp` código 15 · `IVARetTotal` |

  La retención total es el caso contraintuitivo: a diferencia de las otras dos naturalezas "especiales", el IVA sí queda declarado en `MntIVA` — no lo pongas en 0 por analogía con `iva_uso_comun`/`entrega_gratuita`.
- **Fixtures de test de certificado/CAF**: `Crypt::encryptString($password)`, nunca el helper global `encrypt()` — este último serializa el valor, y `CertificateService::loadInMemory()` desencripta con `Crypt::decryptString()` (sin unserializar), así que el `.p12` termina abriéndose con `s:6:"secret";` como contraseña en vez de `secret`.

### Guía de Despacho (DTE 52) desde Portal de Soporte — ago-2026

**Distinción clave: la Guía 52 es un DTE PRODUCTIVO**, a diferencia del Libro de Ventas/Compras que son exclusivos de certificación. No lleva guarda de "solo certificación" propia — la única guarda es la de `SupportEmitCertificationCaseRequest` (Soporte jamás emite en producción), que **no se modifica** de su bloque de ambiente.

- **Traslado interno (`IndTraslado=5`, receptor = la propia empresa)**. La bifurcación ocurre en `SiiCertificationService::emitSaleCase()`: cuando el caso es tipo `'52'` AND `dispatch.ind_traslado === 5`, se resuelve la contraparte vía `resolveSelfCounterparty(companyId)` (un `ThirdCompany` espejo) en vez de la contraparte ficticia de config. Reutiliza el MISMO `thirdCompanyService->crearORecuperarPorRut()` que ya maneja unicidad y multitenancy, pasando `$companyId` explícito. El builder no cambia: lee `$venta->client` sin enterarse de que apunta a la empresa misma.
- **Gotcha del `validated()` silencioso**: `SupportEmitCertificationCaseRequest` carecía de reglas `dispatch.*`. Como el controlador pasa `$request->validated()`, Laravel **descartaba todo el bloque `dispatch`** sin error. Hoy la Guía 52 emitida desde Soporte llegaba al XML sin `<IndTraslado>`, `<TipoDespacho>` ni `<Transporte>`. El Set de Pruebas exige explícitamente "Se debe señalar el tipo de traslado en TODOS los documentos de Guía de Despacho Electrónica" — rechazo silencioso garantizado. **Regla general**: al habilitar un tipo de DTE en un canal nuevo (ej. Soporte), verificar que **TODO su contrato** esté declarado en el FormRequest — no hay punto de inyección en el Service que rescate un campo validado pero no capturado.
- **Gotcha de Pest en tests**: `invocarMetodoPrivado()` está definida en `DteBuilderServiceFactura33Test.php`; redefinir en otro `*Test.php` causa `Fatal Error` (collision de nombres de función global). La solución: definir con un nombre único por caso (`guiaInvocarPrivado`). Solo `SiiFixtures.php` es seguro de compartir vía `require_once`.
- **Semántica verificada contra `DTE_v10.xsd`** (`<IndTraslado>` códigos 1-7, confirmados todos):
  - `5` = Traslado Interno (el caso): **NO lleva `<TipoDespacho>`**, receptor = emisor, documentos sin precio → `MntTotal: 0`.
  - `1` = Operación Constituye Venta, `2` = Venta por Efectuar, etc. — todos llevan `<TipoDespacho>` (1-3) cuando `ind_traslado != 5`.
- **`TipoDespacho` omisión automática**: `emitCase()` detecta `ind_traslado === 5` y setea `tipo_despacho = null` en el payload antes de pasarlo al builder — el builder ya omite cualquier tag cuando su valor es `null`, así que sale limpio sin cambio en `DteBuilderService`.
- **Total cero tolerado**: `createElectronicSale()` acepta ventas de total 0. Probado empíricamente en test: ítem sin precio → `vr_unitary: 0` → total 0 → persistido sin errores de validación.
- **Reuso de transporte productivo**: `DteBuilderService::buildDispatchIdDoc()` + rama `<Transporte>` (para `IndTraslado`/`TipoDespacho`, patente, transportista, chofer, dirección destino) ya estaban implementados para el camino productivo (Portal Cliente). El `DTE_v10.xsd` los exige igual en certificación — **cero cambios de builder**, solo habilitar el contrato en Soporte.

### Cobertura completa de Factura Afecta (33) — patrones descubiertos (jul-2026)

- **`ElectronicDocumentService::computeLines()`/`buildHeader()` es el punto real de persistencia, no el `FormRequest`**: agregar una columna + una regla de validación NUNCA basta. Si el campo nuevo no se agrega también al array que arma `computeLines()` (para ítems) o `buildHeader()` (para cabecera), el dato llega validado hasta el Service y se descarta silenciosamente antes de tocar `Venta::create()`/`VentaItem::create()`. Mismo patrón aplica a `ThirdCompanyService::crearEntidad()`/`actualizaEntidad()`/`crearORecuperarPorRut()`: el Controller (`ThirdController`) usa `$request->all()`, no `validated()`, así que el cuello de botella real está en los arrays armados a mano dentro del Service, no en el `FormRequest`.
- **Tabla nueva `doc_sale_document_references` (1:N) vs. columnas `reference_venta_id`/`reference_cod_ref`/`reference_razon` (1:1)**: son mecanismos conceptualmente distintos y nunca se mezclan. Las columnas 1:1 son para NC/ND (una Factura corregida por una Nota). La tabla nueva es para Factura→Guía(s) de Despacho (una Factura puede referenciar 0, 1 o varias guías). El bloque `<Referencia>` que arma cada mecanismo también difiere: `buildReferencia()` (NC/ND) SIEMPRE lleva `<CodRef>`; `buildReferenciaGuias()` (Factura→Guía) NUNCA lo lleva (confirmado contra los fixtures YAML `033_002/015/016` de libredte-lib-core) — en el modo agregado (>10 guías) usa `<IndGlobal>1</IndGlobal>` + `<FolioRef>0</FolioRef>` + `<RazonRef>`.
- **`sii_boleta_details`/`boletaDetail` se extiende a Factura (33/34) sin migrar tabla**: el campo `IndServicio` no es boleta-exclusivo en el Formato DTE v2.5 (confirmado en `033_009_servicios_periodicos_domiciliarios.yaml`, un caso de Factura). Se reutilizó la tabla existente vía un nuevo gate `DteBuilderService::isFactura()` sumado con `||` al de `isBoleta()` en `buildBoletaIdDoc()` — **nunca modificar `isBoleta()` en sí**, porque `buildReceptor()`/`buildTotales()` tienen ramas boleta-específicas (RUT genérico consumidor final, total exento sin desglose) que no deben aplicar a Factura.
- **`core_taxes` no tenía forma de mapear un impuesto específico al `CodImpAdic`/Anexo 51.5 del SII**: `tributary_code` es del catálogo RCV (espacio de códigos distinto — verificado que `17` en la seed es "IVA anticipado faenamiento carne", no coincide con el Anexo 51.5). Se agregó `core_taxes.sii_cod_imp_adic` (nullable) como la columna real que alimenta tanto `<CdgItem>`/`<CodImpAdic>` en el ítem como `<TipoImp>` de `<ImptoReten>` en Totales — sin poblar esa columna en el impuesto específico, el desglose de Totales queda vacío aunque el ítem tenga `specific_tax_id`.
- **`doc_sale_items.quantity` es `integer` en el schema actual, no soporta cantidades fraccionarias**: el caso real `033_003_iva_anticipado.yaml` usa `QtyItem: 2.5` (harina en toneladas), formato DTE-válido (`Cantidad` es NUM 8.6 con decimales). Esta es una limitación preexistente **fuera del alcance** de la migración de Factura 33 completa — cualquier emisión real con cantidad fraccionaria fallará con `SQLSTATE[22P02]` hasta que se migre esa columna a `decimal`.
- **`GiroRecep`/`DirRecep`/`CmnaRecep`/`CorreoRecep`/`Contacto` viven en la rama por defecto (no-export/no-boleta) de `buildReceptor()`**, compartida por 33/34/52/56/61 — agregar esos campos ahí beneficia a los 5 tipos, no es scope-creep. Pero el **bloqueo de "cliente sin giro" en `EmitDteRequest::withValidator()` se limita explícitamente a `['33','34','56','61']`** (la Guía 52 queda fuera, decisión de producto explícita).

### Aritmética Sii (Venta) — Separación de Responsabilidades
- **`ElectronicDocumentService` es el DUEÑO de los recálculos financieros base**. Toda aritmética que modifique los totales persistidos de una venta (`MntNeto`, `MntExe`, `IVA`, prorrateo por descuentos/recargos globales) debe hacerse aquí antes de llamar a `Venta::create()`.
- **`DteBuilderService` es el DUEÑO de la generación del XML**. No recalcula montos (salvo redondeos al entero más cercano como exige el esquema DTE). Solo mapea lo que `ElectronicDocumentService` persistió hacia los tags XML obligatorios del SII (ej. emitiendo `<IndExe>1</IndExe>`, inyectando `<CodImpAdic>`, etc.). Nunca debe haber discrepancia aritmética entre lo que persiste la BD y lo que viaja en el DTE.

### RCV — Centralización desacoplada de documentos (Fase 1: creación sin items, jul-2026)

> Proceso completo en `qdoora-references/manuales/sii/RCV/proceso.md` (7 puntos). Roadmap acordado con el usuario: **Fase 1 (creación) → Fase 2 (cuentas operativas compra/venta) → Fase 3 (config `total_neto` en auxiliar) → Fase 4 (centralización automática) → Fase 5 (UI de estado + centralización manual)**. Este bloque documenta solo la Fase 1, ya implementada.

- **`RcvService::reconcile()` ya NO delega en `ElectronicDocumentService`** para crear los documentos de un RCV. Ese servicio sigue siendo el dueño exclusivo de la **emisión** de DTE (con ítems reales); para RCV, `reconcile()` ahora llama a `SaleService::creaOActualizaDocumento()` / `PurchaseService::creaOActualizaDocumento()` — métodos nuevos que crean `Venta`/`Compra` **sin ítems**, con los montos ya agregados que trae el `RcvRecord` de staging (`total_neto`, `total_iva`, `total_otros_impuestos`, `total`). `VentaItem`/`CompraItem` se deprecan **solo para el camino RCV** (el flujo manual de compra/venta los sigue usando sin cambios).
- **El documento se crea SIEMPRE tras una extracción RCV exitosa**, con `accounting_status = PENDING`, `sii_status = RECEIVED`, `voucher_id`/`voucher_year = null`. Antes, si `total_otros_impuestos > 0` se lanzaba una excepción que abortaba la creación completa del documento (0 documentos creados por errores de impuestos específicos); ahora el documento se crea igual y el impuesto específico queda pendiente de mapeo manual (`other_tax_id = null`, monto guardado en `total_other_tax`).
- **Idempotencia + inmutabilidad**: `creaOActualizaDocumento()` usa `verifyUniquenessOfSale()`/`verifyUniquenessOfPurchase()`. Si el documento ya existe y **ya fue centralizado** (`voucher_id` seteado o `accounting_status === JOURNALIZED`), el método lo retorna intacto y NO lo actualiza — nunca se pisa un registro contable ya contabilizado (HARD REJECT #6).
- **`centralizarDocumentoRcv()` ya está implementado** (Fase 4 — ver bloque más abajo). `syncAccountingEntries()` (el método existente de centralización manual) NO sirve para este camino porque itera `$sale->items`/`$purchase->items`; los documentos RCV no tienen ítems — por eso la Fase 4 usa un motor propio (`RcvCentralizationService`) que arma el asiento desde los montos agregados.
- **Terceros: usar `ThirdCompanyService::crearORecuperarPorRut()` directo (upsert), nunca `getEntidadByRut()` seguido de creación condicional.** Ese patrón anterior tenía un bug real: `getEntidadByRut($rut, $doc_id=null, ...)` resuelve internamente el tipo de identificación ("RUT", code '03') pero filtra la query por el parámetro `$doc_id` original (literal `null`), no por el id resuelto — nunca hace match y siempre lanza excepción, por lo que la rama `crearORecuperarPorRut()` de fallback jamás se alcanzaba. `crearORecuperarPorRut()` no tiene ese bug (usa el `identification_document_id` que se le pase). El RUT se normaliza sin guion antes de llamar (`str_replace('-', '', ...)`) porque QdoorA persiste el RUT concatenado.
- **`period` de la Venta/Compra creada desde RCV usa `RcvSession::period`** (formato `"MM/YYYY"`, el mismo validado por `RcvExtractRequest` y usado en filtros como `SaleService::getCompanySales()`), **NO** `RcvRecord::sii_period` — ese campo es el `detPcarga` interno del SII, formato `YYYYMM` (ej. `202606`), un campo totalmente distinto que solo sirve para trazabilidad del staging. Confundir ambos rompe cualquier filtro por período en la lista de documentos.
- **Nuevo Enum `App\Enums\Sii\RcvEventCode`** (`A`=acuse automático, `C`=acuse explícito, `P`=pagado al contado, `G`=acuse en guía de despacho), cast en `RcvRecord::sii_event_code`.
- **`doc_purchases.total_exento` es columna nueva** (migración `add_total_exento_to_doc_purchases`, decimal 12,2 default 0). `doc_sales.total_exento` ya existía. No confundir: antes de esta fase, compras extraídas por RCV no tenían dónde guardar el monto exento.
- **Gotcha de fechas en compra RCV — `acknowledgment_date`/`reception_date` son `NOT NULL` en `doc_purchases`, pero su fuente puede venir `null`**: `RcvRecord::sii_receipt_date` (`detFecAcuse`) queda `null` cuando el acuse es automático (código `A`, sin evento explícito del receptor aún) — confirmado en el JSON real de ejemplo. Mapeo correcto: `acknowledgment_date = sii_receipt_date ?? received_at ?? emitted_at` y `reception_date = received_at ?? emitted_at` (encadenado porque `received_at` también es nullable en el schema, aunque en la práctica siempre viene poblado por `detFecRecepcion`). **Nunca asignar `sii_receipt_date` directo sin este fallback** — revienta el insert con `SQLSTATE[23502]`.

### RCV — Fase 2: operativa compra/venta en el plan de cuentas (jul-2026)

- **Columna `rcv_operation`** (enum `App\Enums\AccountRcvOperation`: `purchase`|`sale`, nullable) en `cont_accounts` y `cont_sub_accounts`. Marca si la **cuenta mayor** opera en compra o venta (nunca ambas → un solo enum, no dos booleanos). `null` = no participa en RCV compra/venta. Persistido como `string(10)` + cast a enum (mismo patrón que `sii_event_code`), NO enum nativo de Postgres.
- **`rcv_operation` es leaf-only, igual que `account_category_id` (cuenta maestra)**: solo la cuenta mayor (último nodo) la tiene. En `CuentaService::actualizaCuenta` va dentro del bloque `if (!$tieneHijos)` (junto a `account_category_id`/`ifrs_code`), NUNCA en el bloque de "operatividad heredable" (`trabaja_con_*`). `getDetalleCuenta()` la devuelve `null` cuando la cuenta tiene hijos. `ActualizaCuentaRequest::withValidator()` rechaza `rcv_operation` si la cuenta posee subcuentas.
- **Herencia al CREAR subcuenta, no en cada update**: `SubCuentaService::crearSubCuenta()` hereda `rcv_operation` del padre **solo si la clave NO viene en el request** (`array_key_exists`, no `??`). Esto es clave: el front pre-llena el valor heredado, y si el usuario elige "Ninguna" manda `null` **explícito** que debe respetarse — con `??` el `null` re-heredaría por error. Regla general: para campos donde `null` es una opción válida del usuario y además hay herencia, distinguir "ausente" de "null explícito" con `array_key_exists`.
- **Frontend (`fuse-starter`)**: nueva `app-config-card` "Operativa Compra / Venta" con `mat-radio-group` (Ninguna/Compra/Venta) en `formulario-cuenta` (gated `@if(tieneHijos)` = solo hoja) y `formulario-subcuenta` (siempre, la subcuenta es cuenta mayor). El modelo TS `Cuenta`/`SubCuenta` lleva `rcv_operation?: 'purchase'|'sale'|null`. Ojo: el getter `tieneHijos` del componente está **invertido** (`return !this.cuenta_tiene_hijos`) — significa "NO tiene hijos".
- **Aún no se consume**: la Fase 2 solo captura la operativa. El servicio para **listar** cuentas por operativa (que pide el Punto 2 del proceso) se agrega en Fase 3, cuando el auxiliar lo necesite.

### RCV — Fase 3a (backend): cuentas afecto/exento por auxiliar (jul-2026)

> **Revisión (jul-2026)**: la config pasó de UNA cuenta de `total_neto` a DOS cuentas por naturaleza — **valor afecto** (`total_neto`) y **valor exento** (`total_exento`) — vía el discriminador `value_type` (enum `App\Enums\RcvValueType`: `affected`|`exempt`). Migración alter `add_value_type_to_cont_rcv_net_accounts` (agrega la columna default `'affected'` y rehace el unique). El nombre de tabla/modelo se mantiene (`cont_rcv_net_accounts` / `RcvNetAccount`).

- **Tabla `cont_rcv_net_accounts`** (modelo `App\Models\Empresa\RcvNetAccount`): config **por auxiliar, naturaleza y tipo de valor** de la cuenta mayor que recibe el afecto/exento al centralizar. Columnas: `company_id`, `third_company_id` (auxiliar), `operation` (`purchase`|`sale`, cast `AccountRcvOperation`), `value_type` (`affected`|`exempt`, cast `RcvValueType`), `account_id`+`sub_account_id` (clave compuesta), `auxiliary_id` y `cost_center_id` (nullable). `unique(company_id, third_company_id, operation, value_type)` → un auxiliar cliente+proveedor tiene hasta **4 configs** (venta-afecto, venta-exento, compra-afecto, compra-exento). El rol se deriva de sus `AuxiliaryAccount` (categorías CLIENTE_NACIONAL/PROVEEDOR_NACIONAL); `es_cliente`/`es_proveedor` fueron eliminados de `core_third_companies`.
- **`RcvNetAccountService`** es el dueño: `getConfig` (todas las filas del auxiliar), `getConfigForOperation(company, third, operation, valueType)` (una fila, la consume la Fase 4), `guardarConfig` (updateOrCreate por auxiliar+operation+**value_type**; el `value_type` ausente se asume `affected` con `?? RcvValueType::AFFECTED->value` **resolviendo el raw ANTES del `instanceof`** — acceder a `$data['value_type']` inexistente revienta como `ErrorException` en test), `eliminarConfig(company, third, operation, valueType)`, `checkPrerequisites`, `wipeConfigsForAccount`. Valida que (1) la cuenta esté marcada `rcv_operation` de la misma naturaleza, (2) las cuentas maestras requeridas estén asignadas, (3) auxiliar/centro de costo obligatorios **según los flags de la cuenta** (`trabaja_con_auxiliar*`/`trabaja_con_centro_costo`), NO según el auxiliar dueño.
- **Prerrequisitos por naturaleza** (`REQUIRED_MASTERS`): venta necesita cuentas maestras `CLIENTE_NACIONAL` + `IVA_DEBITO_FISCAL` asignadas; compra `PROVEEDOR_NACIONAL` + `IVA_CREDITO_FISCAL`. Se verifican con `AccountPlanService::checkCategoryAssociationByCode()` (`obtenerAsociacionPorPlan` → `['tipo' => null]` si no está asignada). **`IVA_DEBITO_FISCAL`/`IVA_CREDITO_FISCAL` se agregaron a `App\Constants\AccountCategories`** (ya existían como categorías sembradas en BD desde `create_account_plan`); `PROVEEDOR` fue renombrado a `PROVEEDOR_NACIONAL` en la migración `2024_11_08`.
- **Selector de cuentas operativas**: `AccountPlanService::getAccountsByRcvOperation(company_id, operation)` devuelve el **mismo shape que `getAccountsVoucher`** (`account_id` = id del nodo, `type` = cuenta|subcuenta, + flags `wk_auxiliary_rut`/`wk_auxiliary_concept`/`wk_cost_center`). El servicio de guardado traduce (nodo_id, type) → clave compuesta (account_id, sub_account_id) en `resolveNode()`.
- **Restricción del Punto 2 (link con Fase 2)**: al cambiar `rcv_operation` de una cuenta/subcuenta, `CuentaService`/`SubCuentaService::actualiza` detectan el cambio (`old?->value !== nuevo`) y llaman `RcvNetAccountService::wipeConfigsForAccount()` para borrar las configs de auxiliares que referenciaban ese nodo.
- **Endpoints**: `GET api/v1/account/plan/company/{company_id}/accounts/rcv-operation/{operation}` (cuentas operativas), y sobre el auxiliar `GET|POST api/v1/company/{company_id}/entity/{third_company_id}/rcv-net-account` + `DELETE .../{operation}/{value_type}`. El POST body ahora exige `value_type` (`affected`|`exempt`). Auth company-level (`CompanyAccessRequest` / `SaveRcvNetAccountRequest` con `userHasCompanyPermission`).
- **Fase 3b (frontend) — hecho**: diálogo `dialog/rcv-net-account-config` (patrón `qdoora-dialog-creator`, ancho `.dialog-panel`), abierto con un botón "Configurar" en el formulario de entidad (visible solo si `hasContabilidad && hasAccountPlan && entidad.id && (is_client||is_provider)` → getter `canConfigureRcvNet`). Una config-card por naturaleza aplicable (venta si cliente, compra si proveedor) con estado de prerrequisitos y **dos bloques de cuenta por naturaleza: Valor afecto y Valor exento** (`SlotState[]`), cada uno con su selector (`getAccountsByRcvOperation`) + centro de costo cuando la cuenta lo exige (`CostCenterService.getCostCenters(0, 9999)`) + guardado propio (payload con `value_type`). **Decisión de diseño**: cuando la cuenta exige auxiliar (`wk_auxiliary`), se usa automáticamente el mismo auxiliar configurado (`third_company_id`), sin selector aparte — el hint del proceso apuntaba a `getAccountsAuxiliaryFilter`, pero ese método devuelve CUENTAS (no auxiliares/`ThirdCompany`), así que no aplica. Métodos frontend: `getAccountsByRcvOperation`, `getRcvNetConfig`, `saveRcvNetConfig`, `deleteRcvNetConfig(..., value_type)`.

### RCV — Fase 4 (backend): centralización automática de documentos (jul-2026)

- **`RcvCentralizationService` es el motor compartido** (`App\Services\Contabilidad`). `SaleService::centralizarDocumentoRcv(Venta, User)` y `PurchaseService::centralizarDocumentoRcv(Compra, User)` (antes stubs) construyen una **spec** con la naturaleza (montos, master codes, `base_side`/`third_side`, `tax_module`, etc.) y delegan la resolución + armado del comprobante. **Ownership (HARD REJECT #4)**: el motor NO muta la `Venta`/`Compra` — solo arma el `Voucher` + `VoucherAccount` (como `VoucherIntegrityService`) y devuelve la llave; el servicio dueño hace el `update()` del documento (`voucher_id`, `voucher_year`, `accounting_status = JOURNALIZED`) dentro de su propia `DB::transaction`.
- **Resolución de cuentas por monto** (`resolverCuentas(spec)` → `['lines' => [...], 'missing' => [...]]`, conceptos `afecto`/`exento`/`iva`/`otros`/`tercero`):
  - **afecto** (`total_neto`) → `RcvNetAccountService::getConfigForOperation(..., 'affected')` (config Fase 3). Honra `auxiliary_id` + `cost_center_id` de la config (por eso NO se reusa `persistAccountingEntries`, que fuerza un auxiliar único y `cost_center = null`).
  - **exento** (`total_exento`) → `getConfigForOperation(..., 'exempt')`, **cuenta propia**. Solo se agrega la línea si `total_exento > 0`; si falta la config, entra en `missing`.
  - **IVA** → `CompanyService::getAccountFromImpuesto(company, vat_id, 'venta'|'compra')` (cont_tax_accounts); si el impuesto no está configurado (lanza `GenericException`, se captura) cae al **fallback maestra** `IVA_DEBITO_FISCAL` (venta) / `IVA_CREDITO_FISCAL` (compra) vía `checkCategoryAssociationByCode`. Las dos fuentes que el usuario pidió. La línea `iva` se imputa siempre al **auxiliar del documento** (`spec['third_id']`, ver `buildLine` en `RcvCentralizationService::resolverCuentas()`).
  - **otros impuestos** → cont_tax_accounts por `other_tax_id`; como el RCV llega con `other_tax_id = null`, casi siempre cae en `missing` (flujo manual, proceso Punto 7). A diferencia del IVA, esta línea **no** lleva el auxiliar del documento: para el resto de los impuestos manda la configuración de la propia cuenta (auxiliar/centro de costo), igual que en la configuración manual.
- **Excepción de IVA GENERAL — su auxiliar lo aporta la centralización, no la configuración (ago-2026)**: solo para `Impuesto::TRIBUTARY_CODE_IVA_GENERAL` ('14'), la cuenta de impuesto (`ImpuestoEmpresa::esIvaGeneral()`) se configura **sin auxiliar** aunque la cuenta maestra lo exija (`trabaja_con_auxiliar_con_rut`, forzado por `AccountPlanService::assignMasterAccount()`). El resto de los impuestos sigue exigiendo auxiliar/centro de costo según los flags de su propia cuenta — **no** es una regla del propósito `AccountingImputationPurpose::TAX_PURCHASE`/`TAX_SALE` (eso afectaría a todos los impuestos por igual), sino una excepción **por dueño**: `AccountingImputationService::providedAtRuntime(?Model $owner, $purpose)` amplía `$purpose->provides()` con `'auxiliary'` solo cuando `$owner instanceof ImpuestoEmpresa && $owner->esIvaGeneral()`. Se usa en `save()` (al guardar) y en `recalculateOne()` (al recalcular por cambios de flags de la cuenta — requiere `imputable` eager-loaded, ver `syncAfterAccountFlagsChanged`/`syncAfterCompanyCostCenterToggled`). El centro de costo **no** se exime: ya es derivado (empresa con centro de costo + cuenta de resultado) y las maestras de IVA son cuentas de balance (tipo 1/2), así que nunca lo piden. Frontend: `TaxAccountConfigDialogComponent` (rama `isIvaGeneral`) dejó de pedir auxiliar/centro de costo; la rama de otros impuestos no cambió. Migración `2026_08_01_120000_clear_iva_general_imputation_auxiliaries` limpia `auxiliary_id` y `needs_review` de imputaciones de IVA GENERAL preexistentes.
  - **total** → maestra `CLIENTE_NACIONAL`/`PROVEEDOR_NACIONAL`; es la línea de cobro/pago (`max_amount_application = total`, para tesorería).
- **Sentidos del asiento**: venta = **afecto + exento + IVA + otros** al **haber**, total al **debe**; compra al revés (afecto/exento/IVA/otros al **debe**, total al **haber**). Afecto y exento van a cuentas separadas (cada una con su config), así el comprobante **cuadra** (`debit == credit`).
- **Si falta ≥1 cuenta → `GenericException` con el detalle y NO se crea voucher**: el documento queda `PENDING` (No centralizada) para completarse y centralizarse manualmente (Fase 5). `resolverCuentasCentralizacion(doc)` expone el desglose (resueltas + faltantes) sin crear nada — lo consumirá el modal de la Fase 5.
- **Auto-centralización + usuario sistema**: `reconcile(RcvSession, ?User $user = null)` intenta `centralizarDocumentoRcv()` de cada documento recién creado (dentro de un `try/catch (GenericException)` que se traga config incompleta → queda PENDING). **Con usuario** (reconciliación manual, `RcvController::reconcile` pasa el `$user`) el comprobante queda a su nombre; **sin usuario** (`ExtractRcvJob`/scheduler → `reconcile($session)`) se contabiliza como **sistema**. Para eso `VoucherService::crearCabeceraComprobante(array, ?User $user, ...)` es nullable y hace `created_by_user_id = $user?->id ?? 0` — la columna `cont_vouchers.created_by_user_id` es `BIGINT NOT NULL` **sin FK** (ver `create_voucher_partition`), así que `0` es un centinela válido de "sistema". `centralizarDocumentoRcv(doc, ?User $user = null)` acepta null y lo propaga. Así el job agendado hace el proceso completo: **extracción → creación/edición → centralización**.
- **Reusa el camino de voucher probado**: `VoucherService::crearCabeceraComprobante` (crea partición `voucher_YYYY` si falta) + `crearCuentaComprobante` por línea; el `VoucherAccountObserver` recalcula cuadratura/estado. `Venta::date`/`Compra::date` tienen accessor que ya devuelve `d/m/Y` (formato que espera `crearCabeceraComprobante`). Voucher: `type = TRASPASO`, `voucher_type = LIBRO_VENTA`/`LIBRO_COMPRA`, `norma = AMBOS`, `currency = CLP`.
- **Tests**: `tests/Feature/Contabilidad/RcvCentralizationTest.php` (12) — resolución afecto/IVA/tercero (incluye auxiliar en la línea IVA), exento en cuenta propia, exento faltante, faltantes (afecto sin config / IVA+tercero sin maestras), E2E que crea el comprobante cuadrado (119000 debe = 119000 haber) y marca JOURNALIZED, centralización **sin usuario** (voucher `created_by_user_id = 0`), guardas de inmutabilidad, y la excepción de auxiliar de IVA GENERAL (se configura sin auxiliar / otro impuesto lo sigue exigiendo / el recálculo no lo vuelve a marcar `needs_review`). Falta la **Fase 5** (filtro de estado No centralizada/Centralizado + modal de centralización manual con desglose de cuentas).

### Plan de Cuentas — Nuevos campos de operatividad (jul-2026)

- **`trabaja_con_auxiliar_sin_rut`** (boolean): renombrado desde `trabaja_con_auxiliar`. Auxiliar identificado "como concepto" (sin RUT). Aplica a `cont_accounts`/`cont_sub_accounts`.
- **`trabaja_con_otros_impuestos`** (boolean): marca cuentas asociables a la centralización de documentos con Otros Impuestos (RCV/SII). Patrón idéntico a `trabaja_con_centro_costo` (herencia padre→hijo dentro de "Configuracion Operativa").

---

## 🛃 ADUANA ↔ AUXILIARES — Rol Consignatario (oct-2026)

Diseño: `docs/designs/2026-10-08-sincronizacion-consignatario-auxiliar.md` · plan: `docs/implementations/2026-10-08-sincronizacion-consignatario-auxiliar.md`.

- **El auxiliar manda.** Todo consignatario (`aduana_agent_consignees`, `type = CONSIGNATARIO`) de una empresa con módulo Aduana se vincula a un auxiliar (`core_third_companies`) por `third_company_id`. La copia de los campos compartidos (documento, nombre, dirección, tipo de persona) vive en ambos lados y se mantiene **solo** a través de `ConsigneeAuxiliarySyncService`; ante conflicto gana el auxiliar. Comuna/municipio y país **no** se sincronizan (los catálogos core y Anexo51 no coinciden; ver `PENDIENTE.md`).
- **Toda escritura pasa por el servicio dueño.** El orquestador nunca hace `create/update` sobre el modelo ajeno: muta el auxiliar con `ThirdCompanyService` y el consignatario con `AduanaAgentService`. Para evitar rebote y dependencia circular, `crearEntidad`, `actualizaEntidad`, `storeConsignee` y `updateConsignee` reciben `bool $propagate = true`; el orquestador los llama con `false`, y los servicios se resuelven con `app()` dentro del método (nunca por constructor).
- **`ConsigneeFieldMapper` es puro** (sin base de datos): normaliza documentos (`03` RUT → solo dígitos y `K`; otros → sin espacios) y traduce `natural`/`juridica` ↔ `NATURAL`/`JURIDICA`. Compara siempre documentos normalizados: el auxiliar guarda el RUT plano y el formulario de Aduana lo envía con máscara.
- **Guardia de módulo:** la sincronización solo actúa si el suscriptor tiene `Module::ADUANA` (`isActive()`). Con solo Contabilidad el rol no se asigna (403).
- **Cliente implica Consignatario** (Aduana + Contabilidad): un auxiliar con cuenta `CLIENTE_NACIONAL` (categoría efectiva: la de la subcuenta si existe; si no, la de la cuenta) es también consignatario. Lo deriva `syncImpliedConsignee()` desde los únicos tres puntos que escriben `cont_auxiliary_accounts` (`asegurarCuentasPorCategoria`, `crearEntidad`, `actualizaEntidad`). Sin documento o dirección **no falla**: queda pendiente hasta completarlos. Quitar la cuenta o desmarcar el rol no elimina el consignatario. Clientes existentes: `aduana:link-consignees --from-clients` (no entra en `data:sync` porque crea registros).
- **Exigencia al editar desde Auxiliares:** con Aduana, Contabilidad y plan de cuentas, un auxiliar que ya es consignatario no se guarda sin cuenta `CLIENTE_NACIONAL` (`assertConsigneeKeepsClientAccount`, 422, dentro de la transacción). Solo en ediciones del usuario (`$propagate = true`); crear un consignatario en Aduana **no** asigna la cuenta.
- **Persona natural vinculada:** su nombre lo manda el auxiliar y es de solo lectura en Aduana (el auxiliar lo guarda en partes). Un auxiliar global (`is_standard`) no se edita desde Aduana (403).
- **Despachos:** `aduana_dispatches` **no tiene** `consignee_id` ni `consignee_*`. El consignatario de una DIN queda como **copia** (RUT, nombre, código, dirección…) en `aduana_dispatch_identifications` (en el DUS solo `consignee_name`, sin RUT). Tesorería lo resuelve por RUT normalizado dentro de la empresa (`TreasuryDispatchService::findConsigneeOfDispatch`). La sincronización **jamás reescribe** esas copias.
- **`authorize()` nunca devuelve `true` a ciegas** en un FormRequest con `{company_id}` en la ruta: usar `AuthorizesClientRequests::authorizeCompany()`. `StoreConsigneeRequest` y `UpdateConsigneeRequest` lo hacían y permitían crear/editar en otra empresa (se corrigió con tests de aislamiento).
- **Índice:** `uq_aduana_consignee_active_aux` (único parcial: `company_id` + `third_company_id` para consignatarios no eliminados). Un consignatario eliminado se **restaura** (mismo id) en lugar de recrearse.

---

## 👥 AUXILIARES — Ficha por secciones (dic-2026)

Diseño: `docs/designs/2026-12-05-auxiliar-ficha-dividida.md` · plan: `docs/implementations/2026-12-05-auxiliar-ficha-dividida.md`.

- **Una sección por endpoint:** `PUT /{company_id}/entity/{id}/basic` (documento, RUT, tipo de persona, nombres y correo), `/location` (giro, contacto, teléfono, país, región, ciudad, dirección) y `/roles` (cuentas asociadas, Empleado y Consignatario). Los tres usan `ActualizarEntidadRequest` (por eso `id` y `name` son obligatorios en cada petición) y el servicio aplica **solo los campos de su sección**: `ThirdCompanyService::actualizaDatosBasicos`, `actualizaLocalizacion` y `actualizaRoles`. El `PUT /{id}` completo sigue vivo para emisión, honorarios y su importación.
- **El `{id}` de la ruta manda sobre el del cuerpo**, siempre filtrado por `company_id` (`obtenerEntidadEditable`: `find()` + excepción en español 404; auxiliar estándar → 403). Un `id` manipulado en el cuerpo no edita otro registro.
- **Sin datos personales en logs:** los controladores de sección registran solo `Id` y `company`, nunca `$request->all()` (correo, teléfono, dirección).
- **`/roles` recibe códigos de rol, no cuentas:** el cuerpo es `{ id, roles: string[] }` (`ActualizarRolesEntidadRequest`, lista blanca del catálogo). `roles` ausente se rechaza (422); `roles: []` quita los roles que el auxiliar tiene y puede perder. La cuenta de cada rol la resuelve el backend desde el plan de la empresa, y las asociaciones que no son de rol nunca se tocan. `cuentas` sigue existiendo solo en el `PUT /{id}` completo (`sincronizarCuentasAsociadas`, compartido con `actualizaEntidad`), que filtra cada cuenta por el plan de la empresa (404 si no es suyo) y enruta las de rol por el motor de roles.
- **Perfil de empleado:** `EmployeeService::syncProfileFromAuxiliary` hace `updateOrCreate` y pisa con `null` lo que no recibe (correo corporativo, nacionalidad). Desde una sección parcial entrégale siempre los valores vigentes del auxiliar y del perfil (`propagarDatosAModulos`, y `$datosRoles` en `actualizaRoles`); nunca el payload parcial.
- **El detalle informa los roles:** `ThirdCompanyDetailResource` devuelve `roles` (`code`, `name`, `status` `COMPLETE`|`INCOMPLETE`, `missing_facets`) calculado por `AuxiliaryRoleService::rolesOf()` desde el catálogo de roles y los módulos de la empresa (ver «Roles del auxiliar como dato»). `es_cliente`, `es_proveedor`, `es_emisor` e `is_disbursement` siguen saliendo, derivados del catálogo y `@deprecated`, solo hasta que `formulario-entidad` migre a `roles`. El cliente no debe recalcularlos cruzando catálogos.
- **RCV no tiene endpoint de auxiliar:** se configura con `rcv-net-account` (`AccountingImputationController`, dueño único de las imputaciones).

### Asociaciones de cuentas del auxiliar (`cont_auxiliary_accounts`, ficha CUE, dic-2026)
Diseño: `docs/designs/2026-12-05-auxiliar-asociaciones-cuentas.md`.
- **Los roles viven en el catálogo `cont_auxiliary_roles`** y se persisten en facetas por módulo (ver «Roles del auxiliar como dato»). La faceta de cuenta es una fila de `cont_auxiliary_accounts` cuya cuenta mayor efectiva (subcuenta si existe; si no, la cuenta) tiene una maestra que concede el rol (`cont_account_categories.auxiliary_role_id`: Cliente, Proveedor, Emisor, Empleado, Desembolso, Desembolso por pagar). Consignatario es la faceta `CONSIGNEE` del rol Cliente con Aduana, y la ficha de Nómina la faceta `EMPLOYEE_PROFILE` del rol Empleado. La asociación también es lo que hace que una cuenta con auxiliar con RUT ofrezca solo los auxiliares asociados a ella en un comprobante.
- **Dueño único:** `ThirdCompanyService` (`cuentasAsociadas`, `cuentasDisponibles`, `agregarCuenta`, `quitarCuenta`). Ningún otro servicio escribe `AuxiliaryAccount`.
- **Endpoints** (`entity/{id}/accounts`, `GestionarCuentasAuxiliarRequest`): `GET` lista, `GET /available`, `POST {account_id, type}` y `DELETE /{association_id}`. `type` (`cuenta`|`subcuenta`) viaja siempre: un `account_id` suelto es ambiguo. La fila guarda `account_id` = la Cuenta (padre, si es subcuenta) y `sub_account_id` = la subcuenta o `null`.
- **`company_id` forzoso en cada fila** (se toma del auxiliar, nunca del request) y toda consulta filtra por él. Las filas anteriores a dic-2026 estaban en `NULL`: la migración `2026_12_05_120000_backfill_company_id_cont_auxiliary_accounts` las rellena; sin ella no aparecen en el listado.
- **Agregar valida en el servidor:** la cuenta pertenece al plan de la empresa, es cuenta mayor (una Cuenta con subcuentas se rechaza), es compatible con el tipo de auxiliar (con RUT / de concepto; incompleto ⇒ 422), no está duplicada, y si su maestra concede un rol se completan las demás facetas aplicables del rol (`AuxiliaryRoleService::completeFromAccount()`) y se heredan los defaults RCV (`heredarCuentasRcvPorDefecto`). La unicidad por rol la garantiza la estructura (una cuenta por maestra y plan; no se asocia dos veces la misma cuenta): ya no existe la regla de prefijos CLIENTE/PROVEEDOR.
- **Quitar solo se bloquea para las cuentas de una maestra que concede rol** (`AuxiliaryRoleService::categoryGrantsRole()`, catálogo de roles): 422 «modifique los roles en ROL». Cualquier otra cuenta se puede quitar **aunque el auxiliar tenga movimientos**: la asociación es configuración, no historia. **NUNCA** quitar una asociación elimina o modifica asientos, comprobantes ni imputaciones.
- **Vista inversa desde la cuenta mayor (botón AUX del plan de cuentas, dic-2026):** la misma tabla se gestiona también desde la cuenta. Rutas `entity/accounts/{type}/{account_id}/auxiliaries` (`GET`, `GET /available`, `POST {auxiliary_id}`, `DELETE /{association_id}`; `GestionarAuxiliaresCuentaRequest`, el `type` viaja en la ruta). Se declaran **antes** de `/{id}` en el grupo `entity`. Diseño: `docs/designs/2026-12-05-plan-cuentas-asignacion-auxiliares.md`.
  - **NUNCA dupliques las reglas:** `agregarAuxiliar` y `quitarAuxiliar` resuelven la cuenta (`resolverCuentaMayor`: del plan de la empresa, Cuenta con subcuentas ⇒ 422) y **delegan** en `agregarCuenta`/`quitarCuenta`. Así CUE y AUX aplican siempre las mismas reglas (duplicado, compatibilidad, una sola Cliente/Proveedor, bloqueo de las cuentas de rol al quitar). Una regla nueva de asociación se escribe una sola vez, en esos dos métodos.
  - **Disponibles para la cuenta:** según el flag de la cuenta, con RUT ⇒ auxiliares con `rut` y documento; de concepto ⇒ sin ambos; se excluyen los ya asociados y los `is_standard`; una cuenta que no trabaja con auxiliar devuelve lista vacía + mensaje. Devuelve todo liviano (id, RUT, nombre); con decenas de miles de auxiliares hay que pasar a búsqueda en servidor (pendiente de la fase masiva).

### Roles del auxiliar como dato (dic-2026)
Diseño: `docs/designs/2026-12-06-roles-auxiliar-como-dato.md` · plan: `docs/implementations/2026-12-06-roles-auxiliar-como-dato.md`. **Esta sección reemplaza** las viñetas anteriores que hablan de «los 4 roles», `CATEGORIAS_DE_ROL`, `validateRestrictionsCategoryAccounts` y de `cuentas` como contrato de `/roles`.
- **TODO rol del auxiliar se lee del catálogo `cont_auxiliary_roles` mediante `AuxiliaryRoleService`.** NUNCA mantengas listas fijas de roles ni de categorías de rol, ni en PHP ni en TypeScript. Un rol nuevo es una fila del catálogo (por migración) más, si trae una faceta nueva, un manejador `RoleFacetHandler`.
- **NUNCA asignes una cuenta maestra a una cuenta mayor cuya configuración de auxiliar (con RUT / de concepto / sin auxiliar) difiera de la `required_auxiliary_kind` de la categoría.** Es igualdad exacta, sin excepciones (IVA exige RUT). Se valida con `AccountRequirementService::assertNodeKindMatchesCategory()` / `kindMismatchMessageForId()`; con una maestra asignada los flags de auxiliar quedan fijos.
- **Facetas:** un rol persiste en una o más facetas, cada una activada por su módulo (`ACCOUNT` con Contabilidad, `CONSIGNEE` con Aduana, `EMPLOYEE_PROFILE` con Nómina). El rol aplica a la empresa si tiene todos sus `required_module_codes` y al menos un módulo de sus facetas; el auxiliar lo tiene si existe alguna faceta aplicable (si falta otra, queda `INCOMPLETE`).
- **Contrato:** `PUT /entity/{id}/roles` recibe `roles: string[]` (códigos del catálogo), nunca ids de cuenta; `GET /entity/roles/catalog` entrega los roles aplicables. El detalle devuelve `roles`; `es_*` e `is_disbursement` quedan `@deprecated` hasta migrar `formulario-entidad`.
- **Llamadores internos que ya gestionan otra faceta** (importaciones, regla «consignatario ⇒ cliente») usan `AuxiliaryRoleService::grantFacet()`, nunca `grant()`: desde una faceta crearía recursión.
- **Migrar el catálogo o `required_auxiliary_kind` exige correr antes** `accounting:audit-master-auxiliary-kind` (con `--fix`, tras revisar el reporte). La validación de auxiliar del motor (`AccountingEntryService`) rechaza líneas cuyo auxiliar no corresponde a la cuenta.
- **`DESEMBOLSO` exige auxiliar de concepto** (`required_auxiliary_kind = CONCEPT`; migración `2026_12_06_120000`); `DESEMBOLSO_POR_PAGAR` y el resto de las maestras siguen con RUT/Pasaporte. Solo un auxiliar de concepto puede tener el rol Desembolso.
- **`accounting:audit-master-auxiliary-kind --fix` corrige los flags de las cuentas y QUITA las asociaciones de auxiliares de tipo incorrecto** (borrado físico, vía `ThirdCompanyService::quitarAsociacionesDeCategorias`; no se restauran con la reversa de una migración). `--category=<CODIGO>` acota la corrida a una maestra. NUNCA correr `--fix` en QA sin respaldo ni reporte previo (sin `--fix` solo reporta): revisa con Tesorería los desembolsos pendientes de los auxiliares afectados. La salida no incluye RUT ni nombres.
- **Pendiente obligatorio:** reasignar una cuenta maestra a otra cuenta mayor aún borra el rol en silencio (`deleteReferenceFromAccountMaster`); debe copiar las asociaciones y mover las imputaciones.

### Importaciones por rol con archivo de código y nombre: el tipo de auxiliar es un parámetro (dic-2026)
Diseño: `docs/designs/2026-12-07-importacion-desembolsos-por-pagar.md`.
- **TODO rol de SIGAD con archivo de código y nombre (Desembolsos, Desembolsos por pagar) extiende `CodeNameRoleImportService` y `CodeNameRoleImportExecutor`** (`app/Services/Aduana/RoleImport/`). La subclase solo declara `kind()` (CONCEPT o RUT), `roleClass()`, `rowNormalizerClass()` y `dispatchJob()`. NUNCA copies el servicio ni el executor de otro rol.
- **El `kind()` del rol se contrasta SIEMPRE con `required_auxiliary_kind` de la categoría** en `requirements()` (bloquea con `KIND_NOT_SUPPORTED`). NUNCA lo asumas.
- **Rol con RUT y archivo sin columna Rut:** el contexto lleva `file_has_rut = false`, `match_by_name = true` y `create_with_rut = true`. Sin `create_with_rut`, `AccountAuxiliaryRowValidator` nunca crea fichas (devuelve `AUXILIARY_NOT_FOUND`). Las filas sin RUT cruzan por nombre exacto y las que traen RUT (digitado o en el archivo) buscan o crean por documento tras confirmación.
- **Origen nuevo de importación ⇒ cuatro cambios juntos:** migración que recrea `origin_enum` con la lista COMPLETA vigente (parte de la última migración, no de la `BASE` original), `SUPPORT_ORIGINS` de `PurgeClosedImportItemsCommand`, `ImportWizardService::STEPS` (orden, `depends_on`) y `AccountScenario::OWN_IMPORT_STEPS` si el rol tiene paso propio.
- **Un FormRequest compartido (`UpdateRoleImportItemRequest`) solo se amplía con campos opcionales**, y se corre la regresión de TODOS los roles (`--filter='Disbursement|AccountAuxiliary|IssuerImport|SupplierImport|EmployeeImport|ConsigneeImport|ImportWizard'`).

### Sesión de importación única y reanudable (dic-2026)
- TODO origen de Soporte tiene a lo más **una sesión no cancelada por empresa** (en `accountAuxiliaryImport`, por cuenta destino) y **un solo archivo**. `openSession` lo exige bajo el advisory lock; NUNCA lo repliques en el controlador.
- **Finalizar es una pausa:** deja la sesión `paused` y NUNCA borra filas. Solo pasa a `completed` si todo está importado. `finalized_at` no se borra al reanudar.
- **Cancelar solo sin filas importadas** (`hasImports`, que incluye `purged_imported_count`).
- Un paso finalizado, incluso reanudado, **cumple el requisito previo** de los pasos que dependen de él (`ImportWizardService::rawStatus`). Solo cuenta la sesión vigente (la última no cancelada).
- El paso por cuenta mantiene **a lo más una sesión abierta por empresa**, porque `buildContext()` usa `activeSession`; `guardResume` lo exige al reanudar.
- **Purga (`imports:purge-closed-items`):** una sesión abierta con importadas pasa a `paused`, nunca a `aborted`. Una `paused` pierde solo las filas `imported`, y solo después de escribir su snapshot en S3 (si S3 falla no se borra nada). Se conservan las importadas cuyo `group_key` tenga hermanas sin importar. `--session` y `--days=0` solo fuera de producción.
- Los respaldos son versionados (`import_session_backups`): NUNCA se sobrescribe un `session-*.json`. `counts()` suma `purged_imported_count`. El visor del historial valida `backup_id` contra sesión y empresa y no registra contenido de filas.
- **Reimportar por cambio de tipo de auxiliar (dic-2026, diseño `docs/designs/2026-12-09-reimportar-por-cambio-de-tipo-de-auxiliar.md`):** TODA sesión de Soporte guarda `auxiliary_kind` al abrirse (`requiredAuxiliaryKind()`, que lee la maestra de `masterCategory()`) y NUNCA se actualiza después. La única excepción a «un archivo por importación» es `kindChanged()`: la sesión vigente está `completed` con un tipo distinto del que exige hoy la maestra. Una `paused` con el tipo anterior se cierra definitivamente a mano antes; NUNCA se cierra sola. El asistente muestra ese paso `pending` con `reimport` solo en `state()`/`overview()`, nunca en `rawStatus()`, para que «No aplica» siga rechazado. Un servicio de importación nuevo de un rol sobrescribe `masterCategory()`.

### Retención y cierre de respaldos de importación (dic-2026)
Diseño: `docs/designs/2026-12-08-retencion-y-cierre-de-respaldos-de-importacion.md`. Refina la regla de respaldos versionados anterior: ya no se acumulan snapshots.
- **Snapshot acumulativo en NDJSON (`ndjson-v1`):** cada snapshot nuevo arrastra las importadas del vivo anterior (`carriedRows`) y solo después de subir bien reemplaza al anterior (`supersede`: borra de S3 y marca `superseded_at`/`deleted_at`). Quedan a lo más un original y un snapshot vivos por sesión. Sube SIEMPRE con `S3FileService::uploadStreamOrFail` (el disco `s3` tiene `throw=false`: `put()` devuelve false sin lanzar). `writeSnapshot` corre bajo `Cache::lock("import-snapshot:{id}")`.
- **Lectura por streaming:** el visor usa `ImportSnapshotReader` (memoria constante); el JSON anterior se lee con respaldo. NUNCA cargues un snapshot completo en una petición.
- **Cancelar borra todo (`wipeSession`):** original en S3, filas y respaldos marcados `deleted_at`; no escribe snapshot. La purga reintenta el borrado de canceladas, salvo las que importaron filas con el modelo anterior (`hadImportedRows`): su respaldo es evidencia y NUNCA se borra.
- **Completada y finalizada se conservan siempre en S3** (evidencia del alta del cliente); sin expiración. Excepción aceptada en PENDIENTE §31 con validación legal pendiente.
- **Minimización al terminar:** el snapshot de `completed` y `closed_manual` guarda de las filas no importadas solo `row_number`, `status`, `skip_reason` y códigos de error/advertencia (`redactRow`), sin RUT, nombres ni candidatos. Mientras la sesión está `paused` el snapshot va completo porque las filas se pueden retomar. `imports:redact-completed-snapshots` corrige los anteriores.
- **Reanudar revalida:** `resume()` vuelve a evaluar con `evaluate()` las filas `pending/edited/ready` desde `normalized_data` y el contexto actual, y conserva las advertencias ya verificadas. Las fallidas se reintentan con su botón. La fila siempre se retoma desde `import_items`, nunca desde el snapshot.
- **Cerrar definitivamente (`POST session/{id}/close`, `admin.only`):** solo `paused` con importadas; escribe el snapshot `closed_manual`, borra las filas no importadas y pasa a `completed`. Es irreversible.
- **Por revisar:** `review_due` = `paused` sin actividad más de `config('imports.pause_review_days')` (180). Solo marca; nunca borra. `--days=0` de la purga solo en `config('imports.zero_days_environments')` (`local`, `testing`).
- **Comandos de datos (simulan por defecto, `--fix` aplica; los corre el usuario):** `imports:backfill-backup-counts`, `imports:delete-aborted-backups`, `imports:redact-completed-snapshots`. Tras la migración `2026_12_08_120000` la API falla en consultas a `import_session_backups` hasta migrar.

### Asistente de importaciones — «No aplica» es una declaración (dic-2026)
- **NUNCA un paso pasa a «No aplica» sin motivo.** `ImportWizardService::markNotApplicable` exige `reason_type` (`not_done`: no se realizó, se hará después · `not_planned`: no se va a realizar) y `reason` de 15 a 500 caracteres (`MarkStepNotApplicableRequest`, y el servicio lo revalida con 422). Solo un paso `pending` y solo administradores.
- Se guardan en `import_step_marks` (`reason_type`, `reason`, `marked_by`, `updated_at`) y se registran en el log de auditoría, igual que «Deshacer» (`unmark`). Las marcas anteriores a la migración `2026_12_08_130000` quedan con motivo nulo y se muestran «Sin motivo registrado».
- «No aplica» sigue resolviendo el requisito del paso 7, pero la importación de cada rol debe iniciarse y completarse: es la excepción de Soporte, no el camino normal. El resumen de cada paso expone `not_applicable` (`reason_type`, `reason`, `marked_by_name`, `marked_at`).
- Al certificar, NUNCA marques pasos como «No aplica» para destrabar el paso 7: importa de verdad cada rol.

### Códigos SIGAD por asociación auxiliar-cuenta (dic-2026)
Diseño: `docs/designs/2026-12-07-codigos-sigad-por-asociacion-y-tipo-auxiliar.md` · plan: `docs/implementations/2026-12-07-codigos-sigad-por-asociacion-y-tipo-auxiliar.md`. El código SIGAD solo sirve para resolver al auxiliar al importar los libros de SIGAD (ventas, compras, boletas, comprobantes): cada línea trae cuenta + código.
- **TODO código externo de un auxiliar se escribe contra una cuenta mayor** (`App\Support\Imports\CodeNode`: `node_type` cuenta|subcuenta + `node_id`) con `ThirdCompanyExternalCodeService::assign(..., ?CodeNode $node)`. Es único por (empresa, origen, cuenta) y un auxiliar tiene como máximo un código por cuenta (N códigos en N cuentas). NUNCA lo resuelvas por `type`: usa `resolve($companyId, $origin, $node, $code)`.
- **Dueño único:** solo `ThirdCompanyExternalCodeService` escribe `third_company_external_codes` (incluidos `attachNode` y el backfill). Toda consulta lleva `company_id`; el nodo sale de la sesión o de la cuenta maestra de la empresa (`ExternalCodeNodeResolver::masterNode`), nunca del body.
- **Filas sin nodo = históricas:** conservan su unicidad por tipo (índices parciales `uq_ext_codes_legacy_*`); las filas con nodo usan `uq_ext_codes_node_*`. Las importaciones por rol guardan además el nodo de su cuenta maestra; la importación por cuenta usa el nodo de la sesión con `type = GENERAL` y ya no existe «espacio de códigos» (`code_space`).
- **Tras migrar, en cada ambiente** corre `php artisan aduana:backfill-external-code-nodes` (simulación) y luego `--fix`: asigna la cuenta maestra a los códigos de rol y, a los GENERAL, la cuenta de la sesión que los importó (las cuentas adicionales del mismo auxiliar reciben fila propia). Los que ya no tengan fila importada que los respalde quedan como histórico.
- **Riesgo aceptado (2026-12-08):** reasignar una cuenta maestra puede dejar un mismo tipo con códigos en dos cuentas. No se corrige porque estos códigos solo se usan en el alta del cliente aduanero (el cliente no opera hasta el OK de Soporte). Si pasan a usarse en operación, resuélvelo junto con la reasignación de maestra.
- **Unicidad de fichas (`ThirdCompanyService::validaUnicidadPorEmpresa`):** el tipo de documento distingue la ficha; sin documento es un concepto y su nombre solo choca con otro concepto (coincide con `third_company_name_unique`, que cubre solo fichas sin RUT). Un «LUIS VARGAS» de concepto y otro con RUT coexisten. NUNCA vuelvas a buscar el nombre entre todos los terceros.
- **Tipo de auxiliar forzado en la importación por cuenta:** `force_kind` (RUT|CONCEPT) solo se acepta si `can_force` (sin asociaciones, maestra que no exige tipo, rol sin importación propia) y el escenario no está bloqueado; se guarda en `account_decision.forced_kind`, manda en este orden maestra > forzado > cuenta > archivo y la cuenta cambia recién al ejecutar, con el servicio dueño (`cambiarTipoAuxiliar`).
- **Resolución de fila (`normalized.resolution`, única: `create_new`):** Soporte decide crear una ficha nueva aunque exista otra con el mismo nombre. La sella `AccountAuxiliaryRowNormalizer::fingerprint` y caduca si cambian código, nombre o documento. NUNCA asocies un auxiliar del tipo contrario a la cuenta; el homónimo concepto/RUT solo nace con `create_new` y exige verificar `HOMONYM_CREATED`. No existe «usar una ficha elegida»: con la unicidad por tipo de documento un concepto no puede ser ambiguo y las fichas con RUT se aplican con «Usar este RUT» (se resuelven por documento).

---

## 📧 IDENTIDAD DE USUARIO — Email como identidad canónica (ago-2026)

`users.email` es simultáneamente el identificador de login (`JWTAuth::attempt(['email' => ...])`), la
clave única de negocio y el único canal de recuperación de contraseña. PostgreSQL lo compara
case-sensitive, así que se trata como identidad canónica normalizada, no como string libre.

### Doble capa de normalización — ninguna de las dos es opcional

1. **Mutator en el modelo** (`app/Models/User.php`, método `email(): Attribute`, `set:` normaliza a
   `mb_strtolower(trim($value))`). Cubre TODA escritura vía Eloquent (`create`, `update`, seeders).
2. **Trait en el FormRequest** (`App\Traits\NormalizesEmailInput`, `prepareForValidation()`). El mutator
   NO cubre las lecturas: `User::where('email', $request->email)` y la regla `unique:users,email` comparan
   el valor crudo que envía el cliente. Sin el trait, `Juan@x.cl` y `juan@x.cl` se tratan como cuentas
   distintas y el login/forgot-password puede dejar de encontrar al usuario.

TODO FormRequest nuevo que reciba `email` (login, forgot-password, alta de usuario, perfil) DEBE usar
`use NormalizesEmailInput;`. Implementar solo una de las dos capas deja el bug vivo.

### Baja/reactivación de cuentas con correo único: patrón `previous_email`

Al dar de baja lógica una cuenta cuyo correo debe liberarse para permitir re-registro (ej.
`SubscriberService::deleteSubscriber()`): NUNCA anexar sufijos al email original
(`"{$email}.deleted." . uuid()` desborda `varchar(255)` y no es reversible de forma segura).

Patrón correcto:
- Guardar el correo real en la columna `previous_email` (nullable, mismo largo que `email`).
- Reemplazar `email` por un valor de **largo fijo** en un TLD no enrutable (RFC 2606):
  `'baja.' . Str::uuid() . '@qdoora.invalid'`.
- La reactivación (`reactivateSubscriber(int $id)`) NUNCA recibe el correo a restaurar como parámetro
  externo — permite secuestro de cuenta (quien llama decide a qué correo queda asociada la cuenta). Debe
  leerlo desde `previous_email` y validar que nadie más lo haya tomado mientras la cuenta estaba de baja
  (`GenericException` código 409 si hay colisión).
- Se conserva el índice `unique` global en `email` (no índice parcial `WHERE deleted_at IS NULL`): la
  identidad de login debe ser única incluso entre cuentas borradas.

### Baja de usuarios de trabajo: reversible, con SoftDeletes en el vínculo del equipo (oct-2026)

`SubscriberService::darDeBajaUsuarioTrabajo()` (`DELETE v1/subscriber/user/{id}`, solo `SUBSCRIBER_ROLE`).

- NUNCA bloquear a un usuario solo con `active = false`: `AuthService::login` no revisa `users.active`. El
  bloqueo real es ofuscar el correo (patrón `previous_email` de arriba) y cerrar sus sesiones con
  `revokeAllForUser(..., SessionRevokeReason::ACCOUNT_SUSPENDED)`.
- El cupo `Dimension::USERS` se cuenta en `suscriptor_team_users`. La baja hace soft delete de **esa fila**
  (`SuscriptorTeamUsers` usa `SoftDeletes`), no del usuario: así `teamUsers()`, el cupo, el listado, el
  perfil y soporte excluyen a los dados de baja sin tocar cada consulta, y reactivar es `restore()`.
- NUNCA hacer soft delete de `users` ni borrar sus permisos: los `belongsTo(User)` de registros históricos
  (`created_by_user_id`) deben seguir resolviendo al autor (Hard Reject #6).
- Todo en una sola `DB::transaction()`: correo, fila del equipo y sesiones.
- Resolver siempre el id con `findTeamUser()` (acotado por `suscriptor_id`); un usuario de otro equipo o ya
  dado de baja responde 404 igual, sin filtrar su existencia.
- Gotcha: `HandlesControllerLogs::logAndResponse` solo relanza `GenericException`, `AuthException` y
  `ExchangeRateSyncException`; una `NotFound404Exception` sale con status 404 pero con el mensaje genérico.
  Para mostrar su mensaje, capturarla en el controlador antes del `catch (\Throwable)`.
- Frontend: el diálogo de confirmación (`FuseConfirmationService`) renderiza el mensaje con `[innerHTML]`;
  escapar todo dato del servidor (nombre) antes de interpolarlo.

### Correo con credenciales: siempre fuera de la transacción de creación

`EmailService` envía por MailerSend de forma **síncrona** (`Mail::to()->send()`, sin cola). Si se invoca
dentro de un `DB::transaction()` y la transacción revienta después, el correo con la contraseña ya salió
pero la cuenta no existe. Patrón correcto: capturar los datos necesarios dentro del closure, dejar que la
transacción cierre, y enviar el correo después, fuera del `DB::transaction()`
(ver `SubscriberService::crearUsuarioTrabajo()` y `provisionClientDemo()`).

### Cambio de email de perfil cierra las sesiones del usuario

Dueño de la lógica: `UserService::updateProfile()` (nunca el controlador — regla HARD REJECT #1). Si el
email cambia respecto al valor previo:
- `$this->authSessionService->revokeAllForUser($user, SessionRevokeReason::EMAIL_CHANGE)` — cierra todas
  las sesiones del usuario (access y refresh dejan de servir de inmediato) y fuerza un nuevo login (`QD-09`).
  Ver "Sesiones JWT" en la sección de seguridad.
- Se notifica a la dirección **anterior** vía `EmailService::notificarCambioDeCorreo()`. No es
  verificación double-opt-in; solo evita que un cambio de correo pase inadvertido para el dueño real.

### Corrección administrativa de identidad

Cuando un dato de identidad (ej. email) queda mal cargado en un alta y no hay forma de corregirlo sin
acceso directo a la BD: el patrón es un endpoint dedicado bajo middleware `admin.only`, con su propio
FormRequest (ver `CorrectUserEmailRequest`) y logging explícito del actor + valor anterior/nuevo vía
`LoggerService`. Nunca reutilizar el flujo de autoservicio (`UpdateProfileRequest`) para esto — ese exige
`current_password` del propio usuario, no aplica cuando quien corrige es soporte/admin.

---

## 💳 SUSCRIPCIONES Y PLANES (oct-2026)

### Todo plan tiene tramo por defecto de usuarios y de empresas
TODO plan del catálogo DEBE tener en `plan_quantity_tier` un tramo `is_default` de `users` y otro de `companies`.
NUNCA hagas fallback de tramo: `SubscriberPlanService::resolveTierId()` lanza 422 si falta.
El fallback anterior ("primer tramo por id") dejó planes `full` y `contador-basic` limitados a 1 usuario y 1 empresa.

### El cambio de plan pasa SIEMPRE por `SubscriberPlanService::changePlan()`
NUNCA edites `plan_id`, `user_tier_id` ni `company_tier_id` de un `subscriber_plan` existente.
El plan anterior solo recibe `status = superseded`, `superseded_at` y `superseded_by`; sus módulos reciben
`deactivated_at` y sus cupos extra se revocan (`revoked_*`) y se copian al plan nuevo. Así queda historia.

```php
// ❌ Incorrecto: se pierde la historia
$subscriber->activePlan->update(['plan_id' => $nuevo->id]);

// ✅ Correcto
$planService->changePlan($subscriber, new UpgradePlanDTO(newPlanSlug: 'empresa-pro', reason: 'Upgrade'));
```

### `normalizaPermisosUsuario()` es destructivo
Borra y reinserta toda la matriz `users_permission_submodule` del usuario.
NUNCA lo llames para el equipo en un cambio de plan: borraría los permisos que el suscriptor configuró.
Úsalo solo para el dueño (SUBSCRIBER_ROLE). `crearUsuarioTrabajo` ya NO lo llama: el usuario de trabajo nace sin permisos (ver "Plantillas de rol").

### `activePlan` vs `currentPlan` y el bloqueo 402
- `activePlan`: último plan `trialing`, `active` o `past_due`. Úsalo para decidir qué módulos y límites aplican.
- `currentPlan`: último plan no `superseded`, en cualquier estado. Úsalo para mostrar el estado y para el bloqueo.
- El middleware `subscription.active` responde 402 SOLO si `currentPlan` está `suspended` o `cancelled`.
  Un suscriptor sin plan no se bloquea. Toda ruta nueva que deba funcionar con el plan suspendido
  (perfil, logout, avisos) se agrega a `EnsureSubscriptionActive::ALLOWED`.

---

## 🐳 DEVOPS — Docker Compose

### Reglas Obligatorias
```yaml
services:
  db:
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "postgres"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 10s

  redis:
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s

  api:
    depends_on:
      db:
        condition: service_healthy      # OBLIGATORIO — nunca solo 'depends_on: db'
      redis:
        condition: service_healthy
    healthcheck:
      start_period: 30s                # Mínimo 30s para que Laravel inicialice
    volumes:
      - "../../qdoora-api:/var/www/html"
      - "./.env:/var/www/html/.env"    # OBLIGATORIO — evita Exit Code 130
```

### Worker de cola: conserva el código en memoria
- **Tras cambiar código que usa un job (un enum, una clase nueva, un servicio), el `queue-worker` de larga vida sigue con el código viejo** hasta reiniciarlo. Síntoma: el job falla con `Undefined constant` o `Class not found` y la pantalla de importación dice «terminada» con 0 procesadas. En local: `docker restart queue-worker`.
- **El despliegue a QA debe recrear o reiniciar el worker** junto con la API (misma imagen). Verifícalo en `deploy-qa.sh` antes de dar una funcionalidad con jobs por desplegada.

### AWS (Producción)
- Arquitectura objetivo: **ECS Fargate** (stateless — ya preparado por diseño).
- Storage: EXCLUSIVAMENTE S3. PROHIBIDO almacenamiento local en contenedores.
- Queues: **AWS SQS** para jobs asíncronos (cálculos de nómina, exports pesados).

---

## 🔒 SEGURIDAD — Vectores QD

| Vector | Riesgo | Mitigación obligatoria |
|--------|--------|------------------------|
| **QD-01** | Bypass de autorización en el cliente | Guards server-side + validación en `authorize()` de FormRequest |
| **QD-04** | IDOR de tenant — el `company_id`/`suscriptor_id` llega del payload de creación y permite suplantar el tenant de otro cliente, o el scope de listado/Policy no coincide entre sí (lo que uno expone, el otro debería negar) | El FK de tenant se deriva SIEMPRE server-side; scope Eloquent y Policy deben aplicar exactamente el mismo criterio de aislamiento |
| **QD-05** | IDs secuenciales predecibles | UUIDs en todos los recursos expuestos públicamente |
| **QD-07** | XSS via `[innerHTML]` en frontend | Solo interpolación `{{ }}` — aplicar desde backend con datos saneados |
| **QD-08** | Sin rate limiting | Middleware throttle en TODOS los endpoints |

Para el mapa completo QD-01 a QD-11 y tests de confirmación con curl:
→ Activar skill `qdoora-ethical-hacking-auditor` · leer `skills/qdoora-ethical-hacking-auditor/references/qdoora-vectors.md`.

### Sesiones JWT: `user_sessions` + `auth.session` (oct-2026)

Diseño: `docs/designs/2026-10-09-sesiones-jwt-refresh.md`. Una fila de `user_sessions` por login (pestaña o
dispositivo); su id viaja como claim `sid` en ambos tokens. La sesión dura **24 h absolutas** desde el login:
renovar rota el refresh pero nunca extiende `expires_at`.

- TODA ruta autenticada lleva `['auth:api', 'auth.session', ...]`. `auth:api` solo valida firma y `exp`;
  `auth.session` (`EnsureActiveSession`) exige `typ=access` y una sesión vigente (EXISTS por PK, sin caché).
- TODA invalidación de sesión pasa por `AuthSessionService` (`revoke`, `revokeById`, `revokeAllForUser`).
  PROHIBIDO `$jwtAPI->refresh()`, `invalidate()` o la blacklist de tymon, y PROHIBIDO reintroducir `users.jwt_token`.
- Los tokens se emiten SOLO con `AuthTokenService::issue()`. El tope de 24 h está en código
  (`AuthSessionService::MAX_SESSION_MINUTES`): ninguna variable de entorno puede alargarlo.
- Un refresh ya rotado que vuelve a usarse revoca la sesión completa (`reuse_detected`) y queda en el log.
- Dentro de un `DB::transaction()` que revoca, NUNCA lanzar la excepción desde el closure (el rollback
  desharía la revocación): devolver `null` y lanzar fuera, como `AuthService::refresh()`.
- Revocan sesiones: forgot-password y reset desde Soporte (`UserService::resetToTemporaryPassword`), cambio
  de email propio o por admin, baja de suscriptor (`ACCOUNT_SUSPENDED`) y cambio forzado de clave (conserva la actual).

```php
// ❌ PROHIBIDO
$user->jwt_token = null; $user->save();

// ✅ OBLIGATORIO
$this->authSessionService->revokeAllForUser($user, SessionRevokeReason::PASSWORD_CHANGE);
```

---

## 🛑 HARD REJECT — Backend

Autoridad suprema para rechazar código que:
1. Incluya lógica de negocio o Eloquent directo dentro de un Controlador
2. Consulte registros omitiendo el filtro de `company_id`
3. Use `findOrFail()` en lugar de `find()` + excepción controlada
4. Mute modelos de otro dominio sin pasar por su Servicio
5. Guarde archivos en disco local en lugar de AWS S3 via `S3FileService`
6. Modifique registros históricos inmutables (Contabilidad/Nómina/Aduana/Facturación)
7. Ejecute pruebas unitarias (`php artisan test` o `./vendor/bin/pest`) SIN EXPLÍCITA CONFIRMACIÓN DEL USUARIO, ya que puede borrar la base de datos de desarrollo si no existe el entorno aislado (`.env.testing` o base de datos de pruebas configurada).

---

> **Skills de referencia** (plantillas exactas de código por capa):
> `qdoora-laravel-controllers` · `qdoora-laravel-form-requests` · `qdoora-laravel-services` · `qdoora-laravel-models-enums`
> `qdoora-laravel-database` · `qdoora-laravel-api-resources` · `qdoora-laravel-jobs-events`
> `qdoora-laravel-routes-middleware` · `qdoora-laravel-commands-seeders` · `qdoora-erp-data-modeler`
> `qdoora-security-iam-expert` · `qdoora-ethical-hacking-auditor` · `qdoora-despliegue`
