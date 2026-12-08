# Recetas

## Dónde va cada cambio

| Quiero… | Backend (qdoora-api) | Portal Soporte | Pruebas |
|---|---|---|---|
| Una validación nueva de fila | `*RowValidator::validate()` (puro, recibe el contexto). Error, advertencia verificable o informativa | Texto en `issueLabels` del kind; si se corrige en el diálogo, el campo en el diálogo de la fila | Pest de la fila (`SupplierRowTest`, `ConsigneeImportItemsTest`) |
| Que un campo sea obligatorio | Error `X_REQUIRED` en el validador; si es una columna del Excel, `REQUIRED` del formato PHP | `required` del formato TS (lector) y el campo en el diálogo | Pest + spec del lector |
| Una validación entre filas (repetidos, sucursales) | `afterItemsChanged()` sobre las filas activas de **toda** la sesión; conservar el código en `evaluate()` (`keptDuplicateErrors`) | Texto en `issueLabels` | Pest de sesión |
| Una advertencia que Soporte debe confirmar | Advertencia `level: warning` con `verified: false` (se verifica con `verifyItem`/`bulkVerify`) | Botón "Verificar" en el diálogo; `bulkVerifyCode` si admite bloque | Pest |
| Un cambio en el diálogo de la fila (modal de validación) | Si guarda un dato nuevo: `normalizeEdited()` del normalizador lo acepta y el validador lo revisa | `import-item-panel` (consignatarios) o `supplier-item-panel` (roles), con `persist()` → `updateItem` | Navegador |
| Un requisito de la empresa | `requirements()`: `blockers[{code, message}]` bloquean abrir y ejecutar (`assertReady`) | La pantalla los muestra en la alerta de `blocked` | Pest de requisitos |
| Un requisito que solo bloquee ejecutar | Override de `execute()` (como la maestra en roles) | Deshabilitar Ejecutar con motivo visible | Pest |
| Una cuenta que viene del Excel | Columna opcional en el formato (como `account_code`), comparación en `accountCheck()`, reasignación con `assignMasterAccount` | Barra de cuenta + `account-warning.ts` | `SupplierMasterAccountTest` |
| Una cuenta maestra adicional (no bloquea) | `extraMasterAccounts()` del servicio: `['clave' => ['category' => ..., 'label' => ...]]`; rutas `extra-account/{account}` en el grupo | `extraMasterAccounts` del kind con `path: 'extra-account/clave'`, `hint` y `missingNote` | Pest de requisitos y asignación |
| Un formato de archivo nuevo | Clase nueva con `CODE` propio (nunca relajar el existente), validada en `createSession` | Formato TS espejo + lector + plantilla de ejemplo | Spec del lector + Pest de `createSession` |
| Qué crea la ejecución | `processItem()` / `importRow()` del executor, siempre vía servicios dueños, una transacción por fila | — | Pest de ejecución (`*ExecutionTest`) |

## Requisito previo entre importaciones (p. ej. "carga completa de consignatarios")

El asistente ya modela dependencias, pero **solo para mostrar**:

1. En `ImportWizardService::STEPS`, agrega el código del paso previo a `depends_on` del paso que depende
   (`'depends_on' => ['consignees']`). El paso queda `blocked` con "Complete primero: Consignatarios." hasta que
   el previo esté resuelto según la **regla de paso resuelto** (ver ciclo-de-vida.md): su sesión vigente está
   `paused` o `completed` (finalizar basta, aunque se reanude después), o está `not_applicable`.
2. Si además debe **impedir** abrir o ejecutar la importación, agrégalo como blocker en `requirements()` de la
   importación dependiente (código `PREREQUISITE_PENDING`, mensaje "Complete primero la importación de
   consignatarios."). Para no duplicar la regla, usa `ImportWizardService::unmetPrerequisites($companyId, $stepCode)` desde `requirements()` del
   servicio dependiente (como hace el paso 7); no recalcules el estado con consultas propias.
3. «Completa» hoy es **finalizada**: la sesión vigente `paused`/`completed` (o reanudada tras finalizar, por
   `finalized_at`), no «todas las filas importadas». Si el negocio exige otra cosa, cambia `rawStatus()` con prueba,
   sabiendo que es la fuente única del asistente y de `unmetPrerequisites` y afecta a todos los pasos.
4. Pruebas: `ImportWizardServiceTest`/`ImportWizardStepsTest` (estado bloqueado y desbloqueado, marca "No aplica" con motivo (`reason_type` + `reason`)
   como resuelto) y la prueba de requisitos de la importación dependiente.
5. Portal: el asistente ya pinta `blocked_reason` y "Depende de"; si agregaste el blocker, la pantalla de la
   importación lo muestra sola en la etapa `blocked`.

## Rol de auxiliar nuevo (como proveedores, empleados, emisores)

1. `XRole implements AuxiliaryRole` en `app/Services/Aduana/RoleImport/` (etiquetas, `category()` de la maestra,
   `codeType()`, `origin()`, `format()`, `ensureAccount()` con un `ThirdCompanyService::asegurarCuenta*` estricto,
   `afterAssign()`, `members()`).
2. `ExternalCodeType::X` e `ImportOrigin::X_IMPORT` (+ migración que recrea `origin_enum` con la lista completa;
   el `down()` borra las sesiones de ese origen). La migración la corre el usuario.
   `afterAssign` y el `assign` del executor pasan el `CodeNode` de la cuenta maestra del rol
   (`ExternalCodeNodeResolver::masterNode`); en una importación por cuenta, el nodo de la sesión. Un código sin
   cuenta es un error (queda histórico).
3. Formato `XV1 extends AuxiliaryRoleFormat` (solo `CODE`) y su espejo `listFormat('X_V1', 'Hoja')` en el portal.
4. Clases delgadas: `XImportService`, `XImportExecutor`, `ImportXJob`, `XImportController` (copiar las de emisores).
5. 15 rutas en `routes/api.php` dentro del grupo `admin.only` (copiar el bloque de `issuer-import`) y, si aplica,
   las de `extra-account`.
6. Registrar el origen en `App\Support\Imports\SupportImportServices::origins()` (mapa `SERVICES`; lo usan la
   purga y los comandos de respaldo para resolver el servicio dueño) y sumar el paso a `ImportWizardService::STEPS`.
   La importación hereda de `ImportSessionService` todo lo de retención: snapshot acumulativo NDJSON, cancelar
   con `wipeSession`, cerrar definitivamente, revalidación al reanudar y `review_due`; no los reimplementes. El controlador usa el trait `ManagesImportSessionLifecycle` y
   registra las cuatro rutas nuevas (`GET session/{session_id}`, `POST session/{session_id}/resume`,
   `GET session/{session_id}/backups`, `GET session/{session_id}/history`) además de `backup` con `backup_id` y,
   desde la retención de respaldos, `POST session/{session_id}/close` (`closeDefinitively`).
   Decide si es **única por empresa** (por defecto, `singleSession()` true) o **por cuenta** (`singleSession()` false,
   `assertAccountFree` y, si `buildContext()` usa una sola sesión abierta, `guardResume`, como el paso 7).
7. Portal: `XImportService` (API), `XImportParserService`, `X_KIND` con `masterAccountLabel`/`masterName`/
   `memberLabelPlural`, ruta `admin/x-import/:companyId` con `data.kind`, `STEP_ROUTES` en
   `import-wizard.utils.ts`.
8. Pruebas: copiar `IssuerImport*Test.php` y sus fixtures; actualizar los conteos de pasos en las pruebas del
   asistente (backend y `import-wizard.utils.spec.ts`).

## Caso de homónimo nuevo en la resolución de fila (importación por cuenta)

Hoy la única resolución es `create_new` (`normalized_data.resolution = {type: 'create_new', for}`). No existe
`use_existing`: las fichas con RUT se aplican por documento («Usar este RUT»), no por `aux_id`.

1. **Resolución**: `AccountAuxiliaryRowNormalizer::resolution()` solo acepta `create_new` y la sella con
   `fingerprint(code, name, rut)` en `for`; caduca si cambia código, nombre o documento. Un tipo nuevo de
   resolución es un cambio de contrato: ajusta normalizador, validador y portal (`RowResolution`) juntos.
2. **Efecto**: `AccountAuxiliaryRowValidator::createNewRequested()` entrega `$createNew` a `matchConcept()` y
   `matchByDocument()`. Para un caso de homónimo nuevo, ramifica ahí: con `$createNew` emite una advertencia
   verificable (como `HOMONYM_CREATED`, sumada a la lista de `EvaluatesConceptRows`); sin él, el error que lo
   origina trae `candidates` (`publicHits`: `kind`, `fits_account`).
3. **Mensaje según contexto**: el error ofrece crear la ficha nueva solo si el contexto lleva `resolvable`
   (`ConceptContextBuilder`, importación por cuenta); las importaciones por rol conservan «renombre la fila o omítala».
4. **Escritura**: el executor crea la ficha vía `ThirdCompanyService`/`ConceptAuxiliaryWriter` y asigna el código
   con `assign(..., CodeNode::of(target_node_type, target_account_id))`. Nunca asocies un auxiliar de tipo contrario.
5. **Portal**: texto en `issueLabels`, botón en `account-auxiliary-item-panel` y verificación de la advertencia;
   utilidad en `account-auxiliary-import.utils.ts` con spec.
6. **Pruebas**: Pest del escenario (validación y ejecución) y spec de la utilidad. Reinicia `queue-worker` antes de
   probar jobs en local.

## Importación que no es un rol de auxiliar

Extiende `ImportSessionService` e `ImportBatchExecutor` directamente (como consignatarios): implementa los ganchos
abstractos, su normalizador y validador puros, su job (timeout < 90 s, se re-encola si quedan filas) y su
controlador delgado con los mismos endpoints. Reutiliza la pantalla con un `ImportKind` nuevo y un diálogo de fila
propio solo si los campos lo exigen.

## Mejoras detectadas en el catastro (backlog, 2026-11-26; revisado 2026-12-08)

| # | Mejora | Por qué | Dónde |
|---|---|---|---|
| 1 | Completar RUT en bloque (archivo código → RUT, o aceptar la candidata única de todas las filas) | `RUT_REQUIRED` está en casi todas las filas pendientes de proveedores y emisores (440 y 97 en la foto local); hoy se resuelve fila por fila | Endpoint de acción en bloque en el servicio de rol + botón en la vista de trabajo |
| 2 | Avisar en el portal cuándo la purga pausará o cancelará una sesión abierta | A los 30 días sin actividad la purga pausa (con importadas) o cancela con `wipeSession` (sin importadas) | `presentSession` (fecha límite) + aviso en `work` |
| 3 | Requisito previo real entre pasos | Solo el paso 7 lo exige en la API (`unmetPrerequisites`); `depends_on` de 1 a 6 está vacío | Ver receta "Requisito previo" |
| 4 | Sugerencia de caracteres con vocales tildadas | `BrokenCharacterRepair` pone `Ñ` a todo (`ALARCÓN` → `ALARCÑN`) | `BrokenCharacterRepair` + prueba |
| 6 | Plazo de retención de los respaldos S3 | Completadas y finalizadas se conservan siempre (excepción aceptada, validación legal pendiente: PENDIENTE §31) | Regla de ciclo de vida del bucket o comando |
| 7 | Columnas SIGAD sin destino (bodegas, contactos, ejecutivos) | PENDIENTE §29 | Diseño nuevo |
