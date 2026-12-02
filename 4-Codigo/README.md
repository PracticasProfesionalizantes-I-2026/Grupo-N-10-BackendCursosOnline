# LUMEN API

API RESTful en .NET 10 para el Sistema de Gestión de Cursos Online LUMEN. Implementa registro e inicio de sesión, cursos versionados, auditorías, inscripciones, progreso y reportes.

## Arquitectura

La solución utiliza arquitectura N-Tier e inyección de dependencias por constructor. `API` recibe HTTP y resuelve autenticación, autorización por endpoint y traducción de errores; `BusinessLogic` valida reglas, permisos y transiciones; `DataAccess` concentra entidades, configuración EF Core, repositories y `LumenDbContext`. `Shared` contiene DTOs, enums y excepciones; `Migrations` contiene las migraciones y su ejecutor.

El [registro de auditoría](../AUDITORIA_Y_PLAN_DE_CORRECCIONES.md) vincula los contratos con los 16 casos de uso y sus pruebas. El prototipo usa datos locales y sus diferencias de alcance se identifican por caso.

~~~text
Cliente HTTP
    ↓
API / Controller
    ↓
BusinessLogic / Service
    ↓
DataAccess / Repository
    ↓
LumenDbContext
    ↓
SQLite
~~~

~~~text
4-Codigo/
├── API/                         Controllers, JWT, OpenAPI y arranque
├── BusinessLogic/               Interfaces, services y reglas de negocio
├── DataAccess/                  Entidades, EF Core, repositories y DbInitializer
├── Shared/                      DTOs, enums y excepciones tipadas
├── Migrations/                  Migraciones y ejecutor de inicialización
├── Tests/
│   ├── Lumen.BusinessLogic.Tests/
│   └── Lumen.API.IntegrationTests/
├── bruno/                       Colección de requests
├── Lumen.slnx
└── global.json
~~~

Los controllers no contienen reglas de negocio. Los services validan permisos, datos y transiciones; los repositories realizan únicamente consultas y persistencia.

## Requisitos y ejecución

Requisitos:

- **SDK .NET 10.0.100 o posterior de la línea .NET 10**, según [global.json](global.json), y runtime **ASP.NET Core 10.0.14 o parche posterior** para ejecutar la API, fijado en `API/Lumen.API.csproj`. `rollForward: minor` permite seleccionar otra banda compatible del SDK 10; no cambia el runtime ni las versiones de paquetes. En esta ronda se comprobó la compilación con SDK 10.0.400; otras bandas no se probaron. El runtime por sí solo no alcanza para compilar.
- **Windows PowerShell 5.1 o PowerShell 7** para los bloques de esta guía. Los ejemplos de generación aleatoria son compatibles con ambas versiones.
- Acceso a NuGet para restaurar paquetes que no estén en la caché local. Bruno se necesita únicamente para utilizar su colección; la API y las pruebas .NET no lo requieren.

Desde una copia limpia, abrir PowerShell en la raíz del repositorio:

~~~powershell
Set-Location -LiteralPath '4-Codigo'
dotnet --version
dotnet restore Lumen.slnx
dotnet build Lumen.slnx -c Release --no-restore
~~~

Comprobar que cada comando termine correctamente. Todos los comandos restantes de esta guía parten de **4-Codigo**. Configurar JWT en la sección siguiente y después iniciar la API con el comando indicado allí.

- API: http://localhost:5080
- OpenAPI: http://localhost:5080/openapi/v1.json
- Scalar: http://localhost:5080/scalar/v1

Al arrancar, la API valida JWT antes de abrir la base y aplica las migraciones pendientes. La carga de datos demo depende del entorno, como se detalla más abajo. Verificar siempre el destino SQLite antes de ejecutar la API.

Si falta la clave o es inválida, el proceso de consola muestra instrucciones para configurar `Jwt:Key` mediante User Secrets o `Jwt__Key`, termina con código distinto de cero y no abre la base. No muestra el valor de la clave. Se requieren además `Jwt:Issuer` y `Jwt:Audience`; los valores de desarrollo se encuentran en la configuración del proyecto.

## Configuración JWT local y demostración

No existe una clave de firma predeterminada en los archivos versionados. La API requiere Jwt:Key con contenido no vacío y al menos 32 bytes UTF-8. La clave anterior del repositorio está revocada: suministrarla mediante cualquier proveedor también impide el arranque. Los errores de configuración no muestran la clave.

La firma continúa siendo HS256. La clave se interpreta como texto UTF-8, sin decodificar Base64 ni recortar caracteres. Emisión y validación utilizan las mismas opciones, estables durante la ejecución. Cambiar una clave requiere reiniciar la API y volver a iniciar sesión; los tokens firmados con la clave anterior dejan de ser válidos.

Para CU-04, el Administrador que envió una revisión no puede aprobarla, rechazarla ni solicitarse cambios: `POST /api/course-reviews/{id}/decision` devuelve 403 y conserva la revisión y la publicación. Debe intervenir otro Administrador autorizado. La comparación usa el solicitante de cada revisión, incluso en cursos con revisiones históricas.

### Desarrollo local: User Secrets

Cada persona que ejecute el proyecto localmente debe configurar su propia clave en su equipo, sin compartirla. El proyecto ya declara UserSecretsId; no ejecutar nuevamente dotnet user-secrets init. Ese identificador es público y no contiene credenciales.

Ejecutar una vez por equipo desde 4-Codigo, antes de iniciar la API. Este procedimiento genera 32 bytes aleatorios criptográficos, conserva su representación Base64 como texto y la envía por entrada estándar a Secret Manager. No imprime la clave ni la incorpora como literal al historial de comandos:

~~~powershell
$jwtBytes = New-Object byte[] 32
$jwtGenerator = [System.Security.Cryptography.RandomNumberGenerator]::Create()
try {
    $jwtGenerator.GetBytes($jwtBytes)
    $jwtValue = [Convert]::ToBase64String($jwtBytes)
    @{ 'Jwt:Key' = $jwtValue } |
        ConvertTo-Json -Compress |
        dotnet user-secrets set --project API/Lumen.API.csproj
    if ($LASTEXITCODE -ne 0) { throw 'No se pudo guardar la configuración JWT local.' }
}
finally {
    $jwtGenerator.Dispose()
    [Array]::Clear($jwtBytes, 0, $jwtBytes.Length)
    Remove-Variable jwtBytes, jwtValue, jwtGenerator -ErrorAction SilentlyContinue
}
~~~

User Secrets guarda datos fuera del repositorio, en el perfil del usuario, sin cifrarlos. Es una herramienta de desarrollo local. No ejecutar dotnet user-secrets list ni abrir secrets.json durante una grabación: exponen sus valores.

Después de compilar, iniciar la API. El perfil `http` establece la dirección 5080 y `ASPNETCORE_ENVIRONMENT=Development`. El bloque fija también `DOTNET_ENVIRONMENT`, que tiene precedencia, y restaura su valor al cerrar la API con Ctrl+C:

~~~powershell
$previousDotnetEnvironment = [Environment]::GetEnvironmentVariable('DOTNET_ENVIRONMENT', 'Process')
try {
    $env:DOTNET_ENVIRONMENT = 'Development'
    dotnet run --project API/Lumen.API.csproj -c Release --no-build --no-restore --launch-profile http
}
finally {
    [Environment]::SetEnvironmentVariable('DOTNET_ENVIRONMENT', $previousDotnetEnvironment, 'Process')
    Remove-Variable previousDotnetEnvironment
}
~~~

### Alternativa: variable de entorno del proceso

Jwt__Key corresponde a Jwt:Key. Las variables de entorno tienen precedencia sobre User Secrets y appsettings; los argumentos de línea de comandos tienen precedencia sobre ambas. Una variable antigua puede bloquear el arranque aunque User Secrets tenga una clave nueva. No suministrar secretos como argumentos ni guardarlos en launchSettings.json, archivos .bru, .env o appsettings.

Para una ejecución temporal sin almacenar una clave personal, este ejemplo genera una clave solo para la sesión de la API. Ejecutarlo en una terminal dedicada, desde 4-Codigo:

~~~powershell
$previousJwtKey = [Environment]::GetEnvironmentVariable('Jwt__Key', 'Process')
$previousDotnetEnvironment = [Environment]::GetEnvironmentVariable('DOTNET_ENVIRONMENT', 'Process')
$jwtBytes = New-Object byte[] 32
$jwtGenerator = [System.Security.Cryptography.RandomNumberGenerator]::Create()
try {
    $jwtGenerator.GetBytes($jwtBytes)
    $env:Jwt__Key = [Convert]::ToBase64String($jwtBytes)
    $env:DOTNET_ENVIRONMENT = 'Development'
    dotnet run --project API/Lumen.API.csproj -c Release --no-build --no-restore --launch-profile http
}
finally {
    [Environment]::SetEnvironmentVariable('Jwt__Key', $previousJwtKey, 'Process')
    [Environment]::SetEnvironmentVariable('DOTNET_ENVIRONMENT', $previousDotnetEnvironment, 'Process')
    $jwtGenerator.Dispose()
    [Array]::Clear($jwtBytes, 0, $jwtBytes.Length)
    Remove-Variable previousJwtKey, previousDotnetEnvironment, jwtBytes, jwtGenerator
}
~~~

Cada ejecución de ese ejemplo cambia la clave e invalida los tokens anteriores. Las variables de entorno también son accesibles al proceso y no sustituyen un almacén de secretos productivo. Fuera de Development, no se carga User Secrets automáticamente: proporcionar Jwt__Key por un medio externo al repositorio.

### Exposición con SQLite temporal y Bruno

Seguir el [README de Bruno](bruno/README.md): contiene el bloque completo para iniciar una API en **Testing**, con clave efímera, SQLite temporal absoluta y puerto **5081**. No necesita guardar una clave personal ni usar la base habitual. Seleccionar el environment `demo-temporal` y ejecutar los 19 requests de `00-Exposicion` en orden.

La clave JWT permanece en la API. Bruno obtiene tokens mediante los logins y los conserva con `bru.setVar` como variables runtime. Repetir los logins al cambiar de servidor o clave. No publicar respuestas de login, encabezados Bearer ni exports con tokens.

En Windows, el arranque excluye el proveedor Windows EventLog y conserva Console y los demás proveedores. No se requiere un filtro ambiental que silencie EventLog ni permisos para escribir en el registro de eventos.

### Pruebas JWT

LumenApiFactory genera una clave aleatoria por instancia y la configura en memoria, sin variables globales ni User Secrets personales. Las fábricas derivadas conservan la clave de su raíz; fábricas independientes no aceptan los tokens de la otra. La validación de configuración también se aplica en Testing, sin excepciones ni claves predeterminadas.

JwtConfigurationTests verifica claves ausentes/vacías/cortas, longitud UTF-8 y rechazo antes de abrir o crear SQLite. JwtSecurityIntegrationTests comprueba login y roles, firmas inválidas, vencimiento, issuer/audience, aislamiento y estabilidad de opciones. El vector público RevokedJwtTestVector contiene claims ficticios y una firma precomputada de la clave revocada; no contiene la clave ni un token legítimo del entorno actual.

Referencias: [User Secrets](https://learn.microsoft.com/en-us/aspnet/core/security/app-secrets?view=aspnetcore-10.0), [configuración y precedencia](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/?view=aspnetcore-10.0) y [variables runtime de Bruno](https://docs.usebruno.com/variables/runtime-variables).

## Inicialización por entorno y usuarios demo

`DbInitializer` aplica migraciones en todos los entornos. Solo crea los datos demo si el entorno es **Development o Testing** y la tabla de usuarios está vacía. Si ya existen usuarios, no los elimina, modifica ni completa con otras cuentas demo.

| Entorno | Esquema y migraciones | Datos demo automáticos |
|---|---|---|
| Development | Sí | Solo si no existen usuarios |
| Testing | Sí | Solo si no existen usuarios |
| Production u otro entorno | Sí | No |

Para preparar un entorno académico desde cero:

1. Crear una SQLite temporal separada y configurar `ConnectionStrings__Lumen`, `Jwt__Key` aleatoria y `DOTNET_ENVIRONMENT=Development` o `Testing` con los bloques de ejecución de esta guía.
2. Iniciar la API. `DbInitializer` migra el esquema y, solo si no hay usuarios, crea las identidades demo. Comprobar el login del Administrador de demostración; no usar esas credenciales fuera de este entorno.
3. Para probar el alta de otro Administrador, autenticarse con la primera cuenta y llamar a `POST /api/users/administrators` con datos de prueba. El registro público no permite ese rol.

En Production, preparar una base y una clave JWT propias, ejecutar las migraciones y aprovisionar la primera cuenta mediante un procedimiento restringido aprobado por el responsable del despliegue. El repositorio no entrega ese comando; sin esa operación externa no hay una cuenta administradora inicial. El operador debe usar una contraseña única, guardar solo su hash mediante el mismo servicio de contraseñas, proteger el acceso a SQLite y eliminar los materiales temporales. Tras el primer login, el endpoint interno anterior permite crear el segundo Administrador.

La siembra demo se confirma en una sola transacción. Si falla, SQLite revierte la siembra y se puede reintentar sin reconstruir la base. En entornos no demo también se rechaza el acceso de las tres identidades reservadas, incluso con tokens emitidos previamente; las filas existentes se conservan. Production no crea un administrador automáticamente: el aprovisionamiento de la primera cuenta real debe realizarse con un procedimiento operativo aprobado.

Sin un entorno explícito, la API utiliza Production y el ejecutor de migraciones tampoco genera demos. El perfil `http` y los bloques anteriores seleccionan Development explícitamente. Las pruebas y el recorrido temporal de Bruno utilizan Testing.

Una Production vacía puede arrancar sin cuentas; nunca se deben reutilizar allí las identidades demo. Esta política no elimina filas demo que ya existieran.

En una base nueva de Development o Testing, las cuentas demo siguientes utilizan la contraseña pública de prueba `Lumen123!`:

| Rol | Email |
|---|---|
| Alumno | alumno@lumen.local |
| Profesor | profesor@lumen.local |
| Administrador | admin@lumen.local |

## Persistencia y versiones

El [modelo de datos](MODELO_DE_DATOS.md) describe las relaciones y las restricciones de SQLite.

SQLite se configura mediante ConnectionStrings:Lumen. La base predeterminada es lumen.db.

Un curso mantiene dos referencias independientes:

- PublishedRevisionId: última versión aprobada visible en el catálogo y para alumnos.
- WorkingRevisionId: borrador o versión actualmente sometida a auditoría.

Al editar un curso publicado se crea una revisión de trabajo nueva. La versión pública anterior permanece intacta hasta que el Administrador aprueba la auditoría. Si se solicitan cambios o se rechaza la revisión, el catálogo continúa usando la última revisión publicada.

### CU-05: edición, persistencia y concurrencia

PUT /api/courses/{id} guarda la revisión de trabajo. POST /api/courses/{id}/submit-review valida la información completa y registra la solicitud de auditoría. Profesor opera sobre cursos propios; Administrador puede gestionar todos los cursos. Alumno no puede editar ni enviar solicitudes de auditoría.

La actualización recibe la lista completa de módulos en su orden final. Un ID existente conserva la identidad del módulo; un ID nulo agrega uno nuevo. Los módulos omitidos se retiran únicamente de la revisión de trabajo. IDs vacíos, repetidos o ajenos a esa revisión devuelven ModuleCourseMismatchException (409). Los recursos son referencias textuales, no archivos cargados por este endpoint.

El servicio valida y construye los cambios antes de modificar entidades rastreadas. Comprueba elementos nulos, cupo entre 1 y 10.000 alumnos, duración positiva y suma representable como int. Aplica los límites ya definidos por el modelo: título y nombre de módulo 200 caracteres; descripción del curso 4000; categoría, nivel y modalidad 100; descripción de módulo 2000; contenido 8000; observación de auditoría 2000. Las entradas inválidas generan errores controlados (400). Guardar un borrador permite información incompleta y cero módulos; enviar requiere los campos principales, al menos un módulo y contenido o recursos en cada módulo.

El repositorio guarda la retirada explícita, la modificación y el agregado de módulos en una única transacción. Para intercambiar posiciones bajo el índice único (RevisionId, Order), utiliza posiciones negativas temporales y luego aplica el orden positivo final. Esas posiciones nunca se confirman como resultado de la actualización: cualquier error revierte toda la transacción, incluido UpdatedAtUtc.

EF usa el contador `Course.RowVersion` como token de concurrencia, junto con `WorkingRevisionId`; conserva `Status` de CourseRevision y `Decision` de CourseReview. Cada operación que modifica el curso incrementa el contador antes de guardar; SQLite compara atómicamente el valor anterior en el `UPDATE`. `UpdatedAtUtc` registra la hora real y no se usa como versión ni se adelanta artificialmente. Un conflicto se traduce a CourseStateConflictException (409). Esta protección cubre envíos duplicados, ediciones concurrentes con el envío, primeras actualizaciones simultáneas y decisiones administrativas tardías. La migración `AddCourseRowVersion` añade la columna con valor 1 a cursos históricos sin alterar revisiones ni auditorías. La creación de una revisión y el cambio del puntero de trabajo son atómicos; el envío guarda la solicitud y la transición juntos. Una decisión solo se aplica a una solicitud pendiente de la revisión de trabajo vigente.

`GET /api/courses/{id}` y `PUT /api/courses/{id}` devuelven `ETag` basado en el ID y el contador numérico `RowVersion`. La edición requiere la etiqueta fuerte y específica de la lectura en `If-Match`. La falta de etiqueta o el comodín devuelven `428`; un valor obsoleto devuelve `412` sin escritura y uno sintácticamente inválido devuelve `400`. Las etiquetas anteriores basadas en ticks dejan de ser válidas tras la migración; el cliente debe refrescarlas. Ante `412`, volver a consultar, revisar las diferencias y reintentar sobre la nueva etiqueta. `409` identifica un estado incompatible con una etiqueta vigente. [RFC 6585](https://www.rfc-editor.org/rfc/rfc6585.html#section-3).

`POST /api/courses/{id}/recover-draft` exige la misma precondición. El Profesor propietario o Administrador obtiene un borrador con una versión nueva a partir del contenido rechazado. Se conservan la decisión, la revisión rechazada y la publicación anterior. `workingStatus` identifica el estado de la revisión incluso si `status` refleja pausa o finalización.

`GET /api/course-reviews/{id}` entrega al Administrador o Profesor solicitante la decisión, observaciones, fechas y copia exacta de lo enviado. `submission.publishedVersion` indica qué versión estaba publicada al enviar. Un envío aprobado se identifica por `review.version` y la decisión `Aprobada`. Los envíos previos a la migración que no tienen copia devuelven `submission: null`. Las copias anteriores sin versión se siguen leyendo. Los envíos nuevos guardan `CourseReviewSnapshotPayload` con `SchemaVersion: 1`, independiente de `CourseResponseDTO`; el servicio convierte ambos formatos al mismo contrato HTTP. No se requiere migración ni se modifican copias históricas. La auditoría está en `CourseReviewService` y la validación de cursos en `CourseValidator`.

Los listados de cursos, catálogo, auditorías, usuarios, inscripciones y progreso por curso aceptan `limit` de 1 a 100 y `offset` desde cero. El valor por defecto de `offset` es cero. Los parámetros inválidos devuelven 400 y sin parámetros se conserva el arreglo completo. Los filtros y permisos se aplican antes de paginar en SQLite. El orden existente desempata por ID. Aplicar `offset` sobre una colección cambiante puede desplazar elementos.

Los siguientes aspectos funcionales siguen abiertos en las fuentes oficiales. CU-05 conserva el comportamiento previo, sin establecer reglas nuevas: la edición depende del estado de la revisión aunque el curso esté Pausado o Finalizado; guardar correcciones de CambiosSolicitados pasa a Borrador; objetivos y requisitos sugeridos pueden estar vacíos; alumnos y progreso usan la publicación vigente, conservando finalizaciones por ID de módulo. Las solicitudes conservan decisiones y observaciones, pero no una fotografía inmutable del contenido corregido posteriormente.

Las pruebas CourseUpdateServiceTests, CourseUpdateIntegrationTests y CourseConcurrencyIntegrationTests cubren permisos, validaciones, módulos, rollback con fallo de persistencia, versionado, auditoría, acceso y progreso. Las pruebas de concurrencia fuerzan dos lecturas del mismo estado antes de confirmar la primera escritura y comprobar que la segunda devuelve 409 sin cambios parciales. Las bases de integración son SQLite únicas en el directorio temporal, con pooling deshabilitado y limpieza al finalizar; no usan lumen.db de desarrollo.

LumenApiFactory conserva un único constructor público params IInterceptor[], compatible con las llamadas sin argumentos, con un interceptor individual (incluido DbCommandInterceptor) y con un arreglo, como en CU-06. La configuración adicional de CU-05 se establece mediante la propiedad init ConfigureTestServices; no compite con la resolución del constructor. Un arreglo de interceptores nulo o un elemento nulo se rechaza explícitamente. LumenApiFactoryCompatibilityTests compila y ejecuta esas formas de llamada sobre el host aislado. Las carreras entre edición de módulos y envío modifican contenido, recursos, duración, orden y composición; comprueban tanto una escritura tardía como la liberación conjunta de ambas operaciones, con un único éxito y un conflicto 409.

## Autenticación

La API usa JWT Bearer.

~~~http
POST /api/auth/login
Content-Type: application/json

{
  "email": "alumno@lumen.local",
  "password": "Lumen123!"
}
~~~

Respuesta 200:

~~~json
{
  "accessToken": "<jwt>",
  "expiresAtUtc": "2026-09-10T22:00:00Z",
  "user": {
    "id": "00000000-0000-0000-0000-000000000000",
    "email": "alumno@lumen.local",
    "role": "Alumno",
    "firstName": "María",
    "lastName": "Pérez",
    "isActive": true
  }
}
~~~

Los endpoints protegidos reciben el encabezado:

~~~http
Authorization: Bearer <jwt>
~~~

## Endpoints

Los controladores de la línea base declaran **31 atributos HTTP** según un recuento estático. La cifra anterior de **29 operaciones** no se ha cotejado con el OpenAPI generado en una ejecución actual. El documento [OpenAPI](http://localhost:5080/openapi/v1.json), cuando la API esté iniciada, incluye esquemas de respuesta, códigos HTTP, seguridad Bearer por operación, enums y parámetros de reportes; [Scalar](http://localhost:5080/scalar/v1) permite explorarlo. Registro y login son públicos; las demás acciones declaradas en los controladores requieren autenticación según los permisos indicados abajo. Para la API temporal de Bruno, utilizar el puerto 5081.

OpenAPI es la referencia técnica del contrato HTTP actual; las fichas académicas anteriores conservan propuestas de trazabilidad de etapas previas.

### Autenticación y usuarios

| Método | Ruta | Acceso |
|---|---|---|
| POST | /api/auth/register | Público |
| POST | /api/auth/login | Público |
| GET | /api/users | Administrador |
| GET | /api/users/{id} | Administrador |
| POST | /api/users/administrators | Administrador |

### Catálogo, cursos y auditorías

| Método | Ruta | Acceso |
|---|---|---|
| GET | /api/catalog/courses | Autenticado |
| GET | /api/catalog/courses/{id} | Autenticado |
| GET | /api/courses | Profesor / Administrador |
| GET | /api/courses/{id} | Profesor propietario / Administrador |
| POST | /api/courses | Profesor / Administrador |
| PUT | /api/courses/{id} | Profesor propietario / Administrador |
| POST | /api/courses/{id}/submit-review | Profesor propietario / Administrador |
| POST | /api/courses/{id}/pause | Profesor propietario / Administrador |
| POST | /api/courses/{id}/resume | Profesor propietario / Administrador |
| POST | /api/courses/{id}/finish | Administrador |
| GET | /api/course-reviews | Administrador |
| GET | /api/course-reviews/mine | Profesor / Administrador |
| POST | /api/course-reviews/{id}/decision | Administrador |

Ejemplo de creación:

~~~json
{
  "title": "Introducción a .NET",
  "description": "Fundamentos de desarrollo con .NET",
  "category": "Programación",
  "level": "Inicial",
  "modality": "Online",
  "maxCapacity": 30,
  "learningObjectives": ["Crear aplicaciones básicas"],
  "suggestedPrerequisites": ["Programación básica"],
  "modules": [
    {
      "name": "Fundamentos",
      "description": "Primeros conceptos",
      "durationMinutes": 90,
      "content": "Material del módulo",
      "resources": ["guia.pdf"]
    }
  ]
}
~~~

El curso se crea como Borrador; el envío se realiza mediante submit-review.

### Inscripciones y progreso

| Método | Ruta | Acceso |
|---|---|---|
| POST | /api/enrollments | Alumno |
| GET | /api/enrollments/mine | Alumno |
| GET | /api/enrollments?status=Pendiente | Administrador |
| GET | /api/enrollments/{id} | Alumno propietario / Administrador |
| GET | /api/enrollments/{id}/course-content | Alumno con inscripción aprobada |
| POST | /api/enrollments/{id}/decision | Administrador |
| POST | /api/enrollments/{id}/cancel | Alumno propietario / Administrador |
| GET | /api/enrollments/{id}/progress | Alumno, Profesor propietario o Administrador |
| PUT | /api/enrollments/{id}/modules/{moduleId}/completion | Alumno propietario |
| GET | /api/courses/{courseId}/students/progress | Profesor propietario / Administrador |

Solicitud de inscripción:

~~~json
{ "courseId": "00000000-0000-0000-0000-000000000000" }
~~~

Resolución administrativa:

~~~json
{ "decision": "Aprobada" }
~~~

El progreso se deriva de los módulos completados de la versión publicada vigente. Una inscripción cancelada conserva el historial, pero no permite consultar ni registrar progreso mientras no esté aprobada.

### CU-06: criterios técnicos propuestos

Estos criterios completan aspectos que los requisitos originales no definen expresamente y fueron acordados para esta implementación:

- Después de una inscripción Rechazada o Cancelada se permite una nueva solicitud Pendiente con otro identificador. Se conserva el historial y no se copia el progreso anterior.
- Durante una nueva auditoría se admiten solicitudes si el curso conserva PublishedRevisionId y su estado operativo es Activo. Los cambios sin aprobar no sustituyen la versión pública.
- Curso inexistente devuelve 404; curso existente sin publicación, Pausado o Finalizado devuelve 409.
- CourseId ausente o vacío devuelve 400. Una identidad autenticada sin identificador de alumno válido devuelve 403. Los identificadores de alumno y el estado recibidos como campos extra del cuerpo no se utilizan.
- Una solicitud Pendiente no ocupa cupo. La aprobación comprueba el cupo disponible en la misma sentencia SQLite que cambia el estado.

El servicio conserva las verificaciones de rol, identidad, curso y duplicados. El repositorio inserta solamente la nueva fila mediante ExecuteSqlInterpolatedAsync de EF, con parámetros y un SELECT condicionado a la publicación y al estado operativo requerido por el servicio. La comprobación final y la inserción forman una única sentencia. Si la pausa se confirma antes, la solicitud nueva se rechaza; si la inserción se confirma primero, la solicitud queda pendiente para resolución durante la pausa. Finalizar rechaza todas las pendientes del curso en la misma transacción. Esto evita insertar el grafo del curso obtenido con AsNoTracking.

SQLite garantiza una única inscripción Pendiente o Aprobada por alumno/curso mediante un índice único parcial sobre StudentId y CourseId. Las solicitudes concurrentes que infringen esa restricción se traducen específicamente a DuplicateEnrollmentException (409); otros errores de persistencia no se presentan como duplicados.

Referencias técnicas: [sentencias y transacciones SQLite](https://learn.microsoft.com/en-us/dotnet/standard/data/sqlite/transactions) e [índices de EF Core](https://learn.microsoft.com/en-us/ef/core/modeling/indexes).

### Reportes

| Método | Ruta | Acceso |
|---|---|---|
| GET | /api/reports/summary?from=2026-01-01&to=2026-12-31 | Administrador |

## Errores HTTP

El registro público requiere un rol explícito y devuelve `201` con el usuario creado. Tanto el alta pública como la interna validan el formato del correo y las longitudes del modelo. El inicio de sesión conserva la compatibilidad con correos aceptados antes de esa validación. La auditoría requiere una decisión explícita. La observación es obligatoria al solicitar cambios. Una solicitud inválida no cambia la publicación.

Los errores inesperados devuelven `500 application/problem+json` con `traceId`, sin detalles de la excepción. Los errores de negocio mantienen `code` y `message`.

Un middleware traduce las excepciones de negocio tipadas a respuestas HTTP.

| HTTP | Uso |
|---|---|
| 400 | Datos o rango de fechas inválidos |
| 401 | Credenciales inválidas o JWT ausente |
| 403 | Rol, propiedad o acceso no permitido |
| 404 | Recurso inexistente |
| 409 | Duplicados o transición incompatible |
| 412 | Etiqueta de edición de curso obsoleta |
| 413 | El cuerpo excede el límite de transporte del servidor |
| 428 | Se requiere un ETag específico en `If-Match` |
| 429 | Límite temporal de intentos de login, con `Retry-After` en segundos |
| 500 | Error inesperado, con identificador de trazabilidad |

El login admite 20 solicitudes por ventana de 60 segundos por IP de conexión e instancia. El contador no confía en `X-Forwarded-For` recibido del cliente. En despliegues con proxy o múltiples instancias, el límite local puede agrupar usuarios o multiplicarse entre instancias. El límite agregado requiere una política en el borde.

Un correo inexistente pasa por una verificación con un hash señuelo antes de devolver `401`. Se usa el algoritmo del hasher de Identity instalado. Si cambia su configuración, revisar también el costo del señuelo. Esta defensa reduce la señal temporal de existencia de cuentas. Los hashes históricos o diferencias del despliegue aún pueden alterar los tiempos.

Los endpoints JSON devuelven `413` si el servidor rechaza el tamaño del cuerpo. Si la excepción llega a la aplicación, la respuesta usa `application/problem+json` y omite los detalles internos. El límite efectivo depende del servidor y del proxy. Los máximos funcionales de módulos y recursos se validan por separado.

En `GET /api/reports/summary`, `timeZone` habilita el modo de fechas civiles. Con esa opción, `from` y `to` usan `AAAA-MM-DD` y la zona usa un identificador IANA. Se cuenta desde la medianoche de `from` hasta la siguiente a `to`, excluida. Se devuelve `timeZone` y las medianoches de ambas fechas seleccionadas convertidas a UTC. En este modo, el campo de respuesta `to` representa la medianoche inicial del último día seleccionado, no el límite exclusivo del recuento. Una medianoche inexistente devuelve 400 y, si es ambigua, se usa su primera ocurrencia. Sin `timeZone`, las entradas con `Z` o desplazamiento se convierten a UTC; las fechas sin zona se interpretan como UTC, nunca en la zona local del servidor. `from` es el instante inicial exacto; `to` conserva el instante UTC elegido y el filtro abarca hasta el final de su día UTC. En URLs, codificar `+` de un desplazamiento como `%2B`.

## Migraciones

La migración incremental EnforceSingleActiveEnrollment agrega el índice único parcial sin cambiar la migración inicial ni el historial de inscripciones. Si ya existen duplicados Pendiente/Aprobada, su aplicación falla y no los elimina ni cambia sus estados automáticamente.

`EnforceCourseRevisionOwnership` incorpora disparadores SQLite que impiden asignar al curso una revisión de otro curso o mover de dueño una revisión referenciada. No reescribe filas existentes. Antes de reparar cualquier inconsistencia histórica, aplicar el diagnóstico de solo lectura del [modelo de datos](MODELO_DE_DATOS.md).

`PreserveReviewSnapshots` agrega una tabla de evidencia por envío. Los disparadores impiden modificarla o borrarla. El esquema es aditivo y la migración impide una reversión que eliminaría evidencia. Una versión anterior del binario puede ignorar la tabla, pero los envíos realizados con ese binario carecerían de copia.

`PreventReviewSnapshotReplacement` agrega un control de inserción sobre una auditoría que ya tiene copia. Cubre `INSERT OR REPLACE` incluso con disparadores recursivos desactivados. La migración conserva las copias existentes.

Antes de aplicar esta migración a una base existente, verificar la ruta absoluta de destino, conservar un respaldo y ejecutar sobre ese destino esta consulta de diagnóstico:

~~~sql
SELECT StudentId, CourseId, COUNT(*) AS ActiveCount
FROM Enrollments
WHERE Status IN ('Pendiente', 'Aprobada')
GROUP BY StudentId, CourseId
HAVING COUNT(*) > 1;
~~~

Si devuelve filas, la resolución de esas inconsistencias requiere una decisión sobre los registros; no debe inferirse qué solicitud conservar. Solo después de comprobar el destino y resolver los conflictos puede aplicarse la migración. El arranque de la API aplica migraciones automáticamente, por lo que esta comprobación debe hacerse antes de arrancarla contra una base existente.

La API aplica las migraciones incluidas al iniciar; no es necesario instalar `dotnet-ef` ni crear una migración nueva para ejecutar esta copia.

Para usar el ejecutor por separado, después de compilar Release, este ejemplo crea una base temporal nueva y carga demos en Testing. El argumento `--connection` establece su destino; el ejecutor no toma `ConnectionStrings__Lumen` de la configuración de la API:

~~~powershell
$migrationDatabase = Join-Path ([IO.Path]::GetTempPath()) ('lumen-migrations-' + [Guid]::NewGuid().ToString('N') + '.db')
$previousDotnetEnvironment = [Environment]::GetEnvironmentVariable('DOTNET_ENVIRONMENT', 'Process')
try {
    $env:DOTNET_ENVIRONMENT = 'Testing'
    dotnet run --project Migrations/Lumen.Migrations.csproj -c Release --no-build --no-restore -- "--connection=Data Source=$migrationDatabase;Pooling=False"
    if ($LASTEXITCODE -ne 0) { throw 'No se pudieron aplicar las migraciones.' }
}
finally {
    [Environment]::SetEnvironmentVariable('DOTNET_ENVIRONMENT', $previousDotnetEnvironment, 'Process')
    Remove-Variable previousDotnetEnvironment
}
~~~

El ejemplo no requiere JWT y deja la base en `$migrationDatabase`. No cambia la base utilizada por la API. Para migrar un destino elegido, detener las instancias que lo usan y proporcionar su ruta absoluta en el mismo argumento `--connection`. El ejecutor usa `DOTNET_ENVIRONMENT`, luego `ASPNETCORE_ENVIRONMENT`; Production, un entorno desconocido o la ausencia de ambos aplican solamente el esquema. No cambia la política de cuentas existentes.

## Decisiones funcionales aprobadas en la quinta ronda

El registro público y el alta interna exigen nombre, apellido, dirección y correo. El DNI se conserva como cadena de 7 u 8 dígitos, incluidos ceros iniciales. El teléfono admite formatos nacionales y `+54`, con 10 a 15 dígitos y separadores de espacio, guion o paréntesis. El código postal acepta cuatro dígitos o CPA argentino y se guarda en mayúsculas. Las contraseñas nuevas admiten de 8 a 128 caracteres, incluidos símbolos, Unicode y espacios internos. Se pasan sin recortar al hasher. El login conserva la compatibilidad de cuentas anteriores y no revalida sus datos de alta.

La creación de cursos limita a 100 módulos, 30 objetivos, 30 requisitos y 50 recursos por módulo. Objetivos y requisitos admiten 500 caracteres cada uno; cada recurso textual admite 2.000. Los topes escalares anteriores siguen vigentes. Un borrador puede estar incompleto, pero respeta esos máximos. Una edición de datos históricos por encima de ellos puede reducir un exceso sin aumentarlo. La consulta de esos cursos continúa disponible.

El cupo positivo es efectivo al aprobar una inscripción y solo cuenta las aprobadas activas. La sentencia de aprobación comprueba ocupación y estado operativo en SQLite antes de actualizar. Cancelar libera plaza. Reducir el cupo por debajo de la ocupación devuelve 409. Un curso pausado admite la resolución de pendientes anteriores. Finalizar el curso y rechazar todas sus pendientes con motivo «Curso finalizado.» ocurre en una transacción, conservando las inscripciones aprobadas y el progreso. La sexta migración `EnforceCourseCapacity` agrega `ResolutionReason` a inscripciones y protege cambios de cupo y de revisión publicada frente a reducciones incompatibles. Se aplica sobre bases temporales en las pruebas.

OpenAPI declara contratos, Scalar ofrece exploración interactiva y Bruno ejecuta los recorridos HTTP. La aceptación académica de Scalar y los niveles de complejidad siguen pendientes de confirmación.

## Validación

~~~powershell
dotnet build Lumen.slnx -c Release --no-restore
dotnet test Lumen.slnx -c Release --no-build --no-restore
~~~

Las pruebas unitarias usan xUnit y Moq sin base de datos. Las pruebas de integración usan WebApplicationFactory y bases SQLite únicas en el directorio temporal, con pooling deshabilitado y limpieza al finalizar. Las pruebas de migración de CU-06 usan SQLite en memoria. No utilizan las bases lumen.db de desarrollo.

La cuarta ronda aprobó **389 pruebas** (102 unitarias y 287 de integración), con SDK 10.0.403 y runtime 10.0.14. Incluye concurrencia, recuperación, historial de auditoría, republicación, paginación, seguridad, el límite de transporte en Kestrel y cinco migraciones en SQLite temporal. Las fábricas de integración generan sus claves en memoria.

El cierre local posterior de la ronda de riesgo bajo registró **433 pruebas .NET** (103 unitarias y 330 de integración), además de 12 pruebas del prototipo, lint y build. Véanse el [cierre de auditoría](../AUDITORIA_Y_PLAN_DE_CORRECCIONES.md) y el [seguimiento docente](../SEGUIMIENTO_ISSUES_DOCENTE.md). Estos resultados pertenecen a esa ronda histórica y no se atribuyen al workflow remoto #22.

Las suites EnrollmentCreationServiceTests, EnrollmentCreationIntegrationTests y EnrollmentPersistenceIntegrationTests verifican CU-06, incluyendo HTTP, identidad JWT, persistencia sin alterar cursos/revisiones/módulos, concurrencia, carreras con pausa/finalización, nueva solicitud tras rechazo/cancelación, progreso separado y migración de datos existentes.

## Bruno

La colección contiene **59 requests** y dos environments: `local` para el puerto 5080 y `demo-temporal` para el 5081. El [README de Bruno](bruno/README.md) documenta preparación, arranque aislado, precondiciones, orden y limpieza.

`00-Exposicion` contiene **19 requests**: autentica los tres roles, crea un curso de tres módulos, lo publica mediante auditoría, solicita y aprueba una inscripción y registra progreso hasta 100 %, incluida una repetición idempotente. Ejecutar esa carpeta completa en orden, una iteración y concurrencia 1. La guía separa el recorrido general del recorrido de rechazo y recuperación.

En la segunda etapa Bruno CLI 4.3.0 aprobó los 54 requests y 123 tests en dos instancias SQLite temporales. Los tokens e IDs se mantienen en variables runtime durante el recorrido.

En la cuarta ronda se volvieron a verificar los **58 requests distintos** en 64 ejecuciones y con 139 tests aprobados en tres instancias temporales.
