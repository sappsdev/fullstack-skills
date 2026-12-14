---
name: fullstack
description: Coordina proyectos fullstack nuevos y existentes. Selecciona guías de backend, web, app y diseño según el stack y el alcance de la tarea.
---

# Fullstack

1. Determina qué capas toca la tarea y qué decisiones ya dio el usuario. En un repositorio existente, inspecciona sus instrucciones y los manifiestos pertinentes, como `go.mod`, `package.json` y `pubspec.yaml`. En monorepos identifica el módulo afectado antes de decidir qué guía usar.
2. Para un proyecto o módulo nuevo, pregunta en un solo turno por las decisiones necesarias que sigan abiertas. Ofrece, según el alcance, backend Go con Fiber v3, Bun ORM y PostgreSQL, backend TypeScript con Hono, backend existente, otra tecnología o sin backend propio. Para la interfaz ofrece SvelteKit con Svelte 5, TypeScript, CSS nativo y Bits UI, Flutter con Dart y Riverpod, ambos, otra tecnología o sin interfaz. Si se necesita una app de escritorio con Go y frontend web, ofrece Wails v3 con SvelteKit. Si se elige Flutter o Wails y las plataformas afectan el trabajo, confirma cuáles necesita. Usa las elecciones ya confirmadas y espera solo las respuestas necesarias antes de generar código que dependa de ellas.
3. En un proyecto existente conserva su stack y sus convenciones. Si hay varias tecnologías plausibles en el módulo afectado y la evidencia no resuelve cuál corresponde, pregunta solo por ese punto. Para una elección sin guía específica, aplica las reglas comunes y las convenciones del proyecto.
4. Abre únicamente los archivos indicados por la tabla. Una tecnología instalada, presente en otro módulo o usada por un servicio remoto no basta para cargar su guía. En una tarea sobre varias capas abre solo las guías de las capas que vas a modificar. Si cambia el alcance, abre las guías adicionales en ese momento. Utiliza las rutas relativas a la carpeta de esta skill y evita leer en lote todo el directorio `skills`.

| Trabajo solicitado | Skill que debes leer |
| --- | --- |
| Backend Go con Fiber v3, Bun ORM o PostgreSQL en el stack soportado | [backend-go](../backend-go/SKILL.md) |
| Backend TypeScript con Hono solicitado o identificado por sus rutas de servidor en el módulo afectado | [backend-typescript-hono](../backend-typescript-hono/SKILL.md) |
| Interfaz web, frontend Svelte de Wails o código servidor de SvelteKit | [web-sveltekit](../web-sveltekit/SKILL.md) |
| Aplicación Flutter | [app-flutter](../app-flutter/SKILL.md) |
| Aplicación de escritorio Wails v3 con Go y SvelteKit | [desktop-wails](../desktop-wails/SKILL.md) |
| Diseño general de web o landing page | [diseno-web](../diseno-web/SKILL.md) |
| Diseño de un dashboard administrativo | [diseno-dashboard](../diseno-dashboard/SKILL.md) |
| Diseño de acceso, registro o recuperación | [diseno-login](../diseno-login/SKILL.md) |

Lee [sesiones-redis](../sesiones-redis/SKILL.md) solo cuando la tarea incluya sesiones, autorización basada en sesión o caché Redis de consultas. Una pantalla de acceso puramente visual no requiere esta guía.

Para trabajo visual carga la guía más específica aplicable junto con la de la tecnología si vas a implementar. Una modificación interna de autenticación, datos o lógica no requiere una guía visual. Si trabajas en un login dentro de un dashboard, carga ambas guías visuales solo si la solicitud incluye cambios visuales en ambas superficies.

## Librería Svelte compartida opcional

Cuando una landing SvelteKit y una app Wails necesiten reutilizar componentes, sigue la [guía de librería Svelte compartida](../desktop-wails/references/libreria-svelte.md). Activa esta estructura solo cuando el usuario la elija o el proyecto ya tenga una librería compartida. La coexistencia de la landing y la app de escritorio por sí sola no requiere crear un paquete.

Si la tarea modifica o revisa rutas protegidas, middleware, autenticación, roles, permisos o acceso a recursos, lee [seguridad-autorizacion](../seguridad-autorizacion/SKILL.md). Aplica la revisión a las operaciones y capas afectadas.

Para iniciar un proyecto con alcance definido o cambiar flujos, contratos, módulos, permisos, persistencia o integraciones, aplica [product-graph](../product-graph/SKILL.md). Actualiza el mapa con el cambio verificado. Los ajustes menores que no cambian ese contexto no requieren actualizarlo.

Si el proyecto adopta Loxy y la tarea configura arranque local, dominios `.localhost` o el supervisor de desarrollo, lee [desarrollo-loxy](../desarrollo-loxy/SKILL.md). Usa las tareas de desarrollo existentes cuando ya cubran el flujo.

Si el mismo producto tiene clientes SvelteKit y Flutter y el cambio afecta su tema, componentes o pantallas equivalentes, aplica [paridad-visual](../paridad-visual/SKILL.md).

## Reglas comunes

- Inspecciona la estructura y reutiliza componentes, funciones y convenciones antes de implementar. Realiza cambios enfocados y conserva los contratos y comportamientos existentes.
- Mantén una responsabilidad principal por archivo. Limita a 400 líneas los archivos de código nuevos o modificados, con las excepciones de archivos generados, dependencias y requisitos externos. Divide archivos existentes extensos cuando sea viable dentro del alcance.
- Escribe código sin comentarios, salvo los técnicamente obligatorios. Usa nombres descriptivos y evita duplicación, dependencias y abstracciones innecesarias.
- Valida datos y autorización por recurso en el servidor. Protege secretos y datos sensibles. Usa límites y timeouts para operaciones externas.
- Centraliza tokens de diseño en cambios visuales. Reutiliza componentes y verifica accesibilidad y adaptación a las plataformas solicitadas.
- Ejecuta el formato, análisis estático, pruebas pertinentes y compilación disponibles en el proyecto. Revisa referencias, longitud y comentarios en los archivos modificados. Informa las verificaciones pendientes con su motivo.
