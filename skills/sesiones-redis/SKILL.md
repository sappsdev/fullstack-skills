---
name: sesiones-redis
description: Diseña sesiones revocables con tokens Bearer sin cookies, validación en layouts y caché Redis para consultas.
---

# Sesiones revocables y caché Redis

Aplica solo las secciones correspondientes a las capas y operaciones solicitadas. Reutiliza los clientes, servicios y middleware que cumplan este contrato.

## API y sesiones

- Genera tokens opacos con al menos 256 bits de aleatoriedad criptográfica. Emítelos al iniciar sesión y recíbelos exclusivamente como `Authorization: Bearer <token>` por HTTPS. Evita cookies, URLs, logs y trazas para transportar o guardar credenciales. Envía `Cache-Control: no-store` en respuestas de autenticación y datos privados.
- Usa Redis como registro de sesiones activas. Indexa por hash del token y guarda identificador de sesión, titular, expiración y TTL. Lee del primario para validar existencia, estado y expiración en cada operación protegida. Reutiliza el resultado únicamente dentro de la misma solicitud. PostgreSQL conserva usuarios y, si se requiere, auditoría. Una sesión ausente en Redis nunca se reconstruye a partir de una copia antigua.
- El middleware de Fiber v3 en Go o de Hono en TypeScript valida el Bearer y propaga la identidad en el contexto. Los servicios aplican autorización por recurso y coordinan el repositorio de sesiones Redis y los repositorios de datos del proyecto (Bun ORM en Go). Propaga cancelaciones y timeouts.
- Permite cerrar la sesión actual, una sesión concreta o todas las del usuario. Usa identificadores públicos distintos del token, valida titularidad o permisos y mantén coherentes sesiones e índices con operaciones atómicas. La revocación confirmada debe impedir nuevas validaciones y renovaciones concurrentes de la sesión. Si hay refresh tokens, rota la credencial y revoca su familia junto con la sesión.
- Responde 401 para sesión ausente, expirada o revocada, 403 para permiso insuficiente y 503 cuando no se pueda validar por un fallo de Redis. Rechaza operaciones protegidas durante ese fallo. Aísla el registro de sesiones de las políticas de expulsión de la caché de consultas. Evita que las réplicas atrasadas o las restauraciones reactiven sesiones revocadas. Si no puedes garantizar continuidad de las revocaciones tras recuperar Redis, invalida las sesiones anteriores antes de volver a aceptarlas.

## Validación en layouts

- En SvelteKit, usa runes de Svelte 5 en el layout privado del cliente. Representa el estado de validación con `$state`, calcula la visibilidad del contenido con `$derived` y recibe las props con `$props`. Mantén el token fuera de los datos serializados y del estado compartido del servidor.
- En SvelteKit, valida en el layout privado y contempla los estados pendiente, autenticado, sin sesión y error transitorio. Usa `+layout.server.ts` cuando la solicitud ya trae el Bearer. El hook puede preparar un validador por solicitud y el layout comparte solo el perfil mínimo.
- La navegación web ordinaria no adjunta automáticamente un Bearer. Guarda el token en memoria del cliente, sin cookies, localStorage ni sessionStorage. En el layout privado del cliente llama al endpoint de validación con Bearer antes de mostrar contenido privado o iniciar cargas protegidas. Renderiza en cliente ese grupo o entrega una carcasa pública sin datos privados durante SSR. Conserva SSR en rutas públicas. Una recarga completa que pierde el token requiere iniciar sesión de nuevo.
- Revalida al entrar en rutas privadas y al recuperar el foco según el flujo. Invalida el layout al cambiar la sesión. Ante 401 limpia credenciales y datos privados y redirige al login. Ante 503 permite reintentar sin tratar la sesión como revocada. Si el cierre debe reflejarse en una pantalla inactiva, usa una señal de revocación o revalidación periódica.
- Valida sesión y permisos en cada API, carga de servidor y acción protegida. Si una carga hija depende del layout de servidor, espera `parent()` antes de ejecutar código protegido. Envía el encabezado explícitamente en las solicitudes autenticadas del navegador.
- En Flutter nativo, usa el almacén seguro del sistema para persistir credenciales cuando corresponda. El guard de navegación o el layout privado en `lib/layouts/` (o su equivalente) consulta el estado validado en Riverpod. Las pantallas en `pages/` se componen dentro de esa estructura. Aplica la estrategia web en Flutter Web.

## Caché de consultas

- Aplica cache-aside a lecturas elegibles después de autorizar. Consulta Redis y usa PostgreSQL mediante el repositorio del backend ante un miss o fallo de la caché de consultas. Guarda resultados elegibles con TTL. Mantén esta recuperación independiente del rechazo obligatorio si falla la validación de sesión.
- Versiona las claves, normaliza parámetros y aísla por tenant, usuario o alcance de permisos cuando afecten al resultado. Excluye credenciales y datos que no deban quedar en caché.
- Invalida después de confirmar la escritura. Usa claves versionadas o coordinación equivalente si un lector concurrente puede repoblar datos obsoletos. Para lecturas con exigencia de consistencia inmediata sin garantías de coherencia, consulta la fuente de verdad.

## Verificación

Comprueba expiración, revocación individual y global, renovación concurrente, caída y recuperación de Redis, acceso directo fuera del layout, recarga y navegación privada. Para consultas comprueba hit, miss, fallback a PostgreSQL, invalidación e independencia entre usuarios o tenants.

Para cambios en controles de acceso, aplica también [seguridad-autorizacion](../seguridad-autorizacion/SKILL.md).
