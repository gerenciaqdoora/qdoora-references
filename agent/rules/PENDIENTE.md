---
trigger: model_decision
description: Trabajos técnicos aprobados pero aún no aplicados — leer antes de tocar despliegue o migraciones
---
# PENDIENTE.md — Trabajos Aprobados No Aplicados

> Registro de mitigaciones y cambios ya analizados y aceptados, que quedaron sin ejecutar por requerir
> validación de un especialista o una ventana de despliegue. Al retomar uno, aplícalo y bórralo de aquí.

---

## 1. Automatizar `migrate` en el arranque del contenedor de la API

**Estado**: pendiente · **Detectado**: 2026-08-07 (auditoría del campo `order` en `module`/`submodule`)
**Capa**: infraestructura (`qdoora-api/start-container`) · **Esfuerzo**: M · **Criticidad**: ALTA
**Requiere**: validación de `qdoora-despliegue` antes de aplicar.

### Problema

`qdoora-api/start-container` solo ejecuta `php artisan optimize:clear` — **no corre migraciones**. Si un
contenedor arranca con código que consume una columna todavía no migrada, la API cae por completo hasta
que alguien entra a migrar a mano.

Caso real que lo destapó: `Module::submodulos()` ordena por `submodule.order`. Desplegar ese código antes
de correr la migración produce `SQLSTATE 42703: column "order" does not exist`, y con eso se caen
`/user_navigation` (usuario logueado sin menú), la matriz de roles (`RoleController`), la matriz de
permisos de usuarios y `UserPermissionService::normalizaPermisosUsuario()` — que corre al **crear usuarios**.

Agrava el riesgo que `qdoora-api/InstalacionQA.md` (sección 5) documente el orden inverso
(`docker compose up -d` → `php artisan migrate`): correcto para una instalación desde cero, peligroso
como procedimiento de redeploy.

### Cambio propuesto

Agregar el migrate al arranque en `qdoora-api/start-container`, junto al bloque que hoy hace `optimize:clear`:

```bash
gosu sail php artisan migrate --force --isolated || true
```

**`--isolated` es obligatorio**: `qdoora-api`, `queue-worker` y `qdoora-scheduler` comparten la misma
imagen (`qdoora-chile-qdoora-api`) y sin el flag arrancarían migrando en paralelo sobre la misma base.
El flag toma un lock de caché para que solo un proceso migre y el resto continúe.

### Criterio de aceptación

Levantar los tres contenedores en simultáneo contra una base sin migrar deja las migraciones aplicadas
**una sola vez**, sin errores de migración duplicada en los logs de `queue-worker` ni `qdoora-scheduler`.

### Alternativa más liviana (si no se toma el cambio)

Mantener el procedimiento manual y documentarlo: agregar a `qdoora-api/InstalacionQA.md` una sección de
**redeploy** (distinta de la instalación inicial) que fije el orden obligatorio — migrar primero, levantar
el contenedor después:

```bash
docker exec qdoora-api php artisan migrate --force
docker exec qdoora-api php artisan migrate:status   # verificar antes de abrir tráfico
docker compose -f docker-compose.qa.yml up -d --no-deps qdoora-api
```

### Regla vigente mientras esto siga pendiente

Toda migración que agregue una columna consumida por código (scopes, `orderBy`, `select` explícitos) se
aplica **antes** de reemplazar el contenedor. Nunca al revés.

<!--
Ítems 2 y 3 (catálogo de "abilities" por submódulo + fix de CAPA 1 en usersPermissionSubmodules())
cerrados el 2026-08-10: código implementado y lint-verificado, migración y seed aplicados por el usuario.
Los tests escritos (SubmodulePermissionCapa1Test, SubmoduleActionTest, RoleActionPropagationTest) quedaron
sin ejecutar por decisión explícita del usuario ("no ejecutes los test, demoslo por finalizado") — si algo
falla en QA/prod, correr `php artisan test tests/Feature/Security` es el primer paso de diagnóstico.
Patrones y gotchas descubiertos ya están en BACKEND_RULES.md (autorización de abilities, Collection vs
Builder en Subscriber::modules(), fallback a plantilla de rol) y MEMORY.md (gotchas #16 y #17).
Deuda no resuelta: el endpoint que alimenta PermissionService (frontend) sigue sin construirse.
-->

## 2. Integrar endpoints de Acciones de Documentos RCV en el Frontend

**Estado**: pendiente
**Capa**: frontend (`fuse-starter/src/app/api/sii/api.ts` y componentes UI) · **Esfuerzo**: M · **Criticidad**: MEDIA

### Problema

Los endpoints para consultar el detalle de un documento en el SII (cesibilidad, fecha de recepción) y para emitir acuses de recibo o reclamos (ERM, ACD, RCD, RFP, RFT) ya fueron desarrollados y securizados en el backend:

- `GET /rcv/documents/{tipo_doc}/{folio}` (Requiere `rcv_type` por query string. Valida `COMPRA-REVIEW` o `VENTA-REVIEW`).
- `POST /rcv/documents/{tipo_doc}/{folio}/action` (Requiere `rcv_type` en el body. Valida `COMPRA-UPDATE` o `VENTA-UPDATE`).

**Precisión (verificado 2026-09-15)**: ambas rutas están **comentadas** en `qdoora-api/routes/api.php` (bloque
«DOCUMENTADOS COMO PENDIENTE»). El controlador (`Sii\RcvController::documentDetail` / `submitAction`, con sus
FormRequests) y `RcvActionService` sí existen; el WSDL está en `SiiEnvironment::rcvActionWsdlUrl()`.

Sin embargo, el **Frontend (`fuse-starter`) aún no los consume**. No existen los métodos en `api.ts` y no hay UI en los listados de compras/ventas para gatillar estas acciones contra el SII.

### Cambio propuesto

0. Descomentar las dos rutas en `routes/api.php`.
1. Agregar los métodos `rcvDocumentDetail` y `submitRcvAction` en `fuse-starter/src/app/api/sii/api.ts` asegurando de enviar `rcv_type` en los parámetros correspondientes.
2. Construir la UI en los listados de Contabilidad (Compras/Ventas) que permita hacer clic en un documento y ver su estado de cesión o emitir una aceptación comercial/reclamo.

## 3. Integrar endpoints de Imputación Contable en el Frontend

**Estado**: pendiente (parcial) · **Verificado**: 2026-09-15
**Capa**: full-stack (`qdoora-api` rutas + `fuse-starter`) · **Esfuerzo**: M · **Criticidad**: BAJA

### Problema

`AccountingImputationController` tiene construidos `index`, `pending`, `byAccount` y `destroy`, pero **solo `store`
tiene ruta activa**; las otras cuatro están **comentadas** en `routes/api.php` (grupo
`{company_id}/accounting-imputation`) y el **Frontend (`fuse-starter`) no las consume**:

- `GET {company_id}/accounting-imputation/pending`
- `GET {company_id}/accounting-imputation/by-account/{account_id}`
- `GET {company_id}/accounting-imputation`
- `DELETE {company_id}/accounting-imputation/{purpose}/{imputable_id}`

Ya cubierto: `POST {company_id}/accounting-imputation` → `AccountPlanApi.save_accounting_imputation()` /
`AccountPlanService.saveAccountingImputation()`, consumido por el diálogo `honorarium-centralization`.

No hay componente UI para listar/gestionar las imputaciones contables de un registro (asignación de cuenta,
auxiliar y centro de costo) más allá de ese diálogo.

### Cambio propuesto

0. Descomentar las cuatro rutas en `routes/api.php`.
1. Agregar los métodos correspondientes en `AccountPlanApi`/`AccountPlanService` (junto a `save_accounting_imputation`).
2. Construir la UI que permita configurar y gestionar las imputaciones contables para cada propósito y registro.

## 4. Informar el aporte CCAF en el archivo Previred

**Estado**: pendiente · **Detectado**: 2026-08-24 (implementación del aporte CCAF en la liquidación)
**Capa**: backend (`qdoora-api/app/Services/Nomina/PreviredFieldMapperService.php`) · **Esfuerzo**: S · **Criticidad**: MEDIA

### Problema

La liquidación ya calcula y persiste el aporte a la Caja de Compensación de cargo del empleador
(`rem_liquidaciones.ccaf_empleador`, `ccaf_tasa`, `ccaf_third_company_id`), pero el archivo Previred
**solo informa el código de la caja**, no el monto.

`PreviredFieldMapperService::getCcafConfig()` resuelve la CCAF adherida desde
`NominaCompanySettings` (`feature_key='CCAF'` → `config.third_company_id`) y retorna únicamente el
`previred_code` de la entidad global (o `'00'` si no está adherida). No hay mapeo del aporte calculado
ni de la renta imponible CCAF hacia los campos del bloque "Datos Caja de Compensación".

### Cambio propuesto

1. Mapear en `PreviredFieldMapperService` los campos del bloque CCAF que correspondan a partir de
   `liquidacion->ccaf_empleador` y de la base imponible topada usada en el cálculo.
2. Confirmar antes con `qdoora-erp-nomina-expert` **qué campos exactos** del layout Previred deben poblarse:
   el bloque distingue cotizaciones de trabajadores afiliados a AFP de los no afiliados (IPS), y ese
   criterio no está definido en el código actual.

### Contexto de la decisión

La regla de negocio aplicada en la liquidación (definida por el usuario el 2026-08-24) es:
**0,6% sobre la renta imponible topada en el tope AFP, de cargo del empleador**, informativo en el PDF
(bloque "Aportes Empleador (Referencial)") y sin afectar el líquido del trabajador. La tasa se lee de
`global_lists` (`type=CCAF`, `key`, `period`) → `values.tasa_cotizacion`, visible en
`/general/parameter/social-entities`.

## 5. Centralización contable de la liquidación (incluye el aporte CCAF)

**Estado**: pendiente · **Detectado**: 2026-08-24
**Capa**: backend (`qdoora-api/app/Services/Accounting/AccountingIntegrationService.php`) · **Esfuerzo**: L · **Criticidad**: MEDIA

### Problema

`LiquidacionService::centralizeLiquidacion()` tiene **todo su cuerpo comentado**: la llamada a
`$this->accounting->centralizePayroll()` y la actualización de `integration_status` están inertes. El
método valida el estado de la liquidación y retorna sin generar comprobante alguno.

Consecuencia inmediata: el aporte CCAF recién implementado —igual que el SIS y el AFC del empleador—
**no genera asiento contable**. Ningún costo previsional de cargo de la empresa llega a Contabilidad.

### Cambio propuesto

Implementar la centralización siguiendo el blueprint de la skill `qdoora-new-accounting-process` (3 capas:
servicio dueño del documento → servicio de reglas del dominio → `AccountingEntryService` como motor
genérico). Las cuentas de cada monto deben resolverse vía `cont_accounting_imputations` por concepto
de nómina, no hardcodeadas.

### Dependencia

Requiere que existan los `purpose` de imputación contable para conceptos de nómina (incluido el aporte
CCAF). Coordinar con `qdoora-erp-accounting-expert` para las reglas contables y con `qdoora-new-accounting-process`
para el cómo técnico.

## 6. Informar los aportes mutual (Ley 16.744) y SANNA en el archivo Previred

**Estado**: pendiente · **Detectado**: 2026-08-24 (implementación de los aportes mutual/SANNA en la liquidación)
**Capa**: backend (`qdoora-api/app/Services/Nomina/PreviredFieldMapperService.php`) · **Esfuerzo**: M · **Criticidad**: ALTA
**Hacer junto con el ítem 4** (CCAF en Previred): mismo archivo, mismo tipo de cambio.

### Problema

La liquidación ya calcula y persiste los aportes de cargo del empleador
(`rem_liquidaciones.mutual_empleador`, `mutual_tasa_base`, `mutual_tasa_adicional`, `sanna_empleador`,
`sanna_tasa`, `mutual_third_company_id`), pero `PreviredFieldMapperService` **no los consume**: mantiene
su propio cálculo paralelo, con tres defectos concretos detectados al revisarlo.

**a) Empresas en ISL informan cotización 0.** La línea 39 condiciona el cálculo a
`$codigoMutual !== '00'`. Pero el código Previred `00` **no** significa "sin organismo": es el
**ISL (Instituto de Seguridad Laboral)**, el administrador público y una selección válida. Toda empresa
adherida al ISL declara $0 de cotización Ley 16.744 en su archivo Previred. Es el error más grave de
los tres y afecta datos ya enviados.

**b) La tasa base sale siempre del fallback hardcodeado.** `calcularCotizMutual()` busca
`GlobalVariable::where('key', 'mutual.tasa_base')`, key que **no existe en la base** (0 filas; la única
key con "mutual" es `mutual`, dentro de `LEYES_SOCIALES`). El `?? 0.90` se aplica siempre, así que la
tasa por período configurada en `global_lists` (`type=MUTUAL` → `values.tasa_base`) nunca se usa.

**c) La base imponible no está topada y falta SANNA.** `calcularCotizMutual()` aplica la tasa sobre
`imponible_total` sin topar en el tope AFP, mientras que `MutualCalculator` sí topa. Además el SANNA
(Ley 21.010, `values.sanna`) no se informa en ningún campo.

### Cambio propuesto

1. Reemplazar `calcularCotizMutual()` por la lectura directa de `liquidacion->mutual_empleador` y
   `liquidacion->sanna_empleador`, ya calculados y snapshoteados por período. Elimina el cálculo
   duplicado y con él los tres defectos de una vez.
2. Quitar la condición `$codigoMutual !== '00'`. En MUTUAL no existe la opción "sin organismo"
   — a diferencia de CCAF, donde `SIN_CCAF`/`00` sí significa no adherida.
3. Mapear el SANNA a su campo propio del layout.
4. Confirmar con `qdoora-erp-nomina-expert` **qué campos exactos** corresponden a cada monto antes de tocar
   el layout.

### Criterio de aceptación

Una empresa adherida al ISL con tasa adicional 0% genera un archivo Previred con cotización Ley 16.744
distinta de cero, coincidente con `rem_liquidaciones.mutual_empleador` de esa liquidación.

### Contexto de la decisión

La regla aplicada en la liquidación (definida por el usuario el 2026-08-24) separa los dos aportes:
**Ley 16.744 = (tasa_base + tasa adicional por riesgo)** y **Ley 21.010 (SANNA) = tasa sanna**, ambos
sobre la renta imponible topada en el tope AFP y de cargo del empleador. `tasa_base` y `sanna` se leen
de `global_lists` (`type=MUTUAL`, `key`, `period`), visibles en `/general/parameter/social-entities`;
la tasa adicional por riesgo la fija la Superintendencia por empresa y vive en el `config` de la feature
MUTUAL, no en parámetros globales.

## 7. Informar los aportes APVC en el archivo Previred

**Estado**: pendiente · **Detectado**: 2026-08-24 (implementación del APVC en la liquidación)
**Capa**: backend (`qdoora-api/app/Services/Nomina/PreviredFieldMapperService.php`) · **Esfuerzo**: S · **Criticidad**: ALTA
**Hacer junto con los ítems 4 y 6** (CCAF y mutual en Previred): mismo archivo, mismo tipo de cambio.

### Problema

`PreviredFieldMapperService::getApvcData()` deriva los montos de APVC recorriendo las novedades de la
liquidación, y hoy **siempre informa 0 en ambos aportes**. Tres causas independientes, todas verificadas:

**a) El filtro por institución nunca matchea.** El método filtra
`fn($n) => $n->concept->institution_party_id == $apvcThirdCompanyId`. La columna
`rem_payroll_earnings_discounts.institution_party_id` existe pero está en **NULL en todos los conceptos**
(0 filas con valor en la base). Ninguna novedad pasa el filtro, así que ambos montos salen 0 aunque el
trabajador tenga APVC pactado.

**b) El aporte del empleador ya no es novedad.** El método lo busca entre las novedades cuyo `concept->key`
contiene `'EMP'`. Desde la implementación del APVC en la liquidación, `APVC_EMPLEADOR` está en
`HaberDescuento::APORTE_EMPLEADOR_KEYS` y `syncMovimientosFicha()` lo **omite a propósito**: no puede ser
novedad porque `TipoHaberDescuento` no tiene un caso para aportes patronales y distorsionaría el líquido.
El monto vive ahora en `rem_liquidaciones.apvc_empleador`.

**c) `forma_pago` siempre viaja vacío.** El método lee `$config['forma_pago']`, pero ese campo **no existe
en el `schema_definition`** de la feature APVC. `UpdateNominaFeatureConfig` arma sus reglas recorriendo el
schema y el service persiste solo lo validado, así que la clave nunca llega al config.

### Cambio propuesto

1. Reemplazar el recorrido de novedades por la lectura directa de `liquidacion->apvc_trabajador` y
   `liquidacion->apvc_empleador`, ya calculados y topados. Resuelve (a) y (b) de una vez y elimina la
   dependencia de `institution_party_id`.
2. Tomar la institución de `liquidacion->apvc_third_company_id` (snapshot del período) en vez de releer
   el config actual de la empresa.
3. Decidir qué hacer con `forma_pago`: agregarlo al `schema_definition` de la feature APVC y a la UI de
   `/nomina/settings`, o quitar la lectura si el layout no lo exige.
4. Confirmar con `qdoora-erp-nomina-expert` **qué campos exactos** del layout corresponden a cada monto.

### Criterio de aceptación

Un trabajador con APVC pactado en su ficha (aporte propio y aporte del empleador) genera un archivo
Previred con ambos montos distintos de cero, coincidentes con `apvc_trabajador` y `apvc_empleador` de
su liquidación.

### Contexto de la decisión

La regla aplicada en la liquidación (definida por el usuario el 2026-08-24): los montos APVC **no salen
de una tasa global** —no existen parámetros APV/APVC en `global_lists`— sino de lo pactado por empleado
en Movimientos Programados de su ficha. El aporte del trabajador es descuento y **sí afecta el líquido**,
topado en `tope_apv` (50 UF); el del empleador es costo de la empresa y no lo afecta.

### Deuda relacionada

`institution_party_id` está sin poblar en todo el sistema. Si algún otro flujo depende de esa columna
para vincular conceptos con instituciones, hoy también está roto en silencio. Vale revisarlo al tomar
este ítem.

## 8. Exponer la Actividad Económica del SII (`<Acteco>`) en el alta/edición de empresa

**Estado**: pendiente · **Detectado**: 2026-08-25 (certificación SII, empresa 1)
**Capa**: full-stack (`qdoora-api` + `fuse-starter`) · **Esfuerzo**: M · **Criticidad**: ALTA

### Problema

El código de actividad económica del SII es **obligatorio en el DTE**: el Formato DTE v2.5 (pág. 17)
marca `<Acteco>` con obligatoriedad `1` para los diez tipos de documento, y valida que el código esté
*"registrado en el SII"*. Sin él, cualquier factura es rechazada.

La funcionalidad está a medio construir desde 2024 y quedó inerte:

- `core_economic_activities_sii` se crea en `2024_09_24_164700_create_table_company.php` pero **nunca
  se poblaba** (0 registros). A diferencia de `core_company_types` o `core_tax_regimes`, que sí insertan
  sus datos inline en esa misma migración.
- **No hay endpoint** que liste el catálogo.
- **No hay campo en el formulario**: `fuse-starter/src/app/modules/admin/general/company/create/create.component.ts`
  (línea ~431) envía `economic_activity_sii_id: null` **hardcodeado**.
- `EconomicActivitySii::$fillable` no incluía `code`, así que el código no era asignable en masa.

Consecuencia: **ninguna empresa creada por la UI puede emitir DTE**, porque nace sin actividad económica
y no hay forma de asignársela salvo por consola.

### Ya resuelto (2026-08-25)

- `EconomicActivitySiiSeeder` + `database/seeders/csv/economic_activities_sii.csv`, idempotente por
  código y registrado en `DataSyncCommand`.
- `code` agregado a `$fillable` de `EconomicActivitySii`.
- Empresa 1 asignada a la 620900 por consola, vía `CompanyService::actualizaEmpresa()`.

### Cambio propuesto

1. **Completar el catálogo**: el CSV trae hoy **una sola actividad** (620900), la única verificable
   contra el documento del SII del contribuyente. Falta cargar la nómina oficial completa del SII.
   Los códigos **no se pueden inventar**: el SII los valida contra su registro. Reemplazar el CSV basta,
   el seeder no cambia.
2. **Endpoint** de catálogo (`GET /economic-activities`), consultable al crear/editar empresa.
3. **Select en el formulario de empresa** (`fuse-starter`), reemplazando el `null` hardcodeado.
4. **Prellenar el giro** desde la actividad elegida, dejándolo **editable**: `<GiroEmis>` es glosa libre
   de 80 ALFA *sin validación*, el SII permite informar solo el giro de la transacción, y el Set de
   Pruebas exige explícitamente no abreviar giros. Son dos campos distintos, no uno.

### Decisión abierta

El SII admite **hasta 4 códigos `<Acteco>`** por documento, pero `core_companies.economic_activity_sii_id`
es una FK **única**. Para certificar alcanza con una; hay que decidir si se soporta el caso de empresas
que facturan por varios giros antes de que aparezca en producción.

### Gotcha al tocar esto

`CompanyService::actualizaEmpresa()` **sobrescribe todos los campos** con `$data[...] ?? null`: un payload
parcial borra silenciosamente giro, dirección, comuna y el resto. Siempre enviar el registro completo.
`logo` es la excepción: si la clave viene en `null`, **borra el archivo en S3** — omitirla para no tocarlo.

## 9. Mostrar el ambiente SII en la notificación de "Probar conexión"

**Estado**: pendiente · **Verificado**: 2026-09-15
**Capa**: frontend (`fuse-starter/src/app/modules/admin/billing/setting/setting.component.ts`) · **Esfuerzo**: S · **Criticidad**: BAJA

> La consulta de estado DTE ya está cubierta: `DteStatusService` (SOAP `QueryEstUp` / `QueryEstDte`), rutas
> `GET /dte/status/{track_id}` y `/dte-envios/{envio_id}/items/{item_id}/document-status`, y `SiiApi.dteStatus()`
> en el frontend. La URL `DTEauth?3` es el formulario web manual del SII, no una API — no se integra.

### Problema

Al presionar "Probar conexión SII", `CertificateController` responde:

```json
{
    "data": { "connected": true, "environment": "certificacion" },
    "status": 200,
    "message": "Conexión con el SII establecida correctamente.",
    "errors": []
}
```

`testConnection()` ya notifica con `NotificationService`, pero **descarta la respuesta**: usa un texto fijo y no
informa el ambiente activo (`next: () => this._notification.success('Conexión con el SII establecida correctamente.')`).

### Cambio propuesto

Usar `response.message` y agregar `response.data.environment` (`certificacion`/`produccion`) al texto de la
notificación, para que el usuario sepa contra qué ambiente se validó la conexión.

## 10. Referencia: Tutorial Proceso de Certificación SII ("Certificador")

**Estado**: pendiente
**Capa**: documentación · **Esfuerzo**: S · **Criticidad**: BAJA

### Link: https://www.youtube.com/watch?v=JXktFGtLrJ8

Tutorial que utiliza el programa "Certificador" y que muestra el proceso de certificación de facturas electrónicas para el SII. 
Para mas información visita nuestro sitio https://www.simpleapi.cl

Manual de Certificación 🚀

En SII 🏣

Realizar la postulación
Inscríbase aquí / Postulación: https://maullin.sii.cl/cvc_cgi/dte/pe_ingrut

Descargar set de pruebas:
Para boletas: https://www4.sii.cl/certBolElectDteInternet/?SET=1
Para facturas y otros documentos: https://maullin.sii.cl/cvc_cgi/dte/pe_generar

Verificar que el usuario tenga permisos:
Menú Postulantes / Ambiente de cert / Actualización de datos empresa / Mantención de usuarios: https://maullin.sii.cl/cvc_cgi/dte/eu_enrola_usuarios

Descargar folios y guardar: (Certificador\bin\Debug\out\caf)
Ambiente de certificación y prueba / Timbraje / Solicitar timbraje: https://maullin.sii.cl/cvc_cgi/dte/of_solicita_folios

Configurar los datos de la empresa:
Menú postulante / Ambiente certificación / Ayuda / Instructivo técnico / Datos del contribuyente para la construcción del DTE: https://maullin.sii.cl/cvc_cgi/dte/pe_construccion_dte

Verificar fecha de resolución :
Menú postulante / Ambiente certificación / Actualizar datos empresa: https://maullin.sii.cl/cvc_cgi/dte/ad_empresa1

Consulta Estado de envío ⚠️ (Utilitario)
Ambiente de certificación y envío de DTE y libros / consulta de estado de un envío: https://maullin.sii.cl/cgi_dte/UPL/DTEauth?3

En Certificador 💻
Sistema facturación de mercado / Menú postulante / ambiente certificación y prueba

Paso 1️⃣ 🚩 Generar documentos según set de pruebas:

Set básico afecto (rellenar con set de prueba)
Libro compras (llenar con datos de set de prueba)
Libro ventas (se envía SetBasico. Si desea usar un Folio de Notificación diferente al predefinido, debe hacerlo antes de cargar el archivo EnvioDTE (XML))

Declarar avance: https://maullin.sii.cl/cvc_cgi/dte/pe_avance1

Paso 2️⃣ 🚩 Simulación de documentos

Factura electrónica
Nota de Crédito
Nota de Débito

Verificar que los nuevos documentos generados en esta etapa, no tengan los mismos folios previamente asignados en el paso 1.
Declarar avance: https://maullin.sii.cl/cvc_cgi/dte/pe_avance1

Paso 3️⃣ 🚩 Etapa de intercambio

Bajar archivo xml (EnvioDTE.xml): https://www4.sii.cl/pfeInternet/#menu

Generar documentos de intercambiador y seleccionar el archivo
Subir los 3 archivos xml generados

Paso 4️⃣ 🚩 Upload muestras impresas

Opción postulante / Upload de Muestras Impresas: https://www4.sii.cl/pdfdteInternet/

-----
Declaración de cumplimiento de requisitos: https://maullin.sii.cl/cvc_cgi/dte/pe_avance7

Nª de resolucion es siempre 0 para certificacion.

## 11. Estrechar `allowed_class_codes` de HONO/HONE/GADE/GADX a solo `GANANCIA`

**Estado**: diferido (no bloqueante) · **Verificado**: 2026-09-15
**Capa**: backend (migración) · **Esfuerzo**: S · **Criticidad**: BAJA

> El catastro de hallazgos amarrados al dígito 1..5 (`qdoora-references/Otros/catastro_tipos_plan_cuentas.md`)
> quedó **cerrado**: Fases 1, 2 y 3 ejecutadas el 2026-09-14/15 (`cont_type_classes`, `Tipo.type_class_code`,
> `allowed_class_codes`, `AccountPlanTypeClassMap`, importador por columna "Clase Cuenta", Portal Cliente por
> `type_class_code`). Este es el único seguimiento que dejó abierto.

### Problema

`2026_09_15_100000_replace_allowed_type_codes_with_allowed_class_codes.php` tradujo el `['3','4']` histórico de
HONO/HONE/GADE/GADX a `['PATRIMONIO','GANANCIA']` sin estrecharlo, porque hay planes reales que ubican esos
honorarios/gastos de despacho bajo Patrimonio (ver `AccountPlanImport_SiglaMapping.md`, nota HONO/HONE/GADE/GADX).

### Cambio propuesto

Decidir con `qdoora-erp-accounting-expert` si esas cuatro cuentas maestras deben admitir solo `GANANCIA`; si es así,
nueva migración que actualice `cont_account_categories.allowed_class_codes` y revisar que ningún plan importado
en QA las tenga asignadas bajo un Tipo Patrimonio antes de aplicarla.

## 12. Tesorería: filtrar consignatarios por cuenta CLIENTE_NACIONAL en Provisión de fondos

**Estado**: pendiente (se retoma tras cerrar "Cancelación de facturas") · **Detectado**: 2026-10-08
**Capa**: full-stack (`qdoora-api` Tesorería + `fuse-starter` `common-update-pago-cobro`) · **Esfuerzo**: S · **Criticidad**: MEDIA

### Problema

En Provisión de fondos el consignatario es el auxiliar del asiento, pero la lista de consignatarios
(`TreasuryDispatchService::listConsignees`, tabla `aduana_agent_consignees`) **no se cruza con los auxiliares de
Tesorería**. Aparece cualquier consignatario con `third_company_id`, aunque ese tercero no tenga una cuenta
`CLIENTE_NACIONAL`; `VoucherService` rechazaría después el asiento.

### Cómo funciona hoy

- `GET treasury/auxiliaries` (`TreasuryService::getListaAuxiliares`) entrega `{id, rut, full_name, email,
  cuentas[{account_id, type, category}], is_disbursement}`; la ruta lo carga una vez como `entities`.
- `search-documents` filtra el selector de auxiliar por `cuentas[].account_id` (`filterEntitiesByAccount`).
- `manual-application` pide `getConsignees()` (`{id, auxiliary_id, name, rut}`) solo si el despacho no existe o no
  tiene consignatario.

### Cambio propuesto

1. Pasar `entities` a `manual-application` y dejar solo los consignatarios cuyo `auxiliary_id` coincida con un
   auxiliar que tenga una cuenta `CLIENTE_NACIONAL`.
2. Despacho encontrado cuyo consignatario no cumple: avisar y no permitir continuar.
3. Aplicar la misma regla en backend (`listConsignees` y `TreasuryFlowRules`); la validación real debe estar ahí.

### Decisión abierta

Filtrar por categoría `CLIENTE_NACIONAL` o por el `account_id` exacto de la cuenta elegida (más estricto: una
empresa con varias subcuentas de cliente no dejaría pasar consignatarios asociados a otra).

**Actualización 2026-10-08:** con la sincronización Consignatario ↔ Auxiliar (pendiente 14), `listConsignees` ya devuelve consignatarios vinculados y, con Aduana + Contabilidad, todo cliente (`CLIENTE_NACIONAL`) es también consignatario. El filtro de este pendiente sigue siendo necesario: un consignatario creado en Aduana **puede existir sin cuenta de cliente** (se exige recién al editarlo desde Auxiliares).

## 13. Tesorería: consultar si se pueden hacer ingresos/egresos de asientos sin documento

**Estado**: pendiente — **es una consulta a negocio/contabilidad, no una tarea de código aún** · **Detectado**: 2026-10-08
**Capa**: backend (`VoucherAccount::scopePendingForIncome`/`scopePendingForPayment`, `VoucherService::crearCuentaComprobante`) · **Esfuerzo**: M · **Criticidad**: MEDIA
**Preguntar a**: `qdoora-erp-accounting-expert` / responsable contable antes de tocar código.

### Pregunta abierta

¿Debe poder cobrarse (ingreso) o pagarse (egreso) desde Tesorería un asiento que **no tiene documento**, por ejemplo
una cuenta que trabaja con auxiliar (con RUT o de concepto) pero no con documentos, o un saldo inicial/ajuste cargado
con un comprobante manual?

### Hallazgo (verificado 2026-10-08, solo lectura de código)

Un comprobante manual con Debe en una cuenta de Tesorería (ej. 124 con RUT, 125 de concepto) **nunca aparece** en
`GET treasury/incomes/pending`, por dos causas:

1. **Exige documento.** `scopePendingForIncome` hace `join core_documents` por `document_id`; una línea sin
   documento queda excluida.
2. **`max_amount_application` queda en 0.** El scope exige `applied_amount < max_amount_application`. Ese campo solo lo
   llenan los procesos de centralización (ventas, compras, honorarios) vía `AccountingEntryService`
   (`max_amount`). El comprobante manual no lo envía (ni el `FormRequest` ni el frontend) y
   `VoucherService::crearCuentaComprobante` lo guarda como `0.00`.

Consecuencia: por la UI no hay forma de crear un pendiente de cobro/pago con un comprobante manual; solo la
centralización los genera. Para pruebas se ajustó por SQL (`max_amount_application = debit`, `document_id`,
`document_number`).

### Si la respuesta es "sí"

1. Que las líneas de un comprobante manual a una cuenta de Tesorería con auxiliar guarden
   `max_amount_application = |Debe − Haber|`.
2. Decidir si el documento pasa a ser opcional: cambiar el `join` por `leftJoin` y mostrar "No aplica" en la
   columna Documento. Revisar el efecto en Cancelación (selección por documento, `document_id`/`document_number` de la
   aplicación y del asiento de contrapartida).
3. Definir cómo se identifica la línea sin documento (id de línea del comprobante) y cómo evitar duplicados.
4. Ojo: cambia qué líneas se consideran pendientes. Validar con contabilidad y cubrir con tests de aislamiento
   por `company_id`.

### Si la respuesta es "no"

Documentarlo: las cuentas de Tesorería con auxiliar que no centralizan documento solo admiten Gasto directo, y los
saldos iniciales deben cargarse con documento y `max_amount_application`.

## 14. Auxiliares de empresa: roles (cliente, proveedor, emisor, empleado, consignatario, desembolso) inconsistentes

**Estado**: pendiente · **Detectado**: 2026-10-08 (lectura de código de `/general/catalogue/entity`; la UI no se pudo abrir en vivo)
**Capa**: full-stack (`qdoora-api` `ThirdCompanyService` + `fuse-starter` `formulario-entidad`) · **Esfuerzo**: M · **Criticidad**: MEDIA
**Relacionado**: pendiente 12 (consignatarios en Provisión de fondos) y `Otros/disenno-tesoreria.md` (flujo de ingreso por despacho).

### Cómo funciona hoy (contexto)

- Tabla `core_third_companies` (`company_id`, global scope `not_certification`). Los auxiliares globales
  (`is_standard = true`, enlazados a `global_entities.standard_entity_id`) se ocultan en el listado y no se editan
  ni eliminan desde la empresa.
- Tipo de auxiliar deducido: **con RUT/pasaporte** (`rut` + `identification_document_id` llenos) o **de concepto**
  (ambos vacíos). Con solo uno lleno no califica para ninguno (`esAuxiliarConRut` / `esAuxiliarConcepto`).
- Unicidad por empresa: `rut` + documento, o `full_name` si no hay RUT. El borrado está condicionado a que no existan
  asientos, ventas, compras, honorarios, tesorería ni liquidaciones (no hay `deleted_at` en la tabla).
- **Los roles no son columnas** (`es_cliente`, `es_proveedor`, etc. no están en `fillable`). Se deducen así:

| Rol | Fuente real | Toggle visible si |
|---|---|---|
| Cliente | Cuenta asociada (`cont_auxiliary_accounts`) con categoría maestra `CLIENTE_NACIONAL` | módulo contabilidad |
| Proveedor | Ídem `PROVEEDOR_NACIONAL` | módulo contabilidad |
| Emisor | Ídem `HONORARIO_POR_PAGAR` | módulo contabilidad |
| Empleado | `EmployeeProfile` y, con plan de cuentas, cuenta `REMUNERACIONES_POR_PAGAR` | módulo nómina |
| Consignatario | Fila en `aduana_agent_consignees` (`third_company_id`, `company_id`); categoría frontend `CLIENTE_NACIONAL` | módulo aduana |
| Desembolso | Cuenta con categoría `DESEMBOLSO` | aduana + contabilidad + plan de cuentas |

- Al activar un toggle el frontend agrega la cuenta maestra de esa categoría; si ninguna cuenta la tiene, obliga a
  elegir una cuenta libre (`getAccountsWithOutMasterAccount`). Un auxiliar admite una sola cuenta con prefijo
  `CLIENTE` y una con `PROVEEDOR` (`validateRestrictionsCategoryAccounts`). Si el documento no es RUT (`code` 03) se
  apagan todos los roles. Empleado no se quita desde el auxiliar (se hace en nómina).
- Consignatario y Empleado validan en backend que el módulo (`aduana` / `nomina`) esté activo en el plan.

### Problemas detectados

1. **El filtro por rol Emisor nunca devuelve resultados.** `ThirdCompanyService::getListaEntidad` usa
   `HONORARIOS_POR_PAGAR`; el código real es `HONORARIO_POR_PAGAR` (`AccountCategories`). Usar la constante.
2. **El filtro por rol no incluye Desembolso** (ni el selector `roles` de `entity/list/list.component.ts`).
3. **Empleado se evalúa distinto** en el filtro (solo categoría de la cuenta) y en la ficha (`EmployeeProfile` +
   categoría si hay plan).
4. **`es_consignatario` no viaja en el payload.** `getFormattedData` (`formulario-entidad.component.ts`) no lo envía,
   por lo que el diálogo no crea ni actualiza el consignatario. `crearEntidad` tiene además el `firstOrCreate`
   comentado; `actualizaEntidad` lo ejecuta solo con `company_id` y `third_company_id`.
5. **Verificar la migración de `aduana_agent_consignees`**: define `type` (enum) y `name` NOT NULL, y el
   `firstOrCreate` de (4) no los informa. Confirmar si una migración posterior los relajó; si no, falla al guardar.
6. **El filtro `is_consignee` es una consulta cruda** (`whereExists`) que ignora `deleted_at` (la tabla usa
   SoftDeletes) y `company_id`.
7. **`ThirdCompanyDetailResource` solo devuelve `es_empleado`.** Cliente, proveedor, emisor y desembolso se
   reconstruyen en el frontend cruzando cuentas con el plan; `ThirdCompany.is_disbursement` (TS) no lo llena ningún
   recurso revisado, y el listado (`AuxiliaryResource`) no devuelve roles.
8. **Existen dos categorías**: `DESEMBOLSO` (la del auxiliar) y `DESEMBOLSO_POR_PAGAR` (solo aduana, según
   `disenno-tesoreria.md`). Dejar explícito cuál usa cada flujo.

### Cambio propuesto

1. Corregir 1 a 4 y 6 (cambios chicos y de bajo riesgo). Validar 5 antes de tocar el consignatario.
2. Centralizar la lógica de "rol de un auxiliar" en un solo servicio (backend) y exponer los roles en detalle y
   listado, para que filtro, ficha y Tesorería usen la misma regla.
3. Tras eso, decidir el modelo: (a) mantener roles implícitos por cuenta maestra, (b) índice o vista que materialice
   roles por auxiliar, o (c) tabla `third_company_roles` (`company_id`, `third_company_id`, `role`, índices por FK).

### Decisión abierta

Si el rol debe seguir siendo una relación implícita con la cuenta maestra (útil para la imputación contable, caro de
filtrar) o pasar a una tabla explícita. Recomendación: corregir primero 1 a 4 y decidir con datos de rendimiento.

### Avance (2026-10-08)

Resuelto **para el rol consignatario** por `docs/implementations/2026-10-08-sincronizacion-consignatario-auxiliar.md`: ítems 4 (`es_consignatario` ahora viaja y persiste), 5 (`firstOrCreate` reemplazado por `ConsigneeAuxiliarySyncService`) y 6 (el filtro por rol ignora consignatarios eliminados y se acota por empresa y tipo). Siguen abiertos los ítems 1 a 3, 7 (parcial: el detalle ya informa `es_consignatario`; cliente, proveedor, emisor y desembolso siguen reconstruyéndose en el frontend) y 8, y la decisión de modelo (a/b/c) para el resto de los roles. Ver reglas en `BACKEND_RULES.md` ("ADUANA ↔ AUXILIARES — Rol Consignatario").

## 15. Comuna/municipio entre auxiliar y consignatario

**Estado**: pendiente (retomar al cerrar la sincronización del rol consignatario) · **Detectado**: 2026-10-08
**Capa**: datos (`core_comunas` ↔ `aduana_anexo51_municipality`) · **Esfuerzo**: M · **Criticidad**: MEDIA

### Problema

La sincronización Consignatario ↔ Auxiliar **no** copia comuna: el auxiliar usa `core_comunas` y el consignatario `aduana_anexo51_municipality`, y no existe una clave común confiable. Un auxiliar creado desde Aduana queda con `comuna_id = null`; un consignatario creado desde el auxiliar queda con `municipality_id = null` (el formulario de Aduana lo exige al editar).

### Antecedentes (verificado sobre los CSV de siembra, 2026-10-08)

- `ComunaSeeder` **no carga la columna `CODE`**: las comunas de Chile quedan sin código. Coincidencia por `code` con Anexo51 (CUT, ej. `05804`): 4 de 346.
- `core_comunas` es un catálogo mundial (48.044 filas); Chile tiene solo **204 comunas** contra 346 municipios Anexo51 (faltan casi todas las del Gran Santiago).
- Por nombre normalizado y restringido a Chile: 151 coinciden de forma única, 22 son ambiguas (nombre repetido, ej. Santiago) y 173 no tienen contraparte. Erratas en core: `Villarica`, `Paiguano`, `Punitaci`, `Concon`, `Llaillay`, `Putaendeo`, `Aisen`, `Cabo de Horno`.
- No verificado sobre una base real.

### Cambio propuesto

Cargar el catálogo oficial de comunas de Chile en `core_comunas` con su código CUT (afecta facturación y empresas: validar con `qdoora-erp-electronic-invoicing-expert`), y mapear por código en lugar de por nombre. Alternativa: columna `core_comunas.aduana_municipality_id` poblada por un seeder idempotente (nombre normalizado + excepciones).

## 16. Exigir la cuenta CLIENTE_NACIONAL del consignatario antes de conciliar o contabilizar un despacho (DIN/DUS)

**Estado**: pendiente · **Detectado**: 2026-10-08 · **Capa**: backend (contabilización de despachos) · **Esfuerzo**: M · **Criticidad**: MEDIA

> **Actualización 2026-11-09:** la decisión cambió. Todo alta o vínculo de consignatario asignará `CLIENTE_NACIONAL` automáticamente (regla transversal, ver §30 y el diseño de la importación masiva de consignatarios). Con eso, lo de abajo queda como validación de respaldo al conciliar o contabilizar.

Crear un consignatario en Aduana no le asigna la cuenta `CLIENTE_NACIONAL` (decisión del usuario): hoy solo se exige al editar el auxiliar desde Auxiliares (con Aduana + Contabilidad + plan de cuentas). Debe exigirse, como mínimo, antes de conciliar o contabilizar un despacho.

Nota: en el DUS el consignatario solo guarda `consignee_name` (sin RUT), por lo que `TreasuryDispatchService::resolveDispatch` no puede resolver su auxiliar; hoy solo resuelve DIN.

## 17. Auditar `authorize()` de los FormRequest de Aduana

**Estado**: pendiente · **Detectado**: 2026-10-08 (revisión de cumplimiento) · **Capa**: backend/seguridad · **Esfuerzo**: S · **Criticidad**: ALTA

`StoreConsigneeRequest` y `UpdateConsigneeRequest` devolvían `authorize(): true` y permitían crear/editar en otra empresa (corregido). Quedan con el mismo patrón `Agent/Carrier/StoreCarrierRequest`, `Agent/Carrier/UpdateCarrierRequest` y `Context/GetContextRequest`. Cambiar a `AuthorizesClientRequests::authorizeCompany((int) $this->route('company_id'))` y agregar tests de aislamiento entre empresas (patrón de `ConsigneeEndpointSyncTest`). Revisar también que los tests de Aduana usen la fixture `SetsUpAduanaAccess` (SUBSCRIBER_ROLE).

## 18. Purga de datos personales en filas eliminadas de consignatarios (Ley 21.719)

**Estado**: pendiente · **Detectado**: 2026-10-08 · **Capa**: datos/cumplimiento · **Esfuerzo**: M · **Criticidad**: BAJA

Eliminar un auxiliar hace soft delete de su consignatario (`aduana_agent_consignees.deleted_at`) y deja nombre, RUT y dirección en esa fila; los despachos conservan además su copia. Definir con `ley-21719-datos-personales` el plazo de retención y una política de purga/anonimización de filas eliminadas, y qué copias (despachos) deben conservarse por obligación aduanera.

## 19. Tesorería: condiciones para ofrecer "Cancelación de facturas / Pago de documentos"

**Estado**: pendiente — **requiere validar con un analista (negocio/contabilidad) antes de implementar** · **Detectado**: 2026-10-10
**Capa**: full-stack (`fuse-starter` `treasury-flow.ts` + `qdoora-api` `TreasuryService` / `TreasuryFlowRules`) · **Esfuerzo**: M · **Criticidad**: MEDIA
**Preguntar a**: `qdoora-erp-accounting-expert` / responsable contable. Diseño base: `Otros/disenno-tesoreria.md`.

### Regla planteada por el usuario

La Cancelación de facturas (ingreso) y el Pago de documentos (egreso) solo deben ofrecerse si la cuenta contrapartida cumple **las dos** condiciones a la vez:

1. Trabaja con **auxiliar con RUT/pasaporte**.
2. Tiene **cuenta maestra** cuya categoría tiene **documentos asociados**.

**Requisito: las categorías deben ser dinámicas.** Si se agrega o quita una asociación categoría ↔ documento, Tesorería debe reflejarlo sin tocar código. Hoy ya es así en el frontend (`hasDocuments` sale de `searchDocumentsByMasterAccountCode`) y en el backend (`document_ids` de la categoría); no introducir listas fijas de categorías ni de documentos al implementar.

### Hallazgo (verificado 2026-10-10, solo lectura de código)

El sistema **no exige** esa condición. `resolveTreasuryFlow` (`treasury-flow.ts`) ofrece `CANCELACION` en todo caso salvo los cuatro siguientes, sin mirar auxiliar con RUT ni documentos:

- Ingreso, cliente con despacho: `CANCELACION` + `PROVISION`.
- Ingreso, otra cuenta con despacho: `MANUAL` (no ofrece Cancelación).
- Egreso, cliente con despacho: `DEVOLUCION` + `MANUAL` (no ofrece Cancelación).
- Egreso, desembolso: `DESEMBOLSO` (no ofrece Cancelación).

| Caso (ingreso y egreso) | Hoy ofrece | ¿Cumple la regla? |
|---|---|---|
| Cliente sin despacho (la maestra fuerza auxiliar con RUT y tiene documentos) | Cancelación | Sí, pero solo por convención de la configuración |
| Sin maestra y sin auxiliar | Cancelación + Directo | No: sobra Cancelación |
| Sin maestra, auxiliar con RUT | Cancelación | No: no hay documentos |
| Auxiliar de concepto | Cancelación | No: no es RUT ni hay documentos |
| Con maestra sin documentos (ej. `RETE_2DA_CATEGORIA`) | Cancelación + Directo | No |
| Egreso, `DESEMBOLSO_POR_PAGAR` | Cancelación | **No verificado**: depende de si su maestra tiene documentos asociados |

Otros hechos relevantes:

- **El backend no valida los atributos de la cuenta en la cancelación.** `TreasuryService::applyAndGenerate` (rama de cancelación) solo valida el movimiento pendiente (existe, no saldado, signo correcto, monto ≤ saldo, tiene auxiliar). La regla, si se adopta, hoy solo podría vivir en pantalla; la validación real debe estar también en backend (`TreasuryFlowRules`).
- **Specs que encodan lo contrario** (`treasury-flow.spec.ts`): auxiliar solo con RUT → `['CANCELACION']`; auxiliar de concepto → `['CANCELACION']`; sin auxiliar ni documentos → `['CANCELACION','DIRECTO']`; maestra sin documentos → `['CANCELACION','DIRECTO']`. Habría que reescribirlos.
- **Diseño**: `disenno-tesoreria.md` (caso "Caso contrario / Pago de factura") dice "Si `CUENTA_TRABAJA_CON_AUXILIAR` se selecciona. Si `CUENTA_TRABAJA_CON_DOCUMENTOS` se selecciona", que se lee como condiciones independientes, no como las dos obligatorias. Habría que actualizarlo.
- **`DIRECTO` exige lo contrario**: solo cuentas sin auxiliar, sin despacho y sin documentos.

### Decisión abierta (bloquea la implementación)

Con la regla estricta, estas combinaciones quedan **sin ninguna operación disponible** (no cumplen Cancelación ni Directo):

- Auxiliar con RUT sin documentos.
- Auxiliar de concepto.
- Documentos sin auxiliar con RUT.

Opciones a validar con el analista:

1. Dejarlas sin modos, con un mensaje del tipo "esta cuenta no admite operaciones en Tesorería".
2. Permitir Aplicación manual (solo monto) cuando tienen auxiliar o documentos, pidiendo el auxiliar.
3. Otra regla definida por contabilidad.

Confirmar también si la maestra `DESEMBOLSO_POR_PAGAR` debe tener documentos asociados: si no los tiene, la regla estricta la bloquearía, y el diseño dice que ese caso busca documentos pendientes de pago.

### Cambio propuesto (una vez decidido)

1. Ajustar `resolveTreasuryFlow` para exigir auxiliar con RUT (`wk_auxiliary_rut`) y `hasDocuments` al ofrecer `CANCELACION`, y definir el modo (o mensaje) de las combinaciones sin salida.
2. Replicar la regla en backend (`TreasuryFlowRules` / `applyAndGenerate`) con mensajes en español, y tests de aislamiento por `company_id`.
3. Reescribir los specs de `treasury-flow.spec.ts` y actualizar `disenno-tesoreria.md`.

### Contexto relacionado (ya aplicado el 2026-10-09/10)

- El select de auxiliar en Cancelación solo se muestra si la cuenta trabaja con auxiliar, y una cuenta sin auxiliar ni documentos parte en `DIRECTO` (`defaultMode`).
- Para la maestra `DESEMBOLSO_POR_PAGAR` el selector lista todos los auxiliares con rol desembolso, sin exigir su asociación a esa cuenta. Es solo un filtro de búsqueda: `assertAuxiliaryMatchesAccount` se aplica a aplicaciones manuales, y esa cuenta rechaza la aplicación manual.

---

## 20. Conciliación bancaria: regla del saldo bancario ante el futuro cierre de ejercicio

**Estado**: decisión abierta (parcial) · **Detectado**: 2026-10-15 (análisis de la guía de conciliación bancaria vs QdoorA, pregunta P14)
**Capa**: backend (`BankLedgerService`, futuro cierre de ejercicio) · **Esfuerzo**: S · **Criticidad**: MEDIA
**Requiere**: definirlo junto con el diseño del cierre de ejercicio.

### Ya resuelto (2026-10-15)

El saldo inicial del banco viene del **comprobante de apertura**: un comprobante manual (`voucher_type = CC`) con `type = APERTURA`. El diseño de la conciliación por corte (`docs/designs/2026-10-15-conciliacion-bancaria.md`) excluye esas líneas del universo de cruce, sin sacarlas del saldo contable, y las usa como eslabón 0 de la cadena de cortes.

### Decisión abierta

Hoy no existe lógica de cierre ni de apertura automática de ejercicio (`CR`/`AP` solo existen en `VoucherType`). `BankLedgerService::ledgerBalance()` acumula `debit - credit` desde `2000-01-01`, lo que es correcto mientras nada cierre ni reabra cuentas de balance. Si el futuro cierre de ejercicio cierra y reabre cuentas de balance (incluido el banco), el saldo acumulado del banco quedaría duplicado.

### Cambio propuesto (una vez decidido)

Al diseñar el cierre de ejercicio, dejar escrito uno de estos dos caminos: el cierre no toca cuentas de balance, o el saldo bancario acumulado ignora el par cierre/apertura y se calcula desde la última apertura.

---

## 21. Rotar los secretos expuestos de QA y exigir su rotación cada 2 meses

**Estado**: pendiente · **Detectado**: 2026-10-20 (endurecimiento de seguridad del EC2 compartido)
**Capa**: infraestructura (Secrets Manager `qdoora/chile/qa/api`, `.env.qa` del EC2) · **Esfuerzo**: M · **Criticidad**: ALTA
**Requiere**: `qdoora-despliegue` y `qdoora-security-iam-expert`. Los comandos los ejecuta el usuario: nunca se autoejecutan.

### Problema

Se compararon los hashes SHA-256 de los valores actuales con los del historial de git de `backend_app_cl` (`.env.dev/.local/.prod/.qa`, versionados hasta 2026-01-20), sin mostrar valores. Coinciden, o sea **están expuestos**: `APP_KEY`, `JWT_SECRET`, `DB_USERNAME`/`DB_PASSWORD` (en el secreto y en `.env.qa`), `BC_USER`/`BC_PASS` y `PUSHER_APP_ID`. `PUSHER_APP_KEY` y `PUSHER_APP_SECRET` ya son distintos. También quedaron en un chat `QDOORA_ADMIN_API_KEY`, `THOMSON_COMEX_TOKEN` (vencido el 2026-09-11) y una contraseña antigua de la BD. Una contraseña de BD del historial era la palabra de diccionario "password".

### Cambio propuesto

1. Rotar una vez (el `APP_KEY` queda fuera de este paso; ver más abajo):

| Secreto | Dónde vive | Cómo se rota | Efecto |
|---|---|---|---|
| `JWT_SECRET` | Secreto | Valor aleatorio nuevo (`openssl rand -base64 48`) | Todos vuelven a iniciar sesión |
| `DB_USERNAME`/`DB_PASSWORD` | Secreto y `.env.qa` | `ALTER ROLE` en `postgres-qa` y luego actualizar ambos lugares (`POSTGRES_PASSWORD` solo aplica al crear el volumen) | `up -d --force-recreate qdoora-api queue-worker scheduler` |
| `BC_USER`/`BC_PASS` | Secreto | Cambiar la contraseña en el portal del Banco Central (API SIE) | Ninguno |
| `PUSHER_APP_ID` | Secreto | Crear una app nueva en Pusher si se usa en QA | Actualizar también `PUSHER_APP_KEY`/`SECRET` |
| `MAILERSEND_API_KEY` | Secreto | No está expuesta; entra en la rotación periódica | Ninguno |
| `QDOORA_ADMIN_API_KEY` | `.env.qa` | Valor aleatorio nuevo. Hoy ninguna ruta usa `admin.apikey` | Ninguno |
| `THOMSON_COMEX_TOKEN` | `.env.qa` | Pedir un token nuevo al proveedor | Actualizar `THOMSON_COMEX_EXPIRES_AT` |

Después de cambiar el secreto: `up -d --force-recreate qdoora-api queue-worker scheduler` (los secretos se cachean al arrancar).

2. **Agente de rotación cada 2 meses.** Una rutina programada de Claude Code (`/schedule`, cada 60 días) que:
   - Lee con un rol de solo lectura (`secretsmanager:DescribeSecret` y `ListSecrets`, **sin** `GetSecretValue`) la fecha `LastChangedDate` y los tags `rotated:<KEY>=AAAA-MM-DD` de `qdoora/chile/*/api`.
   - Lista los secretos de la tabla del punto 1 con más de 60 días (no incluye `APP_KEY`) y abre un issue en `backend_app_cl` con la lista de pasos.
   - Nunca rota ni lee valores: solo exige el cambio. Quien rota actualiza el tag `rotated:<KEY>`.
   - Para `DB_PASSWORD`, preferir a futuro la rotación nativa de Secrets Manager con Lambda, cuando la BD salga del contenedor (RDS en producción).

3. **`APP_KEY` para producción (durable, sin rotación periódica).**
   - Se genera una sola vez en la instalación (`php artisan key:generate --show`) y va solo a `qdoora/chile/prod/api`, cifrado con una **llave KMS propia** (no `aws/secretsmanager`). La key policy permite `kms:Decrypt` solo al rol de la tarea ECS de producción. Nunca va en `.env`, git, chat ni logs.
   - No se rota por calendario porque cifra datos persistentes: `Certificate.certificate_password_encrypted`, `ExternalSystem` (`username`, `password`, `api_key`) y `GlobalSystemParameter` con `is_encrypted`. Solo se rota ante un incidente: llave nueva, la anterior en `APP_PREVIOUS_KEYS`, un comando artisan que vuelve a cifrar esos campos y, al terminar, quitar la anterior.
   - Mejora recomendada: separar esos campos del `APP_KEY` usando **cifrado de sobre con KMS** (un Encrypter propio con data keys de KMS). La llave maestra nunca sale de KMS y rota sola cada año, y el `APP_KEY` queda solo para cookies y firmas, por lo que se puede rotar sin tocar datos.
   - El `APP_KEY` de QA también está expuesto: si QA guarda certificados SII reales, sus contraseñas se pueden descifrar con esa llave más acceso a la BD.

4. Correcciones de código relacionadas: `AdminApiKeyMiddleware` debe comparar con `hash_equals()` (hoy usa `!==`, que es vulnerable a ataques de tiempo) y leer la llave desde `config()` en lugar de `env()`, porque `env()` deja de funcionar con `config:cache`.

### Criterio de aceptación

Repetir la comparación de hashes en el EC2 y que ningún secreto marque `EXPUESTO`. Además, la rutina de 60 días ya abrió su primer issue y todos los secretos tienen su tag `rotated:<KEY>`.

---

## 22. Cierre del endurecimiento de seguridad del EC2 compartido

**Estado**: pendiente · **Detectado**: 2026-10-20 (endurecimiento del EC2 `i-0ceea9ec1bca59eda`)
**Capa**: infraestructura AWS, GitHub y backend · **Esfuerzo**: M · **Criticidad**: MEDIA
**Requiere**: `qdoora-despliegue` y `qdoora-security-iam-expert`. Los cambios de IAM, SG y cuenta se ejecutan en **CloudShell con root**: el rol del EC2 ya no administra.

### Ya aplicado (2026-10-19/20)

- SG `sg-0f694298398eab664`: 5432 cerrado (se quitó la IP externa de `pg_hba.conf` del PG14 del host). SSH 22 solo desde `18.237.140.160/29` (EC2 Instance Connect). 4208 (Gregorio) y 4209 (Nutrición) solo desde el SG del ALB `sg-0480b37b4e6611eca`. SSH con `PermitRootLogin no`.
- Rol `qdoora-role-node` reducido a `AmazonSSMManagedInstanceCore`, `AmazonEC2ContainerRegistryReadOnly`, `QdooraQAS3Policy` y `S3AccessLaravelApi`. Se quitaron `AdministratorAccess`, `AmazonS3FullAccess`, las 2 políticas de EKS y la de CodeDeploy, y se deshabilitó el agente de CodeDeploy.
- Llaves: se eliminó el usuario `qdoora-chile-qa`, se borró la llave …7HUM del `.env.prod` de Colombia y se creó la …24KY para `codecommit-franco`.
- Dumps de `/tmp` borrados; permisos `600` en los `.env` y en los respaldos de Gregorio.
- Detección: CloudTrail `qdoora-trail` (multirregión, bucket `qdoora-cloudtrail-310734905914`, 365 días); GuardDuty con avisos de severidad >= 4 a SNS `qdoora-alertas-seguridad` (correo); `scanOnPush` en los 7 repos ECR; presupuesto mensual con alerta al 80%. Root tiene MFA.
- Inventario de solo lectura reutilizable: `qdoora-api/ops/security-inventory.sh` (sin commitear).

### Cambio propuesto

**Con fecha**
1. **~2026-10-27:** desactivar y borrar la llave **…RBOX** de `codecommit-franco`, que está en el historial de git (`InstalacionQA.md`, ramas `dev-temporal` y `aduana-nano`).
2. **~2026-11-19:** termina la prueba gratis de GuardDuty. Revisar en su consola el costo estimado y decidir si se mantiene.

**Cuenta y accesos**

3. Crear un usuario administrador con MFA (o IAM Identity Center) para el trabajo diario y dejar root solo para emergencias.
4. Colombia: 4200 y 4202 siguen abiertos a `0.0.0.0/0`. Llevarlos detrás del ALB con dominio y aceptar solo desde el SG del ALB, como el 4201.
5. Al volver Colombia a producción: usar el rol de la instancia (o uno propio), nunca llaves en `.env`, y agregar una política solo para `co-qdoora-production-disk`.
6. Cuando `agente-gregorio` entre en funcionamiento, crear `GregorioS3Policy` (`ListBucket` sobre `gregorio-disk` y `Get/Put/DeleteObject` sobre `gregorio-disk/*`) y adjuntarla al rol. Si el agente corre fuera del EC2, adjuntarla a su propio rol. `qdoora-latam-disk` es de desarrollo y **no** va en el rol.
7. Evaluar el bloqueo de IMDS para los contenedores que no usan AWS (Nutrición): todos comparten el rol con hop limit 2. El aislamiento real por app llega con ECS (un rol por tarea).

**Código y repositorios**

8. `AdminApiKeyMiddleware`: comparar con `hash_equals()` (hoy usa `!==`) y leer la llave desde `config()` en lugar de `env()`.
9. Agregar `gitleaks` como check de los PR en los 3 repos. En el plan Free de GitHub, el secret scanning no aplica a repos privados.
10. Commitear `qdoora-api/ops/security-inventory.sh`.
11. Borrar `deploy/qdoora_qa.dump` del Mac del usuario y los dumps viejos (`/home/ubuntu/qdoora-colombia/backup-15092023.sql`).

### Gotchas

- Revocar una regla `0.0.0.0/0` corta al instante las conexiones abiertas (AWS no las mantiene). Si es la regla de SSH, se corta la sesión.
- CloudShell: pegar comandos de una sola línea y sin variables (la primera línea de un pegado múltiple se puede perder) y poner entre comillas simples todo texto con `!`.
- Access Advisor del rol va con horas de retraso. Para saber qué usa el rol, mejor `aws cloudtrail lookup-events --lookup-attributes AttributeKey=Username,AttributeValue=i-0ceea9ec1bca59eda`. Las lecturas de S3 no aparecen ahí.

### Criterio de aceptación

Volver a ejecutar `security-inventory.sh`: solo el 22 queda abierto a una IP pública (el rango de Instance Connect), no queda ninguna llave AWS activa con más de 90 días ni escrita en disco, y los puntos 1 a 11 están cerrados.

---

## 23. Dashboard home: `companyId` fijo en 1 (ignora la empresa seleccionada)

**Contexto.** `fuse-starter/src/app/modules/admin/dashboards/home/home.component.ts` carga el dashboard con `const companyId = 1;` fijo, sin importar la empresa seleccionada del usuario. Detectado el 2026-10-21 al certificar el alta de usuarios de trabajo: el endpoint `GET /api/v1/company/1/dashboard` respondió 403 para un usuario sin acceso a esa empresa.

**Efecto.** Cualquier usuario cuya empresa seleccionada no sea la 1 recibe un 403 en esa llamada (el backend autoriza por empresa y hace bien su trabajo), y el dashboard queda sin datos. El aviso «Aún no tienes una empresa seleccionada» ya cubre el caso de usuarios sin empresa, pero no este.

**No se corrigió** porque no está claro si el dashboard «Enterprise» es un prototipo (usa un simulador de módulos activos, `activeModules`, y `userName` fijo en «Administrador»): usar la empresa real empezaría a mostrar datos reales sin revisarlos.

**A resolver.**

1. Confirmar con producto si el dashboard está en uso real o es un prototipo.
2. Si está en uso: tomar la empresa de `UserService.user$` (`user.company.id`), recargar el dashboard cuando el usuario cambie de empresa y quitar el valor fijo.
3. Revisar los datos que devuelve el endpoint para una empresa real (`metrics`, `charts`, `risks`, `pending_actions`) antes de exponerlos.
4. Cubrir con spec: el dashboard pide la empresa seleccionada y no la 1.

**Relacionado.** El aviso de «sin empresa seleccionada» (commit `7a0dada` de `fuse-starter`) y `docs/designs/2026-10-21-mitigacion-observaciones-permisos.md`.

---

## 25. Reactivar usuarios de trabajo dados de baja (Portal Cliente y Portal Soporte)

**Estado**: pendiente (la baja ya está implementada: `DELETE v1/subscriber/user/{id}`, ver `docs/designs/2026-10-21-baja-usuarios-de-trabajo.md`) · **Detectado**: 2026-10-21 · **Capa**: full-stack (`qdoora-api` + `fuse-starter`) · **Esfuerzo**: M · **Criticidad**: MEDIA

**Contexto.** La baja (implementada el 2026-10-21) es reversible a propósito: `suscriptor_team_users.deleted_at` (SoftDeletes), el correo original en `users.previous_email`, `users.active = false`, y permisos y registros históricos intactos. El usuario pidió que la reactivación se haga **desde la misma lista de usuarios** (`/general/user`) y que el diálogo de baja anticipe que el usuario «podrá reactivarse más adelante».

**A resolver.**

1. Endpoint `POST v1/subscriber/user/{id}/reactivate` con FormRequest que exija `authorizeSubscriber()`. Resolver la fila con `SuscriptorTeamUsers::onlyTrashed()` acotada por `suscriptor_id` del suscriptor autenticado (`find()` + `NotFound404Exception`, nunca un id suelto: IDOR).
2. **Cupo:** validar `limitService->canAdd($subscriber, Dimension::USERS)` antes de reactivar; si el plan está lleno, error en español (`LimitExceededException`). La baja liberó el cupo, así que reactivar lo vuelve a consumir.
3. **Correo:** recuperar el correo solo desde `users.previous_email` en el servidor (nunca desde la petición, para evitar secuestro de cuenta, como en `SubscriberService::reactivateSubscriber`). Si otra cuenta ya tomó ese correo, responder 409 en español y no reactivar.
4. `restore()` de la fila del equipo; `users.email = previous_email`, `previous_email = null`, `active = true`.
5. **Credenciales:** la contraseña anterior sigue vigente. Decidir si se genera una contraseña temporal, se fuerza `is_required_pwd_change` y se envía `EmailService::usuarioTrabajoCreado` (recomendado: sí, porque el correo pudo cambiar de manos mientras estuvo de baja). El correo se envía fuera de la transacción.
6. Los permisos del usuario se conservan tal cual; mostrar al suscriptor su pantalla de permisos tras reactivar para que los revise.
7. Frontend: filtro «Dados de baja» en la lista (listado con `onlyTrashed` acotado por suscriptor, con paginación y búsqueda server-side) y acción «Reactivar» por fila con diálogo de confirmación.
8. **Soporte también reactiva** (requisito del usuario, 2026-10-21): endpoint y FormRequest **distintos** del de cliente, en el grupo de rutas de soporte/admin junto a `subscribers/{subscriber_id}/users/{user_id}/force-password-change`, con `AuthorizesSupportRequests` y rol/habilidad de soporte (no `authorizeSubscriber`). Recibe `subscriber_id` y `user_id`; resuelve la fila con `onlyTrashed()` dentro de ese suscriptor (IDOR entre suscriptores) y reutiliza el mismo método de servicio que el de cliente (una sola lógica: cupo, correo desde `previous_email`, credenciales). `SupportSubscriberService` debe poder listar a los dados de baja (`withTrashed()`), y la acción de soporte debe quedar auditada con `LoggerService`. Ver `qdoora-security-iam-expert` para el rol.
9. El diálogo de baja ya anticipa «más adelante podrás reactivarlo» (decisión del usuario): entregar §25 pronto para no dejar la promesa sin función.
10. Pruebas: reactivación feliz, cupo lleno, correo ya tomado, IDOR entre suscriptores, 403 para usuario de trabajo, y que el usuario vuelve a poder iniciar sesión con su correo original; para soporte, 403 a quien no es soporte y reactivación de un usuario de cualquier suscriptor solo con el `subscriber_id` correcto.

**Relacionado.** `docs/designs/2026-10-21-baja-usuarios-de-trabajo.md` y el pendiente 18 (retención de datos personales de quienes quedan dados de baja).

---

## 26. Sacar Node 20 (EOL) de la imagen de la API y de `fuse-demo`

**Estado**: pendiente · **Detectado**: 2026-10-22 (revisión del boletín [Node.js October 2026 Security Releases](https://nodejs.org/en/blog/vulnerability/october-2026-security-releases)) · **Capa**: infraestructura · **Esfuerzo**: S · **Criticidad**: MEDIA
**Requiere**: validación de `qdoora-despliegue` antes de aplicar.

**Contexto.** El 2026-10-21 Node publicó 4 CVE altas (DNS, TLS, Brotli con RCE), 3 medias y 3 bajas, además de actualizar Undici, OpenSSL, c-ares y los certificados raíz (CA intermedia de eMudhra comprometida). Solo se corrigieron las líneas 26.12.1, 24.22.1 y 22.23.4. **Node 20 está en EOL desde abril de 2026 y no recibe el parche.** Los portales ya se movieron el 2026-10-22 (`fuse-starter` → `node:22.23.4` y `.nvmrc` 22; `support-portal` → `node:24.22.1`).

**Quedan en Node 20.**

1. `qdoora-api/Dockerfile`: `ARG NODE_VERSION=20`, instalado desde NodeSource (`node_$NODE_VERSION.x`). Pasar a `22`. Revisar también si `docker-compose` u otro archivo sobrescribe ese `ARG`, y si la API usa Node en tiempo de ejecución o solo en la construcción (assets/Vite). Si es solo en la construcción, la exposición es menor, pero la imagen igual queda sin parches.
2. `fuse-demo/Dockerfile` (`FROM node:20`) y `fuse-demo/.nvmrc` (20). Si `fuse-demo` no se despliega, es lo de menor prioridad; si se despliega, pasar a `node:22.23.4`.

**Criterio de aceptación.** La imagen de la API se construye y levanta con Node 22 (`node -v` dentro del contenedor ≥ 22.23.4), sus assets se construyen sin errores y no queda ningún `node:20` / `NODE_VERSION=20` en los Dockerfile de los repos.

---

## 27. Tesorería · Egreso de devolución de saldo (`CLIENTE_NACIONAL` con despacho)

**Estado**: parcial — hallazgos 1–5 resueltos el 2026-10-27 (plan `docs/implementations/2026-10-27-tesoreria-devolucion-saldo-despachos.md`, sin commit ni verificación en Chrome); quedan 6, 7 y el residuo de concurrencia · **Detectado**: 2026-10-26 (revisión frontend + backend del flujo `DEVOLUCION`) · **Capa**: backend + Portal Cliente · **Esfuerzo**: M · **Criticidad**: ALTA
**Requiere**: diseño aprobado `docs/designs/2026-10-27-tesoreria-devolucion-saldo-despachos.md`, que redefine la búsqueda de saldos. Los hallazgos 1, 3 y 4 aplican igual sobre el diseño nuevo; las preguntas abiertas del diseño quedan en §28.

**Archivos involucrados.** `qdoora-api/app/Services/Contabilidad/TreasuryDispatchService.php` (`creditBalances`, `creditBalanceFor`) · `TreasuryService.php` (`assertDispatchRules`, `generateLines`, `revertLines`) · `app/Support/TreasuryFlowRules.php` · `fuse-starter/.../treasury/common-update-pago-cobro/` (`common-update-pago-cobro.component.ts`, `refund-balances/`, `treasury-flow.ts`).

**Hallazgos.**

1. **CRÍTICO — Sobregiro dentro de un mismo egreso.** Cada línea `DEVOLUCION` se valida sola contra `creditBalanceFor`, que solo cuenta comprobantes `CUADRADO`. Durante el ciclo de líneas el comprobante nuevo está `INICIADO` (el Haber de los medios de pago se crea al final), así que las devoluciones previas del mismo payload no descuentan. Ej.: saldo 100.000 → dos líneas de 60.000 del mismo despacho pasan y se devuelven 120.000. Corrección: agregar el total de líneas `DEVOLUCION` del payload por despacho + auxiliar y validarlo contra el saldo.
2. **ALTO — Saldo inflado por facturas sin despacho.** `RcvCentralizationService` no escribe `numero_despacho`; las facturas de venta del despacho cargadas al Debe del cliente no rebajan el saldo acreedor. Ej.: provisión 100.000, facturado 80.000 → el sistema permite devolver 100.000 en vez de 20.000. Lo resuelve el rediseño (solo despachos facturados, saldo Debe − Haber por despacho).
3. **MEDIO — Doble descuento del saldo en edición.** `loadCreditBalances()` resta las devoluciones ya presentes en la operación, pero al editar el servidor ya las descontó (sus asientos existen y el comprobante está cuadrado). La UI muestra menos saldo del real; el backend revierte primero y valida contra el saldo completo, así que UI y servidor no coinciden.
4. **MEDIO — Bloqueo de concurrencia con número sin normalizar.** `pg_advisory_xact_lock(crc32("treasury-refund:{company}:{dispatchNumber}"))` usa el número tal como llega, mientras la consulta de saldo agrupa con `REPLACE(numero_despacho, '-', '')`. `0000000001-9` y `00000000019` toman bloqueos distintos sobre el mismo saldo. Además `0000000001` (sin dígito verificador) queda como otro grupo de saldo.
5. **MEDIO — Saldo atado a la asignación vigente de la cuenta maestra.** La consulta resuelve `CLIENTE_NACIONAL` por la categoría actual de la cuenta, no por la cuenta elegida como contrapartida. Si la categoría se reasigna, los saldos de la cuenta anterior desaparecen. El rediseño filtra por la cuenta seleccionada.
6. **BAJO — Discrepancia con el diseño `docs/designs/2026-09-28-tesoreria-ingresos-egresos-aduana.md`.** El diseño exige tipo de documento "en ambas operaciones" si la cuenta trabaja con documentos; el código excluye `DEVOLUCION` a propósito (`isDocumentRequired` y `TreasuryFlowRules::assertManualLine`). Decidir cuál manda y alinear el otro.
7. **OBSERVACIÓN — Edición borra asientos.** Editar o eliminar una devolución borra sus `VoucherAccount` (`revertLines`). Es la decisión vigente para toda Tesorería (solo bloquea si un medio de pago está conciliado), pero choca con la inmutabilidad si el período ya se cerró o declaró.

**Resolución 2026-10-27.** El backend recalcula el saldo de cada despacho facturado a la fecha hasta y fija el lado (hallazgos 1, 2 y 5). La edición recalcula después de revertir y la UI ya no descuenta (3). El número se normaliza igual en la consulta y en el bloqueo (4). La revisión de cumplimiento agregó dos defensas:
- **Fecha hasta anterior:** se rechaza si el saldo a hoy difiere del saldo a la fecha hasta ("movimientos posteriores"). Sin esto, el mismo saldo se podía devolver dos veces.
- **Bloqueo compartido:** `TreasuryDispatchService::lockDispatches` lo toman la devolución, toda aplicación manual de Tesorería con despacho y la centralización de la venta que factura el despacho.

**Residuo de concurrencia (abierto, bajo).** Los comprobantes manuales del módulo Comprobantes que escriban `numero_despacho` en una cuenta cliente no toman `lockDispatches`. Si se habilita ese caso, deben tomarlo.

**Criterio de aceptación.** No se puede devolver más que el saldo del despacho ni en un mismo egreso ni con egresos concurrentes (pruebas Pest para ambos casos); en edición la UI y el backend muestran y validan el mismo saldo; el número de despacho se normaliza igual en el bloqueo y en la consulta.

---

## 28. Tesorería · Preguntas abiertas del diseño de devolución de saldo por despacho

**Estado**: pendiente (decisión de negocio) · **Detectado**: 2026-10-27 (diseño `docs/designs/2026-10-27-tesoreria-devolucion-saldo-despachos.md`, aprobado) · **Capa**: backend (RCV + Tesorería) · **Esfuerzo**: S–M según la decisión · **Criticidad**: MEDIA
**Relacionado.** §27 (hallazgos del flujo actual de devolución).

**Preguntas.**

1. **Signo de las notas de crédito en el RCV.** Hoy `RcvCentralizationService` centraliza las NC con el mismo signo que la factura (`is_note_credit => false`). Una NC sobre una factura de despacho aumentaría el Debe del cliente en vez de rebajarlo e inflaría el saldo del despacho. **Bloquea** habilitar NC que referencien despachos: debe resolverse antes de esa fase.
2. **Factura de exportación (110) en moneda extranjera.** Falta definir cómo se convierte a CLP el monto de cada despacho al dividir la línea `CLIENTE_NACIONAL` (tipo de cambio del documento, prorrateo del total en CLP u otro criterio) para que la suma por despacho cuadre con el total del cliente.
3. **Documento en la línea de devolución.** El diseño `2026-09-28-tesoreria-ingresos-egresos-aduana.md` exige tipo de documento si la cuenta trabaja con documentos; el código lo excluye en `DEVOLUCION` (§27, hallazgo 6). El diseño nuevo mantiene la línea **sin documento** salvo decisión contraria.

**Criterio de cierre.** Cada pregunta con decisión registrada (en este archivo o en `MEMORY.md`) y, si cambia el comportamiento, reflejada en el plan de implementación correspondiente.

---

## 29. Aduana · Columnas del listado de clientes SIGAD que no entran en la importación de consignatarios

**Estado**: pendiente (revisar destino en su momento) · **Detectado**: 2026-11-09 (análisis de `docs/sigad/1101006-Clientes.xls` durante el brainstorming de la importación masiva de consignatarios desde el Portal Soporte) · **Capa**: backend + Portal Cliente · **Esfuerzo**: por definir · **Criticidad**: BAJA
**Relacionado.** La importación de consignatarios carga solo: razón social contable (D), RUT/pasaporte (E), dirección (F), comuna (H), email (J), representantes legales de importación (K–P) y exportación (Q–V, con email nuevo), giro (AC), fono comercial (CN) y usa ACTIVO (AI) como filtro. Todo lo demás queda aquí. Cifras sobre 2.927 filas; el archivo contiene datos personales y no debe versionarse.

**Bodegas del cliente (W–AB): definir entidad y cómo se relaciona con el consignatario o el auxiliar.**

| Columna | Contenido | Filas con dato |
|---|---|---|
| W | Dirección bodega 1 | 70 |
| X | Teléfono bodega 1 | 0 |
| Y | Encargado bodega 1 | 3 (mezcla nombre, RUT y dirección: texto libre) |
| Z, AA, AB | Dirección, teléfono y encargado bodega 2 | 0 |

**Sector económico (AD).** Códigos propios de SIGAD: `SE9` (1.482), `900` (1.438) y 7 valores sueltos. Falta saber qué significan y si tienen equivalente en QdoorA (¿actividad económica SII?).

**Contactos (AW–CL).** Hasta 8 contactos por cliente, cada uno con tipo, nombre, email, fono y celular (BA y BC vienen vacías). Tipos usados: "Contacto envío provisión", "Contacto envío factura agencia", "Contacto cuenta corriente cliente", "Contacto Comex" y "Contacto carta envío documentos". Contacto 1: 247 clientes; contacto 8: 5. Hoy el auxiliar solo tiene `email`, `phone` y `contact_note`; no hay entidad de contactos por propósito. Los fonos y celulares vienen casi siempre vacíos o en `null`.

**Ejecutivos de la agencia (CQ y AK–AR).** CQ "EJECUTIVO" (1.685 filas, 25 nombres distintos) y AK/AO ejecutivo titular de importación y exportación; los reemplazos (AL–AN, AP–AR) vienen vacíos. Son usuarios de la agencia asignados al cliente: definir si se relacionan con usuarios de QdoorA.

**Resto de columnas sin destino.**

| Columna | Contenido | Observación |
|---|---|---|
| B | CODIGO | Es el RUT sin DV en 2.901 filas. No confundir con `aduana_agent_consignees.code` (tipo de documento 03/04). |
| C | Razón social aduanera | Máximo 30 caracteres; 514 truncadas. Se usa D en su lugar. |
| AE, AF | Días de pago importación / exportación | Solo 11 clientes con 30 días. |
| AG | Tipo cliente | IMPORTADOR (1.471), EXPORTADOR (482), PROVEEDOR DE NAVES (6). Sin equivalente: todos se importan como CONSIGNATARIO. |
| AH | ID_CLIENTE | RUT + correlativo de sucursal; explica los RUT repetidos. |
| AJ | Fecha de creación en SIGAD | Formato `dd/mm/aaaa h.mm a`. |
| AS | Categoría | ESPORADICO, BUENO, EXCELENTE, REGULAR (334 filas). |
| AT | Comportamiento | Vacía. |
| AU, AV | Crédito / dólar acuerdo cliente | Siempre 0. |
| CM | Pertenece al holding | 17 filas, un solo holding. |
| CO | Observaciones | 396 filas, texto libre (a veces el forwarder). |
| CP | Bloqueo para aperturar | SI (2.538) / NO (389). Revisar si condiciona abrir despachos. |
| CR | Provisiones automáticas (solo derechos + IVA) | Vacía. |
| A, BA, BC, CS | Sin encabezado | Vacías. |

**Criterio de cierre.** Cada grupo con decisión registrada (se importa en una fase posterior con su destino definido, o se descarta) y, si se importa, con su diseño en `docs/designs/`.

---

## 30. Contabilidad · Casos borde de la regla transversal "consignatario ⇒ cliente" (`CLIENTE_NACIONAL`)

**Estado**: pendiente · **Detectado**: 2026-11-09 (brainstorming de la importación masiva de consignatarios) · **Capa**: backend + Portal Cliente · **Esfuerzo**: S–M · **Criticidad**: MEDIA
**Relacionado.** §16 (queda absorbido por la regla nueva) · §28 pregunta 2 (factura de exportación 110).

**Regla decidida (2026-11-09).** Con Aduana + Contabilidad + plan de cuentas, todo auxiliar consignatario tiene asociada la cuenta maestra `CLIENTE_NACIONAL` y su ficha muestra los roles Cliente y Consignatario. La cuenta se asigna automáticamente en todo alta o vínculo de consignatario (mantenedor, popup DIN/DUS, importación masiva). Si el plan no tiene la categoría asignada, o la cuenta no trabaja con auxiliar con RUT, la operación se bloquea con un mensaje que indica qué configurar (hoy `asegurarCuentasPorCategoria` lo omite en silencio).

**Caso 1 — Reasignación de la cuenta maestra.** Si la empresa mueve `CLIENTE_NACIONAL` a otra cuenta, o crea SubCuentas bajo la cuenta que la tenía (deja de ser cuenta mayor), los auxiliares quedan asociados a la cuenta anterior. Como "es cliente" se calcula por la categoría efectiva vigente, todos los consignatarios dejan de cumplir la regla a la vez y quedan bloqueados al editarlos desde Auxiliares. Definir:
- si la reasignación de la categoría (o la creación de la primera SubCuenta) debe migrar las asociaciones de auxiliares, o advertir antes de aplicarse con el conteo de afectados;
- que el comando de corrección de consignatarios sin `CLIENTE_NACIONAL` sea idempotente y re-ejecutable para este caso.

**Caso 2 — Cliente extranjero / factura de exportación.** Para una agencia de aduanas el consignatario es un cliente facturado en Chile, por lo que `CLIENTE_NACIONAL` aplica incluso con pasaporte. Si la agencia emite factura de exportación (110) a un cliente realmente extranjero, ese saldo debería ir a una cuenta de clientes extranjeros, y hoy no existe esa cuenta maestra. Definir si se crea una categoría (p. ej. `CLIENTE_EXTRANJERO`, clase Activo) y cómo convive con la regla "consignatario ⇒ cliente".

**Corrección de consignatarios existentes sin `CLIENTE_NACIONAL` (fuera del plan de la importación masiva; va en el siguiente).** Debe ejecutarse desde el **Portal Soporte** por empresa, con **previsualización previa** (cuántos consignatarios se corrigen, cuáles quedan bloqueados y por qué) antes de aplicar. Idempotente, para re-ejecutarse tras el Caso 1.

**Criterio de cierre.** Caso 1: decisión registrada y prueba Pest que cubra la reasignación (o la advertencia).

---

## 31. Ley 21.719 · Plazo de conservación de los respaldos de importación en S3

**Estado**: pendiente (decisión con asesoría legal) · **Detectado**: 2026-11-09 (diseño de la importación masiva de consignatarios) · **Capa**: backend + infraestructura (S3) · **Esfuerzo**: S · **Criticidad**: MEDIA
**Relacionado.** §18 (purga de datos personales de consignatarios eliminados) · skill `ley-21719-datos-personales`.

Cada sesión de importación de consignatarios deja un respaldo permanente en `company/{company_id}/imports/consignees/{session_id}/` (`original.xls` + `session.json`) con RUT, nombres y correos de clientes, personas naturales y representantes legales. Es de solo lectura: nunca se reprocesa ni se usa para crear otra sesión. Hoy se conserva **sin eliminación automática**, lo que choca con el principio de plazo de conservación limitado (art. 3 de la Ley 21.719, vigente desde el 1 de diciembre de 2026).

**Alcance ampliado (2026-11-11).** Lo mismo ocurre con las importaciones de proveedores (`imports/suppliers/`), empleados (`imports/employees/`, RUT y nombres de trabajadores) y emisores de honorarios (`imports/issuers/`, RUT y nombres de prestadores): los tres orígenes comparten el prefijo `imports/` y el mismo respaldo permanente sin expiración. La decisión de plazo debe cubrirlos a todos.

**Alcance ampliado (2026-12-08).** Con la sesión reanudable, cada finalización y cada purga escribe un `session-<fecha>-<n>.json` completo (también con las filas pendientes), y el original y los snapshots se listan en `import_session_backups`. Antes había uno por sesión; ahora hay varios, todos sin plazo de expiración. Además, las filas sin ejecutar de una sesión pausada se conservan en `import_items` mientras la carga siga pendiente, sin tope de tiempo (decisión de negocio: no perder lo pendiente). El visor «Historial» del portal expone esos datos solo a administradores de Soporte y deja registro de cada consulta.

**Definir (adicional).** (a) Finalidad y plazo máximo de las filas sin ejecutar de una sesión pausada. (b) Expiración de los snapshots, que ahora son varios por sesión. (c) Los respaldos anteriores a la migración `2026_12_08_110000` quedan con 0 importadas en la tabla y no muestran «Ver filas» en el visor (se pueden descargar).

**Actualización (2026-12-08, retención y cierre).** Resuelto en código: (b) quedan a lo más un original y un snapshot vivos por sesión (acumulativo NDJSON); (c) `imports:backfill-backup-counts` recalcula los conteos; las pausadas sin actividad a 180 días se marcan «por revisar» y tienen salida definitiva («Cerrar definitivamente»); cancelar elimina todo (original, filas y respaldos); las filas no importadas de los snapshots de sesiones terminadas se guardan sin RUT ni nombres.
**Excepción aceptada (decisión de negocio, validación legal pendiente).** El original y el último snapshot de las sesiones **completadas y finalizadas se conservan sin plazo de expiración** en S3, como respaldo físico de lo cargado en el alta del cliente y evidencia ante reclamos. Contienen RUT y nombres de lo efectivamente importado. Finalidad: respaldo y trazabilidad de la carga; acceso solo de administradores de Soporte con registro de cada consulta. **Pendiente:** que el abogado valide la finalidad, la base de licitud y si corresponde un plazo (p. ej. alineado al archivo de despachos) y qué hacer al vencer. Las pausadas conservan sus filas completas hasta decidir una persona.
**Seguimiento:** la validación legal se rastrea en §35.

**Definir.**
1. Finalidad declarada del respaldo (auditoría y trazabilidad de la carga) y su base de licitud.
2. Plazo de conservación (p. ej. alineado al plazo que la agencia debe conservar su archivo de despachos) y qué pasa al vencer: eliminación o anonimización.
3. Mecanismo: regla de ciclo de vida del bucket sobre el prefijo `imports/` o comando programado, y si se aplica también a futuros orígenes de importación.

**Criterio de cierre.** Plazo y finalidad registrados, mecanismo de expiración aplicado y probado, y el aviso de privacidad o registro de actividades de tratamiento actualizado. Caso 2: decisión de negocio registrada; si se crea la categoría, con `allowed_class_codes` declarados y su efecto en la regla transversal.

---

## 32. Seguridad IAM · Evaluar cookies HttpOnly frente a tokens en sessionStorage

**Estado**: pendiente (evaluación de arquitectura; migración no decidida) · **Detectado**: 2026-11-10 (revisión de la skill `qdoora-ui-ux-master`) · **Capa**: API + Portal Cliente + Portal Soporte/Admin · **Esfuerzo**: por definir · **Criticidad**: por evaluar
**Requiere**: revisión con `qdoora-security-iam-expert` y `qdoora-despliegue`.

**Problema.** Las reglas actuales de ambos portales exigen tokens en `sessionStorage`. Este almacenamiento limita la persistencia respecto de `localStorage`, pero sigue siendo accesible a JavaScript del mismo origen y no protege el token ante XSS. OWASP recomienda evitar credenciales en ambos mecanismos y evaluar cookies `HttpOnly`, `Secure` y `SameSite`, o un patrón Backend for Frontend (BFF).

**Evaluar.**
1. Inventariar el flujo actual de autenticación, renovación, expiración y cierre de sesión de ambos portales, incluida la separación de scopes y orígenes.
2. Comparar cookies HttpOnly y BFF con la arquitectura vigente: dominios/subdominios, CORS con credenciales, protección CSRF, política SameSite compatible con los flujos reales y aislamiento entre portales.
3. Diseñar la eventual transición, invalidación de sesiones y compatibilidad del cliente HTTP, sin trasladar automáticamente la autenticación a cookies sin resolver CSRF y autorización del servidor.
4. Si se aprueba una alternativa, actualizar las reglas de seguridad y las skills publicadas desde su fuente en suite-agents.

**Criterio de cierre.** Decisión de arquitectura documentada con amenazas, alternativa elegida y motivos. Si se aprueba migrar, contar con un plan que cubra los tres servicios, renovación/revocación, CSRF, CORS, aislamiento de portales y validación de los flujos de sesión. Registrar este pendiente no autoriza todavía el cambio de autenticación.

**Referencia.** [OWASP Session Management Cheat Sheet — HTML5 Web Storage API](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html#html5-web-storage-api).

---

## 33. Aduana · Unicidad del correlativo de despacho (7 dígitos) por empresa

**Estado**: pendiente (decisión de diseño; sin cambio aplicado) · **Detectado**: 2026-11-13 (diseño del submódulo Pago Directo y ajuste de `TreasuryDispatchService`) · **Capa**: API (Aduana + Tesorería + Contabilidad) · **Esfuerzo**: M · **Criticidad**: MEDIA
**Requiere**: validación de negocio (agencias con más de un código de agente) y de `qdoora-erp-customs-expert`.

**Problema.** `AduanaDispatchNumberService::generate` arma `dispatch_number` como prefijo de agencia de 3 dígitos (derivado del código de agente) más una secuencia de 7, y la secuencia se calcula **por prefijo**. Dos códigos de agente distintos en la misma empresa pueden entonces generar el mismo correlativo (`3360000001` y `4120000001` comparten `0000001`). El correlativo de 7 dígitos es lo que queda en la contabilidad (`numero_despacho` de los Pagos Directos), y se asumió único por despacho y por empresa; el generador **no** lo garantiza.

**Mitigación vigente.** `TreasuryDispatchService::findDispatchByNumber` no adivina: si el correlativo calza con más de un despacho vivo de la empresa lanza un 422 pidiendo el número completo con dígito verificador. Eso evita imputar al despacho equivocado, pero no impide que la colisión exista ni que `dispatchBalances`, `lockDispatches` y `hasClientEntries` (que agrupan por correlativo) traten dos despachos distintos como uno solo.

**Evaluar.**
1. Cuántas empresas operan hoy con más de un código de agente y si ya hay correlativos repetidos (consulta de solo lectura sobre `aduana_dispatches`: `company_id` + `RIGHT(dispatch_number, 7)` con más de una fila).
2. Opciones para garantizarlo: (a) secuencia **por empresa** en vez de por prefijo (la unicidad nace en el generador); (b) índice único parcial sobre `(company_id, RIGHT(dispatch_number, 7))` para despachos vivos; (c) mantener la secuencia por prefijo y exigir siempre el número completo en las contabilizaciones.
3. Qué hacer con las colisiones ya existentes: los asientos históricos son inmutables, así que la corrección va por despacho nuevo o por reversa, nunca por edición.
4. Efecto sobre la importación de despachos desde SIGAD, que trae su propio número.

**Criterio de cierre.** Decisión registrada sobre el mecanismo, consulta de colisiones ejecutada en QA y producción, restricción o cambio de generador aplicado con prueba (dos agentes de una misma empresa no pueden repetir correlativo) y regla agregada en `BACKEND_RULES.md`.

---

## 34. Correo de bienvenida: el botón apunta a producción en todos los ambientes

**Estado**: pendiente (corregido en el repo; falta publicar la plantilla en MailerSend) · **Detectado**: 2026-12-06 (alta de un suscriptor desde el Portal Soporte en desarrollo) · **Capa**: API (correo transaccional) + MailerSend · **Esfuerzo**: S · **Criticidad**: BAJA

**Problema.** El correo de bienvenida de un suscriptor nuevo llevaba al usuario a `https://app.qdoora.com` también en desarrollo, donde debía llevarlo a `http://localhost:4201`. `BienvenidaSuscriptor` ya le pasa a la plantilla `app_url` desde `APP_URL_MAIL`, y esa variable está bien definida en los contenedores de la API, el worker y el scheduler. La causa es la plantilla: `resources/views/emails/mailsersend/welcome/welcome.html` tenía el `href` del botón fijo en `https://app.qdoora.com` en vez de `{{ app_url }}`. Las plantillas `nuevo-usuario` y `clonacion` no tienen el problema.

**Ya resuelto (2026-12-06).** En el repo, `welcome.html` usa `href="{{ app_url }}"`.

**Falta.**
1. Pegar el `welcome.html` corregido en la plantilla de MailerSend `3z0vkloo95xl7qrx`. El HTML se sirve desde MailerSend, no desde el repo: mientras no se publique, el enlace seguirá yendo a producción.
2. Confirmar que `APP_URL_MAIL` vale `https://app.qdoora.com` en producción y la URL del portal de QA en QA (hoy el código cae a producción si la variable falta).
3. Revisar `CorreoDeCuentaModificado`, que sigue con `template_id: 'TEMPLATE_ID_PENDIENTE'`, para que al crear su plantilla use la variable `URL` y no un enlace fijo.

**Criterio de cierre.** Un suscriptor creado en desarrollo recibe el correo con el botón hacia `http://localhost:4201`, y el mismo alta en QA lo lleva a la URL de QA. Ninguna plantilla de `resources/views/emails/mailsersend/` contiene un `href` con dominio fijo de la aplicación.

---

## 35. Ley 21.719 · Validación legal de la conservación sin plazo de las importaciones completadas y finalizadas

**Estado**: pendiente (decisión con asesoría legal) · **Detectado**: 2026-12-08 (retención y cierre de respaldos de importación) · **Capa**: negocio + backend (S3) · **Esfuerzo**: S · **Criticidad**: MEDIA
**Relacionado.** §31 (plazo de conservación de los respaldos de importación) · skill `ley-21719-datos-personales`. Diseño: `docs/designs/2026-12-08-retencion-y-cierre-de-respaldos-de-importacion.md`.

**Problema.** Por decisión de negocio, el original y el último snapshot de las sesiones de importación **completadas y finalizadas se conservan sin plazo de expiración** en S3: son el respaldo físico de lo cargado en el alta del cliente y la evidencia si el cliente reclama. Contienen RUT y nombres de lo efectivamente importado (de los no importados solo quedan número de fila, estado y códigos de motivo). La Ley 21.719 (vigente desde el 1 de diciembre de 2026) exige finalidad y plazo de conservación limitado; hoy esa excepción está registrada pero **no validada por un abogado**.

**Falta.**
1. Que el abogado valide la finalidad («respaldo y trazabilidad de la carga inicial del cliente»), la base de licitud y si la conservación indefinida es defendible o corresponde un plazo (p. ej. alineado al archivo de despachos del cliente).
2. Si se fija un plazo: qué ocurre al vencer (eliminación o anonimización) y el mecanismo (comando programado o regla de ciclo de vida del bucket sobre `imports/`). Hoy no existe ninguno para lo completado.
3. Si no se fija plazo: dejar la finalidad y el acceso (solo administradores de Soporte, con registro de cada consulta) en el registro de actividades de tratamiento y en el aviso de privacidad.
4. Confirmar lo mismo para las sesiones **pausadas**: hoy conservan sus filas completas hasta que una persona decide (se marcan «por revisar» a los 180 días, sin borrado automático).

**Ya resuelto (2026-12-08).** Cancelar elimina todo; un solo snapshot vivo por sesión; filas no importadas sin datos personales en snapshots terminados; salida «Cerrar definitivamente» para pausadas; comando `imports:redact-completed-snapshots` para los snapshots anteriores.

**Criterio de cierre.** Opinión legal registrada (finalidad, base de licitud y plazo o ausencia de él), mecanismo de expiración implementado y probado si se fijó plazo, y el registro de actividades de tratamiento y el aviso de privacidad actualizados. Al cerrar, actualizar §31 y la regla «Retención y cierre de respaldos de importación» de `BACKEND_RULES.md`.
