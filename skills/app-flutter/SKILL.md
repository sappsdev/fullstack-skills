---
name: app-flutter
description: Aplica a cambios en aplicaciones Flutter con Dart y Riverpod.
---

# app-flutter

Desarrolla la aplicación utilizando Flutter, Dart y Riverpod, siguiendo una arquitectura modular con `providers` (comunicación HTTP, WebSocket y APIs externas), `store` (estado reactivo con Riverpod), `models` (datos tipados), `pages` (pantallas), `layouts` (estructura compartida de rutas), `components` (widgets reutilizables), `theme` (design system) y `core` (configuración, navegación y utilidades).

Si el mismo producto tiene clientes SvelteKit y Flutter y el cambio afecta su tema, componentes o pantallas equivalentes, aplica [paridad-visual](../paridad-visual/SKILL.md).

## Sistema de diseño

Centraliza colores, tipografía (familia, tamaño, peso e interlineado), espaciados (escala de 4 u 8 px) y bordes (color, grosor y radio) en tokens semánticos. Todos los componentes, páginas y layouts deben consumirlos. Los valores concretos se declaran solo en la capa central de tokens. Si falta un token, reutiliza uno equivalente o añádelo a esa capa antes de usarlo.

La paleta debe exponer estos pares en cada tema: `primary` / `onPrimary`, `secondary` / `onSecondary`, `accent` / `onAccent`, `background` / `onBackground`, `surface` / `onSurface`, `muted` / `onMuted`, `success` / `onSuccess`, `danger` / `onDanger`, `warning` / `onWarning`, `info` / `onInfo`. Cada `on*` es el color de primer plano para texto, iconos e indicadores sobre su fondo correspondiente. Comprueba el contraste WCAG AA de cada par.

Expón los tokens tipados en `lib/theme/` o su equivalente y consúmelos a través del tema de la aplicación. Conserva los nombres semánticos lowerCamelCase, por ejemplo `primary` y `onPrimary`. Usa tokens en `TextStyle`, `EdgeInsets`, `Gap` si existe, `Border` y `BorderRadius` en lugar de pasarles valores visuales literales.

### Colores de interacción

Todos los colores de la interfaz deben proceder del tema efectivo de la app. Define tokens semánticos para borde e indicador de foco, cursor, selección de texto y sus controles, interacción al pasar el puntero o pulsar, estado seleccionado, deshabilitado, error y carga. Deriva el foco y el cursor del color de marca apropiado para cada tema y comprueba el contraste sobre la superficie. Usa un acento distinto solo si forma parte del diseño aprobado. Un token centralizado con un valor ajeno a la identidad visual también debe corregirse.

Configura explícitamente en `EditableText` los colores del cursor normal, cursor de fondo y selección. Aplica los tokens también a bordes, iconos, controles de selección, botones, menús, overlays y barreras que renderice la app. Si una primitiva o dependencia aporta estilos visuales propios, configúralos desde el tema de la app o encapsula el control en un componente compartido. Evita introducir Material o Cupertino como sistema visual y evita sus paletas o estilos predeterminados. Conserva un indicador de foco visible para teclado y accesibilidad. Comprueba en Claro, Oscuro y Sistema que el foco, la escritura, la selección, la interacción por teclado y los estados deshabilitado y error resuelven los tokens correctos.

### Apariencia

Antes de definir un tema, revisa los tokens, estilos globales y recursos de marca del proyecto. Si ya hay un tema definido, reutilízalo y conserva su identidad visual salvo que el usuario pida cambiarla. Si falta el tema, usa la dirección visual que el usuario ya haya definido o una imagen de referencia del frontend que haya compartido. Si aún no hay una referencia suficiente, pregunta si prefiere describir la dirección visual, proporcionar una captura o un mockup, o delegar la elección. Espera la respuesta antes de fijar los valores visuales del tema.

Al generar el tema desde una imagen, identifica la paleta, la jerarquía tipográfica, los ritmos de espaciado y el tratamiento de bordes y radios. Traduce esos rasgos a los tokens semánticos del proyecto. Si la imagen muestra un solo modo, deriva el otro conservando los mismos roles y verifica el contraste WCAG AA de los pares de fondo y primer plano en ambos. Si la tipografía exacta no se puede identificar, usa una familia disponible que respete la dirección visual.

Implementa las opciones `system`, `light` y `dark`, con `system` como valor inicial cuando no haya una preferencia válida. Los temas claro y oscuro deben exponer exactamente los mismos tokens semánticos, incluidos todos los pares de fondo y primer plano. Persiste la opción elegida localmente y restáurala al iniciar. En modo `system` sigue los cambios de apariencia del dispositivo en tiempo real. Una elección explícita tiene prioridad hasta que el usuario vuelva a elegir `system`. Los componentes consumen el tema efectivo a través de los mismos tokens.

Define ambos temas con el mismo tipo de tokens y expón el tema efectivo desde la raíz de `WidgetsApp` mediante el sistema de tema propio. Usa Riverpod para administrar una única preferencia y derivar el tema efectivo a partir del brillo de la plataforma, observado desde la raíz. Restaura la preferencia con el almacenamiento local de configuración existente antes de mostrar la interfaz con tema. Si el valor falta o la lectura falla, usa el modo del sistema.

Crea un único selector de tema reutilizable por aplicación, con las etiquetas **Sistema**, **Claro** y **Oscuro** y los valores `system`, `light` y `dark`. Reutiliza el selector existente si ya cumple este contrato. Muestra el mismo selector en el layout público que envuelve el login y en el layout privado que envuelve el dashboard, directamente o a través de sus cabeceras. Si el login pertenece a un grupo de autenticación independiente, compón allí el layout público o reutiliza el mismo selector en su layout de autenticación. Si un layout ancestro ya muestra el selector, hereda ese control y mantén una sola instancia visible por ruta. Comparte el estado y la persistencia de la preferencia entre ambos layouts para conservar la selección al iniciar o cerrar sesión. El selector muestra la preferencia elegida, incluso si `system` resuelve al mismo tema que una opción explícita, y delega los cambios al estado global que aplica y persiste la preferencia. Usa los tokens del sistema de diseño y conserva una etiqueta accesible, la selección anunciada y los estados de foco.

Ubica `ThemeSelector` en `lib/components/ui/theme_selector.dart` o su equivalente. Usa el control de selección propio y reutilízalo desde `lib/layouts/`. Lee y actualiza la preferencia mediante el provider de Riverpod compartido.

Antes de crear un control, busca su implementación compartida y sus usos, incluidas diferencias de mayúsculas, nombres y rutas. Reutiliza el componente canónico en páginas, layouts, formularios, diálogos y demás componentes. Si falta, crea una sola implementación compartida y úsala desde el primer consumidor. Conserva el nombre canónico existente. Si ya hay duplicados como `Button` y `button`, elige la implementación compatible con el sistema de diseño, unifica las referencias afectadas y retira duplicados únicamente cuando se confirme que dejaron de usarse. Para diferencias de estilo o comportamiento, extiende el componente mediante variantes, tamaños y estados tipados. Centraliza estilos y tokens en el sistema de diseño.

En proyectos nuevos, crea `AppButton` y `AppInput` en `lib/components/ui/` cuando la interfaz los necesite, con archivos `app_button.dart` y `app_input.dart`. En proyectos existentes usa la carpeta compartida equivalente. Construye los controles con primitivas de Flutter y conserva foco, teclado y semántica.

NO utilices Material Design ni Cupertino como sistema visual. Construye componentes propios a partir de `package:flutter/widgets.dart`, utilizando WidgetsApp, Row, Column, Stack, Container, DecoratedBox, EditableText, GestureDetector, Focus, Semantics, CustomPaint y otras primitivas cuando corresponda. Implementa botones, inputs, selects, modales, sheets, navegación y demás componentes con identidad visual propia, estados interactivos y accesibilidad.

Mantén una separación estricta: los providers realizan conexiones externas, el store administra estado y acciones con Riverpod, las pages componen la interfaz y los components encapsulan elementos visuales. Utiliza estados inmutables, Notifier/AsyncNotifier según corresponda, inyección de dependencias, manejo de errores, cancelación de operaciones y reconstrucciones optimizadas.

Separa los layouts en `lib/layouts/` y las pantallas en `lib/pages/` en proyectos nuevos. En proyectos existentes usa carpetas equivalentes según su estructura. Los layouts reciben el contenido de la ruta como `child` y concentran la estructura adaptable, navegación y elementos compartidos. Las páginas componen el contenido y los estados propios de cada pantalla. Mantén los widgets visuales pequeños en `components/`. El layout privado puede consumir el estado de sesión de Riverpod. Mantén la lógica de validación en los servicios de sesión y la autorización en la API.

Aplica diseño responsive y adaptativo para Android, iOS, web y escritorio, modo claro/oscuro, tokens de diseño, accesibilidad, tipografía consistente, espaciados de 4/8 px y microinteracciones sutiles. Evita archivos monolíticos, componentes sobredimensionados, dependencias innecesarias y lógica de negocio en widgets. Prioriza rendimiento, consistencia, código limpio y facilidad de mantenimiento. El resultado debe estar preparado para producción.

## Iconos de marca y de lanzamiento

Usa los SVG de marca del proyecto como fuente de los iconos. Para el icono de lanzamiento, prioriza `icon.svg` o el símbolo aprobado, como `logos/icon.svg`. Conserva el SVG original y genera los recursos necesarios para las plataformas habilitadas. Si solo existe un logotipo horizontal, busca el símbolo oficial o pide confirmación antes de recortarlo. Para iconos de interfaz reutiliza los SVG existentes mediante componentes compartidos y conserva las variantes de tema aprobadas.

Verifica los recursos de Android, iOS, macOS y web que correspondan al proyecto, incluidos los iconos adaptativos y el favicon. Consulta la guía detallada si debes generar variantes por plataforma.

## Navegación

Usa `go_router` y `WidgetsApp.router` para la navegación declarativa. Centraliza las rutas en `lib/core/` y asigna los layouts compartidos desde el router. En Flutter Web, agrega `flutter_web_plugins` como dependencia del SDK y llama a `usePathUrlStrategy()` de `package:flutter_web_plugins/url_strategy.dart` antes de `runApp`. Usa rutas como `/login` y `/dashboard`, con URLs como `https://host/login` y `https://host/dashboard`, sin `#`.

Configura el hosting para servir `index.html` en accesos directos y recargas de rutas Flutter. Conserva las rutas de API y archivos estáticos fuera de esa reescritura. Si la app se publica bajo un subdirectorio, ajusta el `<base href>` al prefijo. Comprueba entrada directa, recarga, navegación atrás y redirección al login cuando la sesión no sea válida.

Para cambios de sesión autenticada, aplica [sesiones-redis](../sesiones-redis/SKILL.md) a esta capa.

Consulta las secciones pertinentes de la [guía detallada](references/guia.md) cuando el resumen no cubra la decisión o implementación. Aplica sus pautas al alcance solicitado y a las convenciones del proyecto. Conserva la identidad visual existente o desarrolla una propia cuando corresponda.
