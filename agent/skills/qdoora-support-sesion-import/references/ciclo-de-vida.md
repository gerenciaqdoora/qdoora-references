# Ciclo de vida, motor común y endpoints

## Estados

**Sesión**

```
initialized ──(primera edición, omisión o verificación)──▶ in_progress ──(execute)──▶ processing
     ▲                                                         ▲                         │
     │                                                         └──(quedan filas abiertas)┘
     │                                                         └──(worker caído > 10 min: findSession la recupera)
     └── replace=true al abrir otra: la anterior queda aborted
processing ──(sin filas pending/edited/ready/failed)──▶ completed   (escribe session.json)
initialized | in_progress ──(Cancelar sesión o purga a los 30 días)──▶ aborted   (lo importado se mantiene)
```
`error` existe en el CHECK pero el motor de Soporte no lo usa. `completed`, `aborted` y `error` son finales:
`assertEditable` responde 409 "La sesión de importación está cerrada.".

**Fila**: `pending` / `edited` / `ready` / `skipped` se recalculan con `applyStatus` (ver modelo-de-datos.md);
`imported` es final; `failed` lo deja el executor y se corrige editando o re-ejecutando.

## Motor común (qdoora-api)

| Pieza | Archivo | Responsabilidad |
|---|---|---|
| `ImportSessionService` (abstracta) | `app/Services/Imports/ImportSessionService.php` | Abrir (advisory lock por origen+empresa, una activa, `replace`, sube original a S3), listar con filtros (`status`, `issue`, `search`, `group_key`, paginado), editar, omitir, restaurar, verificar (una o en bloque), ejecutar, progreso, cancelar, cerrar con respaldo, descarga firmada, recuperación de `processing` huérfano |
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

Prefijo: `v1/support/companies/{company_id}/aduana/{consignee|supplier|employee|issuer}-import`.
Middleware: `auth:api`, `auth.session`, `force.pwd.change`, `subscription.active`, `support.staff`, `admin.only`;
FormRequests con `authorizeAdmin()`. Respuesta `{ success, message, data }`.

| Método y ruta | Acción |
|---|---|
| `GET requirements` | `{ready, modules, role_account, extra_accounts, blockers[{code,message}]}` (+ `client_account` en consignatarios) |
| `GET session` | Sesión activa presentada o `null` |
| `POST session` | Multipart: `file`, `file_name`, `total_rows` (1–20.000), `format_code`, `signature`, `column_headers`, `replace` |
| `POST session/{id}/items` | `rows[{row_number, columns}]`, máx. 500 por llamada, `throttle:60,1` |
| `GET session/{id}/items` | `status`, `issue`, `search`, `group_key`, `page`, `size` → `{records, pagination}` |
| `POST session/{id}/items/verify` | Verificación en bloque: `code` + `item_ids` |
| `POST session/{id}/execute` | `{status: processing, to_process}` |
| `GET session/{id}/progress` | `{status, total, counts}` (el portal la consulta cada 3 s) |
| `GET session/{id}/backup?file=original|snapshot` | URL firmada 5 min |
| `DELETE session/{id}` | Cancelar (aborted) |
| `PUT items/{id}` | Fila normalizada editada → reevalúa |
| `POST items/{id}/verify` | `codes[]` de advertencias de esa fila |
| `POST items/{id}/skip` · `POST items/{id}/restore` | Omitir / restaurar |
| Solo consignatarios: `GET municipalities`, `POST items/{id}/choose-branch`, `GET master-account/options`, `PUT master-account` | Comunas Anexo 51, elegir sucursal, cuenta `CLIENTE_NACIONAL` desde el plan |
| Solo roles: `PUT session/{id}/master-account` | Reasigna la maestra a la `CUENTA MAYOR` del archivo |
| Consignatarios, proveedores, emisores: `GET extra-account/{key}/options`, `PUT extra-account/{key}` | Cuentas adicionales (`vat`, `retention`) |

Relacionados: `v1/support/companies/{id}/aduana/imports` (asistente: `GET /`, `PUT|DELETE steps/{code}/not-applicable`)
y `v1/support/companies/{id}/rcv-defaults` (cuentas RCV por defecto y su aplicación masiva por job).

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
- Estado por paso: `in_progress` (hay sesión abierta) > `completed` (alguna sesión importó filas según
  `execution_log`) > `pending`; `pending` + marca → `not_applicable`. `completed` y `not_applicable` cuentan como resueltos.
- `depends_on` (vacío en los pasos 1 a 6; el paso 7 `account_auxiliaries` depende de `consignees`, `providers`,
  `employees`, `issuers`, `disbursements` y `payable_disbursements`, y es `repeatable`) marca el paso `blocked` con "Complete primero: X." **solo en la
  respuesta del asistente**: la API de la importación no lo verifica (ver recetas.md, "Requisito previo").
- Exige Aduana activa (`ConsigneeAuxiliarySyncService::isActive`).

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
