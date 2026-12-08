---
trigger: model_decision
description: Estándares de ingeniería Frontend — Portal Soporte/Admin Angular 21 (support-portal)
---

# 🏢 SUPPORT_RULES.md — Portal Soporte/Admin (Angular 21 · `support-portal`)

> Lee este archivo antes de escribir o revisar cualquier código del Portal de Soporte y Administración (`support-portal`). Aplica ADEMÁS de los principios generales de `CLIENTE_RULES.md` — este portal tiene diferencias arquitectónicas críticas.

---

## ⚡ DIFERENCIAS VS PORTAL CLIENTE (Resumen Ejecutivo)

| Aspecto | Portal Cliente (Angular 18) | Portal Soporte (Angular 21) |
|---------|-----------------------------|-----------------------------|
| Change Detection | Default + Signals | **Zoneless** — SOLO Signals + APIs nativas |
| Zone.js | Presente | **ELIMINADO** |
| Bundler | Webpack/esbuild | **Vite** (aliases con rutas relativas `./`) |
| Estilos | Tailwind v3 | **Tailwind v4 CSS-first** (sin `tailwind.config.js`) |
| Estructura de módulos | `src/app/modules/` | **`src/modules/`** (`app/` solo core/layout) |
| Interceptores | Clase POO | **Funcionales** con `inject()` |
| Alertas | `NotificationService` + `app-shared-alert` | `NotificationService` + **`QdooraAlertService`** |

---

## 🏛️ ARQUITECTURA ZONELESS (Angular 21)

### Detección de Cambios
ESTÁS OBLIGADO a eliminar `zone.js` completamente. La reactividad es responsabilidad **exclusiva** de:
- **Signals** (`signal()`, `computed()`, `effect()`) para estado local y compartido
- **APIs nativas del framework** para eventos de ciclo de vida

```typescript
// ✅ CORRECTO — reactividad con Signals
export class DashboardComponent {
    protected readonly data = signal<DashboardData | null>(null);
    protected readonly isLoading = signal(false);
    protected readonly total = computed(() => this.data()?.items.length ?? 0);

    loadData(): void {
        this.isLoading.set(true);
        this._service.getData()
            .pipe(finalize(() => this.isLoading.set(false)))
            .subscribe(result => this.data.set(result));
    }
}
```

### Vite — Configuración
- Aliases y tipos de importación DEBEN ser estrictamente relativos (`./`)
- PROHIBIDO usar paths absolutos en la configuración de Vite

### Tailwind v4 — CSS-First
```css
/* ✅ CORRECTO — todo en @theme del CSS principal */
@import "tailwindcss";
@theme {
    --color-primary: #1a1a2e;
    --color-accent: #4f46e5;
    --font-sans: 'Outfit', sans-serif;
}

/* ❌ PROHIBIDO — no crear tailwind.config.js */
```

---

## 🔐 SEGURIDAD IAM — ALTA JERARQUÍA

El Portal de Soporte es el activo de mayor riesgo. La seguridad tiene prioridad absoluta sobre la conveniencia funcional.

### Scopes y Aislamiento
- Inyectar `scope: 'support' | 'admin'` en **cada petición** enviada desde este portal.
- El personal de soporte (`scope: 'support'`) **NUNCA** debe acceder a componentes o rutas `admin`.
- PROHIBIDO confiar en el estado local del cliente para la autorización.

### Guards — Validación Server-Side Obligatoria
```typescript
// Guard funcional — validar contra backend en cada navegación crítica
export const adminGuard: CanActivateFn = () => {
    const authService = inject(AuthService);
    const router = inject(Router);

    return authService.checkPermission('/api/auth/check-permission/').pipe(
        map(allowed => allowed || router.createUrlTree(['/unauthorized']))
    );
};
```

### Tokens de Sesión
- **EXCLUSIVAMENTE `sessionStorage`** — la sesión muere al cerrar la pestaña.
- **TERMINANTEMENTE PROHIBIDO** `localStorage` para tokens o estados de permisos.
- **Rutas de autenticación**: se reconocen SOLO con `isAuthEndpoint()` (`core/interceptors/auth-endpoints.ts`), por ruta exacta. PROHIBIDO `url.includes(...)`. El logout NO es ruta de autenticación: sin el access token el servidor no revoca la sesión.
- **Renovación**: una sola en curso, compartida por todas las peticiones con 401 (`refreshOnce` en el interceptor). `/v1/refresh` responde solo tokens: NUNCA pasar su respuesta por `_setSession()`, que exige `user`.

---

## 🧩 ESTRUCTURA DE MÓDULOS

```
support-portal/src/
├── app/                        # SOLO configuración central
│   ├── core/                   # guards, interceptors, providers
│   └── layout/                 # shell, sidebar, navbar
└── modules/                    # ← TODOS los módulos de vistas aquí
    ├── admin/
    ├── auth/
    └── shared/                 # componentes compartidos del portal
```
**PROHIBIDO** colocar módulos de vistas en `src/app/modules/`. La carpeta `src/app/` se reserva para configuración central.

---

## ⚙️ PATRONES OPERATIVOS

### Interceptores Funcionales (Obligatorio)
```typescript
// ✅ CORRECTO — interceptor funcional Angular 18+
export const authInterceptor: HttpInterceptorFn = (req, next) => {
    const token = inject(AuthService).getToken();
    const scope = inject(AuthService).getScope(); // 'support' | 'admin'

    const authReq = req.clone({
        headers: req.headers
            .set('Authorization', `Bearer ${token}`)
            .set('X-Scope', scope)
    });
    return next(authReq);
};

// ❌ PROHIBIDO — clase interceptora tradicional POO
@Injectable()
export class AuthInterceptor implements HttpInterceptor { ... }
```

### Route Resolvers — Datos Críticos Pre-render
ESTÁS OBLIGADO a cargar datos complejos (PUC, categorías maestras, variables globales) antes del render. PROHIBIDO que un componente administrativo se muestre en estado vacío.
```typescript
// Resolver funcional — datos listos antes de que el componente cargue
export const accountPlanResolver: ResolveFn<AccountPlan[]> = () =>
    inject(AccountingService).getPUC();

// En las rutas
{
    path: 'plan-de-cuentas',
    component: AccountPlanComponent,
    resolve: { accounts: accountPlanResolver }
}
```

### QdooraAlertService — SOLO para Errores Críticos
```typescript
// ✅ CORRECTO — solo para errores que requieren acción explícita del usuario
this._alertService.showAlert({
    appearance: 'border',
    type: 'error',
    message: 'Error crítico que requiere atención del usuario.',
    name: 'component-unique-name'  // identificador único por componente
});

// OBLIGATORIO en ngOnDestroy — previene estados residuales en re-navegación
ngOnDestroy(): void {
    this._alertService.clearAlert('component-unique-name');
}
```

**`AlertMessage` acepta solo**: `appearance`, `type`, `message`, `name`.
Sin timeouts automáticos. Siempre botón close para descarte manual.
PROHIBIDO `[innerHTML]` en el contenedor de alertas — solo `{{ }}`.

### NotificationService — Feedback Pasivo
Mismo patrón que Portal Cliente — para éxito, información o advertencias no bloqueantes.

### ConfirmService — Confirmación Obligatoria de Acciones Críticas
TODA eliminación, creación o carga masiva, proceso grande o acción crítica o irreversible DEBE pedir confirmación con `ConfirmService.confirm()` (`src/modules/shared/confirm-dialog`).
NUNCA uses `confirm()` nativo ni un modal propio armado a mano.
Usa `tone: 'danger'` si la acción es destructiva y `'primary'` si solo es un proceso grande; agrega `warning` cuando sea irreversible.

```ts
// ✅ Correcto
this._confirm.confirm({ title: '¿Cancelar la sesión?', message: '…', warning: 'Acción irreversible' })
  .subscribe((ok) => { if (ok) this.ejecutar(); });

// ❌ Incorrecto
if (!confirm('¿Seguro?')) return;
```

### Tablas — Layout Estándar Obligatorio
TODA vista de listado del Portal Soporte DEBE usar el layout de tabla estándar: **cabecera fija** (`sticky top-0`, `bg-slate-500`), **scroll solo en el cuerpo** y **footer fijo con paginación** (Visualizar 10/20/50, «Página X de Y · a–b de n», Anterior/Siguiente).
NUNCA listas de tarjetas ni scroll de página para datos tabulares.
- Con API paginada usa su `Pagination` (`@core/models/consignee-import.model`); sin ella, pagina en el cliente con `paginate(items, page, size)` (hoy en `import-wizard.utils.ts`; al segundo uso, muévelo a `@core`).
- Una fila expandible usa un `<button>` con `aria-expanded` y `aria-controls`.
- Plantilla completa en la skill `qdoora-ui-ux-master` (`assets/support/ui-patterns.md`). Referencias reales: `import-work.component.ts` y `import-wizard.component.ts`.

### Importaciones — Acción Masiva sobre Filas
TODA acción masiva sobre las filas de una sesión de importación (reintentar fallidas, verificar en bloque, etc.) DEBE seguir las tres piezas, sin copiar lógica por importación:
1. **Método en el motor común** `ImportSessionService` (backend), por lotes (`chunkById`), con `company_id` explícito vía `findSession`, `assertEditable`, `buildContext()` UNA sola vez y `afterItemsChanged` UNA vez al final. Reutiliza `evaluate`/`applyStatus`; el estado de la fila NUNCA se escribe a mano.
2. **Una ruta por controlador** (`ConsigneeImportController`, `AuxiliaryRoleImportController` y sus subclases por rol, `AccountAuxiliaryImportController`; un grupo de rutas por importación), delgada, con el FormRequest de acceso de Soporte existente.
3. **Un botón en la pantalla común** (`consignee-import.component.ts`, que sirve a todas las importaciones vía `ImportKind`), con `ConfirmService` y notificación del resultado. Tras la acción se llama `refreshSession()`: `import-work` recarga la lista solo.
Una acción masiva NUNCA ejecuta la importación: deja las filas listas y el usuario pulsa Ejecutar. El log lleva solo conteos (datos personales).
Referencia real: `retryFailed` (`ImportSessionService`) y `retryFailed()` en `consignee-import.component.ts`.

### Importación por cuenta — verificación del tipo y diálogo de fila (dic-2026)
Diseño: `docs/designs/2026-12-07-codigos-sigad-por-asociacion-y-tipo-auxiliar.md`.
- **El paso de verificación NUNCA ofrece lo que el servidor no permite:** `can_force` y `force_block_reason` mandan. Las opciones de tipo se deshabilitan y el motivo va en texto visible bajo el selector (no en tooltip). Forzar un tipo distinto del de la cuenta pide `ConfirmService` y avisa que la cuenta cambia al ejecutar, no al confirmar.
- **Sin selector de «espacio de códigos»:** el texto fijo «los códigos SIGAD quedarán asociados a esta cuenta» lo reemplaza. NUNCA reintroduzcas `code_space` en el cuerpo de `account-check`.
- **El diálogo de la fila marca el desajuste de tipo y deja resolverlo:** cada candidato muestra su tipo en texto (Con RUT / Concepto) y, si no encaja con la cuenta, la razón; el botón de uso aparece solo si `fits_account`. «Crear ficha nueva» envía `resolution`; el error se mantiene visible hasta que se resuelve. Guardar sin `resolution` la elimina (el servidor solo conserva la que llega en el mismo guardado).
- **Un solo aviso de éxito por operación** (lo emite el componente padre, no el servicio de API) y el estado nunca se comunica solo con color.

### Importaciones — sesión finalizada, historial y primera ejecución (dic-2026)
- La pantalla común tiene la etapa `paused`: aviso con las filas por retomar y **Reanudar** (`resumePaused()`). Si existe una sesión vigente NO se ofrece la carga de un archivo.
- **Finalizar** confirma con el desglose de lo que queda por retomar (`finalizeRemainingText`); ya no exige cero filas abiertas.
- **Primera ejecución** (`first_execution`): el diálogo avisa que la sesión queda definitiva y que, al importar la primera fila, ya no se puede cancelar.
- **Cancelar** solo se muestra con `can_cancel`.
- El historial (`app-import-history`) lee los respaldos de S3, no `import_items`. Los datos de la sesión se refrescan con `api.session(id)`, no con `activeSession`.
- Paso por cuenta: el asistente enlaza cada cuenta con filas por retomar a `?session=ID`, y el resolver abre esa sesión.
- **Pausada:** muestra las filas en solo lectura (`ImportWorkComponent` con `readOnly`) en la pestaña «Filas por retomar», junto a «Historial y respaldos», con **Reanudar** y **Cerrar definitivamente** (`can_close`). Si `review_due`, alerta «Sin actividad hace N días» y chip «Por revisar» en el asistente.
- **Todo botón que elimina o cierra explica qué hace antes de ejecutarse:** el diálogo (tono `danger`) detalla el archivo por nombre, las filas y los respaldos que se eliminan (`cancelDiscardMessage`) o lo que se descarta (`closeDiscardMessage`), y avisa que es irreversible. NUNCA un texto genérico.
- **Cancelada:** «Se eliminaron los archivos y filas de esta sesión»; el encabezado no muestra el archivo (ya no existe en S3).
- El historial muestra los respaldos reemplazados o eliminados sin botones; «Pausa por inactividad» y «Cierre definitivo» son motivos propios. Al paginar, la tabla no colapsa (`aria-busy`).
- Al reanudar, el aviso dice que las filas pendientes se volvieron a evaluar.
- **«No aplica» abre `NotApplicableDialogComponent`, nunca se marca con un clic:** el diálogo avisa que la importación debería iniciarse y completarse y que el paso 7 quedará habilitado sin esos auxiliares, pide el tipo («No se realizó» / «No se va a realizar») y un motivo obligatorio (15 a 500 caracteres, con contador). El botón queda deshabilitado hasta que sea válido. El asistente muestra el motivo y quién lo declaró en el detalle de la fila, la columna de resumen dice qué se declaró (`notApplicableLabel`) y «No se realizó» agrega el chip «Pendiente de hacer».

---

## 🛑 HARD REJECT — Portal Soporte

Autoridad suprema para rechazar código que:
1. Mezcle scopes (`support` accediendo a recursos `admin`)
2. Confíe en estado local del cliente para autorizar acciones administrativas
3. Almacene tokens o permisos en `localStorage`
4. Use `zone.js` o Class-based interceptors
5. Modifique `tailwind.config.js` en lugar de usar el bloque `@theme` del CSS
6. Coloque módulos de vistas en `src/app/modules/` en lugar de `src/modules/`
7. Renderice un componente en estado vacío sin resolver los datos previos (sin Route Resolver)
8. Deje alertas activas sin limpiarlas en `ngOnDestroy` con `clearAlert()`
9. Muestre datos tabulares sin el layout de tabla estándar (cabecera fija, scroll solo en el cuerpo, footer con paginación)

---

> **Skills de referencia**: `qdoora-ui-ux-master` (sección Portal Soporte) · `qdoora-security-iam-expert`
> `contratos-api`
