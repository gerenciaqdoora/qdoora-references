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
ejemplo") → `uploading` (crea la sesión y envía lotes de 500 con avance) → `work` (tabla, Ejecutar (N listas),
Cancelar sesión) → `processing` (panel de avance; consulta `progress` cada 3 s; al recargar se retoma) → `closed`
(resumen, descarga de respaldos, "Empezar de nuevo").

- Si existe una sesión con filas trabajadas, subir otro archivo pide confirmar "reemplazar" (`replace=true`).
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
