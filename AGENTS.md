# Instrucciones generales para LUMEN

## Propósito y línea base

LUMEN es un proyecto académico de gestión de cursos, usuarios, revisiones, inscripciones y progreso, con tres roles: Alumno, Profesor y Administrador. La entrega reúne un backend académico y un prototipo frontend navegable e independiente, sin integración con la API. Para el contexto consolidado, leer [PROJECT_CONTEXT.md](docs/PROJECT_CONTEXT.md); para requisitos y alcance, el [Informe General](1-Entrega%20Personal/1%20-%20Informe/Lumen_Informe_General.md).

La línea base académica consolidada tras el PR #37 es `f5a4c4f52ab2c1b1cf5cd01fafb2cf25331cd123`. Distinguir siempre esa entrega de las correcciones documentales posteriores, las nuevas verificaciones y los posibles desarrollos personales. El dictamen histórico «APTO CON OBSERVACIONES» no equivale a una aprobación nueva. DOC-003 permanece bloqueado por criterio académico externo.

## Mapa del repositorio

- [1-Entrega Personal](1-Entrega%20Personal/): informe, requisitos, casos de uso y entregables académicos.
- [2-Documentos Oscar](2-Documentos%20Oscar/): guías y material docente de referencia.
- [3-Interfaz](3-Interfaz/README.md): prototipo frontend independiente.
- [4-Codigo](4-Codigo/README.md): backend, persistencia, pruebas y colección HTTP.
- [PROJECT_CONTEXT.md](docs/PROJECT_CONTEXT.md): historia, decisiones y estado consolidado.
- [README principal](README.md): presentación y guía de entrada.
- [Auditoría](AUDITORIA_Y_PLAN_DE_CORRECCIONES.md) y [seguimiento docente](SEGUIMIENTO_ISSUES_DOCENTE.md): hallazgos, rondas, observaciones y cierre.
- [Workflow de GitHub Actions](.github/workflows/verification.yml): verificación automatizada.

## Selección de contexto

Consultar solo las fuentes pertinentes a la tarea, junto con el contexto necesario para preservar la línea base:

| Tarea | Fuentes principales |
|---|---|
| Contexto, historia y decisiones | [PROJECT_CONTEXT.md](docs/PROJECT_CONTEXT.md) |
| Requisitos, reglas y alcance | [Informe General](1-Entrega%20Personal/1%20-%20Informe/Lumen_Informe_General.md) |
| Casos de uso | [Fichas](1-Entrega%20Personal/2%20-%20Requerimientos/1%20-%20Casos%20de%20Uso/) y [consolidado](1-Entrega%20Personal/2%20-%20Requerimientos/1%20-%20Casos%20de%20Uso/Lumen_Actores_CasosDeUso.md) |
| Backend | [Instrucciones específicas](4-Codigo/AGENTS.md) y [guía técnica](4-Codigo/README.md) |
| Persistencia | [Modelo de datos](4-Codigo/MODELO_DE_DATOS.md) |
| Contratos y demostración | [Guía técnica](4-Codigo/README.md) y [Bruno](4-Codigo/bruno/README.md) |
| Frontend | [Guía de interfaz](3-Interfaz/README.md) y código del prototipo |
| Calidad y cierre | [Auditoría](AUDITORIA_Y_PLAN_DE_CORRECCIONES.md) y [seguimiento docente](SEGUIMIENTO_ISSUES_DOCENTE.md) |

## Jerarquía de instrucciones

Este archivo orienta el trabajo general. Dentro de `4-Codigo` rige además [4-Codigo/AGENTS.md](4-Codigo/AGENTS.md), cuyas restricciones específicas deben respetarse íntegramente. Estas instrucciones generales no autorizan acciones que allí estén prohibidas. Ante una contradicción o duda de alcance, detener el cambio afectado y pedir aclaración.

## Invariantes académicas y técnicas

Conservar los **16 casos de uso históricos**; CU-12A y CU-12B, así como CU-14A y CU-14B, son subflujos y RF-27b conserva su identificador. Respetar la arquitectura N-Tier, la separación entre revisión de trabajo y publicación, los permisos y reglas de negocio, los snapshots de auditoría, el control de concurrencia, las inscripciones, el cupo efectivo y el progreso derivado de módulos. Consultar el [Informe General](1-Entrega%20Personal/1%20-%20Informe/Lumen_Informe_General.md), las [fichas](1-Entrega%20Personal/2%20-%20Requerimientos/1%20-%20Casos%20de%20Uso/), el [modelo](4-Codigo/MODELO_DE_DATOS.md) y las [instrucciones del backend](4-Codigo/AGENTS.md) para las condiciones completas. No simplificar esas reglas desde este índice.

## Método de trabajo

Al retomar el proyecto, ofrecer un contexto breve y un roadmap que distinga avances, etapa actual y pendientes. Delimitar el objetivo antes de actuar; distinguir análisis, planificación e implementación. Solicitar autorización antes de ampliar el alcance, respetar las restricciones académicas, mantener trazabilidad, explicar las decisiones importantes, verificar en proporción al cambio e informar resultados y límites.

Las ramas por caso de uso y la revisión cruzada fueron una metodología histórica del equipo. No imponer automáticamente ese flujo a un futuro desarrollo personal.

## Repositorio compartido y Git

Comprobar el estado de Git antes de modificar y preservar el trabajo preexistente. Respetar la autoría compartida; evitar acciones destructivas y no alterar unilateralmente entregables académicos. Crear ramas, tags, forks, commits, hacer push o abrir PR requiere alcance y autorización correspondientes. Mantener la experimentación personal separada de la entrega original. Un fork o repositorio independiente es una decisión posterior, no una acción ya autorizada.

## Seguridad y datos

La API aplica migraciones automáticamente al arrancar: comprobar el destino antes de iniciarla. Utilizar bases temporales para pruebas; no iniciar la API contra `4-Codigo/lumen.db` para comprobaciones rutinarias. Ese archivo local está ignorado por Git: no consultar, trasladar, eliminar ni modificar datos locales valiosos sin autorización. Los datos demo dependen del entorno y la clave JWT se suministra externamente; no incorporar secretos a documentos ni respuestas. La política para el primer Administrador de Production está documentada, pero el repositorio no contiene un procedimiento productivo implementado y verificado.

## Frontend y diseño

El frontend actual es un prototipo independiente. En trabajo visual futuro, consultar su [guía](3-Interfaz/README.md), respetar el alcance aprobado y preservar reglas y flujos pertinentes. Considerar diseño responsive, accesibilidad y movimiento reducido; evitar animaciones o dependencias innecesarias. Figma, rediseño, animaciones avanzadas e integración frontend–API son posibilidades futuras, no compromisos de la entrega académica.

## Pruebas y verificación

La estrategia existente reúne pruebas unitarias y de integración con SQLite temporal, [Bruno](4-Codigo/bruno/README.md), OpenAPI, Scalar, pruebas frontend y [GitHub Actions](.github/workflows/verification.yml). Fechar las nuevas ejecuciones y distinguirlas de resultados históricos. No atribuir recuentos históricos al workflow #22 sin evidencia de ese run.

## Mantenimiento documental

Actualizar [PROJECT_CONTEXT.md](docs/PROJECT_CONTEXT.md) cuando cambie el contexto consolidado y, con autorización, la documentación técnica vigente que corresponda. Preservar los registros históricos de auditoría; no reescribir retrospectivamente evidencias académicas. Mantener identificadores de requisitos y casos de uso, referenciar fuentes en lugar de duplicarlas y distinguir propuestas de decisiones aprobadas. Crear documentos especializados adicionales solo con justificación y autorización.

## Entornos y cierre de tareas

Distinguir PC y notebook cuando el entorno afecte la tarea. Preferir rutas relativas al repositorio. Al cerrar una tarea importante, informar objetivo, resultado, archivos modificados, validaciones, limitaciones, decisiones, pendientes, estado de Git y próximo paso recomendado.
