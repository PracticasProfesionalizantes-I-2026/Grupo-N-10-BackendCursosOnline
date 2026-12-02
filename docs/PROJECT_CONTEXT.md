# Contexto del proyecto LUMEN

**Estado de este índice:** contexto documental consolidado con corte al 01/12/2026.  
**Línea base académica:** `f5a4c4f52ab2c1b1cf5cd01fafb2cf25331cd123`.

Este archivo orienta la lectura de fuentes existentes. No reemplaza el Informe General, las fichas de casos de uso, el modelo de datos ni las auditorías. Distingue implementación observada, resultados históricos y cuestiones pendientes; no certifica una ejecución actual.

## A. Propósito y alcance

LUMEN es un proyecto académico de Práctica Profesionalizante I de la Tecnicatura Superior en Desarrollo de Software, desarrollado por Rodrigo Gabriel Astore y Nahuel Ferrino. Busca ordenar la gestión de usuarios, cursos, revisiones, inscripciones y progreso que, de otro modo, queda dispersa entre herramientas. Sus roles son Alumno, Profesor y Administrador.

La entrega reúne una API académica con persistencia y un prototipo frontend navegable. El prototipo utiliza datos simulados en el navegador y **no está integrado con la API**. La integración y un despliegue productivo completo quedan fuera del alcance académico descrito. Alcance, requisitos, reglas y exclusiones: [Informe General](../1-Entrega%20Personal/1%20-%20Informe/Lumen_Informe_General.md).

## B. Línea base académica

El commit `f5a4c4f52ab2c1b1cf5cd01fafb2cf25331cd123` identifica la versión exacta de referencia después del [PR #37](https://github.com/PracticasProfesionalizantes-I-2026/Grupo-N-10-BackendCursosOnline/pull/37), integrado el 16/11/2026. El [seguimiento docente](../SEGUIMIENTO_ISSUES_DOCENTE.md) registra el dictamen histórico **«APTO CON OBSERVACIONES»**.

Este SHA identifica la entrega académica; ningún desarrollo posterior debe confundirse con ella. El dictamen documental no resuelve DOC-003 ni equivale a una nueva prueba o aprobación académica.

## C. Mapa del repositorio

| Ubicación | Contenido y fuente de entrada |
|---|---|
| [1-Entrega Personal](../1-Entrega%20Personal/) | [Informe General](../1-Entrega%20Personal/1%20-%20Informe/Lumen_Informe_General.md), [actores y 16 CU](../1-Entrega%20Personal/2%20-%20Requerimientos/1%20-%20Casos%20de%20Uso/Lumen_Actores_CasosDeUso.md), fichas, Word e informes académicos. |
| [2-Documentos Oscar](../2-Documentos%20Oscar/) | Guía y ejemplo docente; el ejemplo médico no es un requisito funcional de LUMEN. |
| [3-Interfaz](../3-Interfaz/README.md) | Prototipo independiente, componentes, rutas por rol, pruebas y configuración Vercel. |
| [4-Codigo](../4-Codigo/README.md) | API, BusinessLogic, DataAccess, Shared, Migrations y pruebas .NET. |
| [4-Codigo/AGENTS.md](../4-Codigo/AGENTS.md) | Restricciones específicas de trabajo en el backend. |
| [Modelo de datos](../4-Codigo/MODELO_DE_DATOS.md) | DER técnico, relaciones, índices y migraciones. |
| [Bruno](../4-Codigo/bruno/README.md) | Colección y recorrido HTTP de demostración. |
| [GitHub Actions](../.github/workflows/verification.yml) | Workflow de verificación del backend y frontend. |
| [Auditoría](../AUDITORIA_Y_PLAN_DE_CORRECCIONES.md) y [seguimiento](../SEGUIMIENTO_ISSUES_DOCENTE.md) | Hallazgos, trazabilidad, rondas y cierre histórico. |

## D. Historia del proyecto

- **Abril–mayo de 2026:** definición inicial del LMS y actualización de requisitos en README.
- **Junio:** un README enlazó un prototipo externo y un flujo de interfaz. Esos enlaces son antecedentes; su contenido actual no se verificó.
- **Septiembre:** se organizaron informe y casos de uso. El commit `5ffd529` incorporó el prototipo versionado; `c9153f8` incorporó la estructura inicial N-Tier del backend y `4-Codigo/AGENTS.md`.
- **Octubre:** los PR #1–#7 (enlaces directos en DH-19) desarrollaron o verificaron CU específicos. Sus revisiones registran aprobación cruzada entre integrantes. También se corrigieron JWT, concurrencia y recorridos Bruno.
- **6/11:** el [PR #8](https://github.com/PracticasProfesionalizantes-I-2026/Grupo-N-10-BackendCursosOnline/pull/8) integró la auditoría general: 32 de 33 hallazgos completados; DOC-003 quedó pendiente de criterio académico.
- **12–16/11:** los [PR #34](https://github.com/PracticasProfesionalizantes-I-2026/Grupo-N-10-BackendCursosOnline/pull/34), [#35](https://github.com/PracticasProfesionalizantes-I-2026/Grupo-N-10-BackendCursosOnline/pull/35) y [#36](https://github.com/PracticasProfesionalizantes-I-2026/Grupo-N-10-BackendCursosOnline/pull/36) integraron rondas docentes de riesgo alto, medio y bajo. El PR #37 registró el cierre documental.

Los relatos anteriores a cada merge se conservan como historia. Un README temprano mencionaba eliminar cursos; el contrato actual no documenta DELETE. Una descripción previa de CU-15 conservaba solicitudes pendientes al finalizar; la regla posterior aprobada las rechaza con motivo. No se recuperó una decisión formal que explique todos los cambios de alcance tempranos.

## E. Arquitectura general

El backend sigue **Controller → Service → Repository → LumenDbContext → SQLite**. `API` atiende HTTP, JWT y errores; `BusinessLogic` concentra reglas y permisos; `DataAccess` contiene EF Core y repositorios; `Shared` reúne DTO, enums y excepciones; `Migrations` versiona el esquema. La API aplica migraciones al iniciar sobre la base configurada.

El prototipo React mantiene datos en `localStorage` y no llama a la API. Consultar las [instrucciones del backend](../4-Codigo/AGENTS.md), su [guía](../4-Codigo/README.md), el [modelo de datos](../4-Codigo/MODELO_DE_DATOS.md) y la [guía del frontend](../3-Interfaz/README.md). Las reglas específicas de `4-Codigo/AGENTS.md` no se sustituyen por este índice.

## F. Índice de decisiones

Los IDs `DH` son identificadores documentales provisionales; no renumeran RF, RN, RNF ni CU. «Confirmada» identifica una regla documentada y respaldada por código o PR, **no** una prueba ejecutada al leer este índice.

| ID | Decisión breve | Estado | Fuente principal | Restricción para cambios futuros |
|---|---|---|---|---|
| DH-01 | Centralizar cursos, usuarios, inscripciones y progreso. | Confirmada | [Informe](../1-Entrega%20Personal/1%20-%20Informe/Lumen_Informe_General.md) | Conservar propósito y alcance académico. |
| DH-02 | Tres roles; registro público solo de Alumno y Profesor. | Confirmada | [Informe](../1-Entrega%20Personal/1%20-%20Informe/Lumen_Informe_General.md), [AGENTS](../4-Codigo/AGENTS.md) | No abrir alta pública de Administrador sin nuevo alcance. |
| DH-03 | Mantener 16 CU e identificadores históricos. | Confirmada | [Fichas](../1-Entrega%20Personal/2%20-%20Requerimientos/1%20-%20Casos%20de%20Uso/Lumen_Actores_CasosDeUso.md) | No renumerar CU. |
| DH-04 | Arquitectura N-Tier y DTO. | Confirmada | [AGENTS](../4-Codigo/AGENTS.md), commit `c9153f8` | Respetar responsabilidades de capas. |
| DH-05 | Borrador incompleto permitido; envío exige datos y módulos válidos. | Confirmada | [CU-03](../1-Entrega%20Personal/2%20-%20Requerimientos/1%20-%20Casos%20de%20Uso/cu-03-solicitar-creacion-de-curso.md), [PR #1](https://github.com/PracticasProfesionalizantes-I-2026/Grupo-N-10-BackendCursosOnline/pull/1) | No aplicar la misma condición a guardado y envío. |
| DH-06 | Revisión de trabajo y publicada separadas. | Confirmada | [AGENTS](../4-Codigo/AGENTS.md), [modelo](../4-Codigo/MODELO_DE_DATOS.md) | No fusionar `WorkingRevisionId` y `PublishedRevisionId`. |
| DH-07 | Progreso derivado de módulos y RN-13. | Confirmada | [Informe](../1-Entrega%20Personal/1%20-%20Informe/Lumen_Informe_General.md), [PR #3](https://github.com/PracticasProfesionalizantes-I-2026/Grupo-N-10-BackendCursosOnline/pull/3) | No recibir porcentaje como dato autoritativo. |
| DH-08 | Completar módulo es idempotente. | Confirmada | [CU-16](../1-Entrega%20Personal/2%20-%20Requerimientos/1%20-%20Casos%20de%20Uso/cu-16-realizar-modulos-o-actividades-del-curso.md), [PR #7](https://github.com/PracticasProfesionalizantes-I-2026/Grupo-N-10-BackendCursosOnline/pull/7) | Repetir la acción no duplica avance. |
| DH-09 | JWT externo e identidades demo limitadas por entorno. | Confirmada | [Guía backend](../4-Codigo/README.md), [auditoría](../AUDITORIA_Y_PLAN_DE_CORRECCIONES.md) | No versionar claves ni habilitar demo en Production. |
| DH-10 | Los envíos nuevos de revisión conservan snapshot; los registros anteriores a su incorporación pueden carecer de él y se mantienen legibles. | Confirmada | [Modelo](../4-Codigo/MODELO_DE_DATOS.md), [PR #35](https://github.com/PracticasProfesionalizantes-I-2026/Grupo-N-10-BackendCursosOnline/pull/35), [guía backend](../4-Codigo/README.md) | No crear copias retrospectivas ni reescribir evidencia histórica. |
| DH-11 | Impedir que un Administrador resuelva su propio envío. | Confirmada | [Seguimiento](../SEGUIMIENTO_ISSUES_DOCENTE.md), [PR #34](https://github.com/PracticasProfesionalizantes-I-2026/Grupo-N-10-BackendCursosOnline/pull/34) | Preservar segregación de funciones. |
| DH-12 | `RowVersion` reemplaza ticks artificiales para concurrencia. | Confirmada | [Modelo](../4-Codigo/MODELO_DE_DATOS.md), [PR #36](https://github.com/PracticasProfesionalizantes-I-2026/Grupo-N-10-BackendCursosOnline/pull/36) | Respetar ETag; refrescar etiquetas anteriores. |
| DH-13 | Solo aprobadas ocupan cupo; cancelar libera; finalizar rechaza pendientes. | Confirmada | [Informe](../1-Entrega%20Personal/1%20-%20Informe/Lumen_Informe_General.md), [auditoría](../AUDITORIA_Y_PLAN_DE_CORRECCIONES.md) | Conservar comprobaciones y transacción de cierre. |
| DH-14 | RF-27b explicita la acción de completar módulos. | Confirmada | [Informe](../1-Entrega%20Personal/1%20-%20Informe/Lumen_Informe_General.md), [PR #35](https://github.com/PracticasProfesionalizantes-I-2026/Grupo-N-10-BackendCursosOnline/pull/35) | Preservar RF-27 y RF-27b. |
| DH-15 | CU-12A/B y CU-14A/B son subflujos documentales. | Confirmada | [Fichas](../1-Entrega%20Personal/2%20-%20Requerimientos/1%20-%20Casos%20de%20Uso/Lumen_Actores_CasosDeUso.md), [seguimiento](../SEGUIMIENTO_ISSUES_DOCENTE.md) | Mantener CU-12 y CU-14 históricos. |
| DH-16 | Prototipo independiente de la API. | Confirmada | [Informe](../1-Entrega%20Personal/1%20-%20Informe/Lumen_Informe_General.md), [frontend](../3-Interfaz/README.md) | No afirmar integración existente. |
| DH-17 | OpenAPI documenta, Scalar explora y Bruno recorre HTTP. | Confirmada técnicamente; aceptación académica pendiente | [Auditoría](../AUDITORIA_Y_PLAN_DE_CORRECCIONES.md) | No dar DOC-003 por resuelto. |
| DH-18 | Primer Administrador productivo se aprovisiona fuera de API pública. | Política documentada; procedimiento productivo no implementado ni verificado en el repositorio | [Informe](../1-Entrega%20Personal/1%20-%20Informe/Lumen_Informe_General.md), [backend](../4-Codigo/README.md) | No inventar un comando productivo. |
| DH-19 | Ramas por CU, PR y revisión cruzada. | Histórica | [PR #1](https://github.com/PracticasProfesionalizantes-I-2026/Grupo-N-10-BackendCursosOnline/pull/1), [#2](https://github.com/PracticasProfesionalizantes-I-2026/Grupo-N-10-BackendCursosOnline/pull/2), [#3](https://github.com/PracticasProfesionalizantes-I-2026/Grupo-N-10-BackendCursosOnline/pull/3), [#4](https://github.com/PracticasProfesionalizantes-I-2026/Grupo-N-10-BackendCursosOnline/pull/4), [#5](https://github.com/PracticasProfesionalizantes-I-2026/Grupo-N-10-BackendCursosOnline/pull/5), [#6](https://github.com/PracticasProfesionalizantes-I-2026/Grupo-N-10-BackendCursosOnline/pull/6), [#7](https://github.com/PracticasProfesionalizantes-I-2026/Grupo-N-10-BackendCursosOnline/pull/7) | No imponer automáticamente el mismo flujo futuro. |
| DH-20 | LocalTech/Axus y Next.js/GSAP figuran como antecedentes aportados. | Pendiente de confirmación | Contexto comunicado en P03; sin fuente local recuperada | No atribuirlos al prototipo vigente. |
| DH-21 | Excepciones tipadas y middleware traducen errores HTTP. | Confirmada | [AGENTS](../4-Codigo/AGENTS.md), [auditoría](../AUDITORIA_Y_PLAN_DE_CORRECCIONES.md) | Cambiar códigos requiere revisar contratos y pruebas. |
| DH-22 | Unitarias, integración, Bruno, frontend y CI sostienen la verificación. | Confirmada | [AGENTS](../4-Codigo/AGENTS.md), [workflow](../.github/workflows/verification.yml) | Fechar resultados; no presentarlos como pruebas nuevas. |
| DH-23 | React/Vite/TypeScript, Tailwind, Framer Motion y negro/naranja describen el prototipo actual. | Vigente en código; aprobación histórica no recuperada | [Frontend](../3-Interfaz/README.md), commit `5ffd529` | No inferir una motivación formal de diseño. |
| DH-24 | Aceptación de Scalar y rúbrica de complejidad requieren criterio oficial. | Pendiente de confirmación | [Auditoría DOC-003](../AUDITORIA_Y_PLAN_DE_CORRECCIONES.md) | No certificar cumplimiento sin la cátedra. |
| DH-25 | Integración frontend–API es una posibilidad posterior. | Propuesta futura | [Informe](../1-Entrega%20Personal/1%20-%20Informe/Lumen_Informe_General.md) | No convertirla en compromiso académico. |

## G. Invariantes fundamentales

Al trabajar en el backend, seguir [4-Codigo/AGENTS.md](../4-Codigo/AGENTS.md). En particular:

- Registro público solo de Alumno y Profesor; Administradores mediante alta interna.
- Controller → Service → Repository → LumenDbContext → SQLite, con DTO y reglas en sus capas.
- Borrador incompleto permitido; envío a revisión únicamente con datos y módulos válidos.
- `WorkingRevisionId` y `PublishedRevisionId` independientes. Los envíos nuevos de revisión conservan snapshot; las auditorías anteriores a esa incorporación pueden carecer de él y devolver `submission: null`, sin perder la lectura de los formatos históricos existentes.
- `RowVersion`, ETag e `If-Match` para edición y recuperación.
- Un Administrador no resuelve una revisión enviada por él mismo.
- Una sola inscripción Pendiente o Aprobada por alumno y curso; solo Aprobada ocupa cupo.
- Cancelar una Aprobada libera plaza; finalizar rechaza pendientes con motivo y conserva acceso y progreso aprobados.
- Progreso derivado de módulos de la publicación vigente; completar módulo es idempotente.

Consultar [modelo de datos](../4-Codigo/MODELO_DE_DATOS.md), [Informe](../1-Entrega%20Personal/1%20-%20Informe/Lumen_Informe_General.md) y [guía backend](../4-Codigo/README.md) para condiciones y excepciones completas.

## H. Estado académico y técnico al corte

Hay **16 CU originales**. CU-12A y CU-12B, así como CU-14A y CU-14B, son subflujos que no aumentan esa cifra; RF-27b conserva su identificador. La [auditoría](../AUDITORIA_Y_PLAN_DE_CORRECCIONES.md) registra **33 hallazgos originales, 32 completados y DOC-003 bloqueado por criterio académico externo**.

Las **20 issues docentes #14–#33** figuran cerradas en GitHub después de los PR #34, #35 y #36. El cierre independiente clasifica **17 verificadas y tres verificadas con observaciones** (#14, #30 y #32). H-02 es un riesgo técnico potencial no bloqueante sobre la interpretación textual de un error SQLite; no se registró una regresión reproducida.

El PR #37 cerró la documentación. Estos estados y dictámenes son **evidencia histórica**. El código observado en la línea base incluye API, pruebas y prototipo; su ejecución actual en este equipo no está verificada por este índice. La aceptación académica de DOC-003 permanece pendiente.

## I. Evidencias de verificación

- La **cuarta ronda** documentó **389 pruebas .NET**: 102 unitarias y 287 de integración, más verificaciones frontend, Bruno, OpenAPI y Scalar. Véanse los [README](../README.md) y [backend](../4-Codigo/README.md) con su contexto temporal.
- El **cierre local posterior de la ronda baja** documentó **433 pruebas .NET**: 103 unitarias y 330 de integración; también 12 pruebas frontend, lint, build y recorridos Bruno. Fuente: [auditoría](../AUDITORIA_Y_PLAN_DE_CORRECCIONES.md) y [seguimiento](../SEGUIMIENTO_ISSUES_DOCENTE.md). Son resultados de esa ronda, no una ejecución de este índice.
- La estrategia incluye xUnit/Moq, integración con `WebApplicationFactory` y SQLite temporal, pruebas del prototipo, [Bruno](../4-Codigo/bruno/README.md), OpenAPI, Scalar y [GitHub Actions](../.github/workflows/verification.yml).
- El workflow remoto [«Verificación» #22](https://github.com/PracticasProfesionalizantes-I-2026/Grupo-N-10-BackendCursosOnline/actions/runs/43958079622), asociado al commit `b6f30d7` de la rama del PR #37, registró **success** en los jobs frontend y backend. La consulta no demuestra que sea la última ejecución global ni aportó recuentos de pruebas de ese run.

## J. Pendientes, correcciones documentales y estado local

### J.1. Asuntos pendientes vigentes

| Asunto | Dependencia o responsable | Estado |
|---|---|---|
| DOC-003 | Cátedra | Falta criterio oficial sobre Scalar y niveles de complejidad; permanece bloqueado por validación académica externa. |
| H-02 | Verificación técnica | Riesgo potencial no bloqueante en la interpretación de un error SQLite; sin fallo reproducido en el cierre. |
| SDK/runtime actuales y último CI global | Verificación técnica | El cierre documentó límites del entorno; se verificó el run #22 del PR #37, pero no la última ejecución global. |
| Instalación limpia local del frontend | Verificación técnica | El cierre local registró límites; CI #22 sí completó `npm ci`. |
| Vercel | Responsable operativo | Configuración documentada; disponibilidad actual no comprobada. |
| Primer Administrador de Production | Responsable operativo autorizado | Política documentada; no existe un procedimiento productivo implementado y verificado en el repositorio. |
| `4-Codigo/lumen.db` | Usuario, equipo y custodio de datos | Archivo ignorado por Git; relevancia y preservación sin decidir. No se inspeccionó. |
| Documentos externos | Responsables documentales | Vigencia frente a las copias locales sin cotejar. |
| Cotejo actual de OpenAPI | Verificación técnica | Hay 31 atributos HTTP por inspección estática; falta contrastarlos con el documento generado en una ejecución actual. |

### J.2. Correcciones documentales realizadas en P07-B

- El README principal dejó de describir la ronda de riesgo bajo como preparada: el PR #36 ya estaba integrado.
- Ambos README distinguen la descripción anterior de 29 operaciones de los 31 atributos HTTP contados estáticamente. El cotejo actual con OpenAPI sigue pendiente en J.1.
- Los resultados de 389 y 433 pruebas se presentan como verificaciones históricas de rondas distintas.
- La política del primer Administrador productivo se distingue del procedimiento operativo todavía pendiente.

### J.3. Estado de la consolidación documental

- **P01–P10, incluido P07-B:** completados y aprobados por la coordinación. En P07-B se creó este contexto y se corrigieron puntualmente ambos README; P08 incorporó el `AGENTS.md` general; P09 identificó LM-DOC-001 y LM-DOC-002, corregidos en P10.
- **P11-A:** respaldo e integración documental completados. El commit [`194132ec0a344809b3309790ed805d435c3f58f6`](https://github.com/PracticasProfesionalizantes-I-2026/Grupo-N-10-BackendCursosOnline/commit/194132ec0a344809b3309790ed805d435c3f58f6) se integró mediante el [PR #38](https://github.com/PracticasProfesionalizantes-I-2026/Grupo-N-10-BackendCursosOnline/pull/38), cuyo merge es [`f7f78a6d9ff7da3e2e4772bbeb3248010c392a17`](https://github.com/PracticasProfesionalizantes-I-2026/Grupo-N-10-BackendCursosOnline/commit/f7f78a6d9ff7da3e2e4772bbeb3248010c392a17).
- **P11-B:** prueba independiente de continuidad realizada el 02/12/2026 desde una nueva conversación de Codex, con el repositorio local sincronizado y sin modificar archivos. Recuperó ambos `AGENTS.md`, los 25 identificadores DH, los 16 casos de uso históricos, la arquitectura, las invariantes y las evidencias históricas. La coordinación la evaluó con **98/100** y dictamen **APTO**, sin incumplimientos críticos informados.
- **P11-C:** este registro de cierre queda preparado; su integración y la confirmación final de la coordinación permanecen pendientes. El cierre podrá reconocerse tras integrar este registro y recibir esa confirmación, sin alterar la línea base académica.

La puntuación de P11-B es una evaluación cualitativa de recuperación de contexto: no sustituye el dictamen académico histórico «APTO CON OBSERVACIONES», ni constituye una nueva aprobación docente o validación funcional. La línea base académica continúa siendo `f5a4c4f52ab2c1b1cf5cd01fafb2cf25331cd123`. Preservar los registros históricos de auditoría y sus límites; DOC-003 sigue bloqueado por criterio académico externo.

#### Punto de continuación

No existe un roadmap personal aprobado. Antes de iniciar otro trabajo, definir si su objetivo es académico, de mantenimiento o personal; precisar alcance y autorizaciones; evaluar cómo preservar y separar la entrega académica; seleccionar las verificaciones técnicas necesarias; y establecer prioridades. Figma, rediseño visual, responsive, accesibilidad, animaciones, integración frontend–API e infraestructura productiva siguen siendo posibilidades sujetas a decisión posterior. Este cierre no autoriza una rama personal, fork, copia independiente ni cambios funcionales.

## K. Posibles desarrollos futuros

Solo como propuestas sujetas a alcance y autorización posteriores: rediseño visual, sistema de diseño, trabajo de diseño en Figma con Codex, responsive design, animaciones, microinteracciones, accesibilidad, integración frontend–API, infraestructura productiva y funcionalidades nuevas que el usuario defina. Ninguna de ellas es un pendiente académico certificado ni un roadmap personal aprobado.

## L. Mapa de fuentes para continuar en Codex

1. [Informe General](../1-Entrega%20Personal/1%20-%20Informe/Lumen_Informe_General.md) y [actores/CU](../1-Entrega%20Personal/2%20-%20Requerimientos/1%20-%20Casos%20de%20Uso/Lumen_Actores_CasosDeUso.md): alcance, requisitos, reglas y flujos.
2. [4-Codigo/AGENTS.md](../4-Codigo/AGENTS.md): restricciones obligatorias al trabajar en backend.
3. [README backend](../4-Codigo/README.md), [modelo de datos](../4-Codigo/MODELO_DE_DATOS.md) y [Bruno](../4-Codigo/bruno/README.md): arquitectura, operación, persistencia y contratos.
4. [README frontend](../3-Interfaz/README.md): prototipo y límites de la demo.
5. [Auditoría](../AUDITORIA_Y_PLAN_DE_CORRECCIONES.md) y [seguimiento docente](../SEGUIMIENTO_ISSUES_DOCENTE.md): decisiones, matriz, evidencia fechada y observaciones.
6. [README principal](../README.md) y [workflow](../.github/workflows/verification.yml): entrada al repositorio y automatización.

Antes de un cambio futuro, comprobar el commit de trabajo, leer las fuentes del área y distinguir la línea base académica del desarrollo posterior.
