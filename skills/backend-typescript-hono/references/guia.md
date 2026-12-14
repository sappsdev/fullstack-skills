# Implementación modular con Hono

## Composición y entorno

Revisa scripts, lockfile, imports y configuración de despliegue. Distingue el gestor de paquetes del runtime. Para Node usa el adaptador del proyecto, para Bun su servidor Fetch y para Workers el punto de entrada del worker. Evita dependencias exclusivas de Node cuando el destino no las admite. Verifica compatibilidad del controlador SQL y el manejo de conexiones con ese entorno.

En un servicio nuevo separa la fábrica de la app del archivo que inicia el servidor o exporta el handler Fetch. Agrupa routes, handlers, dto, services, repositories, models y providers por funcionalidad cuando existan. Comparte config, database y middleware cuando varias funcionalidades los usen. Crea solo las capas necesarias. Valida configuración al arrancar o al recibir los bindings en entornos que los entregan por solicitud.

## Rutas y validación

Construye cada subaplicación antes de montarla con app.route. Mantén el prefijo y versión de la API en el punto de montaje. Registra middleware antes de las rutas que protege y rutas específicas antes de comodines. Si hay clientes Hono RPC, conserva el tipo inferido de la cadena de rutas y prueba también el cliente.

Tipa Bindings y Variables en Hono. Usa c.set y c.get para identidad validada y datos de la solicitud. Asegura que el middleware se ejecute en todos los caminos que consumen esas variables. Evita guardar identidad en singletons. Pasa al servicio solo los datos necesarios, incluido el actor autenticado.

Limita el tamaño del cuerpo antes de leerlo. Comprueba Content-Type, valida con el esquema del proyecto y consume c.req.valid cuando uses el validador de Hono. Distingue JSON malformado de datos inválidos. Convierte explícitamente números y booleanos de la consulta, limita la paginación y permite solo campos de escritura previstos. Deriva propietario y tenant de la identidad y permisos verificados.

## Servicios y persistencia

El servicio define la unidad atómica y el repositorio ejecuta la transacción. Comparte la misma conexión transaccional en todas las escrituras relacionadas. Aplica filtros de acceso en la consulta, incluye restricciones de unicidad en la base y traduce conflictos esperados a errores de dominio. Selecciona columnas explícitas, evita N+1 y revisa índices según filtros y orden. Usa listas permitidas para columnas de ordenamiento dinámicas.

Para ULID nuevos usa el generador criptográfico del proyecto. Valida exactamente 26 caracteres con `^[0-7][0-9A-HJKMNP-TV-Z]{25}$` antes de consultar y añade una restricción equivalente cuando corresponda. Usa por ejemplo varchar(26) en PK y FK y colación C si se requiere orden ASCII. Prueba referencias y rechazo de desbordamiento. Para migraciones de IDs solicitadas conserva la correspondencia, rellena referencias y verifica integridad antes del cambio definitivo.

Usa el migrador del proyecto con operaciones separadas para aplicar, consultar estado y revertir cuando sea reversible. Prueba en una base desechable desde cero y desde el esquema anterior. Define recuperación para cambios irreversibles. Evita ejecutar migraciones por petición.

## Integraciones y errores

Aísla proveedores externos detrás de funciones tipadas. Valida respuestas, combina el plazo del proveedor con la señal de cancelación disponible y reintenta solo operaciones idempotentes ante fallos transitorios con límite y espera progresiva. Evita mantener transacciones abiertas durante llamadas externas.

Mapea errores de dominio en app.onError y rutas ausentes en app.notFound. Respeta respuestas HTTP previstas del framework y normaliza también los errores devueltos directamente por validadores. Para fallos inesperados devuelve un 500 genérico. Registra ID de solicitud, método, patrón de ruta, estado y duración sin tokens, cuerpos sensibles ni detalles SQL en la respuesta.

## Verificación

- Prueba servicios con dependencias inyectadas y repositorios con el motor real de prueba. Fuerza el fallo de una segunda escritura y comprueba que se revierte la primera.
- Usa app.request con método, cabeceras y cuerpo reales, incluido application/json cuando corresponda. Comprueba estado, cabeceras y DTO de salida. Incluye entrada inválida, falta de autenticación, acceso cruzado entre titulares, recurso ausente y conflicto según el endpoint. Verifica que una solicitud rechazada no produzca escrituras.
- Si cambia el runtime, comprueba arranque, bindings, conectividad y cierre de recursos en el adaptador objetivo. Distingue estas comprobaciones de las pruebas en memoria.

Consulta las guías de Hono sobre [rutas](https://hono.dev/docs/api/routing), [validación](https://hono.dev/docs/guides/validation) y [pruebas](https://hono.dev/docs/guides/testing) cuando haga falta contrastar una API.
