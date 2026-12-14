---
name: desktop-wails
description: Crea o modifica aplicaciones de escritorio con Wails v3, Go y frontend SvelteKit. Aplica al arranque del proyecto, los bindings, la integración del frontend y el empaquetado nativo.
---

# Wails v3 con Go y SvelteKit

## Proyecto nuevo

1. Confirma el nombre, el directorio y las plataformas de destino si el usuario aún no los indicó y afectan el trabajo. Inspecciona el directorio y verifica `wails3 version` y los requisitos del destino. Conserva el proyecto existente cuando la tarea sea una modificación.
2. Desde el directorio padre ejecuta `wails3 init -n {app} -t svelte`, sustituyendo `{app}` por el nombre solicitado. La plantilla inicia con Svelte y Vite. Inspecciona el resultado y añade SvelteKit al frontend generado cuando falte.
3. Configura el frontend SvelteKit como exportación estática con `@sveltejs/adapter-static`. Alinea los directorios de salida de páginas y assets con la ruta que empaqueta Wails, normalmente `frontend/dist`. Conserva las tareas generadas, la configuración del servidor Vite de desarrollo y el orden de generación de bindings, compilación frontend y empaquetado Go. Ajusta las tareas a la versión instalada cuando corresponda.
4. Define rutas que puedan resolverse desde los assets empaquetados. Prerenderiza rutas estáticas o usa el fallback del modo SPA si el servidor integrado sirve ese fallback. Verifica navegación y recarga en la ventana compilada. Para datos o acciones nativas usa bindings de Wails. Mantén cualquier servidor HTTP o SSR externo explícitamente separado si el alcance lo requiere.

## Guías por capa

- Para código Go lee [backend-go](../backend-go/SKILL.md) y reutiliza su separación por responsabilidades, inyección de dependencias, validaciones, contexto, errores, persistencia y pruebas según el alcance. Los servicios registrados en Wails actúan como punto de entrada al código Go desde el frontend. Mantén lógica de negocio y acceso a datos fuera de esa frontera. Aplica Fiber v3, Bun y PostgreSQL solo si la app requiere una API HTTP o esa persistencia.
- Para SvelteKit lee [web-sveltekit](../web-sveltekit/SKILL.md). Usa Svelte 5 con runes, TypeScript, Bits UI, componentes compartidos y tokens. Escribe CSS nativo en los bloques `<style>` de los archivos `.svelte` y evita instalar Tailwind. Aplica las reglas de SSR y autenticación web solo a las partes con un servidor web que las necesite.
- Abre ambas guías únicamente si la tarea afecta ambas capas. Añade una guía de diseño o sesiones cuando el alcance lo requiera.

## Bits UI en el frontend de Wails

Aplica las reglas de la interfaz a `frontend/` de Wails tanto si conserva Svelte con Vite como si ya usa SvelteKit estático. Cuando la interfaz use controles cubiertos por Bits UI, comprueba que `bits-ui` esté en las dependencias del `package.json` del frontend e incorpóralo si falta. Usa wrappers compartidos de Bits UI para Checkbox, Select, Dialog, menús, Tabs y otras primitivas disponibles. Revisa que los controles creados o modificados importen los wrappers y que los estados habilitado, deshabilitado, foco y teclado funcionen. Mantén Svelte 5 con runes, TypeScript y CSS nativo en bloques `<style>` sin Tailwind. Usa HTML semántico para controles sin una primitiva adecuada.

## Librería Svelte compartida opcional

Cuando una landing SvelteKit y una app Wails necesiten reutilizar componentes, sigue la [guía de librería Svelte compartida](references/libreria-svelte.md). Activa esta estructura solo cuando el usuario la elija o el proyecto ya tenga una librería compartida. La coexistencia de la landing y la app de escritorio por sí sola no requiere crear un paquete.

## Bindings y comprobaciones

- Registra servicios con las APIs de Wails v3 y expón únicamente los métodos necesarios. Valida las entradas y el acceso a recursos locales desde Go. Mantén secretos y operaciones privilegiadas en Go.
- Regenera los bindings TypeScript con la tarea provista por el template, basada en `wails3 generate bindings`. Importa esos bindings desde un módulo frontend cuando haga falta encapsular llamadas. Conserva los archivos generados bajo el control del generador.
- En desarrollo valida con `wails3 dev` y, al terminar, ejecuta `go test ./...`, el análisis de SvelteKit y la tarea de build de Wails de la plantilla. Verifica el arranque empaquetado y al menos una llamada real a Go cuando el alcance incluya el puente. Informa las plataformas que no se pudieron compilar o probar.

Para cambios en bindings protegidos o acceso a recursos, aplica [seguridad-autorizacion](../seguridad-autorizacion/SKILL.md).
