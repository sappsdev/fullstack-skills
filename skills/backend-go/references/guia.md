Diseña y desarrolla un backend REST API profesional utilizando **Go, Fiber v3, Bun ORM y PostgreSQL**, siguiendo una arquitectura modular por capas, con separación estricta de responsabilidades, código limpio, seguridad, rendimiento y facilidad de mantenimiento.

El proyecto debe estar preparado para producción, priorizando simplicidad, escalabilidad, tipado fuerte y una estructura organizada, sin introducir abstracciones innecesarias.

### 1. Stack tecnológico
- Lenguaje: Go, utilizando una versión estable compatible con las dependencias.
- Framework HTTP: GoFiber v3.
- ORM: Bun ORM (`github.com/uptrace/bun`).
- Base de datos: PostgreSQL.
- Migraciones: sistema oficial `github.com/uptrace/bun/migrate`.
- Configuración mediante variables de entorno.
- Utiliza preferentemente la biblioteca estándar de Go cuando sea suficiente.
- Evita frameworks, patrones o dependencias que no aporten valor.

### 2. Arquitectura y organización
Organiza el proyecto utilizando las siguientes carpetas:

- `cmd/`: puntos de entrada para API, migraciones y comandos ejecutables.
- `internal/config/`: configuración centralizada del entorno.
- `internal/database/`: conexión, pool y configuración de PostgreSQL.
- `internal/models/`: modelos de persistencia y relaciones de Bun ORM.
- `internal/dto/`: estructuras de entrada y salida de las APIs.
- `internal/providers/`: clientes e integraciones con servicios externos.
- `internal/repositories/`: acceso a datos y consultas mediante Bun ORM.
- `internal/services/`: lógica de negocio y coordinación entre repositories y providers.
- `internal/handlers/`: recepción de solicitudes HTTP y generación de respuestas.
- `internal/middleware/`: autenticación, autorización, CORS, rate limiting y otros middlewares.
- `internal/routes/`: registro y agrupación de rutas.
- `internal/response/`: respuestas y errores HTTP consistentes.
- `migrations/`: migraciones de base de datos versionadas.
- `tests/`: pruebas de integración y pruebas compartidas.

Organiza cada recurso en su archivo correspondiente, utilizando nombres claros y consistentes.

Evita archivos monolíticos, dependencias circulares y abstracciones excesivas.

### 3. Handlers
Los handlers deben encargarse exclusivamente de la capa HTTP.

Responsabilidades:
- Recibir solicitudes.
- Leer parámetros, query strings, headers y body.
- Validar y convertir datos de entrada.
- Invocar los métodos del service correspondiente.
- Transformar resultados a DTOs de respuesta.
- Devolver códigos HTTP y respuestas estandarizadas.
- Delegar el tratamiento de errores al mecanismo centralizado.

Reglas:
- No implementar lógica de negocio en handlers.
- No ejecutar consultas SQL directamente.
- No consumir APIs de terceros directamente.
- No contener reglas de autorización que correspondan al dominio.
- Mantener métodos pequeños, legibles y enfocados.

Utiliza exclusivamente las APIs vigentes de Fiber v3, incluyendo `fiber.Ctx`, evitando patrones obsoletos de Fiber v2.

### 4. Services
Los services representan la capa principal de lógica de negocio.

Responsabilidades:
- Implementar las reglas del dominio.
- Coordinar repositories y providers.
- Validar condiciones de negocio.
- Administrar operaciones que requieren múltiples pasos.
- Manejar transacciones cuando corresponda.
- Implementar autorización sobre recursos.
- Transformar datos entre las distintas capas.
- Devolver resultados y errores tipados.

Reglas:
- No depender directamente de Fiber.
- No generar respuestas HTTP.
- No contener detalles del transporte de servicios externos.
- Recibir `context.Context` en operaciones que realicen I/O.
- Utilizar inyección de dependencias mediante constructores explícitos.
- Definir interfaces pequeñas cuando faciliten el desacoplamiento o las pruebas.
- Evitar interfaces genéricas e implementaciones innecesarias.

### 5. Repositories
Los repositories encapsulan exclusivamente el acceso a datos.

Responsabilidades:
- Consultas SQL mediante Bun ORM.
- Operaciones CRUD.
- Relaciones entre entidades.
- Filtros, ordenamiento y paginación.
- Consultas agregadas y operaciones masivas.
- Soporte para transacciones.
- Manejo de errores de persistencia.

Reglas:
- No implementar lógica HTTP.
- No consumir APIs externas.
- No mezclar reglas complejas de negocio con consultas.
- Utilizar consultas parametrizadas.
- Evitar SQL dinámico inseguro.
- Seleccionar únicamente las columnas necesarias cuando aporte eficiencia.
- Evitar consultas N+1 y cargas innecesarias.
- Permitir utilizar `bun.Tx` cuando el service necesite coordinar una transacción.
- Definir índices apropiados en las migraciones.

### 6. Models
Define los modelos de persistencia mediante structs de Go y etiquetas Bun ORM.

Reglas:
- Cada entidad debe tener un archivo independiente cuando su complejidad lo justifique.
- Definir claves primarias, foráneas, relaciones, restricciones y tipos correctos.
- Utilizar nombres consistentes para tablas y columnas.
- Incorporar `created_at` y `updated_at` cuando corresponda.
- Utilizar soft delete únicamente donde exista una necesidad funcional.
- Evitar exponer modelos de persistencia directamente en las respuestas públicas.
- Separar los modelos de base de datos de los DTOs de la API.
- Utilizar tipos apropiados para dinero, fechas, identificadores y campos nullable.

#### Identificadores ULID

Usa ULID como clave primaria para nuevas entidades persistidas en PostgreSQL. Genera el identificador en Go antes de insertar con Bun, mediante el generador ULID del proyecto o una biblioteca ULID con entropía criptográfica. Usa la representación canónica en mayúsculas de 26 caracteres y conserva los identificadores como strings en modelos y DTO. Evita `SERIAL`, columnas `IDENTITY`, secuencias y contadores incrementales para claves de entidad.

Declara la clave primaria y sus claves foráneas con el mismo tipo PostgreSQL, por ejemplo `varchar(26)`, y define explícitamente las restricciones e índices. Valida los ULID recibidos antes de consultar. Impón la forma canónica en la base de datos cuando corresponda, incluidos el alfabeto Crockford y el primer carácter entre `0` y `7`. Si necesitas orden lexicográfico por ULID, usa una colación determinista compatible con el alfabeto ASCII. Mantén la autorización por recurso aunque el identificador sea un ULID.

En tablas existentes, conserva los IDs y sus contratos mientras no se solicite migrarlos. Si se autoriza una migración, usa pasos versionados para asignar IDs, conservar la correspondencia, migrar referencias y comprobar integridad antes del cambio definitivo. Verifica generación, validación, inserción con Bun y relaciones entre tablas.

### 7. Providers
Los providers encapsulan exclusivamente las integraciones con servicios externos.

Ejemplos:
- Meta Graph API.
- WhatsApp Business Cloud API.
- Servicios de correo.
- Pasarelas de pago.
- Servicios de almacenamiento.
- APIs de inteligencia artificial.

Estructura:
- Cada proveedor debe tener su propio subdirectorio.
- Separar cliente HTTP, operaciones específicas, tipos y webhooks cuando corresponda.
- Centralizar autenticación, configuración, URLs base y headers.
- Definir timeouts por operación.
- Implementar reintentos controlados con backoff únicamente cuando sea seguro.
- Respetar límites de solicitudes y respuestas `429`.
- Validar respuestas y normalizar errores externos.
- Implementar idempotencia cuando corresponda.
- Evitar registrar tokens, credenciales o información sensible.

Reglas:
- Los handlers no deben comunicarse directamente con providers.
- Los services deben coordinar el uso de providers.
- Los providers no deben acceder directamente a repositories.
- Mantener las integraciones independientes del framework HTTP utilizado.

### 8. Migraciones con Bun ORM
Implementa un sistema completo de migraciones utilizando `bun/migrate`.

Requisitos:
- Guardar las migraciones en `migrations/`.
- Versionar cada migración con un identificador único.
- Permitir migraciones escritas en Go o SQL.
- Implementar operaciones `up` y `down` cuando sean seguras y reversibles.
- Registrar las migraciones mediante el mecanismo oficial de Bun.
- Utilizar el historial de migraciones para evitar ejecuciones duplicadas.
- Incorporar comandos para migrar, consultar estado y realizar rollback.
- Separar la ejecución de migraciones del inicio normal del servidor.
- Evitar sincronización automática destructiva del esquema en producción.
- No modificar migraciones ya aplicadas en entornos compartidos.
- Crear nuevas migraciones para cambios posteriores del esquema.
- Evaluar índices, restricciones, integridad referencial y compatibilidad con datos existentes.
- Realizar respaldos y revisar el impacto antes de cambios destructivos.

### 9. Rutas y versionado
- Centralizar el registro de rutas.
- Agrupar endpoints bajo `/api/v1`.
- Separar rutas públicas, autenticadas y administrativas.
- Aplicar middlewares por grupo cuando corresponda.
- Utilizar convenciones REST coherentes.
- Mantener rutas independientes de la lógica de negocio.
- Preparar la arquitectura para futuras versiones sin duplicar innecesariamente el código.

### 10. Autenticación y seguridad
- Implementar autenticación segura según los requisitos del proyecto.
- Utilizar hash de contraseñas robusto, preferiblemente Argon2id o bcrypt con parámetros adecuados.
- Implementar autorización por roles y permisos cuando corresponda.
- Validar la propiedad y el acceso a cada recurso.
- Proteger endpoints sensibles con rate limiting.
- Configurar CORS con orígenes permitidos explícitos.
- Validar entradas y limitar el tamaño de las solicitudes.
- Proteger credenciales y secretos mediante variables de entorno.
- No registrar contraseñas, tokens ni datos sensibles.
- Utilizar consultas parametrizadas para prevenir SQL injection.
- Considerar protección contra SSRF en integraciones externas.
- Manejar correctamente la expiración y revocación de sesiones o tokens.
- No confiar únicamente en validaciones realizadas por el frontend.

### 11. Manejo de errores y respuestas
- Implementar un manejador global de errores.
- Utilizar errores tipados o identificables mediante `errors.Is` y `errors.As`.
- Diferenciar errores de validación, autenticación, autorización, recursos inexistentes, conflictos y errores internos.
- Utilizar códigos HTTP semánticamente correctos.
- Mantener una estructura consistente de respuestas JSON.
- No exponer trazas internas, consultas SQL ni detalles sensibles al cliente.
- Incorporar identificadores de solicitud para facilitar el diagnóstico.
- Registrar los detalles técnicos en el servidor.

### 12. Rendimiento
- Configurar correctamente el pool de conexiones PostgreSQL.
- Utilizar timeouts en operaciones de base de datos y servicios externos.
- Propagar correctamente la cancelación mediante `context.Context`.
- Implementar paginación eficiente.
- Optimizar consultas y evitar N+1.
- Utilizar índices basados en patrones reales de consulta.
- Evitar goroutines innecesarias.
- Manejar correctamente la concurrencia.
- Evitar operaciones bloqueantes o costosas dentro del ciclo HTTP cuando sea posible.
- Garantizar cierre ordenado de conexiones y servidor.
- Implementar health checks y readiness checks.

### 13. Testing
- Crear pruebas unitarias para los services.
- Crear pruebas de integración para repositories con PostgreSQL.
- Probar handlers y validación HTTP.
- Utilizar mocks o fakes para providers externos.
- Probar errores, permisos, paginación y casos límite.
- Probar migraciones contra una base de datos de prueba.
- Mantener pruebas deterministas e independientes.
- Evitar llamadas a servicios externos reales durante los tests.
- Incluir verificaciones de compilación, formato y análisis estático.

### 14. Observabilidad
- Implementar logging estructurado mediante `log/slog` o una alternativa justificada.
- Registrar método HTTP, ruta, estado, duración y request ID.
- Agregar métricas y trazas distribuidas cuando sean necesarias.
- Diferenciar logs de desarrollo y producción.
- No registrar información sensible.
- Facilitar la identificación de fallos de providers y base de datos.

### 15. Calidad del código
- Seguir las convenciones idiomáticas de Go.
- Mantener responsabilidades claras por archivo y paquete.
- Utilizar nombres descriptivos y consistentes.
- Preferir composición sobre abstracciones complejas.
- Evitar paquetes `utils` genéricos cuando exista un dominio específico.
- Mantener dependencias dirigidas hacia interfaces y contratos claros.
- Evitar dependencias circulares.
- Priorizar funciones pequeñas y fáciles de probar.
- Documentar decisiones importantes, no código evidente.
- Utilizar `gofmt`, `go vet` y pruebas automatizadas.
- No introducir patrones enterprise innecesarios.

### 16. Flujo de desarrollo
Cuando implementes una funcionalidad nueva:

1. Identifica las reglas de negocio y los contratos necesarios.
2. Define o actualiza el model.
3. Crea la migración cuando existan cambios de esquema.
4. Implementa el repository.
5. Implementa o actualiza el provider cuando exista una integración externa.
6. Implementa el service.
7. Define los DTOs de entrada y salida.
8. Implementa el handler.
9. Registra las rutas y aplica los middlewares adecuados.
10. Añade las pruebas necesarias.
11. Verifica compilación, formato, migraciones y tests.

No crees archivos, interfaces ni capas que no sean necesarias para la funcionalidad.

### Resultado esperado
Un backend modular, seguro, eficiente y preparado para producción, utilizando Fiber v3, Bun ORM y PostgreSQL, con capas claramente separadas y una arquitectura fácil de entender, mantener, probar y ampliar.

**Principio fundamental: handlers para HTTP, services para negocio, repositories para persistencia, providers para integraciones externas y models para representación de datos.**
