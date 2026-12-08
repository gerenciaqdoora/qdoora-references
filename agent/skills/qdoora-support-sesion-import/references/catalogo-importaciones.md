# Catálogo de importaciones

Para cada importación: archivo aceptado, campos obligatorios, códigos que produce la validación, omisiones
automáticas, qué escribe al ejecutar y qué cuentas exige o muestra. Los textos cortos de cada código viven en
`issueLabels` del `ImportKind` del portal (`ISSUE_LABELS` en `sigad-clientes-v1.ts`, `SUPPLIER_ISSUE_LABELS` en
`proveedores-v1.ts`, reutilizado por empleados y emisores).

Niveles: **error** (bloquea hasta corregir u omitir) · **advertencia** (`level: warning`, bloquea hasta
verificarla) · **informativa** (`level: info`, no bloquea) · **omisión** (`skip_reason`, la fila queda `skipped`).

---

## 1. Consignatarios — `SIGAD_CLIENTES_V1`

**Archivo.** "Listado de clientes" que exporta SIGAD, `.xls` o `.xlsx`, ≤ 10 MB, primera hoja. Firma: la fila 2
contiene `LISTADO DE CLIENTES`. Encabezados en la fila 3, datos desde la fila 4 (una fila es dato si la columna B
tiene valor). Las columnas se leen **por letra** porque hay encabezados repetidos (APELLIDO PATERNO/MATERNO).
Se exigen exactamente estos encabezados (comparación sin tildes, mayúsculas, espacios colapsados):

| Col. | Encabezado | Destino | Col. | Encabezado | Destino |
|---|---|---|---|---|---|
| B | CODIGO | `external_code` (código SIGAD) | O | RUT REP.IMPO | Rep. importación: RUT |
| C | RAZON SOC. ADUANERA | Contexto (truncada a 30) | P | MAIL REPRESENTANTE IMPO | Rep. importación: email |
| D | RAZON SOC. CONTABLE | `name` | Q–T | 1ER/2DO NOM., APELLIDOS (EXP.) | Rep. exportación: nombre |
| E | RUT / PASAPORTE | `document_code` 03 (RUT) o 04 (sufijo `-P`), `document_number` | U | RUT REP.EXPO | Rep. exportación: RUT |
| F | DIRECCION | `address` | V | MAIL REPRESENTANTE EXPO. | Rep. exportación: email |
| G | COMUNA | Contexto | AC | GIRO | `giro` (≤ 40) |
| H | COD. COMUNA | `municipality_id` (Anexo 51) | AH | ID_CLIENTE | Sucursal (contexto) |
| I | CIUDAD | Contexto | AI | ACTIVO | `N` → omitida `inactive` |
| J | EMAIL CLIENTE | `email` | CN | FONO COMERCIAL | `phone` |
| K–N | 1ER/2DO NOM., APELLIDOS (IMPO.) | Rep. importación: nombre | | | |

Columnas sin destino (bodegas, contactos, ejecutivos, sector, etc.): PENDIENTE §29. El portal no las envía.

**Normalización.** Nombre, dirección y giro en mayúsculas con reparación de caracteres dañados; email en minúsculas;
`person_type` = `JURIDICA` si trae al menos un representante, si no `NATURAL` (editable). `group_key` = documento.

**Validaciones (`ConsigneeRowValidator`).**

| Código | Nivel | Regla |
|---|---|---|
| `DOCUMENT_REQUIRED` / `DOCUMENT_INVALID` | error | Falta RUT/pasaporte · RUT con DV inválido o de relleno |
| `NAME_REQUIRED` / `NAME_TOO_LONG` | error | Razón social vacía · > 255 |
| `ADDRESS_REQUIRED` / `ADDRESS_TOO_LONG` | error | Dirección vacía · > 255 |
| `MUNICIPALITY_REQUIRED` | error | Con RUT, código de comuna vacío o fuera del Anexo 51 (`99999`, `00000`, `08401` pre-Ñuble…) |
| `MUNICIPALITY_OPTIONAL` | info | Pasaporte sin comuna: se importa sin ella |
| `EMAIL_INVALID` | error | Email del cliente mal formado |
| `GIRO_TOO_LONG` | error | > 40 |
| `LEGAL_REP_REQUIRED` / `LEGAL_REP_NOT_ALLOWED` | error | Jurídica sin representante · natural con representantes |
| `LEGAL_REP_NAME_REQUIRED` / `LEGAL_REP_RUT_INVALID` / `LEGAL_REP_EMAIL_INVALID` | error | Por representante (`legal_representatives.{i}.campo`) |
| `CODE_IN_USE` | error | El código SIGAD (B) ya es de otro auxiliar de la empresa (en la cuenta maestra del rol; el código es por cuenta) |
| `BRANCH_PENDING` | error | El documento aparece en varias filas activas (sucursales) y no se eligió una (`afterItemsChanged`) |
| `BROKEN_CHARACTERS` | advertencia | Se reemplazó `�` (`N�`+número → `Nº`, resto → `Ñ`): verificar uno a uno o en bloque |
| `ALREADY_CONSIGNEE` | info + omisión `already_consignee` | El documento ya es consignatario de la empresa |
| `AUXILIARY_EXISTS` | info | Se vinculará al auxiliar existente **sin modificarlo** |
| `CLIENT_ACCOUNT` | info | Se asignará `CLIENTE_NACIONAL` |

**Sucursales.** Mismo documento en varias filas: Soporte elige una con `choose-branch`; las demás quedan
`branch_discarded` (no se pueden restaurar con "Restaurar": se elige otra sucursal).

**Ejecución.** Por fila: `AduanaAgentService::storeConsignee` (crea o vincula auxiliar, consignatario y
representantes; email, teléfono y giro solo si el auxiliar es nuevo) → regla "consignatario ⇒ cliente"
(`CLIENTE_NACIONAL`, con Contabilidad + plan) → código SIGAD `CONSIGNATARIO`. Si choca con el índice
`uq_aduana_consignee_active_aux` la fila queda `skipped` (`already_consignee`). Heredan las cuentas RCV de venta
por defecto de la empresa.

**Cuentas.** Requisito: `CLIENTE_NACIONAL` asignada y con auxiliar con RUT (si hay Contabilidad + plan); la
pantalla deja asignarla o cambiarla (clase Activo, con auxiliar con RUT). Adicional: IVA Débito Fiscal (`vat`,
clase Pasivo) con su asociación al impuesto IVA GENERAL (venta). Panel de cuentas RCV de venta por defecto.

---

## 2–4. Auxiliares por rol — `PROVEEDORES_V1`, `EMPLEADOS_V1`, `EMISORES_V1`

**Archivo.** Plantilla amigable que el portal genera ("Descargar formato de ejemplo"): hoja `Proveedores`,
`Empleados` o `Emisores` (si no existe se usa la primera), encabezados en la fila 1, datos desde la fila 2, filas
totalmente vacías se ignoran, ≤ 10 MB. Columnas por **nombre**:

| Clave | Encabezado | Obligatoria | Uso |
|---|---|---|---|
| `code` | CODIGO | Sí | Código SIGAD (≤ 60), único en el archivo y en la empresa |
| `rut` | RUT | Sí (columna) | `12345678-9`; puede venir vacía en la celda: entonces se ofrecen fichas por nombre |
| `name` | NOMBRE | Sí | ≤ 255 |
| `account_code` | CUENTA MAYOR | No | Si viene, debe coincidir con la cuenta maestra del rol (ignora relleno de ceros) |

Formato y validación en espejo: `AuxiliaryRoleFormat` (+ `ProveedoresV1`, `EmpleadosV1`, `EmisoresV1`) ↔
`listFormat()` en `proveedores-v1.ts` / `empleados-v1.ts` / `emisores-v1.ts` y `AuxiliaryRoleParser`.

**Validaciones (`AuxiliaryRowValidator`, comunes a los tres roles).**

| Código | Nivel | Regla |
|---|---|---|
| `CODE_REQUIRED` / `CODE_TOO_LONG` | error | Falta código · > 60 |
| `NAME_REQUIRED` / `NAME_TOO_LONG` | error | Falta nombre · > 255 |
| `RUT_REQUIRED` | error | Sin RUT: trae `candidates` (hasta 5 fichas de la empresa con el mismo nombre; si el nombre tiene ≥ 38 caracteres también por inicio, porque SIGAD trunca a ~40) |
| `RUT_INVALID` | error | DV inválido o RUT de relleno |
| `CODE_IN_USE` | error | El código ya pertenece a otro auxiliar de la empresa en la cuenta maestra del rol |
| `AUX_HAS_OTHER_CODE` | error | El auxiliar del RUT ya tiene otro código SIGAD en la cuenta maestra del rol |
| `CODE_DUPLICATED` / `RUT_DUPLICATED` | error | Repetido entre filas activas del archivo (lo recalcula `afterItemsChanged` sobre toda la sesión) |
| `NAME_DIFFERS` | advertencia | El auxiliar existe con otro nombre: elegir `keep_existing` o `replace` (`name_choice`) |
| `BROKEN_CHARACTERS` | advertencia | Igual que consignatarios |
| `ALREADY_IN_ROLE` | info + omisión `already_in_role` | Ya es miembro del rol con ese mismo código (y sin conflicto de nombre, o se eligió conservar) |
| `AUXILIARY_EXISTS` | info | Se agregará el rol al auxiliar existente |

**Ejecución (`AuxiliaryRoleImportExecutor`).** Por fila, en transacción: crea el auxiliar (`crearEntidad`, RUT
como documento 03; persona jurídica si el cuerpo del RUT ≥ 50.000.000, si no natural con el nombre dividido) o
lo vincula (y lo renombra si `name_choice = replace`) → `role->ensureAccount` (cuenta maestra del rol) →
código SIGAD (con el `CodeNode` de la cuenta maestra del rol, `ExternalCodeNodeResolver::masterNode`) →
`role->afterAssign`.

| Rol | Maestra (`category`) | Miembro del rol | `afterAssign` | Cuenta adicional | RCV |
|---|---|---|---|---|---|
| Proveedor (`SupplierRole`) | `PROVEEDOR_NACIONAL` | Tiene la cuenta | — | IVA Crédito Fiscal (`vat`, Activo, asociada a IVA GENERAL compra) | Compra por defecto (hereda al importar; aplicación masiva después) |
| Empleado (`EmployeeRole`) | `REMUNERACIONES_POR_PAGAR` | Tiene la cuenta **y** perfil de Nómina | `EmployeeService::ensureProfile` | — | — |
| Emisor (`IssuerRole`) | `HONORARIO_POR_PAGAR` | Tiene la cuenta | — | Retención 2ª Categoría (`retention`, Pasivo) | — |

**Cuenta mayor del archivo (`accountCheck`).** `file_codes` (distintos en la sesión), `matches` (null si el archivo
no trae la columna), `can_reassign` (un solo código, existe como cuenta mayor en el plan y la sesión está abierta),
`target` y `impact.members_on_current_master`. Ejecutar se rechaza si `matches === false`; la barra ofrece
"Reasignar a X" (`PUT session/{id}/master-account`), que usa `assignMasterAccount` y reevalúa las filas abiertas.

---

## 5–6. Desembolsos y Desembolsos por pagar — `DESEMBOLSOS_V1`

Motores por rol (`DisbursementRole` → maestra `DESEMBOLSO`, `PayableDisbursementRole` → `DESEMBOLSO_POR_PAGAR`) sobre
una base común por tipo de auxiliar. Reglas del motor por rol (código, nombre, RUT, código SIGAD por cuenta
maestra); el de por pagar cruza por nombre y acepta RUT digitado con confirmación de ficha nueva. Origen y código
SIGAD propios (`ExternalCodeType::DESEMBOLSO`, `DESEMBOLSO_POR_PAGAR`).

---

## 7. Auxiliares por cuenta — `CUENTA_AUXILIARES_V1`

Importa los auxiliares de **una** cuenta mayor o subcuenta elegida (código SIGAD, nombre y, si el archivo lo trae,
RUT/pasaporte). Antes de trabajar filas hay un paso de verificación de la cuenta (ver ciclo-de-vida.md). Clases en
`app/Services/Aduana/AccountAuxiliaryImport/` (`AccountAuxiliaryRowValidator`, `AccountAuxiliaryRowNormalizer`,
`AccountScenario`, `AccountAuxiliaryImportExecutor`). Las cuentas de un rol con importación propia se bloquean
(`own_import_role`).

**Códigos propios (los comunes de `CODE_*`, `NAME_*`, `RUT_*` aplican igual).**

| Código | Nivel | Regla |
|---|---|---|
| `HOMONYM_CREATED` | advertencia (verificable) | Nueva. Aparece al crear la ficha nueva: existe una ficha con RUT del mismo nombre y Soporte eligió `create_new`, así que se crea además una ficha de concepto distinta |
| `NAME_EXISTS_WITH_RUT` | error **resoluble** | Cuenta de concepto y el nombre ya existe como ficha con RUT. Si el contexto lleva `resolvable` (importación por cuenta) el mensaje ofrece crear la ficha nueva: Soporte elige `create_new` y la fila pasa con `HOMONYM_CREATED`. En las importaciones por rol (p. ej. Desembolsos) no hay `resolvable` y conserva «renombre la fila o omítala» |
| `AUXILIARY_NOT_FOUND` | error **resoluble** | Cuenta con RUT, el archivo no trae RUT y el nombre no calza con una ficha con documento: se resuelve con `create_new` (o «Usar este RUT» con una candidata) |
| `NAME_AMBIGUOUS` | error | Más de un concepto con ese nombre (trae `candidates`) |
| `AUX_KIND_MISMATCH` | error | El código pertenece a una ficha de tipo contrario a la cuenta |
| `AUX_HAS_OTHER_CODE` | error | Ahora se refiere a **la cuenta**: el auxiliar ya tiene otro código SIGAD en esta cuenta |

**Candidatos.** Cada candidato trae `{id, rut, name, kind: 'RUT'|'CONCEPT', fits_account}`; `fits_account` es true
si su tipo es el que exige la cuenta. Solo las fichas con RUT que calzan se aplican, con «Usar este RUT» (se resuelven por documento). No existe `use_existing`: con la unicidad por tipo de documento un concepto no puede ser ambiguo, y el resto se resuelve con `create_new`.

**Unicidad de fichas (`ThirdCompanyService::validaUnicidadPorEmpresa`).** El tipo de documento distingue la ficha;
una ficha sin documento es un concepto y su nombre solo choca con otro concepto (coincide con
`third_company_name_unique`, que cubre solo fichas sin RUT). Un «LUIS VARGAS» de concepto y otro con RUT coexisten.
Nunca vuelvas a buscar el nombre entre todos los terceros.

**Ejecución.** Por fila: crea o vincula el auxiliar (`ConceptAuxiliaryWriter`/`ThirdCompanyService`) y asigna el
código con el nodo de la sesión (`type GENERAL`). El tipo efectivo distinto del de la cuenta se aplica en `execute()`, antes de despachar el job y solo si hay filas listas.

---

## Comunes

- **Sesión única y reanudable.** Las siete importaciones heredan el ciclo de `ImportSessionService` (una sesión no
  cancelada por empresa y origen, o por cuenta en el paso 7; finalizar pausa; reanudar revalidando; cancelar borra
  todo; cerrar definitivamente). Los respaldos son un snapshot acumulativo NDJSON (a lo más un original y un snapshot
  vivos por sesión) con retención por estado y la purga solo borra lo importado y respaldado. Todo viene de
  `ImportSessionService`; una importación nueva se registra en `SupportImportServices::origins()`. No cambió ningún
  formato ni validación: ver ciclo-de-vida.md y modelo-de-datos.md.

- **Caracteres dañados** (`BrokenCharacterRepair`): la sugerencia convierte toda `�` en `Ñ` salvo `N�`+número; con
  vocales tildadas se equivoca (`ALARCÓN` → `ALARCÑN`). Por eso es advertencia verificable y Soporte puede corregir el
  texto: si lo edita, la advertencia se cierra sola.
- **Revalidación**: editar, restaurar y ejecutar vuelven a evaluar contra el contexto actual de la empresa (otro
  usuario pudo crear el auxiliar o tomar el código entretanto).
- **Lotes**: el portal envía 500 filas por llamada; la sesión admite hasta 20.000.
