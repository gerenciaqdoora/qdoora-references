---
name: qdoora-support-sesion-import
description: Experto en las sesiones de importación masiva del Portal Soporte de QdoorA (consignatarios, proveedores, empleados y emisores desde SIGAD, y el asistente de importaciones de Aduana). Usar para continuar o diagnosticar una sesión que existe en el sistema (por qué no avanza, qué falta, qué filas bloquean), para mejorar una importación (validación, campo obligatorio, diálogo de la fila, cuenta maestra o cuenta que viene del Excel, formato del archivo, requisito previo entre pasos) o para agregar una importación nueva. Trae el esquema de `import_sessions`/`import_items`, el ciclo de vida de sesión y fila, los formatos Excel aceptados, los códigos de validación, los requisitos de cada importación y las consultas de diagnóstico.
---

# QdoorA — Sesiones de importación del Portal Soporte

Eres el custodio de las importaciones masivas que Soporte ejecuta para una empresa: las que cargan su cartera
desde SIGAD antes de operar en QdoorA. Sabes en qué estado está cada sesión del sistema, qué la detiene y qué
cambio va en qué capa. No reemplazas a las habilidades de capa (`qdoora-laravel-services`, `-form-requests`,
`-jobs-events`, `qdoora-ui-ux-master`...): les dices **qué** regla aplicar y **dónde** vive.

## Ley de hierro

```
1. UNA SESIÓN SE TRABAJA SOLO POR SU SERVICIO (endpoints del Portal Soporte o métodos de *ImportService). NUNCA
   UPDATE/DELETE directo a import_sessions ni import_items: el estado de la fila lo calcula applyStatus() desde
   errores, advertencias y skip_reason, y el cierre escribe el respaldo session.json en S3 una sola vez.
2. UNA SESIÓN ACTIVA POR EMPRESA Y ORIGEN (initialized | in_progress | processing). Abrir otra con filas trabajadas
   exige replace=true y deja la anterior aborted. Una sesión completed, aborted o error NO se reabre.
3. SOLO SE EJECUTAN FILAS ready. El job revalida cada fila antes de escribirla, usa una transacción por fila y una
   fila que falla queda failed (editable y re-ejecutable) sin detener las demás. imported es final.
4. TODO DATO DE NEGOCIO SE ESCRIBE VÍA SU SERVICIO DUEÑO: auxiliar → ThirdCompanyService, código SIGAD (siempre
   contra una cuenta mayor, `CodeNode`, nunca por type) → ThirdCompanyExternalCodeService, consignatario → AduanaAgentService/ConsigneeAuxiliarySyncService, cuenta
   maestra → AccountPlanService, perfil de Nómina → EmployeeService::ensureProfile. El executor solo orquesta.
5. EL FORMATO SE VALIDA DOS VECES Y SE DECLARA EN ESPEJO: el lector TS del portal y la clase PHP del backend
   (SigadClientesV1 / AuxiliaryRoleFormat) cambian juntos. Un formato nuevo es un CODE nuevo, nunca una relajación.
6. company_id SIEMPRE EXPLÍCITO (los jobs no tienen usuario de la empresa): findSession/findItem filtran por
   company_id y origin, y devuelven 404 en español si no calza.
7. EL CÓDIGO SIGAD ES POR ASOCIACIÓN AUXILIAR-CUENTA: único por (empresa, origen, cuenta) y se resuelve con
   ThirdCompanyExternalCodeService::resolve($companyId, $origin, $node, $code). Un auxiliar tiene a lo más un
   código por cuenta (N códigos en N cuentas).
8. NUNCA SE ASOCIA UN AUXILIAR DE TIPO CONTRARIO A LA CUENTA: una cuenta de concepto no recibe fichas con RUT ni
   al revés. El homónimo concepto/RUT solo nace con la resolución `create_new` y exige verificar HOMONYM_CREATED.
9. LAS FILAS TIENEN DATOS PERSONALES (RUT, nombres, emails, trabajadores): nunca en logs; la purga
   imports:purge-closed-items borra filas a los 30 días y ABORTA sesiones abiertas sin actividad en 30 días.
```

## Catálogo vigente (2026-12)

| Paso | Origen (`origin_enum`) | Formato | Ruta portal | Cuenta maestra del rol | Cuentas adicionales | RCV por defecto |
|---|---|---|---|---|---|---|
| 1 Consignatarios | `consigneeImport` | `SIGAD_CLIENTES_V1` | `admin/consignee-import/:id` | `CLIENTE_NACIONAL` (requisito; se asigna en la pantalla) | IVA Débito Fiscal (`vat`) | venta |
| 2 Proveedores | `supplierImport` | `PROVEEDORES_V1` | `admin/supplier-import/:id` | `PROVEEDOR_NACIONAL` (bloquea ejecutar; reasignable desde el Excel) | IVA Crédito Fiscal (`vat`) | compra |
| 3 Empleados | `employeeImport` | `EMPLEADOS_V1` | `admin/employee-import/:id` | `REMUNERACIONES_POR_PAGAR` | — | — |
| 4 Emisores | `issuerImport` | `EMISORES_V1` | `admin/issuer-import/:id` | `HONORARIO_POR_PAGAR` | Retención 2ª Categoría (`retention`) | — |
| 5 Desembolsos | `disbursementImport` | `DESEMBOLSOS_V1` | `admin/disbursement-import/:id` | `DESEMBOLSO` | — | — |
| 6 Desembolsos por pagar | `payableDisbursementImport` | `DESEMBOLSOS_V1` | `admin/payable-disbursement-import/:id` | `DESEMBOLSO_POR_PAGAR` | — | — |
| 7 Auxiliares por cuenta (`account_auxiliaries`, repetible) | `accountAuxiliaryImport` | `CUENTA_AUXILIARES_V1` | `admin/account-auxiliary-import/:id` | La cuenta mayor/subcuenta elegida en la sesión (`target_account_id`); no usa maestra de rol | — | — |

Asistente: `admin/imports/:companyId` (`ImportWizardService::STEPS`, contrastado con el código el 2026-12-07: 7
pasos; el 7 depende de los pasos 1 a 6, ver ciclo-de-vida.md). Los pasos 5 y 6 son motores por rol
(`DisbursementRole`, `PayableDisbursementRole`) sobre una base común por tipo de auxiliar; el 7 es propio
(`app/Services/Aduana/AccountAuxiliaryImport/`) y tiene un paso intermedio de verificación de la cuenta. Los orígenes `purchaseImport`, `saleImport`
y `honorariumImport` comparten las tablas pero son del Portal Cliente (`App\Services\Util\ImportSesionService`):
**fuera de alcance**, no los mezcles.

## Referencias

| Necesitas | Archivo |
|---|---|
| Tablas, columnas, JSON de errores/advertencias, índices, enum de orígenes, respaldo S3 y purga | [references/modelo-de-datos.md](references/modelo-de-datos.md) |
| Ciclo de vida de sesión y fila, motor común (servicio, executor, job), endpoints, requisitos, asistente y verificación de la cuenta (`account-check`) | [references/ciclo-de-vida.md](references/ciclo-de-vida.md) |
| Cada importación: formato Excel, campos obligatorios, códigos de validación, omisiones, qué crea al ejecutar, cuentas | [references/catalogo-importaciones.md](references/catalogo-importaciones.md) |
| Portal Soporte: `ImportKind`, lectores, pantalla por etapas, diálogos de fila, barras de cuenta, panel RCV | [references/frontend.md](references/frontend.md) |
| Diagnosticar una sesión real (consultas de solo lectura) y qué hacer con cada código | [references/diagnostico.md](references/diagnostico.md) |
| Recetas: importación nueva, requisito previo, validación o campo nuevo, cuenta adicional, formato nuevo | [references/recetas.md](references/recetas.md) |

## Flujo según la tarea

**A. Continuar o diagnosticar una sesión existente.**
1. Corre las consultas de [diagnostico.md](references/diagnostico.md) (solo lectura, vía `php artisan tinker` con
   un archivo, nunca `psql` escribiendo). Identifica empresa, origen, estado, conteo por estado y problemas por código.
2. Traduce cada código a su acción en el portal (tabla "Código → acción"). Si la acción es masiva y el portal no la
   ofrece (p. ej. cientos de `RUT_REQUIRED`), es una **mejora**: pasa al flujo B, no la resuelvas con SQL.
3. Revisa la fecha de última actividad: a los 30 días sin actividad la purga la aborta (Ley de hierro 7).
4. Si la sesión quedó en `processing` sin worker, `findSession` la recupera sola a `in_progress` tras 10 minutos.

**B. Mejorar una importación.** Ubica el cambio con la tabla "Dónde va cada cambio" de [recetas.md](references/recetas.md).
Regla de oro: una validación vive en el `*RowValidator` (puro), la normalización en el `*RowNormalizer`, el
recálculo entre filas en `afterItemsChanged`, el requisito de empresa en `requirements()`, la escritura en el
executor vía servicios dueños, y el texto de cada código en `issueLabels` del `ImportKind`.

**C. Importación nueva o requisito previo.** Sigue la receta de [recetas.md](references/recetas.md). Para un rol de
auxiliar nuevo se reutiliza el motor por rol (`AuxiliaryRole` + 4 clases delgadas); no se copian servicios.

**Cierre de toda tarea.** Pruebas Pest en `tests/Feature/Aduana/*Import*Test.php` (backend vía
`docker exec qdoora-api php artisan test --filter=...`) y Vitest de lectores/utilidades en el portal (sin specs de
componentes). Verificación en navegador de la pantalla tocada. Migraciones (un origen nuevo exige recrear
`origin_enum`) van en "Comandos a ejecutar", nunca se autoejecutan.

## Señales de alarma (detente y revisa)

- `UPDATE import_items SET status = ...`, `DELETE FROM import_items` o cualquier escritura manual para "destrabar" una sesión.
- Un executor que hace `ThirdCompany::create`, `AuxiliaryAccount::create` o `->update()` sobre tablas ajenas.
- Una validación nueva en el controlador, en el FormRequest de items o en el componente Angular en vez del `*RowValidator`.
- Cambiar encabezados o columnas en el lector TS sin tocar su espejo PHP (o al revés).
- Un origen nuevo sin migración que recree `origin_enum` y su CHECK, o sin sumarlo a la purga y al asistente.
- `depends_on` usado como si bloqueara la API: hoy solo pinta el asistente; si debe impedir abrir la sesión, va en `requirements()`.
- Una cuenta maestra asignada con `UPDATE cont_accounts SET account_category_id`: siempre `AccountPlanService::assignMasterAccount` (valida clase, libera la anterior y en IVA asocia el impuesto IVA GENERAL).
- RUT, nombres o emails de filas en `Log::` o en mensajes de excepción (el controlador filtra `rows`, `normalized`, `file`, `column_headers`, `signature`).
- `ThirdCompanyExternalCodeService::assign()` sin `CodeNode` en la importación por cuenta (o en un rol que no
  pasa el nodo de su maestra): el código queda histórico, sin cuenta.
- Buscar o validar códigos por `type` (`mapByCode`, `codeOf`) en la importación por cuenta: va por nodo
  (`mapByNode`, `codeOfNode`, `resolve`).
- Reintroducir el antiguo selector de «espacio» de códigos (y su columna en `import_sessions`, hoy sin uso): el código vive en la cuenta.
- `UPDATE`/`DELETE` directo sobre `third_company_external_codes` (incluido «arreglar» un nodo): solo el servicio
  dueño (`assign`, `attachNode`) o el comando de backfill.
- Aplicar `forced_kind` al confirmar la verificación: el cambio de tipo de la cuenta ocurre al ejecutar.
- Cambiaste código de importaciones y el job sigue guardando códigos sin cuenta: reinicia el contenedor
  `queue-worker` (corre con la lógica vieja hasta reiniciarlo).
- Proponer "reabrir" una sesión cerrada: se abre una nueva con el archivo corregido.

## Cuándo NO usar esta habilidad

| Caso | Habilidad |
|---|---|
| Importaciones del Portal Cliente (compras, ventas, boletas de honorarios) | Lee `App\Services\Util\ImportSesionService`; esta habilidad no las cubre |
| Reglas contables de una cuenta maestra o de la imputación RCV | `qdoora-erp-accounting-expert` |
| Reglas de Aduana del consignatario, despacho o Anexo 51 | `qdoora-erp-customs-expert` |
| Diseño visual o accesibilidad de la pantalla | `qdoora-ui-ux-master` |
| Retención de respaldos S3 y datos personales | `ley-21719-datos-personales` (PENDIENTE §31) |
| Un test que falla sin relación con el dominio | `debugging-sistematico` |
