---
name: qdoora-support-sesion-import
description: Experto en las sesiones de importación masiva del Portal Soporte de QdoorA (consignatarios, proveedores, empleados y emisores desde SIGAD, y el asistente de importaciones de Aduana). Usar para continuar o diagnosticar una sesión que existe en el sistema (por qué no avanza, qué falta, qué filas bloquean), para mejorar una importación (validación, campo obligatorio, diálogo de la fila, cuenta maestra o cuenta que viene del Excel, formato del archivo, requisito previo entre pasos) o para agregar una importación nueva. Trae el esquema de `import_sessions`/`import_items`, el ciclo de vida de sesión y fila, la retención y el cierre de respaldos (snapshot acumulativo, cancelar, cerrar definitivamente, purga), los formatos Excel aceptados, los códigos de validación, los requisitos de cada importación y las consultas de diagnóstico.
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
   errores, advertencias y skip_reason. El respaldo es un snapshot ACUMULATIVO en NDJSON (`ndjson-v1`): a lo más
   un original y un snapshot vivos por sesión; el nuevo arrastra las importadas del anterior y, solo tras subir
   bien, lo reemplaza (`supersede`: borra de S3 y marca `superseded_at`/`deleted_at`). `writeSnapshot` corre bajo
   `Cache::lock("import-snapshot:{id}")` y sube con `S3FileService::uploadStreamOrFail` (el disco `s3` tiene
   `throw=false`: `put()` devuelve false sin lanzar).
2. UNA SOLA SESIÓN NO CANCELADA POR EMPRESA Y ORIGEN (por cuenta destino en el paso 7), CON UN SOLO ARCHIVO. Una
   segunda no se abre: se retoma la existente (409 «ya tiene una sesión de importación»; `replace=true` solo
   reemplaza una sin filas importadas). `paused` se reanuda; `completed`, `aborted` y `error` NO se reabren.
3. SOLO SE EJECUTAN FILAS ready. El job revalida cada fila antes de escribirla, usa una transacción por fila y una
   fila que falla queda failed (editable y re-ejecutable) sin detener las demás. imported es final. Ejecutar no cierra la sesión si quedan filas
   omitidas: vuelve a in_progress y Soporte decide cuándo finalizar.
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
9. LAS FILAS TIENEN DATOS PERSONALES (RUT, nombres, emails, trabajadores): nunca en logs. La purga
   imports:purge-closed-items ya no «aborta» sesiones abiertas sin actividad (30 días): una abierta con importadas
   pasa a `paused` (snapshot `auto_paused`) y una sin importadas se cancela con `wipeSession`. Sin perder lo
   pendiente (regla 12; detalle en modelo-de-datos.md).
10. FINALIZAR NUNCA BORRA FILAS Y CUENTA COMO PASO RESUELTO: deja la sesión en `paused` (o `completed` si todo se
    importó), aunque queden filas por ejecutar y aunque se reanude después (`finalized_at` no se borra). El paso 7
    depende de los pasos 1 a 6 y le basta que estén finalizados.
11. CANCELAR BORRA TODO (`wipeSession`): el original en S3, las filas y los respaldos (la fila de
    `import_session_backups` queda marcada `deleted_at`); no escribe snapshot. Solo sin filas importadas (incluye
    `purged_imported_count`) y la primera ejecución pide confirmar que la sesión queda definitiva. La purga
    reintenta el borrado de las canceladas, salvo las que importaron con el modelo anterior (`hadImportedRows`):
    su respaldo es evidencia y NUNCA se borra.
12. LA PURGA DE UNA SESIÓN `paused` BORRA SOLO FILAS `imported` YA RESPALDADAS en un snapshot en S3; las no
    ejecutadas se conservan. Si S3 falla, no borra nada. `--days=0` solo corre en
    `config('imports.zero_days_environments')` (`local`, `testing`); en otro ambiente el mínimo es 1 día.
13. COMPLETADAS Y FINALIZADAS SE CONSERVAN SIEMPRE EN S3 (original y último snapshot, sin expiración): excepción
    aceptada en PENDIENTE §31, con validación legal pendiente. No agregues una expiración sin esa decisión.
14. AL TERMINAR (`completed`, `closed_manual`) LAS FILAS NO IMPORTADAS DEL SNAPSHOT VAN REDACTADAS (`redactRow`):
    solo `row_number`, `status`, `skip_reason`, `error_codes`, `warning_codes` y `redacted=true`, sin RUT, nombres
    ni candidatos. Mientras la sesión está `paused` el snapshot va completo porque las filas se pueden retomar.
15. REANUDAR REVALIDA: `resume()` evalúa de nuevo con `evaluate()` las filas pending/edited/ready desde
    `normalized_data` y el contexto actual, conservando las advertencias ya verificadas. La fila se retoma
    SIEMPRE desde `import_items`, nunca desde el snapshot.
16. «CERRAR DEFINITIVAMENTE» (`POST session/{id}/close`, `admin.only`): solo `paused` con importadas; escribe el
    snapshot `closed_manual`, borra las filas no importadas y pasa a `completed`. Es irreversible.
17. `review_due` = `paused` sin actividad más de `config('imports.pause_review_days')` (180 días): solo marca para
    que Soporte decida (reanudar o cerrar); NUNCA borra nada.
18. «NO APLICA» ES UNA DECLARACIÓN DE SOPORTE, NUNCA UN ATAJO: se marca solo con `reason_type` (`not_done`: no se
    realizó, se hará después · `not_planned`: no se va a realizar) y `reason` de 15 a 500 caracteres, solo en un
    paso `pending` (sin actividad) y solo administradores, por `ImportWizardService::markNotApplicable`. La
    importación de cada rol debe iniciarse y completarse; «No aplica» es la excepción declarada, y queda con quién,
    cuándo y por qué.
```

## Catálogo vigente (2026-12-08)

| Paso | Origen (`origin_enum`) | Formato | Ruta portal | Cuenta maestra del rol | Cuentas adicionales | RCV por defecto |
|---|---|---|---|---|---|---|
| 1 Consignatarios | `consigneeImport` | `SIGAD_CLIENTES_V1` | `admin/consignee-import/:id` | `CLIENTE_NACIONAL` (requisito; se asigna en la pantalla) | IVA Débito Fiscal (`vat`) | venta |
| 2 Proveedores | `supplierImport` | `PROVEEDORES_V1` | `admin/supplier-import/:id` | `PROVEEDOR_NACIONAL` (bloquea ejecutar; reasignable desde el Excel) | IVA Crédito Fiscal (`vat`) | compra |
| 3 Empleados | `employeeImport` | `EMPLEADOS_V1` | `admin/employee-import/:id` | `REMUNERACIONES_POR_PAGAR` | — | — |
| 4 Emisores | `issuerImport` | `EMISORES_V1` | `admin/issuer-import/:id` | `HONORARIO_POR_PAGAR` | Retención 2ª Categoría (`retention`) | — |
| 5 Desembolsos | `disbursementImport` | `DESEMBOLSOS_V1` | `admin/disbursement-import/:id` | `DESEMBOLSO` | — | — |
| 6 Desembolsos por pagar | `payableDisbursementImport` | `DESEMBOLSOS_V1` | `admin/payable-disbursement-import/:id` | `DESEMBOLSO_POR_PAGAR` | — | — |
| 7 Auxiliares por cuenta (`account_auxiliaries`, repetible) | `accountAuxiliaryImport` | `CUENTA_AUXILIARES_V1` | `admin/account-auxiliary-import/:id` | La cuenta mayor/subcuenta elegida en la sesión (`target_account_id`); no usa maestra de rol | — | — |

Asistente: `admin/imports/:companyId` (`ImportWizardService::STEPS`, contrastado con el código el 2026-12-08: 7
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
3. Revisa la fecha de última actividad: a los 30 días sin actividad la purga pausa la sesión (si ya importó filas)
   o la cancela y borra todo con `wipeSession` (si no importó ninguna) (Ley de hierro 9 y 12). Una `paused` sin
   actividad por más de 180 días queda `review_due` («Por revisar»): no se borra sola (Ley de hierro 17).
4. Una sesión `paused` es «finalizada con filas por retomar»: sus filas siguen en la base. Se reanuda desde el
   portal (`POST session/{id}/resume`, botón Reanudar) y solo sirve para trabajar las filas no ejecutadas; no se
   adjuntan archivos nuevos. El 409 «ya tiene una sesión de importación» se resuelve reanudando o retomando esa
   sesión, **no** con `replace`. En el paso 7, Reanudar falla si hay otra sesión por cuenta abierta: finalízala antes.
5. Si la sesión quedó en `processing` sin worker, `findSession` la recupera sola a `in_progress` tras 10 minutos.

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
- `UPDATE import_sessions SET status = 'paused'` o `DELETE` de `import_items` de una sesión pausada: finalizar,
  reanudar y purgar van por el servicio y el comando.
- Abrir una sesión nueva (o `replace`) en vez de reanudar la existente.
- Editar a mano un `session-*.ndjson`/`.json` en S3 o una fila de `import_session_backups`: los respaldos se
  reemplazan solo por la regla de acumulación (`writeSnapshot` + `supersede`).
- Purgar (o borrar filas importadas) sin un snapshot previo en S3.
- Cargar un snapshot completo en una petición (`getContent` + `json_decode`): el visor usa `ImportSnapshotReader`
  en streaming.
- Borrar el respaldo de una cancelada que importó filas (`hadImportedRows`), o dejar de borrar el de una que no.
- Escribir un snapshot sin `uploadStreamOrFail` o sin el lock `import-snapshot:{id}`: el disco `s3` no lanza al fallar.
- Guardar RUT o nombres de filas no importadas en el snapshot de una `completed`/`closed_manual` (usa `redactRow`).
- Reintroducir `finalizeBlockedReason` o exigir cero filas abiertas para finalizar.
- `buildContext()` del paso 7 con más de una sesión abierta (`activeSession`): por eso `guardResume`.
- Crear en una prueba un helper que ya existe: `datosSesionTest` vive en `ConsigneeImportSessionTest` y las
  fixtures del ciclo de vida en `ImportSessionLifecycleFixtures`; reutilízalos.
- Proponer «reabrir» una sesión `completed`/`aborted` (o una cerrada definitivamente): se abre una nueva con el
  archivo corregido. Una cancelada ya no tiene archivo ni filas.
- Marcar pasos como «No aplica» para destrabar el paso 7 al certificar o probar: es una declaración con motivo, no
  un desbloqueo (si el paso debe hacerse, se importa; si no aplica, se declara con su motivo real).
- `INSERT`/`UPDATE` directo a `import_step_marks`, o llamar `markNotApplicable` sin pasar por el servicio (se saltan
  el motivo, el estado `pending` y el log de auditoría).
- Una importación nueva que no se registra en `App\Support\Imports\SupportImportServices::origins()`: la purga y
  los comandos de respaldo no la verían.

## Cuándo NO usar esta habilidad

| Caso | Habilidad |
|---|---|
| Importaciones del Portal Cliente (compras, ventas, boletas de honorarios) | Lee `App\Services\Util\ImportSesionService`; esta habilidad no las cubre |
| Reglas contables de una cuenta maestra o de la imputación RCV | `qdoora-erp-accounting-expert` |
| Reglas de Aduana del consignatario, despacho o Anexo 51 | `qdoora-erp-customs-expert` |
| Diseño visual o accesibilidad de la pantalla | `qdoora-ui-ux-master` |
| Plazo y base legal de conservación de los respaldos S3 y datos personales | `ley-21719-datos-personales` (PENDIENTE §31) |
| Un test que falla sin relación con el dominio | `debugging-sistematico` |
