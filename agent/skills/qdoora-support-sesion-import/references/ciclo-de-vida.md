# Ciclo de vida, motor común y endpoints

## Estados

**Sesión**

```
initialized ──(primera edición, omisión o verificación)──▶ in_progress ──(execute)──▶ processing
     ▲                                                         ▲                         │
     │                                                         └──(quedan filas sin importar u omitidas)┘
     │                                                         └──(worker caído > 10 min: findSession la recupera)
in_progress ──(Finalizar, quedan filas sin importar)──▶ paused      (snapshot `finalized`; finalized_at)
paused ──(Reanudar)──▶ in_progress                                   (guardResume en el paso 7; revalida las filas)
paused ──(Cerrar definitivamente, solo con importadas)──▶ completed  (snapshot `closed_manual`; irreversible)
paused ──(180 días sin actividad)──▶ paused «por revisar»            (`review_due`: solo marca, no cambia de estado ni borra)
in_progress ──(Finalizar o ejecución, todo importado)──▶ completed   (snapshot `completed`; final)
initialized | in_progress | paused ──(Cancelar, SOLO sin filas importadas)──▶ aborted   (`wipeSession`: no queda nada)
initialized | in_progress ──(30 días sin actividad: purga)──▶ paused (snapshot `auto_paused`) si hay importadas
                                                              · aborted con `wipeSession` si no hay
```
`error` existe en el CHECK pero el motor de Soporte no lo usa. `completed`, `aborted` y `error` son finales:
`assertEditable` responde 409 "La sesión de importación está cerrada.". `paused` permite leer (filas, progreso,
respaldos, historial) pero editar, omitir y ejecutar responden 409 «La sesión está finalizada: reanúdela para
trabajar sus filas.». Las filas conservan su estado al finalizar (pending, edited, ready, failed, skipped).

**Reglas del ciclo (`ImportSessionService`).**

| Operación | Regla |
|---|---|
| Abrir (`openSession`) | Bajo el advisory lock por empresa+origen. Hay **una sola sesión no cancelada** (`currentSession`: la más reciente que no es `aborted`/`error`) con **un solo archivo** (`singleSession()` true). Si existe: con filas importadas (`hasImports`, que suma `purged_imported_count`) → 409 «retómela o finalícela»; sin importadas y trabajada → exige `replace=true` y la cancela (con `wipeSession`: no deja archivo ni filas); si no, 409 «ya tiene una sesión de importación… retómela desde el asistente». Registra el respaldo `original/opened` |
| Finalizar (`finalize`) | No exige filas cerradas. Marca `finalized_at`, escribe snapshot (`finalized` o `completed`) y deja `paused` si queda alguna fila pendiente, en revisión, lista, fallida u **omitida**, o `completed` si todo se importó. Devuelve `{status, counts, pending_rows}`. **Nunca borra filas** |
| Reanudar (`resume`) | Solo `paused` → `in_progress` (409 si no está pausada). **Revalida** (`revalidateOpenRows`): reevalúa con `evaluate()`, desde `normalized_data` y el contexto actual de la empresa, las filas `pending`/`edited`/`ready` (otro usuario pudo crear la ficha o tomar el código mientras estuvo en pausa), conserva las advertencias ya verificadas y recalcula grupos (`afterItemsChanged`); el log lleva `revalidated_rows`. Las `failed` se reintentan con su botón. La fila se retoma desde `import_items`, nunca desde el snapshot. No admite archivos nuevos y no vuelve a bloquear a los pasos que dependen de ella |
| Cancelar (`abort`) | Solo `initialized`/`in_progress`/`paused` y **sin importadas**; si no, 409 «La sesión ya importó filas: no se puede cancelar, finalícela.» **Borra todo** (`wipeSession`): el original y cualquier snapshot en S3, las filas y `snapshot_path`; las filas de `import_session_backups` se conservan con `deleted_at` (auditoría). No escribe snapshot. `replace=true` cancela la sesión previa de la misma forma |
| Cerrar definitivamente (`closeDefinitively`) | Solo `paused` **con importadas** (409 «Solo se puede cerrar definitivamente una sesión finalizada con filas importadas.»). Escribe el snapshot `closed_manual` (filas no importadas redactadas), borra de la base las filas no importadas y deja `completed`. Irreversible. Ruta `POST session/{id}/close`, dentro del grupo `admin.only` |
| Ejecutar (`finishExecution`) | Cierra `completed` solo si no quedan filas abiertas **ni omitidas**; con omitidas vuelve a `in_progress` y Soporte decide cuándo finalizar |
| Respaldos | `writeSnapshot` (bajo `Cache::lock("import-snapshot:{id}")`, subida con `uploadStreamOrFail`) escribe un snapshot **acumulativo** NDJSON `session-<Ymd-His>-<n>.ndjson` al finalizar, completar, cerrar definitivamente, pausar por purga y antes de borrar importadas: arrastra las importadas del vivo anterior y, ya subido, lo reemplaza (`supersede`). Quedan a lo más un original y un snapshot vivos por sesión. Detalle y retención en modelo-de-datos.md |

**Fila**: `pending` / `edited` / `ready` / `skipped` se recalculan con `applyStatus` (ver modelo-de-datos.md);
`imported` es final; `failed` lo deja el executor y se corrige editando o re-ejecutando.

## Motor común (qdoora-api)

| Pieza | Archivo | Responsabilidad |
|---|---|---|
| `ImportSessionService` (abstracta) | `app/Services/Imports/ImportSessionService.php` | Abrir (advisory lock por origen+empresa, sesión única, `replace` solo sin importadas, sube original a S3 y registra el respaldo), listar con filtros (`status`, `issue`, `search`, `group_key`, paginado), editar, omitir, restaurar, verificar (una o en bloque), ejecutar, progreso, cancelar, cerrar con respaldo, descarga firmada, recuperación de `processing` huérfano |
| `ImportBatchExecutor` (abstracta) | `app/Services/Imports/ImportBatchExecutor.php` | Corre filas `ready` por orden de fila: hasta 200 por corrida y 45 s de presupuesto; toca `updated_at` en cada fila; al final llama `finishExecution` (agrega al `execution_log`, cierra `completed` o vuelve a `in_progress`) |
| Job por importación | `app/Jobs/Import{Consignees|Suppliers|Employees|Issuers}Job.php` | `timeout 80`, `tries 3`; si quedan filas se re-encola a sí mismo; `failed()` devuelve la sesión a `in_progress`. Debe quedar bajo el `--timeout=90`/`retry_after=90` del worker |
| Ganchos que cada importación implementa | `origin()`, `logPath()`, `logLabel()`, `backupFolder()`, `requirements()`, `buildContext()`, `evaluate()`, `dispatchJob()`, `applySearch()` | Opcionales: `afterItemsChanged()` (recálculos entre filas), `beforeRestore()`, `groupSizes()`, `presentExtras()` |
| Motor por rol | `app/Services/Aduana/RoleImport/` | `AuxiliaryRole` (interfaz: label, plural, masterLabel, routeSegment, backupFolder, category, codeType, origin, format, ensureAccount, afterAssign, members), `AuxiliaryRoleImportService`, `AuxiliaryRoleImportExecutor`, `AuxiliaryRowNormalizer`, `AuxiliaryRowValidator`, trait `ManagesExtraMasterAccounts` |
| Clases delgadas por rol | `app/Services/Aduana/{Supplier,Employee,Issuer}Import/`, `app/Http/Controllers/Support/{Supplier,Employee,Issuer}ImportController.php` | Inyectan el rol y su job; declaran `extraMasterAccounts()` |
| Consignatarios | `app/Services/Aduana/ConsigneeImport/` (`ConsigneeImportService`, `ConsigneeImportExecutor`, `ConsigneeRowNormalizer`, `ConsigneeRowValidator`) + `ConsigneeImportController` | Importación propia (sucursales, representantes, comuna Anexo 51) sobre el mismo motor |

**Contexto por lote.** `buildContext()` arma una vez por tanda los mapas de la empresa (auxiliares por RUT, nombres
para candidatas, miembros del rol, códigos SIGAD, comunas, consignatarios). `evaluate()` es puro sobre ese contexto.
El executor actualiza el contexto en memoria tras cada fila importada para que la siguiente fila lo vea.

**Ejecución.** `execute()` exige `requirements().ready`, al menos una fila `ready` y cambia a `processing` con un
UPDATE condicional (dos clics no despachan dos jobs). En roles exige además la cuenta maestra asignada, con auxiliar
con RUT y que coincida con la `CUENTA MAYOR` del archivo (`accountCheck`). `processItem()` revalida la fila; si ya
no está `ready` la deja con su nuevo estado sin escribir nada.

## Endpoints (Portal Soporte)

Prefijo: `v1/support/companies/{company_id}/aduana/{consignee|supplier|employee|issuer|disbursement|payable-disbursement|account-auxiliary}-import`.
Los cuatro endpoints de ciclo de vida nuevos (`GET session/{id}`, `resume`, `backups`, `history`) los aporta el trait
`ManagesImportSessionLifecycle` a los siete controladores (FormRequests `ImportSessionAccessRequest` e
`ImportHistoryRequest`).
Middleware: `auth:api`, `auth.session`, `force.pwd.change`, `subscription.active`, `support.staff`, `admin.only`;
FormRequests con `authorizeAdmin()`. Respuesta `{ success, message, data }`.

| Método y ruta | Acción |
|---|---|
| `GET requirements` | `{ready, modules, role_account, extra_accounts, blockers[{code,message}]}` (+ `client_account` en consignatarios) |
| `GET session` | Pasos 1 a 6: la sesión **vigente** (la más reciente no cancelada, incluidas `paused` y `completed`) o `null`. Paso 7: la sesión abierta (`activeSession`: la única abierta de la empresa) |
| `GET session/{id}` | Una sesión por id (`showSession`); el asistente abre así la de una cuenta del paso 7 (`?session=ID` en el portal) |
| `POST session` | Multipart: `file`, `file_name`, `total_rows` (1–20.000), `format_code`, `signature`, `column_headers`, `replace` |
| `POST session/{id}/items` | `rows[{row_number, columns}]`, máx. 500 por llamada, `throttle:60,1` |
| `GET session/{id}/items` | `status`, `issue`, `search`, `group_key`, `page`, `size` → `{records, pagination}` |
| `POST session/{id}/items/verify` | Verificación en bloque: `code` + `item_ids` |
| `POST session/{id}/execute` | `{status: processing, to_process}` |
| `GET session/{id}/progress` | `{status, total, counts}` (el portal la consulta cada 3 s) |
| `POST session/{id}/finalize` | Finalizar: `{status: paused\|completed, counts, pending_rows}` |
| `POST session/{id}/resume` | Reanudar (`paused` → `in_progress`); devuelve la sesión presentada |
| `POST session/{id}/close` | Cerrar definitivamente (`admin.only`): solo `paused` con importadas; devuelve la sesión presentada («Sesión cerrada definitivamente.») |
| `GET session/{id}/backups` | Lista de `import_session_backups`: `[{id, kind, reason, rows_count, imported_count, created_at, created_by, format, superseded, deleted}]` (incluye los reemplazados y eliminados) |
| `GET session/{id}/history` | Visor de solo lectura: `backup_id?` (por defecto el último snapshot con importadas), `search`, `page`, `size` (≤ 100) → `{backup_id, records[{row_number, original, normalized, result}], pagination}`. Lee el snapshot vivo de S3 **por streaming** (`ImportSnapshotReader::page`) y filtra las `imported`; con un `backup_id` reemplazado o eliminado responde 404 «El respaldo ya no existe: fue reemplazado por uno más reciente o eliminado.» |
| `GET session/{id}/backup?file=original|snapshot` o `?backup_id=ID` | URL firmada 5 min (`file=snapshot` = el vivo, `file=original` = el original vivo); con `backup_id` de un respaldo reemplazado o eliminado responde 404 «El respaldo ya no existe…»; con `file=` y ninguno vivo, 404 «La sesión no tiene ese respaldo.» |
| `DELETE session/{id}` | Cancelar (aborted), solo sin filas importadas |
| `PUT items/{id}` | Fila normalizada editada → reevalúa |
| `POST items/{id}/verify` | `codes[]` de advertencias de esa fila |
| `POST items/{id}/skip` · `POST items/{id}/restore` | Omitir / restaurar |
| Solo consignatarios: `GET municipalities`, `POST items/{id}/choose-branch`, `GET master-account/options`, `PUT master-account` | Comunas Anexo 51, elegir sucursal, cuenta `CLIENTE_NACIONAL` desde el plan |
| Solo roles: `PUT session/{id}/master-account` | Reasigna la maestra a la `CUENTA MAYOR` del archivo |
| Consignatarios, proveedores, emisores: `GET extra-account/{key}/options`, `PUT extra-account/{key}` | Cuentas adicionales (`vat`, `retention`) |

Relacionados: `v1/support/companies/{id}/aduana/imports` (asistente: `GET /`, `PUT|DELETE steps/{code}/not-applicable`; ver «No aplica» en el asistente)
y `v1/support/companies/{id}/rcv-defaults` (cuentas RCV por defecto y su aplicación masiva por job).

**Sesión presentada (`presentSession`)** agrega: `finalized_at`, `imported_total` (importadas en la base +
`purged_imported_count`), `pending_rows` (no importadas), `has_imports`, `can_cancel` (abierta o pausada y sin
importadas), `can_resume` (`paused`), `first_execution` (sin corridas en `execution_log`), `review_due`
(`paused` sin actividad más de `imports.pause_review_days`, 180 días; solo avisa), `inactive_days` (días sin
actividad; solo en `paused`, `null` en otro estado) y `can_close` (`paused` con importadas: habilita «Cerrar
definitivamente»). `has_backup.original|snapshot` sale ahora de `import_session_backups` (vivos, sin
`deleted_at`), no de `file_path`/`snapshot_path`.

## Requisitos (`requirements()`)

| Importación | Bloquea abrir la sesión | Solo bloquea ejecutar | No bloquea (se muestra) |
|---|---|---|---|
| Consignatarios | `NO_ADUANA`; con Contabilidad + plan: `NO_CLIENT_ACCOUNT`, `CLIENT_ACCOUNT_WITHOUT_RUT` | — | IVA Débito Fiscal y su asociación a IVA GENERAL; RCV de venta |
| Roles | `NO_ADUANA`, `NO_CONTABILIDAD`, `NO_ACCOUNT_PLAN` | Maestra del rol ausente, sin auxiliar con RUT o distinta de la `CUENTA MAYOR` del archivo | Cuentas adicionales; RCV de compra (proveedores) |

La maestra de los roles **no** bloquea abrir: la cabecera la compara con el archivo y ofrece reasignarla. Las cuentas
adicionales (`ManagesExtraMasterAccounts`) informan `{key, category_code, label, assignable, account, tax_linked}`;
`tax_linked` solo aplica a IVA: asignar la maestra de IVA crea o corrige la imputación `tax_purchase`/`tax_sale` del
impuesto IVA GENERAL de la empresa.

## Asistente de importaciones (`ImportWizardService`)

- Siete pasos fijos (consignees, providers, employees, issuers, disbursements, payable_disbursements,
  account_auxiliaries) en la constante `STEPS` (`code`, `order`, `title`, `description`, `origin`, `depends_on`).
- **Regla de paso resuelto** (`rawStatus`, fuente única del asistente y de `unmetPrerequisites`). Solo cuenta la
  sesión **vigente** (la última no cancelada):

| Sesión vigente del paso | Estado | ¿Cumple el requisito previo? |
|---|---|---|
| `paused` o `completed` | `completed` (+ `summary.pending_rows`) | Sí: **finalizar basta**, aunque queden filas por retomar |
| Abierta pero con `finalized_at` (reanudada) | `completed` | Sí: reanudar no vuelve a bloquear a los pasos que dependen |
| Abierta y nunca finalizada | `in_progress` | No: hay que finalizar |
| Sin sesión + marca «No aplica» (con motivo) | `not_applicable` | Sí (`RESOLVED` = `completed` o `not_applicable`) |
| Sin sesión o solo `aborted` | `pending` | No |

  Sesiones antiguas `completed` siguen resolviendo. `summary.pending_rows` cuenta las filas no importadas de la última sesión (el portal pinta «N por retomar») y `summary.review_due` indica si esa sesión pausada está por revisar (chip «Por revisar»).
- **Paso 7 (repetible)**: se evalúa por cuenta (cada cuenta con su sesión) y se resuelve solo con su cierre manual
  (`markFinished`, que ignora las cuentas `paused`: solo exige no tener sesiones `initialized`/`in_progress`/
  `processing` y al menos una cuenta importada). Sus particularidades: `singleSession()` es false (la unicidad es
  por cuenta destino: `assertAccountFree` rechaza una segunda sesión de la misma cuenta, 409) y `guardResume`
  impide reanudar mientras haya **otra** sesión por cuenta abierta, porque `buildContext()` trabaja con la única
  `activeSession` de la empresa. El asistente enlaza cada cuenta con filas por retomar a `…?session=ID`.
- `unmetPrerequisites($companyId, $stepCode)` lista los pasos previos no resueltos según la tabla anterior; lo usan
  las importaciones que exigen un requisito real (la API no deja abrir la sesión: `PREREQUISITE_PENDING`).
- `depends_on` (vacío en los pasos 1 a 6; el paso 7 `account_auxiliaries` depende de `consignees`, `providers`,
  `employees`, `issuers`, `disbursements` y `payable_disbursements`, y es `repeatable`) marca el paso `blocked` con "Complete primero: X." en la
  respuesta del asistente; para impedir abrir la sesión se usa `unmetPrerequisites` en `requirements()` (ver recetas.md, "Requisito previo").
- Exige Aduana activa (`ConsigneeAuxiliarySyncService::isActive`).
- **«No aplica» es una declaración con motivo** (`markNotApplicable`; `MarkStepNotApplicableRequest`, solo
  administradores: rutas dentro de `admin.only`).
  `PUT companies/{id}/aduana/imports/steps/{step}/not-applicable` con cuerpo `{reason_type, reason}`:
  `reason_type` ∈ `not_done` (no se realizó, se hará después) · `not_planned` (no se va a realizar) y `reason` de 15
  a 500 caracteres (se recorta con `trim`). Falta o motivo corto → 422 en español («Escriba el motivo por el que
  este paso no aplica.», «El motivo debe tener al menos 15 caracteres.», etc.); un paso con actividad (no
  `pending`) → 409 «El paso ya tiene actividad: no puede marcarse como no aplica.». Guarda `ImportStepMark`
  (`kind = not_applicable`, `marked_by`, `reason_type`, `reason`) y escribe el log de auditoría (con tipo y motivo).
  `DELETE` el mismo path (`unmark`) quita la marca y también queda en el log de auditoría.
  Cada paso del resumen expone `not_applicable`: `{reason_type, reason, marked_by_name, marked_at}`, o `null` si el
  paso no está en «No aplica». «No aplica» **sigue resolviendo** el requisito del paso 7 (`RESOLVED` = `completed` o
  `not_applicable`), por eso exige declarar el motivo.

## Importación por cuenta (paso 7): verificación de la cuenta

Prefijo `v1/support/companies/{company_id}/aduana/account-auxiliary-import`. La sesión nace con la cuenta destino
(`target_account_id` + `target_node_type`) y queda en el paso intermedio de verificación: no se trabajan filas
hasta confirmar (`account_decision.confirmed`).

**`PUT session/{id}/account-check`**: body `{action, force_kind?: 'RUT'|'CONCEPT'}` (antes llevaba además el campo del
selector de «espacio»; ya no se acepta). `action` ∈ `continue`, `match_by_name`, `change_account`, `cancel`.

**`account_review`** (en la sesión presentada): `scenario`, `blocked`, `message`, `actions`, `file_kind`,
asociaciones de la cuenta y, nuevos:

| Campo | Significado |
|---|---|
| `detected` | `{has_rut_column, rows_with_rut, rows_total}`: evidencia con la que se dedujo el tipo del archivo |
| `can_force` | Soporte puede imponer el tipo de la cuenta |
| `force_block_reason` | Si `can_force` es false: `has_associations` (la cuenta ya tiene auxiliares) · `master_requires` (la maestra exige un tipo) · `own_import_role` (el rol tiene su propia importación) |
| `forced_kind` | El tipo ya impuesto (`RUT`\|`CONCEPT`) o null |

(`account_review` perdió el campo del «espacio».)

**Forzar el tipo (`force_kind`).** Se acepta solo si `can_force` y el escenario **no** está bloqueado
(`AccountScenario::forceInfo`); si no, 422 en español con el motivo (`has_associations`, `master_requires` o rol con
importación propia; un escenario bloqueado devuelve su mensaje). Se guarda en `account_decision.forced_kind`. Si se
fuerza RUT sobre un archivo sin columna Rut, la sesión queda en `name_match` (cruce por nombre con fichas que ya
tienen documento).

**Mensaje `account_kind_differs`.** La frase «Ya tiene N auxiliares asociados…» aparece solo cuando la sesión queda
bloqueada; con el selector visible el motivo lo da el selector (`force_block_reason`).

**Precedencia del tipo efectivo** (`effectiveKind`): maestra (si exige RUT o concepto) > forzado > cuenta > archivo.

**Aplicación.** El tipo efectivo (forzado) se aplica a la cuenta **al ejecutar** (`execute()`, antes de despachar el job y solo si hay filas listas), no al confirmar (cancelar no deja la cuenta
modificada), con el servicio dueño (`cuentas|subCuentas->cambiarTipoAuxiliar`). `change_account` (cuenta sin
asociaciones) sí cambia el tipo al confirmar. Tras confirmar se reevalúan todas las filas.

**Código SIGAD de la fila.** El executor lo asigna contra el nodo de la sesión: `assign(..., type GENERAL,
CodeNode::of($session->target_node_type, $session->target_account_id))`.
