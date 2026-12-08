# Diagnóstico de sesiones reales

Todo lo de este archivo es **solo lectura**. Para cambiar una fila o una sesión se usa el portal o el método del
servicio; nunca SQL.

## Cómo consultar

En local, con `php artisan tinker` alimentado desde un archivo (evita problemas de comillas en la terminal):

```bash
docker exec -i qdoora-api php artisan tinker < /ruta/consulta.php
```

En QA no se entra a la base con un cliente: se usa la misma consulta vía `docker exec` en el contenedor de la API
por SSM (ver `qdoora-despliegue`). No copies RUT ni nombres al chat ni a informes: reporta conteos y códigos.

### 1. Sesiones de Soporte y su avance

```php
$rows = DB::table('import_sessions as s')
    ->whereIn(DB::raw('s.origin::text'), ['consigneeImport', 'supplierImport', 'employeeImport', 'issuerImport', 'disbursementImport', 'payableDisbursementImport', 'accountAuxiliaryImport'])
    // ->where('s.company_id', 5)
    ->orderBy('s.id')
    ->get(['s.id', 's.company_id', 's.origin', 's.status', 's.format_code', 's.total_rows', 's.updated_at', 's.snapshot_path', 's.execution_log']);
foreach ($rows as $r) {
    $counts = DB::table('import_items')->where('session_id', $r->id)
        ->selectRaw('status, count(*) c')->groupBy('status')->pluck('c', 'status')->all();
    $log = json_decode($r->execution_log ?? '[]', true) ?: [];
    echo implode(' | ', [$r->id, 'empresa ' . $r->company_id, $r->origin, $r->status, $r->format_code,
        'filas ' . $r->total_rows, 'última actividad ' . $r->updated_at, 'corridas ' . count($log),
        'importadas ' . array_sum(array_column($log, 'imported')), 'respaldo ' . ($r->snapshot_path ? 'sí' : 'no'),
        json_encode($counts)]) . PHP_EOL;
}
```

### 2. Qué detiene a una sesión (problemas por código)

```php
$sid = 1; // id de la sesión
$issues = [];
DB::table('import_items')->where('session_id', $sid)->whereIn('status', ['pending', 'edited', 'failed'])
    ->get(['validation_errors', 'validation_warnings', 'status'])
    ->each(function ($i) use (&$issues) {
        foreach (json_decode($i->validation_errors ?? '[]', true) ?: [] as $e) { $issues['error ' . $e['code']] = ($issues['error ' . $e['code']] ?? 0) + 1; }
        foreach (json_decode($i->validation_warnings ?? '[]', true) ?: [] as $w) {
            if (($w['level'] ?? null) === 'warning' && !($w['verified'] ?? false)) { $issues['advertencia ' . $w['code']] = ($issues['advertencia ' . $w['code']] ?? 0) + 1; }
        }
        if ($i->status === 'failed') { $issues['failed'] = ($issues['failed'] ?? 0) + 1; }
    });
arsort($issues);
echo json_encode($issues) . PHP_EOL;
echo 'omitidas ' . json_encode(DB::table('import_items')->where('session_id', $sid)->whereNotNull('skip_reason')
    ->selectRaw('skip_reason, count(*) c')->groupBy('skip_reason')->pluck('c', 'skip_reason')) . PHP_EOL;
echo 'fallas ' . json_encode(DB::table('import_items')->where('session_id', $sid)->where('status', 'failed')
    ->selectRaw('failure_message, count(*) c')->groupBy('failure_message')->pluck('c', 'failure_message')) . PHP_EOL;
```

### 3. Estado del asistente y requisitos de una empresa

```php
$companyId = 5;
echo json_encode(app(\App\Services\Aduana\ImportWizard\ImportWizardService::class)->overview($companyId)['steps']) . PHP_EOL;
foreach ([\App\Services\Aduana\ConsigneeImport\ConsigneeImportService::class, \App\Services\Aduana\SupplierImport\SupplierImportService::class,
          \App\Services\Aduana\EmployeeImport\EmployeeImportService::class, \App\Services\Aduana\IssuerImport\IssuerImportService::class] as $svc) {
    echo class_basename($svc) . ' ' . json_encode(app($svc)->requirements($companyId)) . PHP_EOL;
}
```

### 4. Sesiones por estado, pausa y purga (solo lectura)

```php
$origins = ['consigneeImport', 'supplierImport', 'employeeImport', 'issuerImport', 'disbursementImport', 'payableDisbursementImport', 'accountAuxiliaryImport'];
// Sesiones por estado (incluye paused), con marca de finalización y filas ya purgadas
$rows = DB::table('import_sessions')->whereIn(DB::raw('origin::text'), $origins)
    ->orderBy('id')->get(['id', 'company_id', 'origin', 'status', 'finalized_at', 'purged_imported_count', 'updated_at', 'target_account_id']);
foreach ($rows as $r) {
    $counts = DB::table('import_items')->where('session_id', $r->id)->selectRaw('status, count(*) c')->groupBy('status')->pluck('c', 'status')->all();
    echo implode(' | ', [$r->id, 'empresa ' . $r->company_id, $r->origin, $r->status, 'finalizada ' . ($r->finalized_at ?? 'nunca'),
        'purgadas ' . $r->purged_imported_count, 'actividad ' . $r->updated_at, json_encode($counts)]) . PHP_EOL;
}
// Respaldos de una sesión
$sid = 1;
foreach (DB::table('import_session_backups')->where('session_id', $sid)->orderBy('id')->get(['id', 'kind', 'reason', 'path', 'rows_count', 'imported_count', 'created_at']) as $b) {
    echo implode(' | ', [$b->id, $b->kind, $b->reason, $b->rows_count . ' filas', $b->imported_count . ' importadas', $b->created_at, $b->path]) . PHP_EOL;
}
// El objeto existe en S3 (no imprime su contenido: tiene datos personales)
$s3 = app(\App\Services\Util\S3FileService::class);
foreach (DB::table('import_session_backups')->where('session_id', $sid)->pluck('path') as $p) {
    echo $p . ' → ' . (strlen((string) $s3->getContent($p)) > 0 ? 'existe' : 'VACÍO') . PHP_EOL;
}
// Coherencia tras una purga: filas importadas que quedan + purgadas = importadas del último snapshot `purge`
$remaining = DB::table('import_items')->where('session_id', $sid)->where('status', 'imported')->count();
$purged = DB::table('import_sessions')->where('id', $sid)->value('purged_imported_count');
$last = DB::table('import_session_backups')->where('session_id', $sid)->where('kind', 'snapshot')->orderByDesc('id')->first();
echo "importadas en base $remaining + purgadas $purged; último snapshot " . ($last->imported_count ?? 'ninguno') . PHP_EOL;
// Filas importadas conservadas porque su grupo de sucursales tiene hermanas sin importar
$kept = DB::table('import_items')->where('session_id', $sid)->where('status', 'imported')->whereNotNull('group_key')
    ->whereIn('group_key', fn ($q) => $q->select('group_key')->from('import_items')->where('session_id', $sid)->where('status', '!=', 'imported')->whereNotNull('group_key'))->count();
echo "importadas conservadas por grupo $kept" . PHP_EOL;
```

`S3FileService` es el que usa `ImportSessionService`. No imprimas el contenido de los respaldos: reporta conteos y
rutas, no filas.

**Retención de respaldos (solo lectura).** A lo más un original y un snapshot vivos por sesión:

```php
$origins = ['consigneeImport', 'supplierImport', 'employeeImport', 'issuerImport', 'disbursementImport', 'payableDisbursementImport', 'accountAuxiliaryImport'];
// Respaldos vivos vs reemplazados/eliminados por sesión
$b = DB::table('import_session_backups as b')->join('import_sessions as s', 's.id', '=', 'b.session_id')
    ->whereIn(DB::raw('s.origin::text'), $origins)
    ->selectRaw("b.session_id, s.status, b.kind,
        count(*) filter (where b.superseded_at is null and b.deleted_at is null) as vivos,
        count(*) filter (where b.superseded_at is not null) as reemplazados,
        count(*) filter (where b.deleted_at is not null) as eliminados")
    ->groupBy('b.session_id', 's.status', 'b.kind')->orderBy('b.session_id')->get();
foreach ($b as $r) { echo implode(' | ', [$r->session_id, $r->status, $r->kind, "vivos $r->vivos", "reemplazados $r->reemplazados", "eliminados $r->eliminados"]) . PHP_EOL; }
// Sesiones con más de un snapshot vivo (no debería haber: `writeSnapshot` reemplaza todos los vivos; si aparece, revisa ese camino)
echo 'con más de un snapshot vivo: ' . json_encode(DB::table('import_session_backups')->where('kind', 'snapshot')->whereNull('superseded_at')->whereNull('deleted_at')
    ->groupBy('session_id')->havingRaw('count(*) > 1')->pluck('session_id')) . PHP_EOL;
// Reemplazados cuyo borrado en S3 falló (la purga los reintenta)
echo 'reemplazados sin borrar de S3: ' . DB::table('import_session_backups')->whereNotNull('superseded_at')->whereNull('deleted_at')->count() . PHP_EOL;
// Snapshots vivos de completadas con filas no importadas SIN redactar (los corrige imports:redact-completed-snapshots)
$reader = app(\App\Services\Imports\ImportSnapshotReader::class);
foreach (DB::table('import_session_backups as b')->join('import_sessions as s', 's.id', '=', 'b.session_id')
    ->where('s.status', 'completed')->where('b.kind', 'snapshot')->whereNull('b.superseded_at')->whereNull('b.deleted_at')
    ->get(['b.id', 'b.session_id', 'b.path', 'b.format']) as $x) {
    $sin = 0;
    foreach ($reader->items($x->path, $x->format) as $row) { $sin += (($row['status'] ?? null) !== 'imported' && !($row['redacted'] ?? false)) ? 1 : 0; }
    if ($sin > 0) { echo "sesión $x->session_id respaldo $x->id: $sin filas no importadas sin redactar" . PHP_EOL; } // solo conteos
}
```

**Comandos de datos** (simulan por defecto; `--fix` aplica; los corre **el usuario**, nunca el agente; tras ellos
repite las consultas):

| Comando | Qué hace |
|---|---|
| `imports:backfill-backup-counts` | Recalcula `rows_count`/`imported_count` de los snapshots JSON antiguos (quedaron en 0), para que el visor ofrezca «Ver filas» |
| `imports:delete-aborted-backups` | Borra archivo, respaldos y filas de las canceladas con el modelo anterior; salta (y avisa) las que importaron filas |
| `imports:redact-completed-snapshots` | Reescribe el snapshot vivo de las `completed` sin RUT ni nombres en las filas no importadas |
| `imports:purge-closed-items` | La purga diaria (`--days=30`, `--session=ID`); `--days=0` solo en `local`/`testing` |

### Pasos del asistente en «No aplica» (solo lectura)

```php
// Pasos declarados «No aplica» por empresa, con su motivo (texto libre de Soporte: no lo copies fuera del reporte)
foreach (DB::table('import_step_marks as m')->leftJoin('users as u', 'u.id', '=', 'm.marked_by')
    ->where('m.kind', 'not_applicable')->orderBy('m.company_id')->orderBy('m.step_code')
    ->get(['m.company_id', 'm.step_code', 'm.reason_type', 'm.reason', 'u.name as marcado_por', 'm.updated_at']) as $m) {
    echo implode(' | ', ['empresa ' . $m->company_id, $m->step_code, $m->reason_type ?? 'sin tipo', $m->reason ?? 'sin motivo registrado', $m->marcado_por, $m->updated_at]) . PHP_EOL;
}
```

### 5. Códigos SIGAD (solo lectura)

```php
$base = DB::table('third_company_external_codes');
// Códigos sin cuenta (históricos): candidatos al backfill
echo 'sin cuenta ' . json_encode((clone $base)->whereNull('node_id')->selectRaw('type, count(*) c')->groupBy('type')->pluck('c', 'type')) . PHP_EOL;
// Huérfanos: apuntan a una cuenta que ya no existe (para subcuentas, repite con 'subcuenta' y cont_sub_accounts)
echo 'huérfanos cuenta ' . (clone $base)->where('node_type', 'cuenta')
    ->whereNotExists(fn ($q) => $q->select(DB::raw(1))->from('cont_accounts')->whereColumn('cont_accounts.id', 'third_company_external_codes.node_id'))->count() . PHP_EOL;
// Auxiliares con varios códigos (N cuentas es válido; dos en la misma cuenta no puede ocurrir)
$multi = (clone $base)->whereNotNull('node_id')->selectRaw('third_company_id, count(*) c')->groupBy('third_company_id')->havingRaw('count(*) > 1')->get();
echo 'auxiliares con varios códigos ' . $multi->count() . ' (máx ' . ($multi->max('c') ?? 0) . ')' . PHP_EOL;
// GENERAL sin asociación: código de la importación por cuenta que quedó sin cuenta
echo 'GENERAL sin cuenta ' . (clone $base)->where('type', 'GENERAL')->whereNull('node_id')->count() . PHP_EOL;
```

Reporta solo conteos y tipos; no copies códigos ni auxiliares.

**Backfill.** `docker exec qdoora-api php artisan aduana:backfill-external-code-nodes` (simulación: solo informa)
y luego `... --fix` (escribe). Asigna la cuenta maestra a los códigos de rol y, a los `GENERAL`, la cuenta de la
sesión que los importó (las cuentas extra del mismo auxiliar reciben fila propia). Informa sin cuenta maestra,
conflictos de unicidad (no se tocan) y los que quedan como histórico. Corre la simulación primero en cada ambiente
tras migrar y revisa los conflictos antes de `--fix`.

**Gotcha del worker.** Tras cambiar código de importaciones reinicia el contenedor `queue-worker`
(`docker restart queue-worker`, o su equivalente en el ambiente): si no, el job corre la lógica vieja y guarda
códigos **sin cuenta**, que reaparecen en la consulta «sin cuenta».

## Cómo leer el resultado

| Situación | Significado | Qué hacer |
|---|---|---|
| `in_progress` con filas `ready` y 0 corridas | Se trabajó pero nunca se ejecutó | Ejecutar desde el portal; las demás filas se siguen trabajando después |
| `in_progress` con corridas y filas `imported` | Ejecución parcial: quedan filas por corregir | Corregir lo pendiente y volver a ejecutar; no se pierde lo importado |
| `processing` con `updated_at` de hace > 10 min | Worker caído | Abrir la sesión en el portal (o llamar `findSession`): vuelve sola a `in_progress`. Revisar `queue-worker` |
| `paused` | Finalizada con filas por retomar (o pausada por la purga a los 30 días con importadas) | Normal: las filas siguen en la base. Reanudar desde el portal para trabajarlas (revalida las filas); revisa `finalized_at` y `purged_imported_count` |
| `paused` con `review_due` (sin actividad > 180 días) | Nadie la retomó; «Por revisar» en el asistente. No se borra sola | Pedir a Soporte que decida: **Reanudar** o **Cerrar definitivamente** (solo con importadas; irreversible, descarta las filas no importadas) |
| «No deja abrir otra sesión» (409 «ya tiene una sesión de importación») | Solo se admite una sesión no cancelada y un archivo por importación (por cuenta en el paso 7) | Retomar/reanudar la existente; `replace` no aplica si ya importó filas. Solo se cancela sin importadas |
| El paso 7 sigue bloqueado (`PREREQUISITE_PENDING` / «Complete primero») | Un paso previo (1 a 6) nunca se finalizó (`in_progress` sin `finalized_at`) o no tiene sesión | Finalizar ese paso (basta que quede `paused`); un paso reanudado ya cuenta como resuelto |
| Reanudar falla en el paso 7 | Hay otra sesión por cuenta abierta (`guardResume`) | Finalizar la otra antes de reanudar esta |
| Varias `aborted` seguidas del mismo origen | Se reemplazó una sesión sin importadas o se canceló: `aborted` ya significa «sin archivo ni filas» | Normal; **no queda respaldo** (salvo una cancelada con el modelo anterior que importó filas: su respaldo se conserva). Si una `aborted` aún tiene respaldos vivos, `imports:delete-aborted-backups` |
| `in_progress` con `updated_at` cercano a 30 días | La purga nocturna la pausará si ya importó filas, o la cancelará y borrará todo (`wipeSession`) si no importó ninguna | Avisar a Soporte: retomarla (cualquier edición renueva la actividad), ejecutar lo listo o finalizar |
| Un paso del asistente figura «No aplica» sin motivo (`reason_type` y `reason` nulos; «Sin motivo registrado») | Marca anterior a la migración `2026_12_08_130000` | No la edites por SQL: pedir a Soporte que quite la marca (`DELETE .../not-applicable`) y la declare de nuevo con tipo y motivo |
| Paso «No aplica» con `not_done` («Pendiente de hacer») | Soporte declaró que la importación no se realizó y se hará después | Seguimiento: debe importarse; el paso 7 ya está habilitado sin esos auxiliares |
| «No aplica» rechazado (409 «El paso ya tiene actividad…») | El paso ya tiene sesión | Trabajar o cancelar la sesión; «No aplica» solo vale en un paso `pending` |
| `ready` > 0 pero Ejecutar rechazado | Falta requisito (maestra ausente, sin RUT o distinta del archivo) | Ver `requirements` y `account_check`; resolver en la barra de cuenta |

## Código → acción en el portal

| Código | Acción |
|---|---|
| `RUT_REQUIRED` (roles) | Abrir la fila: elegir una ficha candidata o escribir el RUT. Si son cientos, el portal no tiene carga masiva de RUT: es una **mejora** (ver recetas.md) |
| `RUT_INVALID`, `DOCUMENT_INVALID` | Corregir el RUT u omitir la fila (RUT de relleno como `77777777`) |
| `CODE_DUPLICATED`, `RUT_DUPLICATED` | Omitir una de las filas repetidas; la otra se libera sola |
| `CODE_IN_USE`, `AUX_HAS_OTHER_CODE` | El código está tomado en esa cuenta o el auxiliar ya tiene otro código en ella: corregir el código o omitir |
| `NAME_EXISTS_WITH_RUT` | Importación por cuenta: «Crear ficha nueva en esta cuenta» (homónimo, queda `HOMONYM_CREATED`) o renombrar/omitir. En roles (Desembolsos): renombrar u omitir |
| `AUXILIARY_NOT_FOUND` | Cuenta con RUT sin RUT en el archivo: «Usar este RUT» con una candidata, «Crear ficha nueva» o corregir el RUT |
| `HOMONYM_CREATED` | Verificar que la ficha de concepto nueva no es la misma que la que tiene RUT |
| `AUX_KIND_MISMATCH` | El código es de una ficha del tipo contrario a la cuenta: corregir el código u omitir |
| Verificación de la cuenta sin selector de tipo habilitado | Leer `force_block_reason`: `has_associations`, `master_requires` u `own_import_role`; no es un fallo, es la regla |
| 422 al confirmar con `force_kind` | El escenario está bloqueado o `can_force` es false: no se salta forzando el tipo |
| `NAME_DIFFERS` | Elegir "Conservar el nombre existente" o "Reemplazar por el del archivo" |
| `BROKEN_CHARACTERS` | Verificar la sugerencia (una o en bloque) o corregir el texto (cierra la advertencia) |
| `BRANCH_PENDING` | "Usar esta sucursal" en la fila que se importa; las demás quedan descartadas |
| `MUNICIPALITY_REQUIRED` | Elegir la comuna del Anexo 51 en el diálogo |
| `EMAIL_INVALID`, `LEGAL_REP_*`, `ADDRESS_REQUIRED`, `NAME_REQUIRED` | Corregir en el diálogo de la fila u omitirla |
| `failed` | Leer `failure_message`; corregir y volver a ejecutar. Un mensaje genérico ("Error inesperado…") exige revisar el log del worker por `session_id` e `item_id` |

## Foto de referencia (local, empresa 5, 2026-11-26)

Sirve para reconocer patrones, no como dato vigente: vuelve a consultar.

| Sesión | Origen | Estado | Filas por estado | Problema principal |
|---|---|---|---|---|
| 1 | consignatarios | `in_progress`, nunca ejecutada | 2.764 ready · 146 pending · 11 edited · 6 skipped (inactive) | `BRANCH_PENDING` 50, `EMAIL_INVALID` 40, `MUNICIPALITY_REQUIRED` 22 |
| 6 | empleados | `in_progress`, 2 corridas | 94 imported · 32 pending · 3 edited | `RUT_REQUIRED` 27, `RUT_DUPLICATED` 8 |
| 8 | emisores | `in_progress`, 1 corrida | 6 imported · 98 pending | `RUT_REQUIRED` 97 |
| 9 | proveedores | `in_progress`, 1 corrida | 73 imported · 423 pending · 17 edited · 2 skipped | `RUT_REQUIRED` 440 |

Lectura: en los roles, el cuello de botella es el RUT que SIGAD no exporta; en consignatarios, la sesión lleva
semanas lista para ejecutar y, sin actividad en 30 días, la purga la cancelará con todo su contenido (sin importadas) o la pausará (con importadas).

## Receta de certificación (purga de una sesión pausada)

Para comprobar de punta a punta que la purga respalda antes de borrar. La corre **el usuario**, no el agente, en un
ambiente de `config('imports.zero_days_environments')` (`local`, `testing`): `--days=0` solo vale ahí y en cualquier otro el mínimo es 1 día:

1. Finalizar la sesión desde el portal (queda `paused`; snapshot `finalized`).
2. Simular la purga con `docker exec qdoora-api php artisan imports:purge-closed-items --session=ID --days=0`
   (solo esa sesión).
3. Verificar en las consultas 4: nuevo snapshot `purge` en `import_session_backups`, el objeto existe en S3,
   `importadas en base + purgadas` es consistente con `imported_count` del snapshot y las filas no ejecutadas
   siguen en la base (más las importadas conservadas por grupo).
4. Abrir la pestaña Historial del portal: lista el respaldo y el visor muestra las filas importadas purgadas
   (paginadas, con búsqueda).
