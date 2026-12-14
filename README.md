# Fullstack Skills

Plugin de Victor Riveros con 14 skills en español para desarrollar y mantener aplicaciones fullstack. La guía principal identifica el módulo que cambia y selecciona las instrucciones pertinentes.

## Instalación desde GitHub en Codex

En una versión de Codex CLI con soporte para plugins, ejecuta una vez cada comando en este orden.

```sh
codex plugin marketplace add https://github.com/sappsdev/fullstack-skills.git
codex plugin add fullstack-skills@sappsdev
```

El identificador de este plugin es `fullstack-skills@sappsdev`. La instalación anterior `fullstack-modular@fullstack-local` es independiente. Si tienes ambas activas, puedes desactivar la anterior para evitar que aparezcan las mismas skills dos veces.

## Uso

Con el plugin instalado, invoca `$fullstack` o elige una skill específica.

- «Usa $fullstack para añadir un módulo de pedidos al proyecto y verificar las capas afectadas».
- «Usa $backend-typescript-hono para implementar una ruta de pedidos con validación y pruebas».
- «Usa $backend-go para agregar un repositorio con Bun ORM y PostgreSQL».

## Guías incluidas

| Área | Skills |
| --- | --- |
| Coordinación y contexto | [fullstack](skills/fullstack/SKILL.md), [product-graph](skills/product-graph/SKILL.md) |
| Backend | [backend-go](skills/backend-go/SKILL.md), [backend-typescript-hono](skills/backend-typescript-hono/SKILL.md) |
| Seguridad y sesiones | [seguridad-autorizacion](skills/seguridad-autorizacion/SKILL.md), [sesiones-redis](skills/sesiones-redis/SKILL.md) |
| Web, móvil y escritorio | [web-sveltekit](skills/web-sveltekit/SKILL.md), [app-flutter](skills/app-flutter/SKILL.md), [desktop-wails](skills/desktop-wails/SKILL.md) |
| Diseño | [diseno-web](skills/diseno-web/SKILL.md), [diseno-login](skills/diseno-login/SKILL.md), [diseno-dashboard](skills/diseno-dashboard/SKILL.md), [paridad-visual](skills/paridad-visual/SKILL.md) |
| Desarrollo local | [desarrollo-loxy](skills/desarrollo-loxy/SKILL.md) |

El paquete contiene instrucciones y referencias en Markdown. Incluye el manifiesto principal en `plugin.json` y el de compatibilidad en `.codex-plugin/plugin.json`.
