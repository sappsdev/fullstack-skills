---
name: web-sveltekit
description: Aplica al código web o servidor de un módulo SvelteKit con Svelte 5, TypeScript, CSS nativo y Bits UI.
---

# web-sveltekit

Desarrolla la aplicación utilizando SvelteKit, Svelte 5, TypeScript, CSS nativo y Bits UI, siguiendo una arquitectura modular con componentes reutilizables y un sistema de diseño centralizado.

## Bits UI en el frontend de Wails

Aplica las reglas de la interfaz a `frontend/` de Wails tanto si conserva Svelte con Vite como si ya usa SvelteKit estático. Cuando la interfaz use controles cubiertos por Bits UI, comprueba que `bits-ui` esté en las dependencias del `package.json` del frontend e incorpóralo si falta. Usa wrappers compartidos de Bits UI para Checkbox, Select, Dialog, menús, Tabs y otras primitivas disponibles. Revisa que los controles creados o modificados importen los wrappers y que los estados habilitado, deshabilitado, foco y teclado funcionen. Mantén Svelte 5 con runes, TypeScript y CSS nativo en bloques `<style>` sin Tailwind. Usa HTML semántico para controles sin una primitiva adecuada.

## Librería Svelte compartida opcional

Cuando una landing SvelteKit y una app Wails necesiten reutilizar componentes, sigue la [guía de librería Svelte compartida](../desktop-wails/references/libreria-svelte.md). Activa esta estructura solo cuando el usuario la elija o el proyecto ya tenga una librería compartida. La coexistencia de la landing y la app de escritorio por sí sola no requiere crear un paquete.

Si el mismo producto tiene clientes SvelteKit y Flutter y el cambio afecta su tema, componentes o pantallas equivalentes, aplica [paridad-visual](../paridad-visual/SKILL.md).

## Sistema de diseño

Centraliza colores, tipografía (familia, tamaño, peso e interlineado), espaciados (escala de 4 u 8 px) y bordes (color, grosor y radio) en tokens semánticos. Todos los componentes, páginas y layouts deben consumirlos. Los valores concretos se declaran solo en la capa central de tokens. Si falta un token, reutiliza uno equivalente o añádelo a esa capa antes de usarlo.

La paleta debe exponer estos pares en cada tema: `primary` / `onPrimary`, `secondary` / `onSecondary`, `accent` / `onAccent`, `background` / `onBackground`, `surface` / `onSurface`, `muted` / `onMuted`, `success` / `onSuccess`, `danger` / `onDanger`, `warning` / `onWarning`, `info` / `onInfo`. Cada `on*` es el color de primer plano para texto, iconos e indicadores sobre su fondo correspondiente. Comprueba el contraste WCAG AA de cada par.

Declara los tokens compartidos en el bloque `<style>` de `src/routes/+layout.svelte` o de un componente de tema cargado desde ese layout. Expón las variables en `:global(:root)` para que también estén disponibles en diálogos y menús renderizados en portales. Usa nombres kebab-case como `--primary` y `--on-primary` y consume sus valores mediante `var(...)`.

### Barras de desplazamiento

Al crear o actualizar el tema de un proyecto web, define el estilo compartido de las barras de desplazamiento con CSS nativo. Busca un acabado discreto similar al de Flutter, con un control delgado, colores del tema y extremos redondeados donde el navegador lo permita. Define tokens de pista y control en los temas claro y oscuro y deja que sigan el modo Sistema. Aplica el estilo desde el bloque `<style>` del layout raíz o componente de tema. Reutiliza los tokens para los contenedores desplazables de la app.

Usa `scrollbar-width` y `scrollbar-color` como base. Si el proyecto necesita estilos adicionales, aplica los pseudoelementos `::-webkit-scrollbar*` como mejora progresiva con los mismos tokens. Conserva el desplazamiento nativo y un control visible con contraste suficiente. Respeta `forced-colors` restaurando los estilos del navegador. Verifica el desplazamiento vertical y horizontal, los temas claro y oscuro y el acceso por teclado y táctil. Mantén el estilo local en los wrappers que requieran una variante.

### Apariencia

Antes de definir un tema, revisa los tokens, estilos globales y recursos de marca del proyecto. Si ya hay un tema definido, reutilízalo y conserva su identidad visual salvo que el usuario pida cambiarla. Si falta el tema, usa la dirección visual que el usuario ya haya definido o una imagen de referencia del frontend que haya compartido. Si aún no hay una referencia suficiente, pregunta si prefiere describir la dirección visual, proporcionar una captura o un mockup, o delegar la elección. Espera la respuesta antes de fijar los valores visuales del tema.

Al generar el tema desde una imagen, identifica la paleta, la jerarquía tipográfica, los ritmos de espaciado y el tratamiento de bordes y radios. Traduce esos rasgos a los tokens semánticos del proyecto. Si la imagen muestra un solo modo, deriva el otro conservando los mismos roles y verifica el contraste WCAG AA de los pares de fondo y primer plano en ambos. Si la tipografía exacta no se puede identificar, usa una familia disponible que respete la dirección visual.

Implementa las opciones `system`, `light` y `dark`, con `system` como valor inicial cuando no haya una preferencia válida. Los temas claro y oscuro deben exponer exactamente los mismos tokens semánticos, incluidos todos los pares de fondo y primer plano. Persiste la opción elegida localmente y restáurala al iniciar. En modo `system` sigue los cambios de apariencia del dispositivo en tiempo real. Una elección explícita tiene prioridad hasta que el usuario vuelva a elegir `system`. Los componentes consumen el tema efectivo a través de los mismos tokens.

Define los valores de ambos temas en CSS centralizado y aplica el tema efectivo en el elemento raíz. Usa `prefers-color-scheme` para el modo del sistema y sincroniza `color-scheme` con el tema efectivo. Guarda solo la preferencia no sensible en `localStorage`, sin cookies ni credenciales. Aplica la preferencia antes del primer pintado con un mecanismo compatible con la CSP del proyecto para evitar destellos y discrepancias al hidratar. Si el almacenamiento no está disponible, usa el tema del sistema al iniciar. Mantén la selección global en un único estado reactivo del cliente con runes de Svelte 5 y libera los listeners al desmontar.

Crea un único selector de tema reutilizable por aplicación, con las etiquetas **Sistema**, **Claro** y **Oscuro** y los valores `system`, `light` y `dark`. Reutiliza el selector existente si ya cumple este contrato. Muestra el mismo selector en el layout público que envuelve el login y en el layout privado que envuelve el dashboard, directamente o a través de sus cabeceras. Si el login pertenece a un grupo de autenticación independiente, compón allí el layout público o reutiliza el mismo selector en su layout de autenticación. Si un layout ancestro ya muestra el selector, hereda ese control y mantén una sola instancia visible por ruta. Comparte el estado y la persistencia de la preferencia entre ambos layouts para conservar la selección al iniciar o cerrar sesión. El selector muestra la preferencia elegida, incluso si `system` resuelve al mismo tema que una opción explícita, y delega los cambios al estado global que aplica y persiste la preferencia. Usa los tokens del sistema de diseño y conserva una etiqueta accesible, la selección anunciada y los estados de foco.

Ubica `ThemeSelector.svelte` en `$lib/components/ui/` o su equivalente. Usa el wrapper compartido de Bits UI Select y compón el selector en `+layout.svelte` o en la cabecera que este renderiza.

Antes de crear un control, busca su implementación compartida y sus usos, incluidas diferencias de mayúsculas, nombres y rutas. Reutiliza el componente canónico en páginas, layouts, formularios, diálogos y demás componentes. Si falta, crea una sola implementación compartida y úsala desde el primer consumidor. Conserva el nombre canónico existente. Si ya hay duplicados como `Button` y `button`, elige la implementación compatible con el sistema de diseño, unifica las referencias afectadas y retira duplicados únicamente cuando se confirme que dejaron de usarse. Para diferencias de estilo o comportamiento, extiende el componente mediante variantes, tamaños y estados tipados. Centraliza estilos y tokens en el sistema de diseño.

En proyectos nuevos, crea `AppButton.svelte` y `AppInput.svelte` en `$lib/components/ui/` cuando la interfaz los necesite. Usa `PascalCase` para los componentes y sus archivos. Encapsula las primitivas de Bits UI donde estén disponibles y conserva la semántica HTML en los controles.

**Reglas obligatorias:**

Escribe el CSS de cada página, componente, layout o wrapper de Bits UI en el bloque `<style>` de su propio archivo `.svelte`. No instales ni agregues Tailwind CSS, otros frameworks o librerías de estilos, ni preprocesadores para este flujo. Evita crear hojas `.css` separadas para estos estilos. Usa CSS encapsulado por defecto. Cuando Bits UI soporte el snippet `child`, utilízalo con los props que entrega la primitiva para aplicar estilos encapsulados y conservar accesibilidad y comportamiento. Cuando debas seleccionar un elemento generado por Bits UI, limita `:global(...)` a una clase propia del wrapper y usa los atributos `data-*` pertinentes para sus estados. En un proyecto existente con Tailwind u otro framework, usa CSS local para el trabajo nuevo y elimina la dependencia existente solo después de migrar todos sus consumidores dentro del alcance solicitado.

- Nunca utilices `<select>` nativos. Utiliza siempre Bits UI Select o Combobox.
- Utiliza Bits UI para Popover, Dialog, Dropdown, Tooltip, Checkbox, Tabs y otros componentes interactivos disponibles.
- Nunca utilices colores hexadecimales, RGB, HSL u OKLCH hardcodeados en componentes. Define los valores de la paleta exclusivamente en tokens CSS centralizados y consúmelos mediante variables y clases semánticas.
- Utiliza un design system consistente para colores, espaciados, radios, tipografía, bordes y estados.
- Valida la sesión Bearer sin cookies en los layouts privados y protege cada operación en el servidor. Para cambios de autenticación lee [sesiones-redis](../sesiones-redis/SKILL.md).
- Organiza las rutas en grupos `(public)`, `(auth)` y `(app)` según corresponda.
- Separa componentes, providers de API, lógica de servidor, tipos, utilidades y páginas.
- Usa obligatoriamente runes de Svelte 5 en componentes, páginas y layouts `.svelte` nuevos, incluida la autenticación. Usa `$state` para estado mutable local, `$derived` para valores calculados, `$props` para props y `$bindable` solo al exponer un enlace bidireccional. Reserva `$effect` para efectos secundarios reales. En código nuevo evita la sintaxis heredada `$:` y `export let`.
- Prioriza SSR, SEO y rendimiento para landing pages.
- Utiliza grid de 12 columnas, espaciados equilibrados, jerarquía visual clara y diseño responsive mobile-first.
- Evita componentes duplicados, estilos arbitrarios, dependencias innecesarias y archivos monolíticos.
- Respeta los componentes, tokens y patrones existentes antes de crear nuevos.
- Implementa estados loading, empty, error, disabled y success donde correspondan.
- Verifica accesibilidad, compatibilidad responsive, TypeScript y `svelte-check`.

El resultado debe ser una aplicación profesional, rápida, accesible, coherente, escalable y preparada para producción.

**Prioriza reutilización, consistencia visual, separación de responsabilidades y simplicidad de mantenimiento.**

Consulta las secciones pertinentes de la [guía detallada](references/guia.md) cuando el resumen no cubra la decisión o implementación. Aplica sus pautas al alcance solicitado y a las convenciones del proyecto. Conserva la identidad visual existente o desarrolla una propia cuando corresponda.

Para cambios en endpoints, acciones, cargas de servidor, sesiones o permisos, aplica [seguridad-autorizacion](../seguridad-autorizacion/SKILL.md).
