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
    ->whereIn(DB::raw('s.origin::text'), ['consigneeImport', 'supplierImport', 'employeeImport', 'issuerImport'])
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

## Cómo leer el resultado

| Situación | Significado | Qué hacer |
|---|---|---|
| `in_progress` con filas `ready` y 0 corridas | Se trabajó pero nunca se ejecutó | Ejecutar desde el portal; las demás filas se siguen trabajando después |
| `in_progress` con corridas y filas `imported` | Ejecución parcial: quedan filas por corregir | Corregir lo pendiente y volver a ejecutar; no se pierde lo importado |
| `processing` con `updated_at` de hace > 10 min | Worker caído | Abrir la sesión en el portal (o llamar `findSession`): vuelve sola a `in_progress`. Revisar `queue-worker` |
| Varias `aborted` seguidas del mismo origen | Se reemplazó la sesión (`replace`) o se canceló | Normal; queda su respaldo |
| `in_progress` con `updated_at` cercano a 30 días | La purga nocturna la abortará | Avisar a Soporte: retomarla (cualquier edición renueva la actividad) o ejecutar lo listo |
| `ready` > 0 pero Ejecutar rechazado | Falta requisito (maestra ausente, sin RUT o distinta del archivo) | Ver `requirements` y `account_check`; resolver en la barra de cuenta |

## Código → acción en el portal

| Código | Acción |
|---|---|
| `RUT_REQUIRED` (roles) | Abrir la fila: elegir una ficha candidata o escribir el RUT. Si son cientos, el portal no tiene carga masiva de RUT: es una **mejora** (ver recetas.md) |
| `RUT_INVALID`, `DOCUMENT_INVALID` | Corregir el RUT u omitir la fila (RUT de relleno como `77777777`) |
| `CODE_DUPLICATED`, `RUT_DUPLICATED` | Omitir una de las filas repetidas; la otra se libera sola |
| `CODE_IN_USE`, `AUX_HAS_OTHER_CODE` | El código o el auxiliar ya están tomados en la empresa: corregir el código o omitir |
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
semanas lista para ejecutar y la purga la abortará si no tiene actividad en 30 días.
