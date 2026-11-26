# Patrones de Diseño UI: Portal de Soporte

Estructuras de componentes y layouts reales extraídos del portal de administración.

### Shell Layout (Estructura Principal)
```html
<div class="flex h-screen overflow-hidden bg-[#f8fafc] font-sans">
    <!-- Sidebar Navy (w-64) -->
    <aside class="w-64 bg-[#172B4D] text-white hidden lg:flex flex-col z-20 shadow-[8px_0_24px_rgba(0,0,0,0.1)]">
        <!-- Logo y Navegación -->
    </aside>

    <div class="flex-1 flex flex-col min-w-0 relative">
        <!-- Header White (h-16) -->
        <header class="h-16 bg-white border-b border-slate-200 flex items-center justify-between px-8 shadow-sm">
            <!-- Breadcrumbs y Logout -->
        </header>

        <!-- Main Content con Pattern Background -->
        <main class="flex-1 relative bg-[#f4f7fa]">
            <div class="absolute inset-0 z-0 opacity-[0.03] pointer-events-none" 
                 style="background-image: radial-gradient(#172B4D 1px, transparent 1px); background-size: 40px 40px;">
            </div>
            <div class="relative z-10 h-full overflow-y-auto">
                <router-outlet></router-outlet>
            </div>
        </main>
    </div>
</div>
```

### Botones Enterprise (Premium)
```html
<!-- Botón Dark Action -->
<button class="flex items-center gap-2 px-4 py-2 bg-slate-900 hover:bg-red-600 text-white rounded-lg text-[10px] font-black uppercase tracking-widest transition-all shadow-md active:scale-95">
    <span>Salir del Sistema</span>
</button>

<!-- Ítem de Navegación Activo -->
<a class="bg-blue-600 shadow-lg shadow-blue-900/40 text-white font-bold flex items-center gap-3 px-4 py-3 rounded-xl">
    <span>📊</span>
    <span>Tablero</span>
</a>
```

### Micro-interacciones
- **Hover Scale**: `transition-transform duration-200 hover:scale-[1.02] active:scale-[0.98]`
- **Glass Card**: `bg-white/70 backdrop-blur-xl border border-white/20 shadow-xl`

### Scrollbar Personalizado
Es el scrollbar de las tablas; se usa también en cualquier contenedor con scroll propio.
```css
.custom-scrollbar::-webkit-scrollbar { width: 6px; height: 6px; }
.custom-scrollbar::-webkit-scrollbar-track { background: #f8fafc; }
.custom-scrollbar::-webkit-scrollbar-thumb { background: #e2e8f0; border-radius: 10px; }
.custom-scrollbar::-webkit-scrollbar-thumb:hover { background: #cbd5e1; }
```

### Tablas del Portal Soporte (estándar obligatorio)
TODA vista de listado o tabla del portal usa este layout: **cabecera fija, scroll solo en el cuerpo y footer fijo con paginación**. Nunca listas de tarjetas ni scroll de página para datos tabulares. Referencias reales: `consignee-import/import-work/import-work.component.ts` (API paginada) y `import-wizard/import-wizard.component.ts` (paginación local).

```html
<!-- Contenedor: ocupa el alto disponible; solo el cuerpo hace scroll -->
<div class="flex-1 min-h-0 overflow-hidden flex flex-col bg-white">
  <div class="flex-1 overflow-auto custom-scrollbar relative min-h-0">
    <table class="w-full text-left text-xs border-separate border-spacing-0 min-w-[760px]">
      <caption class="sr-only">Descripción de la tabla</caption>
      <thead class="sticky top-0 z-20">
        <tr class="bg-slate-500 text-white shadow-[0_4px_20px_rgba(0,0,0,0.1)]">
          <th scope="col" class="px-6 py-2 font-black uppercase tracking-widest text-[8px] border-r border-white/5">Columna</th>
        </tr>
      </thead>
      <tbody class="divide-y divide-slate-100">
        @for (row of rows(); track row.id) {
          <tr class="hover:bg-slate-50/80 transition-all border-l-[6px] border-transparent hover:border-blue-600">
            <td class="px-6 py-1.5 font-bold text-slate-700 text-[11px]">{{ row.name }}</td>
          </tr>
        } @empty {
          <tr><td colspan="1" class="p-10 text-center text-[11px] font-black uppercase tracking-widest text-slate-400">Sin resultados</td></tr>
        }
      </tbody>
    </table>
  </div>

  <footer class="bg-slate-500 border-t border-white/10 px-8 py-3 flex justify-between items-center shrink-0 z-30 shadow-[0_-15px_40px_rgba(0,0,0,0.15)]">
    <div class="flex items-center gap-8 text-white">
      <div class="flex items-center gap-4">
        <label for="page-size" class="text-[9px] font-black uppercase tracking-widest opacity-60">Visualizar</label>
        <select id="page-size" (change)="setSize(+$any($event.target).value)"
          class="bg-white/10 border border-white/20 text-white rounded-xl px-4 py-1.5 text-[10px] font-black outline-none cursor-pointer hover:bg-white/20 transition-all">
          @for (n of sizes; track n) {
            <option [value]="n" [selected]="size() === n" class="text-slate-800">{{ n }} REGISTROS</option>
          }
        </select>
      </div>
      <div class="h-6 w-px bg-white/10"></div>
      <span class="text-[10px] font-black uppercase tracking-[0.3em] opacity-80">
        PÁGINA {{ p.page + 1 }} DE {{ p.lastPage + 1 }} · {{ p.startIndex }}–{{ p.endIndex }} DE {{ p.length }}
      </span>
    </div>
    <div class="flex gap-4">
      <button type="button" (click)="goTo(p.page - 1)" [disabled]="p.page === 0"
        class="px-6 py-2 bg-white/5 hover:bg-white/15 text-white rounded-xl border border-white/10 text-[10px] font-black uppercase tracking-widest transition-all disabled:opacity-30 disabled:cursor-not-allowed cursor-pointer active:scale-95">Anterior</button>
      <button type="button" (click)="goTo(p.page + 1)" [disabled]="p.page >= p.lastPage"
        class="px-8 py-2 bg-blue-600 hover:bg-blue-500 text-white rounded-xl border border-blue-400/40 text-[10px] font-black uppercase tracking-widest transition-all shadow-xl shadow-blue-950/30 disabled:opacity-30 disabled:cursor-not-allowed cursor-pointer active:scale-95">Siguiente</button>
    </div>
  </footer>
</div>
```

Reglas de la tabla:
- **Paginación:** si el endpoint pagina, usar su `Pagination` (`page` base 0, `lastPage`, `startIndex`, `endIndex`, `length`; modelo en `@core/models/consignee-import.model`). Si la lista ya está completa en el cliente, paginar con `paginate(items, page, size)` (hoy en `import-wizard.utils.ts`; moverlo a `@core` al segundo uso). Tamaños `[10, 20, 50]` (100 si el volumen lo justifica). Cambiar filtro o tamaño vuelve a la página 1.
- **Cabecera:** siempre `sticky top-0 z-20` y `scope="col"`; el scroll vive en el contenedor, no en la página.
- **Fila expandible:** el disparador es un `<button>` con `aria-expanded` y `aria-controls` al `id` de la fila de detalle (una abierta a la vez); la fila abierta lleva `bg-blue-50` y la de detalle `bg-slate-50`.
- **Fila clicable completa:** `cursor-pointer` + `active:bg-blue-50` (diálogo de edición); el estado va con texto, no solo color.
- **Estados:** carga con overlay `absolute inset-0 bg-white/60 backdrop-blur-md` y `role="status"`; vacío con una fila `@empty`.
- **Columnas largas:** `max-w-xs truncate`; ocultar columnas secundarias bajo `md` (`hidden md:table-cell`).
