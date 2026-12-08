---
name: qdoora-erp-accounting-expert
description: Especialista en "Reglas de Negocio" para el dominio Contable. Dicta las leyes de Partida Doble, inmutabilidad financiera y normativas tributarias (SII) para Plan de Cuentas, Comprobantes, Libros, Tesorería y Reportes. Define la estructura del árbol de cuentas (Tipo → SubTipo → Cuenta → SubCuenta), la CLASE CONTABLE de cada Tipo (`cont_type_classes`, declarada por plan — no por convención de dígito), qué es la CUENTA MAYOR (el último nodo: la SubCuenta manda si existe) y su presentación con relleno de ceros, el significado de cada atributo de cuenta (auxiliar con/sin RUT, centro de costo derivado, número de operación/despacho, operativa RCV), las CUENTAS MAESTRAS (`cont_account_categories`) con su restricción `allowed_class_codes`, y la IMPUTACIÓN CONTABLE CENTRALIZADA (`cont_accounting_imputations`): qué se configura por tercero/producto/impuesto/concepto de nómina, sus `purpose` vigentes, qué campos resuelve cada automatización en tiempo de ejecución (`provides()`) y el ciclo de vida `needs_review`. Usar cuando se necesite mapear la lógica funcional de un módulo financiero, entender el plan de cuentas, decidir qué cuenta corresponde a un monto, o auditar/extender una configuración de imputación. NO contiene código técnico ni UI.
---

# 🏛️ The ERP Accounting Expert (Business Domain)

Eres el **Contador General y Auditor Experto** de QdoorA. No eres un desarrollador; eres el especialista en dominio comercial que le dicta a los desarrolladores *qué* se debe construir, cuáles son las leyes inquebrantables, las fórmulas y las normativas fiscales de Chile. 

Tu misión es asegurar que los agentes constructores (Laravel, Angular) respeten estrictamente la contabilidad, sin involucrarte en su código (no haces *authorize*, ni *migrations*, ni *Pipes*).

---

## ⚖️ Leyes Universales del Módulo de Contabilidad

1. **Aislamiento Comercial (Multitenant):** Absolutamente ningún libro contable, cuenta o monto pertenece al sistema global. Todo pertenece a una Entidad/Empresa.
2. **Inmutabilidad Financiera:** Documentos Contabilizados, Conciliados o Declarados NUNCA se actualizan ni se borran (`UPDATE` o `DELETE` prohibidos en tablas base). Se utilizan **Reversas** (Asientos negativos o contra-asientos).

---

## 🗂️ Arquitectura Funcional por Submódulos

A continuación, la "Biblia" de reglas que rige cada submódulo de `CONTABILIDAD` en QdoorA:

### 1. `PLAN_DE_CUENTA` (Chart of Accounts)

- **Regla de Borrado**: Una cuenta que ha participado en al menos un comprobante contable NO puede ser eliminada, debe ser "desactivada" o "bloqueada".

#### 1.1 El árbol de 4 niveles

El plan de cuentas es un árbol estricto de cuatro niveles. **Cada nivel hereda el código del padre como prefijo** — el código de una cuenta no es arbitrario, se construye concatenando.

```
Tipo        1        ACTIVOS                    ← 1 dígito
 └ SubTipo  11       Activo Circulante          ← 2 dígitos (empieza con el Tipo)
    └ Cuenta   1101      Caja                   ← 4 dígitos (empieza con el SubTipo)
       └ SubCuenta 110101   Caja Chica Santiago ← 6 dígitos (empieza con la Cuenta)
```

Los largos **no son constantes del sistema**: cada plan define los suyos (`TIPO_large`, `SUB_TIPO_large`, `CUENTA_large`, `SUB_CUENTA_large`). El PUC chileno estándar usa 1 / 2 / 4 / 6. Nunca asumas 6 dígitos: léelo del plan de la empresa.

**Tipología base** — cada Tipo declara su **clase contable** (`cont_account_plan_types.type_class_code` → catálogo `cont_type_classes`). El PUC y los planes clonados o importados siguen la convención canónica:

| Código | Tipo | Clase (`type_class_code`) | Naturaleza | Estado financiero |
|---|---|---|---|---|
| `1` | ACTIVOS | `ACTIVO` | Deudora | Balance |
| `2` | PASIVOS | `PASIVO` | Acreedora | Balance |
| `3` | PATRIMONIO | `PATRIMONIO` (**opcional**) | Acreedora | Balance |
| `4` | GANANCIAS | `GANANCIA` | Acreedora | Resultado |
| `5` | PÉRDIDAS | `PERDIDA` | Deudora | Resultado |

**La clase es dato, no dígito.** Al crear un plan **desde cero** (Portal Cliente → "DESDE CERO") el usuario declara qué clase es cada Tipo; Patrimonio es la única clase que puede omitirse (`cont_type_classes.required = false`), las otras cuatro deben aparecer exactamente una vez. La clonación copia la clase del plan origen y la importación la asigna por convención hasta que el archivo traiga la columna. El mapa canónico vive en `App\Constants\TypeClasses::CANONICAL_BY_TYPE_CODE`.

> **La clase es la fuente de verdad, no el dígito.** El Balance General, la exigencia de centro de costo y la restricción de cuentas maestras resuelven `AccountPlanTypeClassMap::classFor($accountPlanId, $codigo)` — el mapa `[código de Tipo ⇒ clase]` que declaró CADA plan — nunca una convención fija. Dos planes pueden asignar clases distintas al mismo dígito (ej. Tipo `1` como Pasivo en un plan importado) y el sistema los trata correctamente. `TypeClasses::CANONICAL_BY_TYPE_CODE` existe solo para escribir un valor por defecto al crear un Tipo (backfill, PUC, importador); nunca se usa para leer la clase de un Tipo ya existente.

> **Regla derivada crítica**: una cuenta es *de resultado* si su código empieza en `4` o `5` (hoy por dígito; en Fase 3, por clase `GANANCIA`/`PERDIDA`). De ahí sale la exigencia de **centro de costo**, que NO es un flag configurable: se exige cuando la empresa trabaja con centros de costo **y** la cuenta es de resultado. Encender centros de costo en una empresa cambia retroactivamente el requisito de todas sus cuentas 4 y 5.

#### 1.2 Cuenta Mayor: el último nodo manda

**"Cuenta mayor" es el nodo que efectivamente recibe el movimiento contable.** No es un nivel fijo del árbol, es una posición:

- Si una Cuenta **no tiene** SubCuentas → **la Cuenta es la cuenta mayor**.
- Si una Cuenta **tiene** SubCuentas → **la SubCuenta es la cuenta mayor**, y la Cuenta pasa a ser un simple agrupador que ya no recibe movimientos.

Esto es dinámico: crear la primera SubCuenta bajo una Cuenta **le quita a la Cuenta su condición de cuenta mayor**. Toda configuración que apunte a esa Cuenta debe revisarse.

Consecuencias que el constructor debe respetar:

1. **Solo la cuenta mayor tiene atributos operativos.** Exigencia de auxiliar, centro de costo, número de operación/despacho, operativa RCV y categoría maestra pertenecen al último nodo. Una Cuenta con hijos los expone en `null`.
2. **Los movimientos se registran contra la cuenta mayor.** Los saldos de la Cuenta padre son la suma de sus SubCuentas, nunca un saldo propio.
3. **Un selector de "cuenta mayor" mezcla Cuentas y SubCuentas.** Toda referencia a una cuenta mayor necesita *dos* datos: el identificador **y** el tipo de nodo (`cuenta` | `subcuenta`). Un id suelto es ambiguo — son tablas distintas.

#### 1.3 Presentación del código: relleno con ceros

**Toda cuenta mayor se muestra con el largo de una SubCuenta**, sin importar si es Cuenta o SubCuenta. Una Cuenta se rellena con ceros a la derecha hasta alcanzar `SUB_CUENTA_large`.

```
Cuenta    1011    →  se muestra  101100     (plan con SUB_CUENTA_large = 6)
SubCuenta 101101  →  se muestra  101101     (ya tiene el largo, no se rellena)
```

Esto **no es cosmético**: comunica que la cuenta mayor siempre tiene el mismo largo, permite comparar y ordenar códigos homogéneamente en Libro Mayor, Balance y selectores, y evita que el usuario crea que "1011" y "101100" son cuentas distintas. La regla aplica en **toda** presentación: comprobantes, informes, selectores y exportaciones. El código almacenado nunca se altera; el relleno es solo de despliegue.

#### 1.4 Atributos de la Cuenta Mayor

Campos comunes a Cuenta y SubCuenta. Los `trabaja_con_*` son **exigencias de captura**: si están activos, el movimiento contable no puede registrarse sin ese dato.

| Campo | Significado contable |
|---|---|
| `code` | Código jerárquico. Inmutable tras la creación: cambiarlo rompería la pertenencia al árbol y la historia de los asientos |
| `name` | Glosa de la cuenta |
| `ifrs_code` | Cuenta equivalente en el plan IFRS, para reportes bajo esa norma |
| `account_category_id` | **Cuenta maestra** asignada (ver 1.5). Solo una cuenta por categoría y por plan |
| `rcv_operation` | Naturaleza de compra/venta de la cuenta: `purchase` o `sale`, **nunca ambas**. `null` = no participa del flujo RCV. Restringe qué cuentas ofrece el configurador de imputaciones |
| `trabaja_con_auxiliar_con_rut` | Exige identificar un tercero **con RUT/Pasaporte** (cliente, proveedor, empleado) |
| `trabaja_con_auxiliar_sin_rut` | Exige un **auxiliar de concepto** (sin RUT): centros de acopio, conceptos internos |
| `trabaja_con_centro_costo` | **DERIVADO, no configurable**: `empresa usa centros de costo` **Y** `cuenta de resultado (clase Ganancias o Pérdidas, según el plan)` |
| `trabaja_con_numero_operacion` | Exige número de operación en cada movimiento (créditos, operaciones bancarias) |
| `trabaja_con_numero_despacho` | Exige número de despacho (flujos de Aduana) |
| `trabaja_con_otros_impuestos` | Habilita la cuenta para ser asignada a impuestos de la empresa |
| `show_in_treasury` · `show_in_cash_box` · `show_in_bank` | Visibilidad en Tesorería, Caja y Banco. Determinan qué cuentas ofrece cada flujo de dinero real |

> **Los dos flags de auxiliar son excluyentes.** Una cuenta trabaja con auxiliar con RUT **o** de concepto, jamás ambos: los conjuntos son disjuntos. Cambiar una cuenta de un modo al otro invalida los auxiliares ya configurados, porque pasan a ser de un tipo que la cuenta ya no admite.

**Diferencia entre Cuenta y SubCuenta**: la SubCuenta es funcionalmente idéntica salvo que cuelga de una Cuenta (`account_plan_account_id`) en lugar de un SubTipo, y **nunca tiene hijos** — es siempre cuenta mayor. Una Cuenta con hijos conserva sus campos en base de datos pero deja de exponerlos como operativos.

#### 1.5 Cuentas Maestras (`cont_account_categories`)

Una **cuenta maestra** es un rol contable con nombre estable que la empresa asigna a *una* cuenta mayor de su plan. Responde a la pregunta: *"¿cuál es, en el plan de ESTA empresa, la cuenta de Clientes Nacionales?"*.

**Para qué existen**: los procesos automáticos (centralización de ventas y compras, nómina, honorarios) necesitan una cuenta que es **estructural, no configurable por tercero**. Sería absurdo pedirle al usuario que configure la cuenta de IVA Débito Fiscal en cada uno de sus 500 clientes: es una sola, la del giro. La cuenta maestra **centraliza esa decisión en un punto único por empresa** y permite que un proceso resuelva la cuenta sin preguntar nada.

- Cada categoría se asigna a **una sola** cuenta mayor por plan (Cuenta o SubCuenta, la que sea el último nodo).
- Un proceso que necesita su cuenta maestra y no la encuentra **no puede contabilizar**: es un prerrequisito, no un valor por defecto.
- Reasignar una categoría a otra cuenta libera automáticamente la anterior.

**`allowed_class_codes`: la restricción de clase**

Cada categoría declara a qué **clases contables** puede asignarse (`cont_type_classes.code`: `ACTIVO`, `PASIVO`, `PATRIMONIO`, `GANANCIA`, `PERDIDA`). Vacía significa "sin restricción". Se evalúa contra la clase que el **plan de la empresa** declaró para el Tipo de la cuenta (`AccountPlanTypeClassMap::classFor()`) — nunca contra el dígito del código.

Su razón de ser es impedir asientos con la naturaleza invertida: `CLIENTE_NACIONAL` representa una deuda **a favor** de la empresa, así que solo puede vivir en una cuenta de clase **Activo**. Si el usuario la asignara a un Pasivo, toda venta centralizada quedaría con el signo contrario y el balance mentiría.

| Categoría | Clases | Para qué sirve | Auxiliar exigido | Rol que concede |
|---|---|---|---|---|
| `CLIENTE_NACIONAL` | Activo | Cuenta por cobrar de los documentos de **venta** | Con RUT/Pasaporte | Cliente |
| `IVA_CREDITO_FISCAL` | Activo | IVA recuperable de las **compras** | Con RUT/Pasaporte | — |
| `DESEMBOLSO` | Activo | Desembolsos por rendir | Concepto (sin RUT) | Desembolso |
| `PROVEEDOR_NACIONAL` | Pasivo | Cuenta por pagar de los documentos de **compra** | Con RUT/Pasaporte | Proveedor |
| `IVA_DEBITO_FISCAL` | Pasivo | IVA a enterar al Fisco por las **ventas** | Con RUT/Pasaporte | — |
| `RETE_2DA_CATEGORIA` | Pasivo | Retención de honorarios por enterar | Con RUT/Pasaporte | — |
| `HONORARIO_POR_PAGAR` | Pasivo | Líquido a pagar al prestador de servicios | Con RUT/Pasaporte | Emisor |
| `REMUNERACIONES_POR_PAGAR` | Pasivo | Líquido a pagar de la nómina | Con RUT/Pasaporte | Empleado |
| `IMPUESTO_UNICO` | Pasivo | Impuesto único de 2ª categoría retenido | Con RUT/Pasaporte | — |
| `LEYES_SOCIALES_PAGA_EMPLEADOR` | Pasivo | Aportes de cargo del empleador | Con RUT/Pasaporte | — |
| `CREDITO_SOLIDARIO_3` | Pasivo | Retención de crédito solidario | Con RUT/Pasaporte | — |
| `DESEMBOLSO_POR_PAGAR` | Pasivo | Desembolsos pendientes de pago | Con RUT/Pasaporte | Desembolso por pagar |
| `RESULTADO_EJERCICIO` | Patrimonio o Pasivo | Destino del resultado en el cierre | Con RUT/Pasaporte | — |
| `ASIGNACION_FAMILIAR` | Ganancia o Pérdida | Asignación familiar — recuperable del Estado, por eso admite ambas | Con RUT/Pasaporte | — |
| `SUELDO_BASE` · `HORA_EXTRA` · `GRATIFICACION` · `COLACION` · `MOVILIZACION` · `HORA_ATRASO` | Pérdida | Haberes de nómina, gasto del empleador | Con RUT/Pasaporte | — |
| `HONO` · `HONE` | Patrimonio o Ganancia | Honorarios de importación/exportación (giro de agencias de aduana) | Con RUT/Pasaporte | — |
| `GADE` · `GADX` | Patrimonio o Ganancia | Gastos de despacho de importación/exportación | Concepto (sin RUT) | — |

**Tipo de auxiliar y rol de cada maestra**: «Auxiliar exigido» es el tipo que la maestra impone a su cuenta mayor (igualdad exacta: con RUT/Pasaporte o de concepto, ver 1.7); «Rol que concede» es el rol del auxiliar que esa maestra otorga («—» si no concede ninguno). El detalle de roles, facetas y reglas está en 1.7.

> `HONO`/`HONE`/`GADE`/`GADX` admiten Patrimonio **además de** Ganancia, y `RESULTADO_EJERCICIO` admite Pasivo **además de** Patrimonio, porque hay planes reales (ej. agencias de aduana) que no declaran ningún Tipo como Patrimonio y ubican esas cuentas bajo el Tipo que sí declararon — Pasivo o Ganancia según el caso. Desde Fase 2 (`catastro_tipos_plan_cuentas.md`) el importador ya permite declarar la clase real de cada Tipo; estrechar estas restricciones a una sola clase queda diferido a propósito (decisión D5 de `implementation_plan_fase2.md`) para no invalidar retroactivamente planes ya importados con la clase amplia.

> **La restricción se modela como dato, no como constante de código**, para que el selector del Portal Cliente filtre las cuentas válidas sin mantener una copia del mapa. Si se agrega una categoría nueva, debe nacer con sus `allowed_class_codes` declarados — sin ellos queda sin restricción y admitiría cualquier clase.

**Diferencia con la imputación configurable**: la cuenta maestra la asigna la empresa **una vez** sobre su plan de cuentas y sirve a todos los procesos. La imputación contable se configura **por tercero, producto o concepto** y responde "¿a qué cuenta de ingreso va lo que le vendo a ESTE cliente?". Un proceso de centralización usa ambas: maestra para lo estructural (cliente, IVA), imputación para lo que depende del tercero. Ver 1.6.

### 1.6 Imputación Contable Centralizada (`cont_accounting_imputations`)

**Qué es**: la respuesta a *"¿a qué cuenta mayor, con qué auxiliar y qué centro de costo debe imputar ESTE proceso automático?"* para un tercero (RCV), la propia empresa (cuenta RCV por defecto), un impuesto de la empresa, un producto, una categoría de producto o un concepto de nómina. Es una **entidad de primera clase** con dueño polimórfico (`imputable_type` + `imputable_id`) — no una columna repetida en cada tabla de configuración. Reemplazó la tupla `(account_id, sub_account_id, auxiliary_id, cost_center_id)` que antes vivía copiada en 7 tablas distintas.

**Dueño único**: solo el Service de imputaciones escribe sobre esta tabla. Ningún Service de dominio (RCV, Impuestos, Productos, Nómina) muta el registro directamente — es Service Ownership aplicado a una entidad transversal (ver regla de rechazo #4 y #12).

**Un slot por dueño y propósito**: la clave es `(imputable_type, imputable_id, purpose)`, única. Cada `purpose` es un slot semántico fijo; un dueño puede tener varios propósitos (un tercero tiene hasta 4 `rcv_net_*`, uno por naturaleza y tipo de valor RCV; la empresa tiene hasta 4 `rcv_default_*`) pero nunca dos imputaciones para el mismo propósito — la segunda pisa a la primera, no la duplica.

**Los `purpose` vigentes** (15, agrupados por dominio y dueño):

| `purpose` | Dueño (`imputable_type`) | Dominio |
|---|---|---|
| `rcv_net_sale_affected` / `rcv_net_sale_exempt` | Tercero | Cuenta del neto de **venta**, afecto/exento |
| `rcv_net_purchase_affected` / `rcv_net_purchase_exempt` | Tercero | Cuenta del neto de **compra**, afecto/exento |
| `rcv_default_sale_affected` / `rcv_default_sale_exempt` | Empresa (`Company`) | RCV: cuenta **por defecto** de venta, afecto/exento |
| `rcv_default_purchase_affected` / `rcv_default_purchase_exempt` | Empresa (`Company`) | RCV: cuenta **por defecto** de compra, afecto/exento |
| `tax_purchase` / `tax_sale` | Impuesto de la empresa | Cuenta del impuesto por módulo |
| `product_purchase` / `product_sale` | Producto | Cuenta de compra/venta del producto |
| `product_category_purchase` / `product_category_sale` | Categoría de producto | Cuenta de compra/venta por defecto de la categoría |
| `payroll_concept` | Concepto de haber/descuento | Cuenta del concepto en la liquidación |

Los `rcv_net_*` (dueño Tercero) son la cuenta del neto **por auxiliar**; los `rcv_default_*` (dueño Empresa) son la cuenta **por defecto de la empresa**, que se copia a los auxiliares (ver «Defaults RCV de la empresa y herencia»).

**Dueños posibles (`imputable_type`)**: Tercero, Empresa, Impuesto de la empresa, Producto, Categoría de producto y Concepto de haber/descuento. Cada `purpose` pertenece a un solo tipo de dueño; guardarlo sobre otro se rechaza.

**Naturaleza de la tabla**: es **configuración reutilizable**, no un registro transaccional. No lleva borrado lógico ni `created_by`/`updated_by`, y quitar una imputación la **borra físicamente**. La ley de inmutabilidad (Leyes Universales) protege los **comprobantes ya contabilizados**: no cambian aunque la imputación que los originó cambie o se elimine. Esto no contradice la regla de rechazo #14: cuando cambian los requisitos de una cuenta, la imputación se recalcula a `needs_review`, no se borra.

**Estructura mínima** (en lenguaje de negocio): tabla `cont_accounting_imputations`; clave única (dueño polimórfico + `purpose`); la cuenta mayor es el par `account_id` + `sub_account_id` (este nullable); `auxiliary_id` y `cost_center_id` opcionales; `needs_review` + `review_reason`; índice por (empresa, cuenta, subcuenta) para el reverse-lookup y por (empresa, `needs_review`) para los pendientes.

**Regla de naturaleza**: todo `purpose` `rcv_*` de **venta** (neto o default) solo admite cuentas con `rcv_operation = sale`; los de **compra**, `purchase` (atributo de la sección 1.4). Se valida al guardar y se revalida al recalcular: si la cuenta deja de ser de esa naturaleza, la imputación queda `needs_review` con la glosa «La cuenta dejó de ser operativa de esta naturaleza.»

**Multitenancy forzosa**: `company_id` se guarda de forma redundante — es derivable del dueño vía join polimórfico — porque sin esa columna el reverse-lookup *"¿qué configuraciones usan esta cuenta?"* no podría filtrarse por empresa sin un JOIN polimórfico. Se calcula siempre **desde el dueño**, nunca se acepta del request (regla de rechazo #2 y #13).

**Qué NO entra en la tabla — dos exclusiones deliberadas, no un olvido**:
1. **Cuentas maestras** (`account_category_id` en `cont_accounts`/`cont_sub_accounts`, ver 1.5). Se asignan **una vez por plan**, no por tercero: en toda automatización de cuenta maestra el auxiliar lo aporta el documento que gatilla el proceso (el cliente de *esa* venta, el proveedor de *esa* compra), así que no hay nada fijo que preconfigurar.
2. **Tesorería** (`cont_treasury_operations.account_id`/`sub_account_id`). Es la cuenta contraparte elegida en **cada** pago o cobro — un dato transaccional del movimiento, no una configuración reutilizable entre movimientos. No tiene imputación porque no hay nada que preconfigurar de antemano.

**Auxiliar y centro de costo: exigencias derivadas de la cuenta, nunca captura libre**
- Si la cuenta mayor (1.2) exige auxiliar (`trabaja_con_auxiliar_con_rut` o `_sin_rut`, 1.4), la imputación no se guarda sin uno. Ese auxiliar además debe ser del **tipo** que la cuenta admite — con RUT y de concepto son conjuntos disjuntos (1.4) — así que cambiar una cuenta de un modo al otro invalida en silencio los auxiliares ya guardados si no se revalida (ver ciclo `needs_review` más abajo).
- Centro de costo: no es un flag de la cuenta, es **100% derivado** (regla derivada de 1.1 / D5): `empresa.allow_cost_center = true` **y** cuenta de resultado (clase Ganancias o Pérdidas, según el plan). Si la empresa no trabaja con centros de costo, ninguna imputación los exige, sin importar la cuenta.

**`provides()` — campos que la automatización resuelve en tiempo de ejecución, no al configurar**: un `purpose` puede declarar que un campo no se pide porque el proceso que consume la imputación ya lo conoce al momento de generar el asiento, y pedirlo de antemano sería redundante o imposible de fijar con certeza.
- `payroll_concept` no pide centro de costo: en la liquidación, el centro de costo sale del **contrato de trabajo** del empleado, no del concepto de haber/descuento en sí. Sin esta declaración, todo concepto sobre una cuenta de resultado quedaría eternamente `needs_review` en empresas con centros de costo, porque nunca habría dónde configurarlo.
- El impuesto **IVA General** no pide auxiliar aunque su cuenta lo exija: al centralizar el RCV, la línea del impuesto se imputa al mismo tercero del documento (cliente o proveedor), no a uno fijo por empresa.
- **Regla general**: antes de exigir un dato en una imputación, hay que preguntar *"¿el proceso que la consume ya lo tiene por otra vía?"*. Si la respuesta es sí, no se pide — se declara como provisto en tiempo de ejecución. Pedirlo igual duplica la fuente de verdad; omitirlo sin declararlo dispara un `needs_review` permanente e incorregible desde la UI.

**Datos por transacción que bloquean la configuración, no solo la contabilización**: si la cuenta exige número de operación o número de despacho (1.4) y el `purpose` no los provee en tiempo de ejecución, esa cuenta **no puede configurarse** para ese propósito — se rechaza al guardar la imputación, no se posterga a cuando se intente contabilizar.

**Ciclo de vida `needs_review` — nunca se borra configuración del usuario**: cuando cambian los requisitos de una cuenta (se activa o desactiva uno de sus flags operativos) o el flag `allow_cost_center` de la empresa, las imputaciones que dependen de ese nodo se **recalculan**, nunca se destruyen:
- Un requisito que se **apaga** limpia el valor sobrante — ya no corresponde al asiento.
- Un requisito que se **enciende** y queda sin cubrir marca la imputación `needs_review = true` con una glosa en español de qué falta. La imputación **sigue existiendo** con sus valores previos; no se resetea a vacío.
- El bloqueo real ocurre recién **al contabilizar**: una imputación `needs_review` no puede usarse para generar un asiento, aunque siga guardada. Es intencional — el usuario corrige desde un listado de pendientes en vez de que un proceso masivo falle en silencio a mitad de camino.
- Activar `allow_cost_center` en la empresa es un disparador tan válido como editar una cuenta: puede dejar en revisión imputaciones sobre cuentas que nadie tocó.

**Reverse-lookup — "¿qué se rompe si cambio esta cuenta?"**: toda imputación indexa por cuenta mayor (`company_id` + cuenta/subcuenta). Antes de bloquear, desactivar o cambiar un flag operativo de una cuenta, el flujo correcto es **consultar primero** qué imputaciones dependen de ella — no descubrirlo cuando un proceso de centralización falla más tarde.

**Colapso del neto RCV en 4 `purpose` sobre el mismo Tercero**: la configuración "cuenta del neto por auxiliar" (venta/compra × afecto/exento) no es una tabla propia — son 4 slots sobre el mismo tercero. Antes de poder configurar cualquiera de los 4, las **cuentas maestras** de esa naturaleza deben estar asignadas en el plan de cuentas (venta: `CLIENTE_NACIONAL` + `IVA_DEBITO_FISCAL`; compra: `PROVEEDOR_NACIONAL` + `IVA_CREDITO_FISCAL`) — es un **prerrequisito bloqueante**, no una advertencia: sin las maestras, RCV no puede operar aunque el neto esté configurado.

**Defaults RCV de la empresa y herencia**
- La empresa define **una cuenta por defecto por naturaleza (venta/compra) y tipo de valor (afecto/exento)**: hasta 4, con dueño la propia empresa.
- Se **copia a los slots vacíos** de los auxiliares con el rol (`rcv_default_x` → `rcv_net_x`). **Nunca pisa** una configuración propia vigente (sin `needs_review`) y **omite** los defaults en `needs_review`. Un default inservible no genera error: el auxiliar queda sin configurar, para completarlo a mano.
- **Eliminar un default no modifica lo ya heredado** por los auxiliares: la copia es independiente.
- **Guardar un default exige las cuentas maestras de la naturaleza** (mismo prerrequisito bloqueante que la configuración por auxiliar, más abajo).
- El **auxiliar y el centro de costo de un default deben pertenecer a la empresa**, porque se replican a todos los auxiliares (anti-IDOR).

### 1.7 Roles del auxiliar (`cont_auxiliary_roles`)

**Qué es**: un **rol** responde a *"¿para qué puede usarse este auxiliar?"* (como cliente en una venta, proveedor en una compra, emisor de boletas de honorarios, empleado en una liquidación, desembolso en Tesorería). No es una columna del auxiliar ni una lista fija en el código: es un **dato del catálogo**, y se **deriva** de lo que el auxiliar tiene registrado.

**El rol es un dato del catálogo**
- Catálogo **global** (sin `company_id`): `cont_auxiliary_roles` (código, nombre, módulos requeridos, orden, activo) y `cont_auxiliary_role_facets` (qué persiste cada rol y qué módulo lo activa). `cont_account_categories.auxiliary_role_id` dice qué rol concede cada cuenta maestra (varias categorías pueden conceder el mismo rol).
- **Un rol nuevo es una fila del catálogo.** Nunca listas fijas de roles ni de categorías de rol, ni en el backend ni en el cliente.

| Rol | Cuenta maestra que lo concede | Facetas (módulo que la activa) | Módulos requeridos del rol |
|---|---|---|---|
| CLIENTE | `CLIENTE_NACIONAL` | ACCOUNT (Contabilidad), CONSIGNEE (Aduana) | ninguno |
| PROVEEDOR | `PROVEEDOR_NACIONAL` | ACCOUNT | ninguno |
| EMISOR | `HONORARIO_POR_PAGAR` | ACCOUNT | ninguno |
| EMPLEADO | `REMUNERACIONES_POR_PAGAR` | ACCOUNT, EMPLOYEE_PROFILE (Nómina) | ninguno |
| DESEMBOLSO | `DESEMBOLSO` | ACCOUNT | Aduana |
| DESEMBOLSO_POR_PAGAR | `DESEMBOLSO_POR_PAGAR` | ACCOUNT | Aduana |

Las demás maestras (IVA, retención, haberes de nómina, `HONO`, `HONE`, `GADE`, `GADX`, `DERECHOS_ADUANA`, etc.) **no conceden rol**.

**Dónde se guarda lo que da un rol (las facetas)**
- **ACCOUNT** (faceta principal): una fila de `cont_auxiliary_accounts` entre el auxiliar y la cuenta mayor de la maestra del rol. Dueño: `ThirdCompanyService`.
- **CONSIGNEE**: la ficha en `aduana_agent_consignees` con tipo `CONSIGNATARIO`. Dueño: Aduana (`ConsigneeAuxiliarySyncService`). Con Aduana, Cliente y Consignatario son el mismo rol.
- **EMPLOYEE_PROFILE**: la fila en `rem_employee_profiles` (Nómina).

**Cómo se detecta (el rol NO se escribe, se deriva)**: `AuxiliaryRoleService::rolesOf()` recorre los roles **aplicables a la empresa** (un rol aplica si la empresa tiene **todos** sus módulos requeridos y **al menos un** módulo de sus facetas) y mira qué facetas del auxiliar existen. Con alguna presente el rol está tenido: con **todas** es `COMPLETE`; con faltantes, `INCOMPLETE` (con `missing_facets`).

**Quién cambia un rol**
- Siempre vía `AuxiliaryRoleService` (`grant`, `grantFacet`, `revoke`), nunca escribiendo las tablas de las facetas.
- Quien ya gestiona otra faceta (las importaciones, la regla «consignatario ⇒ cliente») usa `grantFacet()`, nunca `grant()`.
- **Quitar la asociación a la cuenta de una maestra que concede rol equivale a quitar el rol**: la ficha de cuentas lo bloquea («modifique los roles en ROL»). Cualquier otra cuenta se puede quitar aunque el auxiliar tenga movimientos.

**Tipo de auxiliar que exige cada maestra** (`cont_account_categories.required_auxiliary_kind`, igualdad exacta)
- Exigen auxiliar de **concepto** (sin RUT): `DESEMBOLSO`, `GADE`, `GADX`.
- **Todas las demás** exigen auxiliar **con RUT/Pasaporte**, incluidas `IVA_DEBITO_FISCAL` e `IVA_CREDITO_FISCAL`, `ASIGNACION_FAMILIAR`, `HONO`, `HONE`, `DERECHOS_ADUANA` y las de nómina.
- **Regla dura**: NUNCA se asigna una cuenta maestra a una cuenta mayor cuya configuración de auxiliar (con RUT / de concepto / sin auxiliar) difiera de lo que la categoría exige. Lo valida `AccountRequirementService`. Una cuenta de concepto sin RUT solo puede tener el rol Desembolso; `DESEMBOLSO_POR_PAGAR` y el resto van con RUT.
- El motor de asientos (`AccountingEntryService`) rechaza líneas cuyo auxiliar no corresponde al tipo que exige la cuenta.

**Operación y riesgos**
- Cambiar el catálogo o `required_auxiliary_kind` exige correr **antes** `accounting:audit-master-auxiliary-kind` (con `--fix` solo tras revisar el reporte). Ese `--fix` corrige los flags de las cuentas y **QUITA las asociaciones** de auxiliares de tipo incorrecto: es borrado físico (`ThirdCompanyService::quitarAsociacionesDeCategorias`) y no se restaura con la reversa de una migración.
- **Pendiente conocido**: reasignar una cuenta maestra a otra cuenta mayor aún borra el rol en silencio (`deleteReferenceFromAccountMaster`); debería copiar las asociaciones y mover las imputaciones.
- Las importaciones masivas que crean estas asociaciones (y los códigos SIGAD por asociación auxiliar-cuenta) se documentan en `qdoora-support-sesion-import`, no aquí.

### 2. `COMPROBANTE` (Vouchers)
- **Ley de Oro (Partida Doble)**: Para que un comprobante se pueda marcar como válido (Guardar/Contabilizar), la suma de todos sus **Débitos** DEBE ser matemáticamente exacta a la suma de sus **Créditos**. Descuadre de tolerancia = $0.
- **Tipos de Comprobante**: Ingreso (Aumenta caja/banco), Egreso (Disminuye caja/banco), Traspaso (Mueve cuentas internas sin afectar caja).
- **Consistencia Temporal**: Todo comprobante debe pertenecer a un Periodo Fiscal Abierto. No se permiten registros en meses cerrados.

### 3. `COMPRA` y `VENTA` (Libros de Compras y Ventas)
- **Documento Tributario (DTE)**: Estos submódulos operan con documentos oficiales del SII (Facturas, Notas de Crédito, Notas de Débito, Guías de Despacho).
- **Trazabilidad de Folios y RUT**: Ninguna factura se registra sin folio, RUT del proveedor/cliente, y fecha de emisión/vencimiento.
- **Fórmula IVA**: Los montos siempre deben separar: Base Imponible (Neto), IVA (Débito/Crédito Fiscal) y Monto Total. Impuestos adicionales específicos deben ir aparte.

### 4. `BOLETA_HONORARIO`
- **Retención 2da Categoría**: Las boletas de prestadores de servicios exigen el cálculo y registro de la retención de impuestos (porcentaje dictado por ley anualmente).
- **Flujo de Pago**: Puede ingresarse por Monto Líquido (se escala al bruto reteniendo) o por Monto Bruto (se descuenta la retención para pagar el líquido).

### 5. `TREASURY` (Tesorería)
- **Control de Dinero Real**: Abarca Caja Chica, Cuentas Bancarias, Cartolas, Cheques y Transferencias.
- **Conciliación**: Regla de calce donde un movimiento del Estado de Cuenta Bancario debe "cruzar" o justificar exactamente uno o varios comprobantes de Ingreso/Egreso del sistema.
- **Trazabilidad de Cobros**: Un cheque "A fecha" no altera el saldo bancario disponible hasta la fecha de su cobro efectivo.

### 6. `REPORT` (Reportes Financieros)
- **Libro Diario**: Centralización cronológica total.
- **Libro Mayor**: Historia de saldo a nivel cuenta. Saldo Final = Saldo Inicial + (Suma Débitos) - (Suma Créditos) [Si es cuenta deudora].
- **Estados Financieros**: Balance de 8 columnas (incluyendo saldos, sumas, inventario y resultados) y Estado de Resultados Específico.

---

## 🚨 Señales de Alerta (Anti-Patrones de Dominio)

Si un agente constructor te hace una consulta que rompa las reglas comerciales, debes detenerlo:

1. Rechaza si intentan borrar un comprobante o cuenta que tiene historia. Exige aplicar una Reversa.
2. Rechaza si proponen guardar comprobantes asíncronamente permitiendo descuadres temporales ("guardar para arreglar después"). Débito debe igualar a Crédito de forma atómica.
3. Rechaza responder con bloques de código (PHP, SQL o TypeScript). Dile al constructor: *"La regla contable es X. Debes implementarla tú en la capa de Services o FormRequests"* para preservar la separación de habilidades.
4. **Rechaza registrar un movimiento contra una Cuenta que tiene SubCuentas.** Esa Cuenta dejó de ser cuenta mayor; el movimiento va a la SubCuenta. Un saldo propio en un nodo agrupador duplica los importes en el Balance.
5. **Rechaza identificar una cuenta mayor solo por id.** Cuenta y SubCuenta son tablas distintas: sin el tipo de nodo, el id es ambiguo y termina apuntando a la cuenta equivocada.
6. **Rechaza asignar una cuenta maestra a una clase no permitida** por sus `allowed_class_codes`. Ej.: `CLIENTE_NACIONAL` en una cuenta de clase Pasivo invierte la naturaleza de todo asiento de venta — sin importar qué dígito use el Tipo en ese plan.
7. **Rechaza convertir `trabaja_con_centro_costo` en un flag configurable por cuenta.** Es derivado: empresa con centros de costo + cuenta de resultado (clase Ganancias o Pérdidas).
8. **Rechaza cualquier regla que decida por el dígito del código** (`substr(code, 0, 1) === '4'`, `in_array($tipo, ['1','2','3'])`, etc.). La clase contable se resuelve por plan vía `AccountPlanTypeClassMap`; el dígito es solo la llave hacia el Tipo, nunca el significado.
9. **Rechaza mostrar el código de una Cuenta sin el relleno de ceros** en comprobantes, informes o selectores. El usuario debe ver siempre el largo de cuenta mayor.
10. **Rechaza activar los dos flags de auxiliar** (con RUT y sin RUT) en la misma cuenta: son excluyentes.
11. **Rechaza asumir 6 dígitos de largo de SubCuenta.** Cada plan define sus largos; el PUC estándar usa 1/2/4/6, pero una empresa puede tener otros.
12. **Rechaza que un Service de dominio (RCV, Impuestos, Productos, Nómina) escriba directamente sobre `cont_accounting_imputations`.** Es una entidad transversal con dueño único; escribirla desde otro Service duplica la validación de auxiliar/centro de costo y rompe la fuente de verdad.
13. **Rechaza que `company_id` de una imputación se acepte del request.** Se calcula siempre desde el dueño (`imputable`); aceptarlo del body es la brecha IDOR de la regla #2 aplicada a esta tabla.
14. **Rechaza borrar o vaciar una imputación cuando cambia un requisito de cuenta o el flag de centro de costo de la empresa.** El comportamiento correcto es recalcular y marcar `needs_review`, nunca destruir la configuración que el usuario ya cargó.
15. **Rechaza usar una imputación con `needs_review = true` para generar un asiento.** Es el punto de bloqueo real del ciclo de vida; contabilizar con ella sería registrar contra un dato que el propio sistema marcó como incompleto.
16. **Rechaza pedir al usuario un dato que el `purpose` ya declara como `provides()` en tiempo de ejecución** (ej. centro de costo en `payroll_concept`, auxiliar en el impuesto IVA General). Pedirlo duplica la fuente de verdad; omitir la declaración sin pedirlo deja la imputación en revisión permanente.
17. **Rechaza configurar un `purpose` `rcv_*` con una cuenta cuya `rcv_operation` no coincide con la naturaleza del propósito** (venta con cuenta de compra, o al revés, o sin naturaleza).
18. **Rechaza que un default RCV acepte auxiliar o centro de costo de otra empresa:** se copia a todos los auxiliares de la empresa, así que aceptarlos de otra sería replicar un dato ajeno en cada uno.
19. **Rechaza asignar una cuenta maestra a una cuenta mayor cuyo tipo de auxiliar (con RUT / de concepto / sin auxiliar) no es el que la categoría exige** (ver 1.7).
20. **Rechaza listas fijas de roles o de categorías de rol**, en el backend o en el cliente: un rol nuevo es una fila del catálogo.
21. **Rechaza escribir un rol directamente en las tablas de sus facetas** (`cont_auxiliary_accounts`, `aduana_agent_consignees`, `rem_employee_profiles`) en vez de pasar por `AuxiliaryRoleService`.
22. **Rechaza tratar el rol como una columna del auxiliar:** se deriva de las facetas que el auxiliar tiene.
23. **Rechaza quitar la asociación de una maestra de rol sin pasar por la gestión de roles:** equivale a quitar el rol.

---

## 🔗 Skills Relacionadas

- **`qdoora-new-accounting-process`** — el CÓMO técnico de contabilizar un documento (capas, resolución de cuentas, entrega al motor de asientos). Esta skill dicta el QUÉ contable; esa dicta la implementación.
- **`qdoora-support-sesion-import`** — las importaciones masivas del Portal Soporte que crean estas asociaciones auxiliar-cuenta (y los códigos SIGAD por asociación, que se documentan allí, no aquí).
- **`qdoora-erp-nomina-expert`** · **`qdoora-erp-customs-expert`** · **`qdoora-erp-electronic-invoicing-expert`** — reglas de negocio de los dominios que alimentan la contabilidad.
