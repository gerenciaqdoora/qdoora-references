# Portal Soporte (support-portal, Angular 21 zoneless)

Una sola pantalla sirve a las siete importaciones (rutas `admin/{consignee|supplier|employee|issuer|disbursement|payable-disbursement|account-auxiliary}-import/:companyId`): lo que cambia entre ellas se declara en un `ImportKind`.
Rutas en `src/app/app.routes.ts`: `admin/{consignee|supplier|employee|issuer}-import/:companyId` cargan
`ConsigneeImportComponent` con `data.kind` y el resolver `consigneeImportResolver` (requisitos + sesión activa
antes de pintar). `admin/imports/:companyId` es el asistente.

## Archivos

| Pieza | Ruta |
|---|---|
| Contrato del tipo de importación | `src/app/core/imports/import-kind.ts` (`ImportKind`, `ImportColumn`, `ImportFileParser`, `ImportItemDialogContext`) |
| Formatos (espejo del backend) | `src/app/core/imports/sigad-clientes-v1.ts` (`SIGAD_CLIENTES_V1`, `ISSUE_LABELS`, `COLUMN_LABELS`, `normalizeHeader`) · `proveedores-v1.ts` (`listFormat()`, `PROVEEDORES_V1`, `SUPPLIER_ISSUE_LABELS`) · `empleados-v1.ts` · `emisores-v1.ts` |
| Lectores de archivo | `src/app/core/services/consignee-import-parser.service.ts` · `auxiliary-role-parser.ts` (`AuxiliaryRoleParser`: lee la hoja por nombre, ubica columnas por encabezado, arma la plantilla con hoja de instrucciones) · `{supplier,employee,issuer}-import-parser.service.ts` |
| API | `src/app/core/services/import-session-api.ts` (base `ImportSessionApi`: sesión, filas, verificar, ejecutar, progreso, respaldo, cuenta maestra, cuentas adicionales) · `consignee-import.service.ts` · `auxiliary-role-import-api.ts` · `{supplier,employee,issuer}-import.service.ts` |
| Modelos | `src/app/core/models/consignee-import.model.ts` (sesión, fila, `Pagination`, `ParsedSigadFile`, opciones de cuenta) · `supplier-import.model.ts` (`AccountCheck`, `MasterAccountSummary`) |
| `ImportKind` de cada importación | `src/modules/admin/consignee-import/consignee-import.kind.ts` · `supplier-import/supplier-import.kind.ts` · `employee-import/employee-import.kind.ts` · `issuer-import/issuer-import.kind.ts` |
| Pantalla | `src/modules/admin/consignee-import/consignee-import.component.ts` (+ `consignee-import.utils.ts`: `BATCH_SIZE = 500`, `POLL_MS = 3000`, `chunkRows`) |
| Vista de trabajo (tabla) | `consignee-import/import-work/import-work.component.ts`: filtros por estado y problema, búsqueda, paginación 10/20/50/100, verificación en bloque, abre el diálogo de la fila |
| Diálogos de fila | `consignee-import/import-item-panel/import-item-panel.component.ts` (consignatario: campos, comuna con filtro, representantes, sucursal, verificar, omitir/restaurar) · `supplier-import/supplier-item-panel/supplier-item-panel.component.ts` (roles: RUT con candidatas de `RUT_REQUIRED`, elegir nombre `keep_existing`/`replace` de `NAME_DIFFERS`, verificar, omitir/restaurar) |
| Avance de la ejecución | `consignee-import/import-progress/import-progress-panel.component.ts` |
| Cuentas | `consignee-import/master-account-bar/master-account-bar.component.ts` (maestra del rol y cuentas adicionales) · `master-account-assign-dialog.component.ts` (elegir cuenta del plan) · `account-warning.ts` (aviso "distinta del archivo") |
| RCV por defecto | `supplier-import/rcv-defaults/rcv-defaults-panel.component.ts` (operación `purchase` o `sale` según el kind) · `src/app/core/services/rcv-defaults.service.ts` · `src/app/core/imports/rcv-defaults.utils.ts` |
| Asistente | `src/modules/admin/import-wizard/` (`import-wizard.component.ts`, `import-wizard.utils.ts` con `STEP_ROUTES` código → ruta, resolver) · `src/app/core/services/import-wizard.service.ts` |

## Importación por cuenta (paso 7)

`src/modules/admin/account-auxiliary-import/`: `account-auxiliary-import.kind.ts`, `account-auxiliary-import.utils.ts`
(+ spec), `account-review-step/` (paso de verificación) y `account-auxiliary-item-panel/` (diálogo de fila).
Modelo: `src/app/core/models/account-auxiliary-import.model.ts`; formato `src/app/core/imports/cuenta-auxiliares-v1.ts`.

- **Paso de verificación** (`account-review-step.component.ts`): muestra la evidencia de detección
  (`detectedLabel(review.detected)`) y un selector de tipo (RUT / Concepto). Las opciones no permitidas quedan
  **deshabilitadas con el motivo en texto visible** (`forceBlockLabel(review.force_block_reason, asociaciones)`),
  no solo en `title`. Forzar un tipo distinto del actual de la cuenta pide confirmación con `ConfirmService`. Envía
  `PUT account-check` con `{action, force_kind?}`. Ya no hay selector del «espacio» de códigos.
- **Diálogo de fila** (`account-auxiliary-item-panel`): lista los candidatos con su tipo (`candidateKindLabel`:
  «Con RUT» / «Concepto»); «Usar este RUT» aparece solo para fichas con RUT que encajan (`fits_account`; no hay botón para usar un
  concepto); «Crear ficha nueva en esta cuenta» (`create_new`, la única resolución) y el aviso de `HOMONYM_CREATED` con su verificación. Persiste con `persist(..., resolution)`.
- **Utilidades** (`account-auxiliary-import.utils.ts`): `detectedLabel`, `forceBlockLabel`, `candidateKindLabel`, `kindPhrase` (frase del tipo, p. ej. «con RUT o pasaporte» / «de concepto (sin RUT)»).

## Campos del `ImportKind`

| Campo | Para qué |
|---|---|
| `key`, `title`, `formatLabel`, `uploadTitle`, `uploadAccept`, `templateFileName`, `templateLinkText`, `alertName`, `executeWarning`, `searchLabel` | Textos y nombres |
| `api`, `parser` | Tokens del servicio HTTP y del lector |
| `issueLabels` | Texto corto de cada código de validación (chips y filtro "Problema") |
| `columns` | Columnas de la tabla de trabajo (`header`, `widthClass`, `value(item)`) |
| `openItem(ctx)` | Abre el diálogo propio de la fila |
| `bulkVerifyCode` | Código que admite "verificar todo" (hoy `BROKEN_CHARACTERS`) |
| `masterAccountLabel`, `masterName`, `memberLabelPlural` | Barra de la maestra del rol y textos del popup de reasignación |
| `masterAccountAssign` | La maestra se elige desde el plan (consignatarios) en vez de reasignarse desde el Excel |
| `extraMasterAccounts[{categoryCode, path, hint, missingNote}]` | Cuentas adicionales; `path` = `extra-account/{key}` |
| `rcvDefaultsOperation` | Muestra el panel de cuentas RCV por defecto (`purchase` o `sale`) |

## Etapas de la pantalla (`stage`)

`blocked` (requisitos no cumplidos: alerta con los `blockers`) → `upload` (dropzone + "Descargar formato de
ejemplo") → `uploading` (crea la sesión y envía lotes de 500 con avance) → `verify` (solo paso 7: verificación de la
cuenta) → `work` (tabla, Ejecutar (N listas), Finalizar, Cancelar sesión solo si `can_cancel`) → `processing` (panel
de avance; consulta `progress` cada 3 s; al recargar se retoma) → `paused` (sesión finalizada) o `closed`
(completada/abortada: resumen y descargas). La etapa sale de `stage` (computed) según `session().status`.

- **`paused`**: aviso «Sesión finalizada · N filas por retomar» (`pending_rows`, `imported_total`), botón
  **Reanudar** (`resumePaused()` → `api.resume`, deja la sesión `in_progress` y vuelve a `work`), **Cerrar
  definitivamente** si `can_close` (`closeDefinitively()` → `api.closeDefinitively`, `POST session/{id}/close`),
  Cancelar si `can_cancel` y, en el paso 7, «Importar otra cuenta» (`startOver()`). No ofrece adjuntar archivos.
  Muestra las filas **en solo lectura**: `ImportWorkComponent` con `[readOnly]="stage() === 'paused'"` (sin edición,
  omisión ni verificación en bloque) en la pestaña «Filas por retomar» (`pausedTab`), junto a «Historial y
  respaldos». Si `review_due`, el aviso se pinta en rojo con la alerta «Sin actividad hace N días. Revise la
  sesión: reanúdela o ciérrela definitivamente.» (`reviewAlertText(inactive_days)`); en el asistente la tarjeta del
  paso lleva el chip «Por revisar» (`summary.review_due`).
- **`ImportHistoryComponent`** (`consignee-import/import-history/`, `app-import-history`, entradas `companyId` y
  `session`): se muestra en `paused` y, con `has_imports`, en `closed`. Lista los respaldos
  (`api.backups`) con **Descargar** (`api.backupUrl(..., backup_id)`) y un visor paginado de solo lectura de las
  filas importadas (`api.history` con `backupId`, búsqueda y página; `PAGE_SIZE`). Los respaldos `superseded` o
  `deleted` se listan sin botones («Reemplazado por uno más reciente» / «Eliminado»); los motivos tienen etiqueta
  propia («Pausa por inactividad» = `auto_paused`, «Cierre definitivo» = `closed_manual`).
- **Confirmaciones** (`ConfirmService`): *Finalizar* (`finalize()`) dice qué filas quedan por retomar
  (`finalizeRemainingText`) o que se completará; *Ejecutar* (`execute()`) agrega, si `first_execution`, la
  advertencia de que la sesión queda como la definitiva (sin otro archivo y, con la primera fila importada, sin
  cancelar). **Todo botón que elimina o cierra explica qué hace** (diálogo de tono `danger`, nunca un texto
  genérico): *Cancelar* usa `cancelDiscardMessage(file_name, counts)` (el archivo por nombre, las filas cargadas,
  los respaldos y el registro; «No se podrá recuperar nada») y *Cerrar definitivamente* usa
  `closeDiscardMessage(counts)` (las filas que se descartan; en el respaldo solo quedan número y motivo, sin RUT ni
  nombres; no se podrá reanudar).
- **Cancelar** solo se muestra con `session.can_cancel`. Una sesión cancelada (`aborted`) muestra «Se eliminaron
  los archivos y filas de esta sesión» y el encabezado **no** muestra el archivo (ya no existe en S3).
- **Reanudar** avisa con una notificación que se volvieron a evaluar las filas pendientes (la API las revalida).
- **Resolver** (`consignee-import.resolver.ts`): lee `?session=ID` y, si viene, carga esa sesión
  (`api.session(companyId, id)`; paso 7 desde el asistente); si no, `api.activeSession(companyId)` (la vigente).
- **«Marcar como no aplica»** (solo en un paso `pending`) abre `NotApplicableDialogComponent`
  (`import-wizard/not-applicable-dialog/`): aviso de consecuencia (la importación debería iniciarse y completarse;
  el paso «Auxiliares por cuenta» quedará habilitado sin esos auxiliares; quedan registrados el nombre y el
  motivo), opciones «No se realizó» (`not_done`) / «No se va a realizar» (`not_planned`) y motivo obligatorio con
  contador (`REASON_MIN` 15, `REASON_MAX` 500); «Declarar no aplica» queda deshabilitado hasta que el formulario
  es válido. La fila del paso muestra lo declarado con `notApplicableLabel` («No se realizó · se hará después» /
  «No se va a realizar» / «Sin motivo registrado») y, con `not_done`, el chip «Pendiente de hacer». Modelo TS:
  `ImportStepNotApplicable`, `NotApplicableReasonType`.
- **Asistente** (`import-wizard/`): el resumen agrega «N por retomar» (`pending_rows`) y cada cuenta del paso 7 con
  filas por retomar enlaza a la importación con `?session=ID` («Retomar (N)»).
- **Descargas** con `window.open(url, '_blank', 'noopener')`: `SecureTabService` no existe en el Portal Soporte.
- **Utilidades** (`consignee-import.utils.ts`): nuevas `finalizeRemainingText(counts)` (texto de lo que queda,
  incluidas omitidas) y `pendingRowsCount(counts)`; se eliminó `finalizeBlockedReason`. Pruebas en
  `consignee-import.utils.spec.ts` y `import-wizard.utils.spec.ts`.
- **Modelos TS** (`consignee-import.model.ts`): `ImportBackup {id, kind, reason, rows_count, imported_count,
  created_at, created_by}`, `ImportHistoryRow`, `ImportHistoryPage` (paginación + `backup_id`), `FinalizeResult` y
  los campos nuevos de la sesión (`finalized_at`, `imported_total`, `pending_rows`, `has_imports`, `can_cancel`,
  `can_resume`, `first_execution`); `import-wizard.model.ts` suma `pending_rows` y `session_id` por cuenta.

- Con una sesión sin importadas pero trabajada, subir otro archivo pide confirmar "reemplazar" (`replace=true`). Con
  filas importadas el backend responde 409 y no hay reemplazo: se retoma la sesión.
- El botón Ejecutar se deshabilita si no hay filas `ready` o si la maestra no calza con el archivo.
- Las barras de cuenta y el panel RCV se muestran en `upload`, `work` (y `closed` para RCV). Las cuentas
  adicionales no bloquean; un IVA sin asociar a IVA GENERAL ofrece "Asociar al impuesto".

## Reglas del portal que aplican

- Signals, `OnPush`, control flow `@if/@for`, sin `standalone: true`, `inject()`.
- Toda confirmación con `ConfirmService` (popup estándar), avisos con `NotificationService`, alertas persistentes
  con `QdooraAlertService`.
- Tablas con el layout estándar de Soporte (cabecera fija `bg-slate-500`, scroll solo en el cuerpo, footer con
  paginación) — `SUPPORT_RULES.md`.
- Sin specs de componentes. Sí specs de lectores, utilidades y servicios (`*.spec.ts` en `core/`), con Vitest dentro
  del contenedor `qdoora-support-portal` (`npx vitest run <archivo>`).
