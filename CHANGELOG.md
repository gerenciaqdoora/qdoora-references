# Historial de Cambios (Changelog) - qdoora-references

Todos los cambios notables de este proyecto serán documentados en este archivo.

---

- [2026-12-09] docs(reglas): reimportar un paso de importación de Soporte cuando la cuenta maestra cambia de tipo de auxiliar (auxiliary_kind por sesión, única excepción a un archivo por importación)

- [2026-12-08] docs(importaciones): regla de «No aplica» con motivo y pendiente §35 de validación legal de la conservación

- [2026-12-08] docs(importaciones): reglas de retención y cierre de respaldos, excepción de conservación en PENDIENTE §31 y memoria

- [2026-12-08] docs(reglas): sesión de importación única y reanudable (reglas de backend y Soporte, decisión en MEMORY y retención de respaldos en PENDIENTE 31)

- [2026-12-08] docs(reglas): la resolución de fila de la importación por cuenta es solo create_new (se retira use_existing y RESOLUTION_INVALID)

- [2026-12-07] docs(reglas): códigos SIGAD por asociación auxiliar-cuenta (CodeNode, backfill, unicidad de fichas por tipo de documento, tipo forzado y resolución de fila), reglas de la verificación y del diálogo de fila en el Portal Soporte y gotcha 28 en la memoria del proyecto

- [2026-12-07] docs(reglas): importaciones por rol con tipo de auxiliar como parámetro (base CodeNameRoleImportService, create_with_rut, origen nuevo en cuatro puntos), worker de cola con código en memoria, cifras de importaciones del Portal Soporte sin valores fijos y pasos vigentes del asistente de Aduana

- [2026-12-07] docs(reglas): patrón de acción masiva sobre filas de importación en SUPPORT_RULES

- [2026-12-06] docs(reglas): roles del auxiliar como dato, Desembolso de concepto y pendiente del correo de bienvenida

- [2026-12-05] docs(reglas): vista inversa de asociaciones auxiliar-cuenta desde el plan de cuentas (botón AUX) en reglas de backend y cliente

- [2026-12-05] docs(reglas): ficha CUE y asociaciones de cuentas del auxiliar (cont_auxiliary_accounts, bloqueo solo para los 4 roles, company_id forzoso), patrón de lista con buscador desde 5 y paginación desde 10 en diálogos, y anchos por columna, celda multiline_badge y acciones angostas en generic-table

- [2026-12-05] docs(reglas): registrar los badges de acción de generic-table (badgeConfig), la ficha de auxiliar por secciones en el Portal Cliente y las actualizaciones parciales del auxiliar en el backend

- [2026-11-26] docs(skills): publicar qdoora-support-sesion-import (sesiones de importación masiva del Portal Soporte) y actualizar qdoora-ui-ux-master (criterios de calidad UX/UI y layout estándar de tablas de Soporte) desde suite-agents 692b9fd

- [2026-11-16] docs(reglas): PENDIENTE §27-28 (devolución de saldo por despacho en Tesorería), §32 (cookies HttpOnly frente a tokens en sessionStorage) y §33 (unicidad del correlativo de despacho); regla de layout estándar de tablas en el Portal Soporte

- [2026-11-11] docs(pendiente): ampliar §31 (conservación de respaldos de importación en S3) a proveedores, empleados y emisores

- [2026-11-10] docs(soporte): regla de confirmación obligatoria con ConfirmService en Portal Soporte

- [2026-11-10] docs(pendiente): importación masiva de consignatarios — columnas SIGAD sin destino, casos borde de consignatario ⇒ cliente y plazo de conservación de respaldos (§29-31)

- [2026-10-22] docs(pendiente): registrar §26 para sacar Node 20 (EOL) de la imagen de qdoora-api y de fuse-demo tras el boletín de seguridad de Node de octubre 2026

- [2026-10-21] docs(reglas): baja reversible de usuarios de trabajo — ofuscar correo, SoftDeletes en suscriptor_team_users para liberar el cupo, conservar usuario y permisos, gotcha del 404 en logAndResponse y escape del nombre en el diálogo

- [2026-10-21] docs(pendiente): cerrar la baja de usuarios de trabajo (§24) y registrar la reactivación desde cliente y soporte (§25)

- [2026-10-21] docs(pendiente): registrar que eliminar y editar usuarios de trabajo no tiene backend y que el botón de eliminar no hace nada (§24)

- [2026-10-21] docs(pendiente): registrar el dashboard home con companyId fijo en 1 que ignora la empresa seleccionada (§23)

- [2026-10-21] docs(reglas): usuarios de trabajo nacen sin permisos (crearUsuarioTrabajo no normaliza), plantillas validan sus códigos contra allowedSubmoduleCodes y se cierra el pendiente §23 del permiso review por defecto

- [2026-10-21] docs(reglas): herencia de permisos por plantilla de rol (el usuario persiste solo extras, matriz granted/inherited calculada por el backend) y caso abierto del permiso review por defecto en PENDIENTE

- [2026-10-20] feat(skills): nueva habilidad qdoora-subscriber-plan (suscriptores, planes, módulos, tramos, cupos, plazos y vencimiento) publicada desde suite-agents 2bb05fd y registrada en el mapa de activación

- [2026-10-20] docs(reglas): suscripciones y planes — tramos por defecto, cambio de plan con historial, normalizaPermisosUsuario destructivo y bloqueo 402

- [2026-10-20] chore(git): ignorar .DS_Store en todo el repositorio y dejar de versionar los existentes

- [2026-10-20] docs(despliegue): qdoora-despliegue con QA en EC2 compartido, pipeline ECR + SSM, seguridad y alertas, diseño de producción en ECS; PENDIENTE §21 rotación de secretos y §22 cierre del endurecimiento

- [2026-10-10] docs(pendientes): condiciones de cancelación de facturas y pago de documentos en tesorería (ítem 19) para validar con un analista

- [2026-10-09] docs(reglas): edición de tesorería en el lugar con bloqueo por conciliación y colores de dominio con badgeColors

- [2026-10-09] docs(rules): sesiones JWT con user_sessions y auth.session, claims reales del JWT y rutas de autenticación en los portales

- [2026-09-30] docs: documentar en el README la instalación de graphify con graphify-setup.sh

- [2026-09-30] feat(agent): graphify-setup.sh instala la skill graphify si falta, guía la instalación del CLI y usa la ruta real de graphify en los hooks

- [2026-09-30] feat(agent): agregar graphify-setup.sh para preparar graphify en máquinas nuevas y regla de respaldo sin grafo en AGENT_BASE

- [2026-09-30] feat(agent): integrar graphify como base de consulta de Claude y Codex (sección en AGENT_BASE, gotcha #23 en MEMORY y script graphify-sync.sh)

- [2026-09-30] refactor(agent): fusionar qdoora-cloud-devops-engineer y qdoora-docker-compose-expert en qdoora-despliegue

- [2026-09-30] refactor(agent): retirar qdoora-technical-scribe-documentarian; el protocolo de documentación viva pasa a AGENT_BASE.md (sección 5)

- [2026-09-30] refactor(agent): reemplazar skills genéricas por las universales de suite-agents, perfil del proyecto en AGENT_BASE y retiro de GEMINI.md

- [2026-09-30] refactor(agent): publicar skills de negocio con prefijo qdoora- desde suite-agents y sincronización que respeta enlaces externos

- [2026-09-15] docs[knowledge]: actualización de reglas de memoria, estándares backend/frontend y refinamiento de skills contables y de seguridad

- [2026-09-07] docs(rules): documentar reglas de libros de certificacion sii, guia 52, folios caf y pendientes

- [2026-08-26] docs(agent): actualizar reglas de backend y pendientes

- [2026-08-18] docs(rules): documentar gotchas de testing, proteccion de bd y reglas de backend

- [2026-08-12] docs(agent): actualizar reglas backend memoria y agregar skill qdoora-new-guided-tour

- [2026-08-06] docs(agent): actualizar reglas y habilidades de referencia

- [2026-08-06] feat(agent): agregar skill erp-technical-auditor y actualizar catastro de reglas

- [2026-08-05] feat(agent): agregar skill new-accounting-process y actualizar reglas contables y evals

- [2026-07-31] docs(agent): actualizar reglas base, catastro de skills y manuales de referencia

- [2026-06-22] docs(previred): agregar plan de previred y documentar regla de relaciones intermodulos en backend

- [2026-05-28] refactor(skills): fusionar habilidades de superpowers con qdoora

- [2026-05-28] docs(rules): agregar estandar de layout bento grid en Frontend.md

- [2026-05-28] feat(agent): integrar superpowers de manera opcional en la sincronización

- [2026-05-28] docs: actualizar reglas frontend con estandar de HeaderPremiumComponent

- [2026-05-26] docs(security): agregar reporte de hallazgos de auditoria

- [2026-05-26] docs(ia): rediseñar diagramas de secuencia Mermaid y agregar Prompt Executor

- [2026-05-26] docs: actualizar reglas de estructura de modulos en Support.md

- [2026-05-26] docs(rules): actualizar directrices sobre el uso de NotificationService y QdooraAlertService en Support.md

- [2026-05-26] docs(rules): documentar patron de alertas atomicas y seguras en support.md

- [2026-05-25] docs[agent]: actualizar documentacion del planificador y evaluaciones

- [2026-05-25] docs(agent): formatear reglas globales y completar prompt-executor-master

- [2026-05-25] docs(rules): documentar estandar de Route Resolvers en portal de soporte

- [2026-05-25] docs(workflow): agregar protocolo de secuencia obligatorio de Agunsa

- [2026-05-24] docs[agent]: actualizar reglas globales de desarrollo y estandarización frontend

- [2026-05-22] feat(agent/skills): crear habilidad erp-data-modeler para diseño avanzado de PostgreSQL

- [2026-05-22] refactor(agent/rules): unificar reglas globales, mover lógicas de negocio (Nómina/Aduana) a sus dominios y consolidar orquestadores (SRP)

- [2026-05-22] refactor(agent): transformar erp-electronic-invoicing y erp-customs en Business Domain Skills puras

- [2026-05-22] feat(agent): crear habilidad angular-shared-components-expert con catastro de UI de Fuse

- [2026-05-22] refactor(agent): transformar erp-nomina-expert y global-parameters en Business Domain Skills sin codigo tecnico

- [2026-05-22] refactor(agent): transformar erp-accounting-expert en Business Domain Skill sin codigo especifico

- [2026-05-22] refactor(agent): potenciar prompt architect usando planning mode y eliminar workflow redundante prompt-protocol

- [2026-05-22] chore(agent): evitar copiar reglas y workflows redundantes a la carpeta .claude

- [2026-05-22] refactor(agent): reorganizar reglas de backend en skills srp y robustecer rbac en security-iam-expert

- [2026-05-22] feat(agent): integrar límites de ahorro de tokens y nuevos vectores de auditoría de seguridad

- [2026-05-19] docs(rules): actualizar estándares y reglas de ingeniería backend, frontend, soporte y globales

- [2026-05-19] docs(rules): actualizar estandares de backend y frontend para liquidaciones

- [2026-05-18] docs[walkthrough]: documentar correccion de asignacion masiva de previsionales

- [2026-05-18] docs[walkthrough]: registrar invalidador por dirty checking y parametro force de regeneracion

- [2026-05-18] docs[walkthrough]: documentar refactorizacion centralizada de MIME types en S3FileService

- [2026-05-18] docs[walkthrough]: documentar adaptacion de liquidacion de sueldo chilena, formateo de RUT y base64 logo

- [2026-05-18] docs[walkthrough]: documentar mecanismo de autoreparacion S3 de paths obsoletos en el walkthrough

- [2026-05-18] docs[frontend]: documentar regla maestra y estandar de uso de SecureTabService en Frontend.md

- [2026-05-18] docs[walkthrough]: actualizar explicacion de bypass de popup blocker para visualizacion inline en nueva pestaña

- [2026-05-18] docs[frontend]: clarificar reglas de uso entre notification-service y app-shared-alert

- [2026-05-18] docs[frontend]: registrar estandares de notificaciones stacked simultaneas

- [2026-05-15] docs(manual): integrar reporte de auditoría de integridad del modelo de datos para liquidación

- [2026-05-15] docs(manual): detallar fórmulas específicas de gratificación en borrador

- [2026-05-15] docs(manual): corregir sincronización de lógica de gratificación en borrador

- [2026-05-15] docs(manual): actualizar lógica de gratificación y base de horas extras en borrador de cálculo

- [2026-04-30] docs[support]: actualización de estándares para gestión administrativa de clientes

- [2026-04-26] docs(rules): agregar protocolo de refinamiento de prompts @[/qdoora-workflow-protocol]

- [2026-04-26] docs: agregar README detallado con guías de Rules y Agent configuration

