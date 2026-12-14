# Fullstack Skills

Plugin de Victor Riveros con 14 skills en español para desarrollar y mantener aplicaciones fullstack. La guía principal identifica el módulo que cambia y selecciona las instrucciones pertinentes.

## Instalación desde GitHub en Codex

Necesitas Git y Codex CLI con soporte para plugins. Abre una terminal y ejecuta `git --version` y `codex plugin --help` para comprobar que ambos están disponibles. Puedes instalar el plugin desde cualquier carpeta sin clonar el repositorio.

### 1. Agrega el catálogo de Sappsdev

Si ya agregaste este catálogo, pasa al paso 2.

```sh
codex plugin marketplace add https://github.com/sappsdev/fullstack-skills.git
```

### 2. Instala Fullstack Skills

```sh
codex plugin add fullstack-skills@sappsdev
```

### 3. Comprueba la instalación

```sh
codex plugin list --marketplace sappsdev
```

Busca la fila `fullstack-skills@sappsdev`. El estado `installed, enabled` indica que el plugin está instalado y activo.

Abre una conversación nueva en Codex dentro de tu proyecto y prueba esta solicitud.

> Usa $fullstack para identificar las tecnologías del proyecto y recomendar las skills que aplican. No modifiques archivos.

### Si tienes problemas

- **Codex no reconoce el comando `plugin`.** Actualiza Codex CLI y vuelve a ejecutar `codex plugin --help`.
- **Codex no encuentra el plugin.** Comprueba que usaste `fullstack-skills@sappsdev`. Si ya habías agregado el catálogo, ejecuta `codex plugin marketplace upgrade sappsdev` y repite el paso 2.
- **Las skills aparecen duplicadas.** La instalación anterior `fullstack-modular@fullstack-local` es independiente. Si ambas están activas, puedes desactivar la anterior.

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
