Diseña y desarrolla aplicaciones web y landing pages profesionales utilizando SvelteKit, Svelte 5, TypeScript, CSS nativo y Bits UI, siguiendo una arquitectura modular, con componentes reutilizables, un sistema de diseño centralizado y autenticación gestionada desde los layouts privados.

El proyecto debe estar preparado para producción, priorizando calidad visual, rendimiento, accesibilidad, SEO, seguridad y facilidad de mantenimiento.

### 1. Stack tecnológico
- Framework: SvelteKit.
- Interfaz: Svelte 5 con runes.
- Lenguaje: TypeScript.
- Estilos: CSS nativo en bloques `<style>` de archivos `.svelte`.
- Componentes interactivos: Bits UI.
- Estado local: `$state`, `$derived` y `$effect` cuando corresponda.
- Renderizado: SSR por defecto.
- Navegación: sistema nativo de SvelteKit.
- Formularios: SvelteKit Form Actions cuando corresponda.
- Mantener las dependencias actualizadas y compatibles con las versiones instaladas.

No utilizar sintaxis obsoleta cuando exista una alternativa estable de Svelte 5.

### 2. Arquitectura y organización
Organiza los archivos separando claramente:

- `components/ui/`: componentes visuales genéricos y reutilizables.
- `components/layout/`: header, footer, navegación y estructuras de página.
- `components/landing/`: secciones reutilizables para landing pages.
- `providers/`: clientes de API y conexiones con servicios externos.
- `server/`: autenticación y operaciones exclusivas del servidor.
- `stores/`: estado compartido de interfaz cuando sea necesario.
- `types/`: tipos e interfaces TypeScript.
- `utils/`: funciones puras y utilidades.
- `styles/`: tokens visuales y estilos globales.
- `routes/`: páginas, layouts y endpoints.

Evita archivos monolíticos, lógica duplicada y estructuras innecesariamente complejas.

### 3. Bits UI obligatorio

Escribe el CSS de cada página, componente, layout o wrapper de Bits UI en el bloque `<style>` de su propio archivo `.svelte`. No instales ni agregues Tailwind CSS, otros frameworks o librerías de estilos, ni preprocesadores para este flujo. Evita crear hojas `.css` separadas para estos estilos. Usa CSS encapsulado por defecto. Cuando Bits UI soporte el snippet `child`, utilízalo con los props que entrega la primitiva para aplicar estilos encapsulados y conservar accesibilidad y comportamiento. Cuando debas seleccionar un elemento generado por Bits UI, limita `:global(...)` a una clase propia del wrapper y usa los atributos `data-*` pertinentes para sus estados. En un proyecto existente con Tailwind u otro framework, usa CSS local para el trabajo nuevo y elimina la dependencia existente solo después de migrar todos sus consumidores dentro del alcance solicitado.

Utiliza Bits UI como base para todos los componentes interactivos que tengan una primitiva adecuada en la librería.

Reglas estrictas:
- NUNCA utilizar `<select>` nativo en la interfaz.
- Utilizar siempre Bits UI Select para selecciones simples.
- Utilizar Bits UI Combobox para selecciones con búsqueda cuando corresponda.
- Utilizar Bits UI Popover para contenido flotante interactivo.
- Utilizar Bits UI Dropdown Menu para menús de acciones.
- Utilizar Bits UI Dialog para modales.
- Utilizar los componentes correspondientes de Bits UI para checkbox, radio, tabs, tooltip y demás controles disponibles.
- No implementar manualmente popovers, dropdowns o selects cuando Bits UI ya proporciona esa funcionalidad.
- No utilizar librerías de componentes visuales que introduzcan otro sistema de diseño.
- No mezclar controles nativos y personalizados con apariencias inconsistentes.

Los inputs de texto pueden utilizar elementos HTML semánticos, encapsulados en componentes propios con estilos y estados consistentes.

### 4. Componentes reutilizables

Antes de crear un control, busca su implementación compartida y sus usos, incluidas diferencias de mayúsculas, nombres y rutas. Reutiliza el componente canónico en páginas, layouts, formularios, diálogos y demás componentes. Si falta, crea una sola implementación compartida y úsala desde el primer consumidor. Conserva el nombre canónico existente. Si ya hay duplicados como `Button` y `button`, elige la implementación compatible con el sistema de diseño, unifica las referencias afectadas y retira duplicados únicamente cuando se confirme que dejaron de usarse. Para diferencias de estilo o comportamiento, extiende el componente mediante variantes, tamaños y estados tipados. Centraliza estilos y tokens en el sistema de diseño.

En proyectos nuevos, crea `AppButton.svelte` y `AppInput.svelte` en `$lib/components/ui/` cuando la interfaz los necesite. Usa `PascalCase` para los componentes y sus archivos. Encapsula las primitivas de Bits UI donde estén disponibles y conserva la semántica HTML en los controles.

Define estados coherentes de foco, deshabilitado, carga y error según corresponda. Al verificar los cambios, revisa que los controles de las pantallas afectadas importen los componentes canónicos y mantengan accesibilidad y comportamiento.
Crea wrappers reutilizables sobre las primitivas de Bits UI.

Componentes recomendados:
- AppButton.
- AppInput.
- AppSelect.
- AppCombobox.
- AppPopover.
- AppDialog.
- AppSheet.
- AppDropdown.
- AppCheckbox.
- AppRadio.
- AppTabs.
- AppTooltip.
- AppToast.
- AppCard.

Reglas:
- Antes de crear un componente, revisa si existe uno reutilizable.
- No repitas la implementación de un select, modal o popover dentro de cada página.
- Los componentes deben aceptar props tipadas.
- Utiliza snippets de Svelte 5 para contenido componible.
- Utiliza `$bindable()` cuando se requiera enlace bidireccional.
- Permite variantes, tamaños y estados mediante props.
- Mantén consistencia en padding, alturas, radios y tipografía.
- Preserva las capacidades de accesibilidad, foco y teclado de Bits UI.
- No introduzcas componentes genéricos excesivamente complejos para casos de uso únicos.

### 5. Tokens del sistema de diseño

Centraliza colores, tipografía (familia, tamaño, peso e interlineado), espaciados (escala de 4 u 8 px) y bordes (color, grosor y radio) en tokens semánticos. Todos los componentes, páginas y layouts deben consumirlos. Los valores concretos se declaran solo en la capa central de tokens. Si falta un token, reutiliza uno equivalente o añádelo a esa capa antes de usarlo.

La paleta debe exponer estos pares en cada tema: `primary` / `onPrimary`, `secondary` / `onSecondary`, `accent` / `onAccent`, `background` / `onBackground`, `surface` / `onSurface`, `muted` / `onMuted`, `success` / `onSuccess`, `danger` / `onDanger`, `warning` / `onWarning`, `info` / `onInfo`. Cada `on*` es el color de primer plano para texto, iconos e indicadores sobre su fondo correspondiente. Comprueba el contraste WCAG AA de cada par.

Declara los tokens compartidos en el bloque `<style>` de `src/routes/+layout.svelte` o de un componente de tema cargado desde ese layout. Expón las variables en `:global(:root)` para que también estén disponibles en diálogos y menús renderizados en portales. Usa nombres kebab-case como `--primary` y `--on-primary` y consume sus valores mediante `var(...)`.

Incluye tokens de borde y foco para los estados interactivos. Si ya hay un sistema de diseño, mapea o migra sus tokens a los roles requeridos en la capa central. Verifica que actualizar un token se refleje en todos sus consumidores y revisa que los archivos de interfaz modificados usen los tokens para colores, tipografía, espaciados y bordes.

#### Barras de desplazamiento

Al crear o actualizar el tema de un proyecto web, define el estilo compartido de las barras de desplazamiento con CSS nativo. Busca un acabado discreto similar al de Flutter, con un control delgado, colores del tema y extremos redondeados donde el navegador lo permita. Define tokens de pista y control en los temas claro y oscuro y deja que sigan el modo Sistema. Aplica el estilo desde el bloque `<style>` del layout raíz o componente de tema. Reutiliza los tokens para los contenedores desplazables de la app.

Usa `scrollbar-width` y `scrollbar-color` como base. Si el proyecto necesita estilos adicionales, aplica los pseudoelementos `::-webkit-scrollbar*` como mejora progresiva con los mismos tokens. Conserva el desplazamiento nativo y un control visible con contraste suficiente. Respeta `forced-colors` restaurando los estilos del navegador. Verifica el desplazamiento vertical y horizontal, los temas claro y oscuro y el acceso por teclado y táctil. Mantén el estilo local en los wrappers que requieran una variante.

#### Apariencia y preferencia

Antes de definir un tema, revisa los tokens, estilos globales y recursos de marca del proyecto. Si ya hay un tema definido, reutilízalo y conserva su identidad visual salvo que el usuario pida cambiarla. Si falta el tema, usa la dirección visual que el usuario ya haya definido o una imagen de referencia del frontend que haya compartido. Si aún no hay una referencia suficiente, pregunta si prefiere describir la dirección visual, proporcionar una captura o un mockup, o delegar la elección. Espera la respuesta antes de fijar los valores visuales del tema.

Al generar el tema desde una imagen, identifica la paleta, la jerarquía tipográfica, los ritmos de espaciado y el tratamiento de bordes y radios. Traduce esos rasgos a los tokens semánticos del proyecto. Si la imagen muestra un solo modo, deriva el otro conservando los mismos roles y verifica el contraste WCAG AA de los pares de fondo y primer plano en ambos. Si la tipografía exacta no se puede identificar, usa una familia disponible que respete la dirección visual.

Implementa las opciones `system`, `light` y `dark`, con `system` como valor inicial cuando no haya una preferencia válida. Los temas claro y oscuro deben exponer exactamente los mismos tokens semánticos, incluidos todos los pares de fondo y primer plano. Persiste la opción elegida localmente y restáurala al iniciar. En modo `system` sigue los cambios de apariencia del dispositivo en tiempo real. Una elección explícita tiene prioridad hasta que el usuario vuelva a elegir `system`. Los componentes consumen el tema efectivo a través de los mismos tokens.

Define los valores de ambos temas en CSS centralizado y aplica el tema efectivo en el elemento raíz. Usa `prefers-color-scheme` para el modo del sistema y sincroniza `color-scheme` con el tema efectivo. Guarda solo la preferencia no sensible en `localStorage`, sin cookies ni credenciales. Aplica la preferencia antes del primer pintado con un mecanismo compatible con la CSP del proyecto para evitar destellos y discrepancias al hidratar. Si el almacenamiento no está disponible, usa el tema del sistema al iniciar. Mantén la selección global en un único estado reactivo del cliente con runes de Svelte 5 y libera los listeners al desmontar.

Crea un único selector de tema reutilizable por aplicación, con las etiquetas **Sistema**, **Claro** y **Oscuro** y los valores `system`, `light` y `dark`. Reutiliza el selector existente si ya cumple este contrato. Muestra el mismo selector en el layout público que envuelve el login y en el layout privado que envuelve el dashboard, directamente o a través de sus cabeceras. Si el login pertenece a un grupo de autenticación independiente, compón allí el layout público o reutiliza el mismo selector en su layout de autenticación. Si un layout ancestro ya muestra el selector, hereda ese control y mantén una sola instancia visible por ruta. Comparte el estado y la persistencia de la preferencia entre ambos layouts para conservar la selección al iniciar o cerrar sesión. El selector muestra la preferencia elegida, incluso si `system` resuelve al mismo tema que una opción explícita, y delega los cambios al estado global que aplica y persiste la preferencia. Usa los tokens del sistema de diseño y conserva una etiqueta accesible, la selección anunciada y los estados de foco.

Ubica `ThemeSelector.svelte` en `$lib/components/ui/` o su equivalente. Usa el wrapper compartido de Bits UI Select y compón el selector en `+layout.svelte` o en la cabecera que este renderiza.

Verifica que el selector aparezca una sola vez en el login y una sola vez en el dashboard. Cambia el tema desde ambas pantallas y comprueba que la preferencia se mantenga al iniciar sesión, cerrar sesión y reiniciar la aplicación.

Verifica el arranque sin preferencia, la restauración de una elección explícita, el retorno al modo del sistema y los cambios del dispositivo en ambos casos. Comprueba el contraste en ambos temas.

### 6. Sistema de espaciados y tipografía
- Utiliza un grid de 12 columnas para layouts complejos.
- Define un contenedor principal con max-width coherente.
- Utiliza espaciados basados en una escala de 4 u 8 px.
- Mantén jerarquía tipográfica consistente.
- Utiliza tamaños fluidos cuando corresponda.
- Evita tamaños y separaciones arbitrarios.
- Mantén alturas coherentes para inputs, selects y botones.
- Aplica radios y sombras mediante tokens reutilizables.
- Utiliza una tipografía legible y contrastes accesibles WCAG AA.

### 7. Landing pages
Diseña landing pages modernas, elegantes y enfocadas en conversión.

Estructura recomendada:
- Header.
- Hero.
- Beneficios.
- Características.
- Demostración del producto.
- Prueba social cuando exista información real.
- Precios cuando corresponda.
- Preguntas frecuentes.
- CTA final.
- Footer.

Reglas:
- No agregar secciones innecesarias.
- Utilizar una única acción principal por contexto.
- Aplicar espaciados generosos entre secciones.
- Mantener alineación consistente mediante grid.
- Evitar textos demasiado extensos.
- Mantener una jerarquía visual clara.
- Utilizar imágenes optimizadas.
- Evitar decoraciones excesivas.
- Diseñar primero una experiencia responsive.

Las secciones deben ser componentes independientes cuando exista reutilización o complejidad suficiente.

### 8. Layouts y autenticación
Organiza las rutas en `(public)`, `(auth)` y `(app)`. Aplica [sesiones-redis](../../sesiones-redis/SKILL.md) al flujo de sesión.

- Valida la sesión en el layout del grupo privado. Usa `+layout.server.ts` cuando la solicitud ya trae el Bearer y el layout del cliente cuando el token está en memoria del navegador.
- `hooks.server.ts` puede preparar un validador reutilizable por solicitud en `event.locals`. Comparte con las páginas solo datos mínimos y evita serializar el token.
- En el layout, espera la validación antes de mostrar contenido privado. Redirige al login cuando falte una sesión válida y permite reintentar fallos transitorios.
- Comprueba sesión y permisos en cada carga de servidor, endpoint y acción protegida. Los clientes deben enviar el Bearer explícitamente.

### 9. Providers y comunicación con APIs
Los providers deben encapsular la comunicación con APIs externas.

Responsabilidades:
- Solicitudes HTTP.
- Serialización y validación de respuestas.
- Manejo de errores.
- Headers.
- Timeouts.
- Autenticación de solicitudes.
- Reutilización de endpoints.

Reglas:
- No realizar llamadas HTTP repetidas directamente desde múltiples componentes.
- Centralizar la URL base y configuración.
- Preferir `load` de SvelteKit para datos necesarios durante SSR.
- Utilizar el `fetch` proporcionado por SvelteKit en las funciones load.
- Mantener los secretos y credenciales privadas exclusivamente en el servidor.
- No importar módulos `.server.ts` dentro de código cliente.
- Utilizar clientes separados cuando las operaciones públicas y privadas lo requieran.

### 10. Estado reactivo
Usa obligatoriamente el modo runes de Svelte 5 en componentes, páginas y layouts `.svelte` nuevos. Aplica las mismas convenciones al extraer lógica reactiva a módulos `.svelte.ts`. Si modificas un componente heredado, adopta runes cuando la migración sea acotada y preserve su comportamiento. Mantén `load`, hooks y módulos de servidor con TypeScript convencional y estado por solicitud.

- `$state` para estado local modificable.
- `$derived` para valores calculados.
- `$effect` únicamente cuando existan efectos secundarios reales.
- `$props` para propiedades de componentes.
- `$bindable` para valores enlazables.
- Snippets para composición visual.

Reglas:
- Evitar duplicar el estado de datos proporcionados por SvelteKit.
- No utilizar stores globales para todo.
- No utilizar `$effect` para sincronizar valores que pueden ser derivados.
- No crear estados compartidos entre solicitudes SSR.
- No almacenar sesiones de usuarios en variables globales del servidor.

### 11. Formularios
- Utilizar componentes reutilizables.
- Utilizar Bits UI Select y Combobox obligatoriamente.
- Mantener labels visibles.
- Mostrar mensajes de validación próximos a los campos.
- Implementar estados loading, error, disabled y success.
- Utilizar Form Actions cuando correspondan.
- Validar en cliente para mejorar UX y siempre en servidor para seguridad.
- Preservar valores durante errores recuperables.
- Evitar formularios excesivamente altos.
- Utilizar grids compactos cuando corresponda.
- Limitar el ancho de inputs que no requieran ocupar todo el contenedor.

### 12. SEO y rendimiento
- Mantener SSR en páginas públicas.
- Utilizar títulos y metadescripciones únicos.
- Implementar Open Graph cuando corresponda.
- Utilizar HTML semántico.
- Optimizar imágenes y fuentes.
- Evitar JavaScript innecesario.
- Utilizar lazy loading en recursos no críticos.
- Mantener estabilidad visual.
- Evitar dependencias pesadas para funcionalidades simples.
- No desactivar SSR o CSR globalmente sin una justificación técnica.
- Utilizar prerender para páginas completamente estáticas cuando corresponda.

### 13. Responsive y accesibilidad
- Aplicar diseño mobile-first.
- Utilizar layouts fluidos.
- Adaptar navegación y contenido según breakpoints.
- Mantener tamaños táctiles adecuados.
- Utilizar foco visible.
- Respetar navegación mediante teclado.
- Mantener contraste WCAG AA.
- Preservar los atributos ARIA y la semántica de Bits UI.
- Evitar interfaces que dependan exclusivamente del hover.
- Evitar desbordamientos horizontales.
- Mantener popovers y overlays dentro de áreas visibles.

### 14. Calidad del código
- Utilizar TypeScript estricto.
- Utilizar las convenciones modernas de Svelte 5.
- Mantener componentes pequeños y enfocados.
- Evitar lógica duplicada.
- Mantener estilos reutilizables.
- Evitar colores hardcodeados.
- No crear selects nativos.
- No implementar manualmente componentes ya disponibles en Bits UI.
- Evitar archivos monolíticos.
- Separar UI, acceso a datos y operaciones del servidor.
- No modificar funcionalidades existentes innecesariamente.
- Ejecutar `svelte-check`, análisis estático y pruebas relevantes.

### 15. Flujo de implementación
Antes de desarrollar una nueva funcionalidad:

1. Revisa los componentes disponibles.
2. Revisa los tokens visuales existentes.
3. Identifica si la ruta es pública o privada.
4. Define tipos y contratos de datos.
5. Implementa el provider cuando sea necesario.
6. Implementa la carga de datos o Form Action.
7. Reutiliza los componentes de Bits UI.
8. Construye la página.
9. Verifica autenticación y autorización.
10. Comprueba responsive y accesibilidad.
11. Ejecuta análisis y pruebas.

No crees componentes, estilos ni mecanismos de autenticación duplicados.

### Resultado esperado
Una aplicación SvelteKit moderna, segura, escalable y profesional, con identidad visual consistente, componentes reutilizables basados en Bits UI, paleta de colores centralizada, autenticación integrada en los layouts y una arquitectura sencilla de mantener.

**Principio fundamental: una sola fuente de verdad para los colores, una sola librería de componentes visuales y una arquitectura centralizada de autenticación y acceso a datos.**
