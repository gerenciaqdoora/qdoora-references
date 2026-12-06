---
trigger: model_decision
description: Estándares de ingeniería Frontend — Portal Cliente Angular 18 (fuse-starter)
---

# 🎨 CLIENTE_RULES.md — Portal Cliente (Angular 18 · `fuse-starter`)

> Lee este archivo antes de escribir o revisar cualquier código del Portal Cliente (`fuse-starter`).

---

## ⚡ ARQUITECTURA MODERNA (Non-Negotiable)

- **Standalone Components**: 100% sin NgModules. Cada componente es completamente autosuficiente.
- **Control Flow**: `@if`, `@for`, `@switch` SIEMPRE. **TERMINANTEMENTE PROHIBIDO** `*ngIf`/`*ngFor`.
- **Signals**: Usa Signals para reactividad granular y estados de UI locales.
- **Interceptores**: Funcionales (Angular 18+ style con `inject()`), no clases POO.

### Reutilización — REGLA DE ORO
ANTES de crear cualquier componente, revisar exhaustivamente `/app/modules/shared`.

Componentes clave disponibles:
- `app-input-form` — inputs de formulario
- `app-table` — tablas con paginación
- `app-header-premium` — headers de sección (**USAR SIEMPRE, `app-header` está OBSOLETO**)
- `app-dialog-header` / `app-dialog-footer` — estructura de modales
- `app-shared-alert` — alertas bloqueantes
- `app-period-picker` — selector de periodo

**PROHIBIDO** reinventar componentes existentes.

---

## 💎 DISEÑO PREMIUM QDOORA

Cada pantalla debe generar un impacto visual inmediato. PROHIBIDO entregar diseños genéricos o planos.

- **Tipografía**: Outfit o Space Grotesk. PROHIBIDO fuentes por defecto del navegador.
- **Espacio negativo**: Generoso, composiciones asimétricas limpias.
- **Profundidad**: Gradientes sutiles, `backdrop-blur`, transparencias en capas.
- **Dashboard Bento Grid**:
```css
/* grid-cols-1 md:grid-cols-2 xl:grid-cols-4 gap-6 */
/* KPIs → tarjetas individuales */
/* Gráfico principal → col-span-2 row-span-2 */
/* Panel de estado del módulo → columna lateral integrada */
```

---

## 🔐 SEGURIDAD DEL LADO DEL CLIENTE

- **XSS (QD-07)**: **TERMINANTEMENTE PROHIBIDO** `[innerHTML]` con datos dinámicos. Solo `{{ }}`.
- **Sesión**: Token **SOLO en `sessionStorage`**. PROHIBIDO `localStorage`.
- **Contratos**: Sincronizar tipos con Backend siguiendo `contratos-api` y el flujo de `qdoora-full-stack-architect` antes de escribir interfaces TypeScript.
- **Guards**: Revalidar permisos contra backend en navegaciones críticas. No confiar solo en el JWT decodificado.
- **Tokens**: se leen y escriben SOLO con `TokenStorage` (`core/auth/token-storage.ts`). PROHIBIDO `sessionStorage.getItem('accessToken')` disperso por el código.
- **Rutas de autenticación**: se reconocen SOLO con `isAuthEndpoint()` (`core/auth/auth-endpoints.ts`), por ruta exacta. PROHIBIDO `url.includes('/refresh')` y similares: calza con `nomina/liquidaciones/{id}/refresh`. El logout NO es ruta de autenticación: necesita el access token para que el servidor revoque la sesión.

### Autorización por submódulo (espejo del backend)

El frontend replica el modelo de dos capas del trait `AuthorizesClientRequests`. Skill dedicada: **`qdoora-guard`**.

| Capa | Backend | Frontend | Origen del dato |
|---|---|---|---|
| Módulo contratado | `authorizeModuleContracted()` | `hasModuleGuard(['BILLING'])` | `User.active_modules` (login) |
| Submódulo + operación | `authorizeSubmodule($id, 'CODE', OP)` | `hasSubmodulePermissionGuard('CODE', 'op')` | `GET /v1/company/{id}/permissions/mine` |

- **El guard es UX, nunca seguridad.** Prohibido escribir un guard sin verificar antes que el endpoint que consume la ruta valida el mismo submódulo y operación en su `authorize()`. Un guard sin contraparte backend es decoración (QD-01).
- **`can$()` en guards, `can()` en templates.** La matriz llega por HTTP después del arranque: un guard síncrono deniega deep-links a usuarios con permiso. En templates el re-render corrige solo.
- **La matriz vive solo en memoria.** Prohibido `localStorage`/`sessionStorage`, fusionarla al objeto `User` o al payload del login, o entregarla dentro de un JWT — firmar no cifra, y `qdoora-security-iam-expert` lo veta expresamente (QD-09).
- **Ocultar acciones con `@if` + método booleano**, nunca con directivas estructurales nuevas. Precedente: `canEmit(doc)` en `emission-type-selector.component.ts`.
- **Fail-closed**: si la consulta de permisos falla, `PermissionService` devuelve `{}`. Clave ausente y `false` son equivalentes — el payload viene minimizado (solo submódulos con algún permiso concedido).

### Pantalla de permisos de usuario: la matriz viene calculada por el backend (`users/edit`, oct-2026)

La matriz de `GET /v1/subscriber/user/{id}/permissions` trae cada celda CRUD y cada habilidad especial como `{granted, inherited}`. `inherited` = viene de la plantilla de rol y no es revocable a nivel de usuario. Detalle del modelo en `BACKEND_RULES.md` ("Plantillas de rol").

- **El cliente no deriva lo heredado.** PROHIBIDO calcular `inherited` cruzando la matriz del usuario con la de la plantilla (`getRolePermissions`) o copiar la plantilla a la matriz. Al cambiar la plantilla se pide la vista previa al backend: `getPermissions(userId, roleId ?? 0)`; `0` = "Sin rol" y llega en blanco.
- **Heredado = marcado y deshabilitado.** `[checked]="cell.granted" [disabled]="cell.inherited"` con tooltip "Heredado de la plantilla". Toda mutación pasa por `setPermission()`, que ignora las celdas heredadas; los toggles masivos (`toggleAllSubmodules`, `toggleSubmoduleAllRow`) lo reutilizan, nunca asignan `granted` directo.
- **Habilidades especiales**: se habilitan solo si su operación base es efectiva (`isActionEnabled()`); al quitar la base, `_syncActions()` desmarca las extra dependientes. Menú con `mat-slide-toggle` como en `roles/edit`.
- **Cambiar o quitar la plantilla pide confirmación** (`FuseConfirmationService`): cambiar conserva los extras; "Sin rol" los borra. Cancelar revierte el selector con `_currentRoleId`.
- **Guardar envía booleans** (el efectivo deseado) y `actions[].granted`; el backend descarta lo heredado. Tras guardar, se relee la matriz del servidor (`_reloadFromServer()`): lo extra, lo heredado y lo descartado los decide el backend, no el estado local.

```ts
// ❌ Incorrecto — el cliente decide qué es heredado y puede pisarlo
userSub.permissions = { ...roleSub.permissions };

// ✅ Correcto — el backend entrega granted/inherited; el cliente solo respeta inherited
this._usersService.getPermissions(userId, roleId ?? 0).subscribe(res => this.data.modules = res.modules);
```

---

## ⚙️ PATRONES OPERATIVOS OBLIGATORIOS

### Memory Leaks (RxJS)
```typescript
private _unsubscribeAll: Subject<any> = new Subject<any>();

ngOnInit(): void {
    this._service.getData()
        .pipe(takeUntil(this._unsubscribeAll))
        .subscribe(data => this.data = data);
}

ngOnDestroy(): void {
    this._unsubscribeAll.next(null);
    this._unsubscribeAll.complete();
}
```

### Peticiones HTTP dependientes de una selección de usuario (cancelación con `switchMap`)
Cuando una selección de usuario (un `<select>`, un cambio de cuenta, un autocomplete) dispara una petición HTTP para traer el detalle relacionado, canaliza la selección por un `Subject` + `switchMap`. **Nunca** `subscribe()` directo dentro del handler del evento, y nunca `setTimeout()` como sustituto de cancelación — ninguno de los dos cancela la petición anterior. Si el usuario selecciona A y luego B antes de que responda A, `setTimeout`/`subscribe()` deja que gane **la última respuesta en llegar**, no la última seleccionada — los validadores/datos mostrados terminan correspondiendo a la opción incorrecta.
```typescript
// ❌ No cancela la peticion anterior — race condition si el usuario cambia rapido
onAccountChange(cuenta: ListaCuenta) {
    setTimeout(() => {
        this._service.getDetalle(cuenta.id).subscribe(res => this.detalle = res);
    });
}

// ✅ switchMap cancela automaticamente la peticion en vuelo al llegar una nueva seleccion
private _selection$ = new Subject<ListaCuenta>();

constructor() {
    this._selection$.pipe(
        switchMap(cuenta => this._service.getDetalle(cuenta.id)),
        takeUntilDestroyed(this._destroyRef)
    ).subscribe(res => this.detalle = res);
}

onAccountChange(cuenta: ListaCuenta) {
    if (!cuenta) return;
    this._selection$.next(cuenta);
}
```
Caso: `formulario-cuenta.component.ts::handleAccountSelection()` reemplazó a los antiguos `getDetalleCuenta()`/`getDetalleSubCuenta()` (con `setTimeout` + `subscribe()` directo), que dejaban aplicados los validadores de una cuenta distinta a la seleccionada si las respuestas llegaban fuera de orden.

### Loading States (determinista)
```typescript
this._service.save(payload)
    .pipe(
        finalize(() => this.isLoading = false) // limpia en éxito Y en error
    )
    .subscribe({ next: () => {...}, error: () => {...} });
```

### Valores agregados derivados de un `@Input`: precalcular en `ngOnChanges`, nunca invocar métodos desde el template
Cada binding de template que **llama a un método** (`{{ voucher.showSumaDebito() }}`, `[ngStyle]="{...: getGridCols() }"`) se reevalúa en **cada ciclo de detección de cambios**, sin importar si el dato cambió. Con `OnPush` sigue ocurriendo en cada evento que marque el componente. Si el método recorre una colección (`reduce`, `filter`), el costo se multiplica por la cantidad de filas renderizadas.
```typescript
// ❌ 6 metodos que recorren voucher_accounts, invocados desde el template
// -> ~10 recorridos completos de la coleccion por ciclo de deteccion
// {{ voucher.showSumaDebito() }} / {{ voucher.isSquare() }} / [ngStyle]="{...: getGridTemplateCols()}"

// ✅ propiedades planas actualizadas solo cuando cambia el @Input
gridTemplateCols = '';
sumaDebito = 0;
esCuadrado = false;

ngOnChanges(changes: SimpleChanges): void {
    if (changes['columnsVisibility']) {
        this.gridTemplateCols = this.buildGridTemplateCols();
    }
    if (changes['voucher'] && this.voucher) {
        this.sumaDebito = this.voucher.showSumaDebito();
        this.esCuadrado = this.voucher.isSquare();
    }
}
```
Caso: `voucher/table.component.ts` — 6 métodos que recorrían `voucher_accounts` con `reduce()` se invocaban desde el template en cada render, y `getGridTemplateCols()` se reconstruía por cada fila. Con un comprobante centralizado de 1.000+ líneas la vista se congelaba en cada interacción.

Complemento obligatorio: el `@for` **exige** `track` — usa la clave real del registro (`track cuenta.id + '-' + cuenta.year` para claves compuestas). Sin `track` correcto, cualquier cambio de referencia del `@Input` destruye y reconstruye todas las filas del DOM.

### Errores HTTP
```typescript
// En servicios — SIEMPRE usar ErrorHandler
return this._http.get<T>(url).pipe(
    catchError((error) => this._errorHandler.handle(error))
);

// En componentes — tipar como JsonResponse<any>, NUNCA HttpErrorResponse
.subscribe({
    error: (err: JsonResponse<any>) => this._notifications.error(err.message)
    // NUNCA: err?.error?.message (frágil ante cambios de estructura)
});
```

### Integridad de Contratos (FormRequest → TypeScript)
Al modificar un FormRequest en Backend:
1. Identifica el endpoint y controlador afectado
2. Busca (`grep_search`) los servicios Angular que consumen ese endpoint
3. Actualiza las Interfaces TypeScript:
   - `required` → campo obligatorio
   - `nullable` → campo `optional?`
   - `numeric` → `number`

### Formularios multi-variante (selección de tipo → sub-bloques por sub-FormGroup)

Patrón descubierto en el rediseño de `billing/emission` (11 tipos de DTE, jul-2026): cuando un formulario cambia de forma según un tipo elegido por el usuario (documento, categoría, etc.), **no** crear un componente por variante duplicando el tronco común. En su lugar:

1. Un **shell único** (el componente orquestador) mantiene el `FormGroup` raíz con TODOS los sub-grupos posibles como controles fijos (`this.form = fb.group({ ..., bloqueA: fb.group({...}), bloqueB: fb.group({...}) })`), nunca añadidos/quitados dinámicamente con `addControl`/`removeControl` — así `form.getRawValue()`/`.value` siempre tiene forma estable y ningún consumidor (payload de submit) se rompe según el tipo activo.
2. Cada bloque variante es un **componente standalone Reactive Forms** que recibe su sub-`FormGroup` por `@Input() group!: FormGroup` (patrón `[formGroup]="group"` + `formControlName` internos) — nunca `ngModel` suelto.
3. El shell decide **qué bloques renderizar** (`@if (isTipoX) { <bloque-x [group]="xGroup" /> }`), pero el control del `FormGroup` siempre existe — el `@if` solo oculta UI, no invalida datos.
4. Al armar el payload final, leer siempre desde los getters del sub-group (`this.xGroup.value`), nunca desde propiedades planas del componente — evita que la migración a Reactive Forms cambie accidentalmente la forma de lo que se envía al backend.
5. Paso 1 (selector de tipo) vive en un componente separado (`@Output() selected` emite el tipo elegido); el shell guarda el tipo en un `signal` y hace `@if (!tipoElegido()) { <selector /> } @else { <shell-paso-2 /> }` en la MISMA ruta — evita duplicar guards/resolvers de ruta solo para un flujo de 2 pasos.

**Gotcha de testing**: `mat-icon` con `[svgIcon]` custom (heroicons_outline/etc.) lanza `"Unable to find icon"` en tests aislados (`TestBed`) porque el registro de iconos solo se puebla en el bootstrap completo de la app. Mockear `MatIconRegistry` en el `TestBed` (`getNamedSvgIcon: () => of(svgElement)`) en vez de tocar config global de test. Además: los spies de Jasmine declarados en el `describe` (no en `beforeEach`) acumulan historial de llamadas entre tests — llamar `spy.calls.reset()` en `beforeEach` antes de aserciones tipo `not.toHaveBeenCalled()`.

**Gotcha de UX — el paso 1 (selector) SIEMPRE necesita estado vacío**: cuando el paso 1 depende de una lista que llega por HTTP (`@Input() documents`), el gating `@if (loading) {...} @else if (!tipoElegido()) { <selector> } @else {...}` oculta silenciosamente cualquier fallo de datos (backend devuelve `[]`, un filtro cliente descarta todo, o la petición falla y el catch solo dispara un toast transitorio) detrás de una pantalla en blanco sin explicación — el diseño previo (formulario único siempre visible) toleraba esto porque el resto del formulario seguía ahí; el shell de 2 pasos no. **Regla**: todo componente selector de paso 1 debe exponer un `@if (hasAnyDocs) {...} @else { <empty-state con mensaje + acción> }` explícito — nunca dejar que un `@for` sobre una lista vacía sea el único fallback visual. Caso real: `emission-type-selector.component.ts` en `/billing/emission` quedaba en blanco cuando `core_documents.can_emit_dte` no estaba poblado en el ambiente (ver [[BACKEND_RULES.md]] sección `can_emit_dte`); el fix fue el empty-state, no un cambio de datos.

**Gotcha crítico — `app-qdoora-smart-select` guarda el OBJETO completo, no el escalar**: a diferencia de un `<select formControlName="x"><option [ngValue]="opt.id">`, `app-qdoora-smart-select` setea el FormControl con el **objeto completo** elegido de `[allOptions]` (confirmado en `crearCabecera.component.ts:273: client: formData.client?.id` — el consumidor real extrae `.id` al armar el payload, nunca asume un escalar). `[primaryKey]`/`[show_atribute_option]` solo controlan comparación y display, NO qué se guarda. Al migrar un `<select>` nativo a este componente:
1. El control retiene su valor inicial (escalar u `null`) hasta que el usuario interactúa; tras eso pasa a ser el objeto — **doble forma posible**, no solo una.
2. En cualquier punto donde se lea `.value` para armar un payload o pasarlo a un servicio, hay que desenvolverlo con un helper tipo `unwrap(val, key) => typeof val === 'object' ? val[key] ?? null : val` — nunca asumir que sigue siendo un escalar. Ver `emission.component.ts::unwrap()` (aplicado en `submit()` y en la suscripción a `valueChanges` de `reference_venta_id` antes de pasarlo a `loadChainPreview`).
3. Los campos derivados de `<option>` estáticos (sin `[allOptions]` previo) necesitan convertirse a un array `readonly` de `{code, label}` — el componente no soporta `<option>` proyectado.
4. Escribe un test que simule la interacción REAL (patch con el objeto completo, no con el escalar) — un test que solo hace `patchValue({ campo: 5 })` nunca ejercita el `unwrap()` y puede dar falso verde mientras el payload real se rompe en producción.

**Patrón "crear entidad inline desde el smart-select" (`needAddItem`)**: para replicar el flujo de creación de cliente/proveedor de `formulario-cabecera.component.ts` (`/accounting/sale/create`) en otro selector de `ThirdCompany`: `[needAddItem]="true"` + `[labelAddItem]="'Crear cliente'"` + `(addItem)="onCreateClient()"` en el smart-select, y en el handler abrir `FormularioEntidadDialogComponent` (`app/dialog/formulario-entidad/`) con un `DialogThirdCompany` — `countries: []` es suficiente, el diálogo se autocarga los países vía `CompanyService.getCountries()` cuando detecta que `data.countries`/`data.identification_documents` no vienen completos (no hace falta prefetch en el componente padre). Al cerrar (`afterClosed()`), si `response?.record` existe: anteponer el nuevo registro a la lista y `setValue()` sobre el control para autoseleccionarlo. Ver `emission.component.ts::onCreateClient()`.

**Extensión (jul-2026) — reutilizar el mismo handler en modo edición**: cuando una validación de negocio bloquea el submit porque el registro YA elegido le falta un campo (ej. Factura sin `giro` en el cliente — ver [[BACKEND_RULES.md]] sección Factura 33), generaliza la firma a `onCreateClient(existing?: ThirdCompany)`: si `existing?.id` viene, pasa `is_new_record: false, info: existing` al `DialogThirdCompany` (el dialog ya soporta modo edición vía `initEditMode()`) y, al cerrar, **reemplaza** el registro en la lista (`map` por id) en vez de anteponerlo. El flujo típico es: `submit()` detecta el campo faltante leyendo el OBJETO completo que ya guarda el smart-select (no un fetch adicional — ver el Gotcha de `unwrap()` arriba), dispara un `NotificationService.warning(...)` y llama `this.onCreateClient(counterpartyObj)` en el mismo click, evitando un viaje de ida y vuelta.

**Eliminación de catálogo/mantenedor de un dialog de captura de línea**: al quitar la dependencia de un catálogo (`app-select-with-filter` + `needAddItem` hacia un dialog "crear producto") de un formulario de captura rápida (ej. `item-emision-dialog`), el único control que normalmente llevaba `Validators.required` apuntando al catálogo debe eliminarse por completo (no dejarlo opcional) — los campos que antes se prellenaban desde el catálogo (nombre, precio) pasan a ser inputs manuales con sus propios validators. El campo `product_id`/`producto_id` que consume el backend se fija en `null` en el resultado, preservando el contrato existente (el backend ya lo trataba como opcional). Ver `item-emision-dialog.component.ts::buildResult()`.

**Actualización (jul-2026) — paso 1 migrado al patrón `qdoora-new-setting-page`**: `emission-type-selector.component.ts` reemplazó el grid de cards agrupadas por familia (apiladas verticalmente) por el estándar `mat-drawer-container` de [[qdoora-new-setting-page]]: categorías fijas (Ventas/Notas/Guía/Exportación) en un `mat-drawer` a la derecha (`[position]="'end'"`), contenido filtrado por categoría activa a la izquierda. Las 4 categorías se muestran **siempre**, incluso con 0 documentos (badge "Próx." en el botón), para que una futura habilitación de `can_emit_dte` aparezca sin tocar UI — y el empty-state ahora es de dos niveles: por-categoría ("todavía no hay documentos en esta categoría") y global (ningún documento habilitado en absoluto). Como el shell (`emission.component.ts`) ya trae su propio `app-header-premium` con título/subtítulo/botón volver, el sub-componente de selección **no duplica el header** — solo implementa `mat-drawer-container`/`mat-drawer`/`mat-drawer-content`, evitando doble cabecera en la misma vista.

---

## 🧩 COMPONENTES DE UI — ESTÁNDARES

### Headers (SIEMPRE `app-header-premium`)
```html
<app-header-premium
    [title]="'Nombre del Módulo'"
    [isSearchable]="true"
    [isAvailableButton]="true"
    [buttonLabel]="'Nueva acción'"
    (action)="onAction()"
    (search)="onSearch($event)">
    <!-- Filtros adicionales alineados a la derecha -->
    <div filters>
        <app-period-picker></app-period-picker>
    </div>
</app-header-premium>
```

### Formateo de Montos Monetarios (SIEMPRE `formatAmount`)
Para renderizar valores monetarios, usar exclusivamente el pipe personalizado `formatAmount` importado desde `app/core/pipes/format-amount.pipe`. Este pipe maneja correctamente los separadores de miles y decimales según la configuración regional para CLP.
**PROHIBIDO** usar el pipe nativo de Angular `number` (ej. `number:'1.0-0'`) o el pipe `currency`.
```html
<!-- Correcto -->
<span>{{ monto | formatAmount }}</span>

<!-- PROHIBIDO -->
<span>{{ monto | number:'1.0-0' }}</span>
```

### Notificaciones Pasivas (`NotificationService`)
Para feedback de éxito, advertencias o errores no bloqueantes. Apila alertas simultáneamente sin destruir las anteriores. **PROHIBIDO** `MatSnackBar` nativo.
```typescript
this._notificationService.success('Registro guardado correctamente.');
this._notificationService.warning('Revisa los campos antes de continuar.');
this._notificationService.error(err.message);
```
El contenedor usa `pointer-events: none` · las alertas usan `pointer-events: auto`.
Inyectar texto SOLO con `{{ }}` — nunca `[innerHTML]` (vector QD-07).

### Alertas Bloqueantes (`app-shared-alert`)
Para decisiones destructivas o advertencias que requieren acción explícita del usuario. Captura el foco e impide continuar sin interactuar.

### Diálogos (`MatDialog`) — Estructura Obligatoria
```html
<div class="standard-dialog-container relative">
    <app-dialog-header
        title="Título del modal"
        subtitle="Descripción opcional"
        [showCloseButton]="true">
    </app-dialog-header>
    <div class="standard-dialog-content">
        <!-- contenido del modal -->
    </div>
    <app-dialog-footer>
        <!-- botones de acción -->
    </app-dialog-footer>
</div>
```
Al abrir el diálogo: `panelClass: 'dialog-panel'` con `padding: 0 !important`.
`.mdc-dialog__surface` debe mantener `overflow: hidden !important` globalmente.
PROHIBIDO aplicar márgenes negativos (`-m-6`) para corregir espacios.

### Descargas y Archivos Asíncronos (`SecureTabService`)
SIEMPRE para abrir/descargar documentos tras peticiones HTTP. Evita el bloqueo de popups en navegadores modernos.
```typescript
// 1. SYNC — en el hilo inmediato del clic del usuario
const tab = this._secureTabService.open(); // inyecta loader animado

// 2. ASYNC — cuando el servidor responde
try {
    const url = await lastValueFrom(this._api.getDocument(id));
    tab.redirect(url);
} catch (err: any) {
    tab.close(); // cierra limpiamente si el backend falla
    this._notificationService.error(err.message);
}
```

### Colores de dominio en badges de `generic-table` (`badgeColors`, oct-2026)
Si un dominio necesita colores propios en una columna `type: 'badge'`, defínelos en un mapa del dominio y pásalos en la propiedad opcional `badgeColors` de la columna (valor mostrado → clases Tailwind, con variante dark). NUNCA agregues literales de dominio a la paleta fija de `table.component.html`: sin `badgeColors`, la columna sigue usando esa paleta estándar.

El mapa vive junto al dominio para reutilizar el mismo color en toda la app (listados, resúmenes, informes). Las clases van completas como string literal en un `.ts`, porque Tailwind escanea `./src/**/*.{html,scss,ts}` y no ve clases armadas dinámicamente.
```typescript
// ✅ treasury-flow.ts — colores por modo, únicos en todo el sistema
export const TREASURY_FLOW_COLORS: Record<TreasuryMode, string> = {
    CANCELACION: 'bg-blue-100 text-blue-700 dark:bg-blue-500/20 dark:text-blue-400',
    // ...
};

// ✅ Listado: la columna recibe el mapa indexado por la etiqueta mostrada
{ key: 'flow_label', label: 'Tipo', type: 'badge', badgeColors: TREASURY_FLOW_BADGE_COLORS }

// ❌ Agregar 'PROVISIÓN DE FONDOS' a la paleta fija de table.component.html
```

### Badges de acción en `generic-table` (`badgeConfig`, dic-2026)
La columna `type: 'badges'` (Novedades de Liquidaciones, Ficha de Auxiliares) abre diálogos desde la fila: emite `badgeClick({row, badge})` y la lista decide qué abrir según la clave. Sin configuración conserva la paleta de Novedades (AU/HE/HB, orden alfabético por clave, con contador). Para otro dominio declara `badgeConfig` en la columna (clave → `label`, `classes`, `tooltip`, `showCount`, `disabledReason`); NUNCA agregues claves de dominio al HTML ni a `getBadgeTooltip()` de `table.component`.
- Con `badgeConfig` se pintan **todas** las claves declaradas aunque la fila no traiga datos; `showCount: false` oculta el contador.
- `disabledReason(row)` devuelve el motivo (queda como tooltip) o `null`. Úsalo solo para condiciones que se conocen en el cliente (módulo contratado, plan de cuentas); una condición que depende del detalle del registro se valida al abrir y se avisa con `NotificationService`.
- Las clases van completas como string literal en un `.ts` (Tailwind no ve clases armadas dinámicamente).
```typescript
// ✅ Ficha del auxiliar: abreviaturas + tooltip completo (la clave DAT es interna; el usuario ve BAS)
{ key: 'ficha', label: 'Ficha', type: 'badges', badgeConfig: {
    DAT: { label: 'BAS', showCount: false, classes: 'bg-emerald-100 text-emerald-700 hover:bg-emerald-200', tooltip: 'Datos básicos' },
    RCV: { label: 'RCV', showCount: false, classes: '...', disabledReason: () => this.rcvDisabledReason },
} }
```

### Anchos, celda de dos líneas y acciones angostas en `generic-table` (`width`, `multiline_badge`, `compactActions`, dic-2026)
Para ajustar la distribución de una tabla **declara la columna**, no la CSS de la lista.
- **`width`** (en `GenericTableColumn`, p. ej. `'minmax(120px, 150px)'`): fija el ancho de esa columna. Si **alguna** columna lo declara, la tabla arma un `grid-template-columns` explícito (`gridTemplate`, calculado en `ngOnChanges`) y las columnas sin `width` reparten el resto con `1fr`. Sin ninguna `width` la tabla conserva su plantilla de siempre: no cambia nada en las demás listas.
- **`type: 'multiline_badge'`** (`badgeKey`, `badgeSubkey`): una celda con una insignia **encima** del valor de `key` (p. ej. el tipo de documento sobre el número). La insignia sale del objeto `row[badgeKey][badgeSubkey]` y su color lo da `getBadgeStatusClasses` (paleta fija: `RUT` verde, `PASAPORTE` índigo, cualquier otro valor gris); un valor nuevo con color propio se agrega a esa función, no al HTML. Úsala para fusionar dos columnas relacionadas en una.
- **`sortKey`**: orden server-side cuando `key` no es la columna real de ordenamiento (la celda fusionada ordena por `rut`, no por `selectable_option`).
- **`[compactActions]="true"`** (input del componente): la columna de acciones pasa a una pista fija de 56 px pegada a la derecha (`grid-column: -2 / -1`); úsalo con `[useEdit]="false"` cuando solo queda el botón eliminar.
- **Gotcha:** `generic-table` trae su propia regla `.lista-grid` que pisa la de la lista (misma especificidad, se carga después). Un `.lista-grid { grid-template-columns: ... }` en el `styles` del `list.component` **no hace efecto**; borra ese bloque en vez de intentar ajustarlo.
```typescript
// ✅ Documento (tipo arriba, número abajo) con ancho máximo + acciones angostas
{ key: 'selectable_option', label: 'Documento', type: 'multiline_badge',
  badgeKey: 'identification_document', badgeSubkey: 'name', sortKey: 'rut', width: 'minmax(120px, 150px)' }
// <generic-table [useEdit]="false" [compactActions]="true" ...>

// ❌ Ajustar columnas con .lista-grid en el styles de la lista (la regla de generic-table gana)
```

### Ficha de auxiliar por secciones (dic-2026)
El listado `/general/catalogue/entity` no tiene botón editar: la ficha se edita por secciones desde la columna **Ficha**, cada una en su diálogo (`app/dialog/auxiliary-*-dialog`) con su propio guardado: **BAS** (clave `DAT`; documento, RUT, tipo de persona, nombres y correo), **LOC** (giro, contacto, teléfono, país, región, ciudad, dirección), **ROL** (roles y cuentas maestras) y **RCV** (`RcvNetAccountConfigDialogComponent`). Crear usa solo BAS.
- **Cabecera de contexto:** LOC, ROL y RCV muestran `app-dialog-auxiliary-info` (nombre, documento con `RutFormatPipe`, tipo de persona, roles activos). Reutilízala para cualquier diálogo que edite una parte de un registro.
- **Guardar y continuar:** cada diálogo cierra con `{ record, next }` y la lista abre el siguiente (BAS → LOC → ROL → RCV). El último paso aplicable no ofrece "continuar" (ROL solo ofrece RCV si el auxiliar es Cliente o Proveedor y hay Contabilidad con plan de cuentas).
- **Cada sección envía `id` y `name`** (los exige el FormRequest compartido) y el servidor aplica solo los campos de su sección: no reenvíes campos de otras secciones.
- `FormularioEntidadDialogComponent` sigue siendo el formulario único de emisión, honorarios y su importación: no lo modifiques al tocar la ficha por secciones.
- El rol Empleado exige correo, segundo nombre y apellido materno (todos en BAS): ROL lo valida al activarlo y avisa dónde completarlo.

### Asociaciones de cuentas del auxiliar — ficha CUE (dic-2026)
Badge **CUE** de la columna Ficha: abre `AuxiliaryAccountsDialogComponent` (`app/dialog/auxiliary-accounts-dialog`), el único lugar para ver y gestionar **todas** las cuentas mayores asociadas a un auxiliar. Diseño: `docs/designs/2026-12-05-auxiliar-asociaciones-cuentas.md` (con Anexo A de escalado).
- **Acción inmediata por fila:** agregar (`POST`) y quitar (`DELETE`) guardan al instante; no hay botón Guardar ni se encadena con "Guardar y continuar". Éxito = un solo toast; error = alerta persistente dentro del diálogo (`app-shared-alert`), sin toast duplicado.
- **Quitar SIEMPRE pide confirmación** (`FuseConfirmationService`) y avisa que los asientos existentes no se modifican. Solo las cuentas de los 4 roles (Cliente, Proveedor, Emisor, Desembolso) van sin botón de quitar, con la insignia «Rol · …»; se gestionan en ROL. Otras cuentas maestras se pueden quitar y llevan una etiqueta neutra con su categoría. El bloqueo real lo impone el servidor (422): ocultar el botón es solo cortesía.
- **El selector solo ofrece cuentas compatibles** con el tipo de auxiliar (con RUT/Pasaporte → `trabaja_con_auxiliar_con_rut`; de concepto → `trabaja_con_auxiliar_sin_rut`); las filtra el backend (`GET .../accounts/available`), el cliente no recalcula compatibilidad. Un auxiliar con identificación incompleta recibe lista vacía + mensaje: la zona de agregar queda deshabilitada.
- **`qdoora-smart-select` guarda en el control el objeto completo de la opción**, no su clave. Una cuenta y una subcuenta pueden compartir `id`: arma una `key` única (`${type}-${account_id}`) y úsala como `primaryKey`.
- **Escalado 0 → 100+ cuentas (patrón reutilizable para listas de asociaciones en un diálogo):** sin cuentas, estado vacío con la zona de agregar abierta; con cuentas, la zona de agregar va colapsada tras un botón («＋ Asociar cuenta», `aria-expanded`, foco al selector al abrir) y se cierra al agregar con éxito; **buscador con más de 5** (`searchThreshold`, normaliza tildes y mayúsculas, vuelve a la página 1 al escribir, y se limpia si deja de mostrarse); **paginación en pantalla con más de 10** (`pageThreshold`/`pageSize`, `mat-paginator` con `MatPaginatorIntl` en español, altura mínima fija para que el diálogo no salte). El backend devuelve todo: 100 filas livianas no justifican paginar en servidor.
- **Vista inversa — botón AUX en el plan de cuentas (dic-2026):** en la columna ACCIONES de `account-plan-tree-grid`, insignia **AUX** (tooltip «Asignación de auxiliares») que abre `AccountAuxiliariesDialogComponent` (`app/dialog/account-auxiliaries-dialog`) con la cabecera `app-dialog-account-info`. Diseño: `docs/designs/2026-12-05-plan-cuentas-asignacion-auxiliares.md`.
  - **Solo en cuenta mayor** (`level >= 2 && !expandable`) y solo en el plan propio (`is_available_crud`). `level 3` ⇒ `type: 'subcuenta'`; `level 2` ⇒ `'cuenta'`. Sin auxiliar en la cuenta, el botón va deshabilitado: envuélvelo en un `span` con el `matTooltip`, porque un botón deshabilitado no dispara tooltips.
  - Es el espejo de CUE: mismas reglas de UX (acción inmediata, confirmación al quitar, filas de rol sin papelera con tooltip hacia la ficha ROL, buscador >5, paginación >10, zona de asociar colapsable). La clave de opción del selector es `auxiliary_id`. Si cambias el patrón en uno de los dos diálogos, revisa el otro.

---

## 🛑 HARD REJECT — Frontend Cliente

Autoridad suprema para rechazar código que:
1. Cree un componente sin revisar primero `/app/modules/shared`
2. Use `*ngIf`/`*ngFor` en lugar de `@if`/`@for`
3. Use `[innerHTML]` con datos dinámicos del servidor
4. Almacene tokens o estados de sesión en `localStorage`
5. Use `MatSnackBar` nativo en lugar de `NotificationService`
6. Abra descargas asíncronas sin `SecureTabService`
7. Use `<app-header>` obsoleto en lugar de `<app-header-premium>`

---

> **Skills de referencia**: `qdoora-angular-shared-components-expert`
> `qdoora-ui-ux-master` (sección Portal Cliente) · `contratos-api`
