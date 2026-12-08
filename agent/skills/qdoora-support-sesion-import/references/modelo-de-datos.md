# Modelo de datos de las importaciones

Migraciones de origen: `2025_07_24_235148_add_import_job` (tablas base, nacidas para compras),
`2026_11_10_110000_fix_and_extend_import_sessions_for_consignees` (corrección y extensión),
`2026_11_11_100000_create_import_step_marks_table`, `2026_11_12_100000_create_third_company_external_codes_table`
y una migración por origen nuevo (`2026_11_12_110000` proveedores, `2026_11_13_100000` empleados,
`2026_11_14_100000` emisores) y `2026_12_08_110000_add_pause_to_import_sessions` (estado `paused`, `finalized_at`,
`purged_imported_count` y `import_session_backups`).

## `import_sessions` (modelo `App\Models\Imports\SesionImportacion`)

| Columna | Tipo | Uso |
|---|---|---|
| `id` | bigint | — |
| `user_id` | FK `users` (null on delete) | Quien abrió la sesión. Antes apuntaba por error a `core_taxes` |
| `company_id` | FK `core_companies` | Tenant. Toda consulta filtra por él |
| `origin` | `origin_enum` + CHECK | `purchaseImport`, `saleImport`, `honorariumImport` (Portal Cliente) · `consigneeImport`, `supplierImport`, `employeeImport`, `issuerImport` (Soporte) |
| `status` | varchar + CHECK | `initialized`, `in_progress`, `processing`, `paused`, `completed`, `error`, `aborted`. `paused` = finalizada con filas por retomar (reanudable) |
| `period` | nullable | Solo lo usan las importaciones del Portal Cliente |
| `file_path` | string | Ruta S3 del archivo original (`.../original.xls(x)`) |
| `generated_file_path` | nullable | Legado del Portal Cliente |
| `file_name` | string | Nombre original del archivo (se usa al descargar el respaldo) |
| `total_rows` | int | Filas que el lector del portal declaró al abrir (≤ 20.000) |
| `format_code` | string(50) | `SIGAD_CLIENTES_V1`, `PROVEEDORES_V1`, `EMPLEADOS_V1`, `EMISORES_V1` (auditoría) |
| `snapshot_path` | nullable | Ruta S3 del **último** snapshot (`session-<Ymd-His>-<n>.ndjson`); el estado vivo/reemplazado vive en `import_session_backups` (cancelar la deja en `null`) |
| `finalized_at` | timestamptz null | Se marca al finalizar (o al pausar la purga) y **no se borra al reanudar**: distingue «reanudada» de «nunca finalizada» para el asistente |
| `purged_imported_count` | int, default 0 | Filas `imported` que la purga ya borró (están en un snapshot). Suma a `counts.imported` e `imported_total` y cuenta como importación (`hasImports`) |
| `execution_log` | json | Arreglo de corridas: `{user_id, started_at, finished_at, imported, failed, skipped, pending}`. Sobrevive a la purga de filas: el asistente cuenta importados desde aquí |
| `target_account_id`, `target_node_type` | bigint, string(10) | Solo `accountAuxiliaryImport`: cuenta destino (`cuenta`\|`subcuenta`) |
| `account_decision` | json | Solo `accountAuxiliaryImport`: decisión de la verificación `{confirmed, name_match, has_rut_column, forced_kind}`. `forced_kind` (`RUT`\|`CONCEPT`\|null) es el tipo que Soporte impuso; se aplica a la cuenta al ejecutar |
| `code_space` | string(30) | **Sin uso** en sesiones nuevas (el «espacio de códigos» desapareció; el código vive en la cuenta). Queda la columna por las sesiones históricas: no la leas ni la escribas |
| `created_at`, `updated_at` | timestamptz | `updated_at` es el latido: el job lo toca en cada fila y la recuperación de `processing` lo compara en la base |

Índice: `idx_import_sessions_company_origin_status (company_id, origin, status)`.

**`origin_enum` es un tipo de PostgreSQL.** `ALTER TYPE ... ADD VALUE` no puede correr en la misma transacción
que lo usa: cada origen nuevo **recrea** el tipo y el CHECK (`recreateOrigin()` en la migración, con la lista
completa) y el `down()` borra primero las sesiones de ese origen.

## `import_items` (modelo `App\Models\Imports\ItemImportacion`)

| Columna | Tipo | Uso |
|---|---|---|
| `session_id` | FK cascade | — |
| `row_number` | int | Fila del Excel (consignatarios ≥ 4, roles ≥ 2) |
| `raw_data` | json | Columnas tal como llegaron (letra → valor en consignatarios; clave → valor en roles). **Inmutable** |
| `normalized_data` | json | Fila normalizada y editable por Soporte. En la importación por cuenta puede traer `resolution = {type: 'create_new', for}`: es la **única** resolución (Soporte decide crear una ficha nueva aunque exista otra con el mismo nombre; no existe `use_existing`, las fichas con RUT se aplican por documento con «Usar este RUT»). `for` es la huella de la fila (`AccountAuxiliaryRowNormalizer::fingerprint`: código, nombre y documento) y la resolución caduca si alguno cambia |
| `validation_errors` | json | `[{code, field, message, candidates?}]`: bloquean |
| `validation_warnings` | json | Advertencias e informativas mezcladas: `[{code, level: warning|info, field, message, original?, suggested?, verified, verified_by, verified_at, bulk}]` |
| `is_valid` | bool | `true` solo si `ready` o `imported` |
| `status` | varchar + CHECK | `pending`, `edited`, `ready`, `skipped`, `imported`, `failed` |
| `group_key` | string(60) | Consignatarios: documento (`03|761234560`) para agrupar sucursales. Roles: RUT limpio |
| `branch_chosen` | bool | Sucursal elegida dentro del grupo (consignatarios) |
| `skip_reason` | string(30) | `manual`, `branch_discarded`, `inactive`, `already_consignee`, `already_in_role` |
| `result_data` | json | Lo que dejó la ejecución: `{third_company_id, auxiliary: created|linked, consignee_id?, name_replaced?}` |
| `failure_message` | text | Mensaje en español de la última falla (GenericException) o genérico |
| `updated_by` | FK `users` | Marca una fila "trabajada": decide `edited` vs `pending` y si abrir otra sesión exige `replace` |
| `linked_supplier_id` | FK | Legado de compras; no se usa en Soporte |

Índices: `idx_import_items_session_status (session_id, status)`, `idx_import_items_session_group (session_id, group_key)`.
Los filtros por código usan `validation_errors::jsonb @> '[{"code":"X"}]'`.

### Cómo se calcula el estado de una fila (`ImportSessionService::applyStatus`)

```
imported            → no cambia nunca
skip_reason != null → skipped
errores o advertencia (level=warning) sin verificar → edited si updated_by, si no pending
resto               → ready
```
`failed` lo pone el executor; editar una fila `failed` la vuelve a evaluar. Las omisiones "pegajosas" de
consignatarios (`manual`, `branch_discarded`, `inactive`) sobreviven a la reevaluación; en roles solo `manual`.

## `import_step_marks`

Marca "No aplica" (`kind = not_applicable`) o de cierre manual (`finished`) de un paso del asistente: `company_id`,
`step_code`, `marked_by`, `kind`, único `(company_id, step_code)`. «No aplica» es una declaración con motivo y solo
se marca en un paso **pendiente** (sin sesiones). Se borra con `DELETE .../not-applicable`.

| Columna | Uso |
|---|---|
| `reason_type` | varchar(20), nullable: `not_done` (no se realizó, se hará después) · `not_planned` (no se va a realizar) |
| `reason` | text, nullable: motivo de 15 a 500 caracteres que escribe Soporte |

Migración `2026_12_08_130000_add_reason_to_import_step_marks`. Las marcas anteriores a ella tienen ambos campos en
`NULL` y el portal las muestra como «Sin motivo registrado».

## `third_company_external_codes`

Código externo de un auxiliar (hoy el código SIGAD), **por asociación auxiliar-cuenta**: solo sirve para resolver
auxiliares al importar los libros de SIGAD, donde cada línea trae cuenta + código. `origin`
(`ExternalCodeOrigin::SIGAD`) y `type` (`ExternalCodeType`: `PROVEEDOR`, `CONSIGNATARIO`, `EMPLEADO`, `EMISOR`,
`DESEMBOLSO`, `DESEMBOLSO_POR_PAGAR`, `GENERAL`) son texto: un valor nuevo es un `case` nuevo, sin migración.

| Columna | Uso |
|---|---|
| `node_type`, `node_id` | Cuenta mayor del código (`cuenta`\|`subcuenta` + id). Ambas null = código histórico sin cuenta. Migración `2026_12_08_100000_add_node_to_third_company_external_codes` |

Reglas de unicidad (índices parciales; el CHECK `ck_ext_codes_node` exige `node_type` y `node_id` juntos o ambos null):

| Índice | Aplica a | Garantiza |
|---|---|---|
| `uq_ext_codes_node_code` | filas con cuenta | `(company_id, origin, node_type, node_id, code)`: un código pertenece a un solo auxiliar **en esa cuenta** |
| `uq_ext_codes_node_third` | filas con cuenta | `(third_company_id, origin, node_type, node_id)`: un auxiliar tiene a lo más un código por cuenta (N códigos en N cuentas) |
| `uq_ext_codes_legacy_code`, `uq_ext_codes_legacy_third` | históricas (sin cuenta) | La unicidad por tipo de antes: `(company_id, origin, type, code)` y `(third_company_id, origin, type)` |
| `idx_ext_codes_node` | consulta | `(company_id, node_type, node_id)` |

Dueño único: `ThirdCompanyExternalCodeService` (`App\Services\Empresa`), con `assign(..., ?CodeNode $node)`,
`resolve($companyId, $origin, $node, $code)`, `mapByNode`, `codeOfNode` y `attachNode` (ponerle cuenta a un código
histórico). `mapByCode`/`codeOf` (por tipo) quedan solo para filas históricas. `CodeNode` es
`App\Support\Imports\CodeNode`. Las importaciones por rol guardan además el nodo de su cuenta maestra
(`ExternalCodeNodeResolver::masterNode`); la importación por cuenta usa el nodo de la sesión con `type = GENERAL`.
El nodo sale de la sesión o de la maestra de la empresa, nunca del body.

Riesgo aceptado: reasignar una cuenta maestra puede dejar un tipo con códigos en dos cuentas; estos códigos solo se
usan en el alta del cliente aduanero.

## Tablas que la ejecución escribe (siempre vía su servicio)

| Importación | Tablas tocadas | Servicio |
|---|---|---|
| Todas las de rol | `core_third_companies` (crea o renombra), `cont_auxiliary_accounts` (cuenta maestra), `third_company_external_codes` | `ThirdCompanyService::crearEntidad/renombrarEntidad/asegurarCuenta*`, `ThirdCompanyExternalCodeService::assign` (con `CodeNode` de la maestra) |
| Empleados | + perfil de Nómina vacío | `EmployeeService::ensureProfile` (nunca `syncProfileFromAuxiliary`, pisa con null) |
| Consignatarios | `aduana_agent_consignees`, representantes legales, auxiliar, `CLIENTE_NACIONAL`, código `CONSIGNATARIO` | `AduanaAgentService::storeConsignee` + `ConsigneeAuxiliarySyncService` |
| Cualquiera con rol cliente/proveedor | `cont_accounting_imputations` (RCV heredado de los defaults de la empresa) | Hook `ThirdCompanyService::heredarCuentasRcvPorDefecto` (nunca interrumpe) |

## `import_session_backups` (modelo `App\Models\Imports\ImportSessionBackup`)

Lista de respaldos en S3 por sesión. Nunca se borra una fila (la tabla cae en cascada con la sesión): un respaldo
reemplazado o eliminado queda marcado con `superseded_at`/`deleted_at`, como auditoría. Migración
`2026_12_08_120000_add_retention_to_import_session_backups` (la API falla en consultas a esta tabla hasta migrar).

| Columna | Uso |
|---|---|
| `company_id`, `session_id` | Tenant y sesión (FK; la descarga valida ambos, 404 si el respaldo es de otra sesión) |
| `kind` | `original` (el Excel, al abrir) · `snapshot` (fotografía de la sesión) |
| `reason` | `opened` · `finalized` · `completed` · `auto_paused` (purga pausó una abierta con importadas) · `closed_manual` (Cerrar definitivamente) · `purge` (snapshot previo a borrar filas importadas). `aborted` solo existe en respaldos antiguos: cancelar ya no escribe snapshot |
| `format` | `json` (snapshots anteriores a la migración; se leen con respaldo) · `ndjson` (vigente; default de la columna: `json`) |
| `superseded_at` | Se marca cuando un snapshot posterior lo reemplazó (lo arrastró y se subió bien) |
| `deleted_at` | Se marca cuando el objeto se borró de S3 (reemplazo o cancelación). Reemplazado con `deleted_at` null = el borrado falló y la purga lo reintenta |
| `path`, `rows_count`, `imported_count` | Ruta S3, filas fotografiadas e importadas entre ellas |
| `created_by`, `created_at` | Usuario (null si lo escribió la purga) y fecha. Índice `idx_import_session_backups_session (session_id, created_at)` |

La migración `2026_12_08_110000` rellenó, por cada sesión de Soporte existente, `file_path` → `original/opened` y
`snapshot_path` → `snapshot` (`completed` o `aborted` según su estado) con conteos en 0; `imports:backfill-backup-counts`
los recalcula para que el visor ofrezca «Ver filas».

**Formato NDJSON (`ndjson-v1`, `ImportSnapshotWriter`).** Una línea de cabecera `{"type":"header","format":"ndjson-v1", …}`
(sesión, motivo, ejecuciones, conteos y `unimported_rows_redacted`) y una línea `{"type":"item", …}` por fila, ordenadas
por `row_number`. Si una fila está en la base y en el snapshot anterior gana la de la base. Se lee solo con
`ImportSnapshotReader` (streaming, memoria constante): nunca cargues un snapshot completo en una petición.
`config/imports.php`: `pause_review_days` (180) y `zero_days_environments` (`local`, `testing`).

## Respaldo en S3 y retención

- Carpeta: `company/{company_id}/imports/{consignees|suppliers|employees|issuers|…}/{session_id}/` (la de cada
  servicio dueño, `backupFolder()`).
- `original.xls(x)`: se sube al abrir la sesión (respaldo `opened`). Los snapshots son
  `session-<Ymd-His>-<n>.ndjson` (`n` = ordinal del snapshot de la sesión): sesión, conteos, `execution_log`, el
  `reason` y las filas con original, normalizada, errores y resultado. Se escribe uno al finalizar, completar,
  cerrar definitivamente, pausar por purga y antes de borrar filas importadas. **Es acumulativo**: arrastra las
  importadas del snapshot vivo anterior (las que la purga ya borró de la base siguen ahí) y, solo si el nuevo se
  subió bien, lo reemplaza (`supersede`: borra el objeto de S3 y marca `superseded_at`/`deleted_at`). A lo más hay
  un original y un snapshot vivos por sesión. `writeSnapshot` corre bajo `Cache::lock("import-snapshot:{id}")` y
  sube con `S3FileService::uploadStreamOrFail`, que lanza si falla (el disco `s3` tiene `throw=false`).
- **Minimización (Ley 21.719):** el snapshot de `completed` y `closed_manual` guarda de las filas no importadas solo
  `row_number`, `status`, `skip_reason`, `error_codes`, `warning_codes` y `redacted=true` (`redactRow`), sin RUT,
  nombres ni candidatos; las importadas van completas. Mientras la sesión está `paused` el snapshot va completo
  porque esas filas se pueden retomar (y se retoman siempre desde `import_items`).
- Descarga solo con URL firmada de 5 minutos (`GET .../session/{id}/backup?file=original|snapshot` o
  `?backup_id=ID`), con log. El visor de historial lee el snapshot desde S3 y devuelve solo la página
  (`GET .../session/{id}/history`). Un respaldo reemplazado o eliminado responde 404.
- **Purga** `imports:purge-closed-items --days=30` (diaria 03:30; opciones `--session=ID` y `--days=0`, este
  último solo en `config('imports.zero_days_environments')` (`local`, `testing`); en otro ambiente el mínimo es 1 día). Resuelve el servicio dueño de cada origen
  (mapa `SERVICES`); ya no usa `ConsigneeImportService` para todo.

| Sesión (inactiva hace > N días) | Acción |
|---|---|
| `initialized`/`in_progress` **con** importadas | → `paused` (snapshot `auto_paused`, marca `finalized_at`): no se pierde lo pendiente |
| `initialized`/`in_progress` **sin** importadas | → `aborted` con `wipeSession` (borra original, filas y respaldos; no escribe snapshot) |
| `paused` | Escribe un snapshot (`purge`) y solo entonces borra las filas `imported`, sumándolas a `purged_imported_count`. Conserva las importadas cuyo `group_key` tenga hermanas sin importar. Las no ejecutadas se conservan. Si S3 falla no se borra nada |
| `completed`/`aborted` con `snapshot_path` | Borra todas sus filas (la copia queda en S3, redactada en las no importadas), como antes |
| Snapshots reemplazados sin `deleted_at` | Reintenta el borrado en S3 |
| `aborted` con respaldos sin `deleted_at` | Reintenta `wipeSession`, salvo las que importaron filas con el modelo anterior (`hadImportedRows`: importadas en la base, `purged_imported_count` o `execution_log` con importadas): su respaldo es evidencia y nunca se borra |

**Retención por estado**

| Estado | Qué se conserva en S3 |
|---|---|
| `completed` y finalizadas (incluye `closed_manual`) | Original y último snapshot **siempre**, sin expiración (excepción aceptada en PENDIENTE §31; validación legal pendiente) |
| `aborted` (cancelada) | Nada: sin archivo ni filas (salvo las que importaron con el modelo anterior) |
| `paused` | Original y snapshot vivos; sin borrado automático. A los 180 días sin actividad se marca `review_due` («por revisar») y Soporte decide: reanudar o cerrar definitivamente |

- Plazo de expiración de los respaldos conservados: **sin definir** (PENDIENTE §31, Ley 21.719).
- Comandos de datos (simulan por defecto, `--fix` aplica; los corre el usuario, nunca el agente): ver diagnostico.md.
