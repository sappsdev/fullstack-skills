Diseña y desarrolla una aplicación multiplataforma profesional utilizando Flutter, Dart y Riverpod, con una arquitectura modular por capas, componentes visuales completamente personalizados y una separación estricta de responsabilidades.

La aplicación debe ejecutarse en Android, iOS, web y escritorio cuando el proyecto lo requiera, manteniendo una identidad visual consistente y aprovechando las capacidades nativas de Flutter.

**Requisito fundamental: NO utilizar Material Design ni Cupertino como sistema de diseño. Construir una librería visual propia utilizando los widgets fundamentales de Flutter.**

### 1. Stack y principios
- Framework: Flutter.
- Lenguaje: Dart.
- Gestión de estado: Riverpod.
- UI: widgets fundamentales de `package:flutter/widgets.dart`.
- Arquitectura: separación por `providers`, `store`, `pages`, `components`, `models`, `theme` y `core`.
- Comunicación: HTTP, WebSocket u otros protocolos según las necesidades.
- Navegación: `go_router` con `WidgetsApp.router`.
- Mantener compatibilidad multiplataforma cuando corresponda.
- Evitar dependencias innecesarias y abstracciones excesivas.

### 2. Arquitectura y estructura
Organiza el proyecto de esta manera:

- `core/`: configuración, cliente HTTP, routing, almacenamiento seguro y utilidades compartidas.
- `models/`: modelos de datos tipados, serialización y deserialización.
- `providers/`: conexiones con APIs, servicios externos y fuentes de datos.
- `store/`: gestión del estado reactivo mediante Riverpod.
- `pages/`: pantallas asociadas a rutas, contenido específico y estados de la pantalla.
- `layouts/`: estructura compartida y adaptable de las rutas, separada de las pantallas.
- `components/`: librería propia de widgets visuales reutilizables.
- `theme/`: tokens de diseño, colores, tipografía, espaciados, radios y configuración de apariencia.

Mantén los archivos organizados por responsabilidad y utiliza nombres claros y consistentes.

Evita archivos gigantes, dependencias circulares y estructuras innecesariamente profundas.

### 3. Providers: integración con APIs
Los providers representan exclusivamente la capa de comunicación con fuentes externas.

Responsabilidades:
- Realizar solicitudes HTTP.
- Consumir APIs REST.
- Administrar conexiones WebSocket.
- Serializar y deserializar respuestas.
- Incorporar headers y mecanismos de autenticación.
- Administrar timeouts.
- Manejar errores de red y respuestas HTTP.
- Implementar cancelación y reintentos controlados cuando corresponda.
- Interactuar con servicios externos.

Reglas:
- No mantener estado visual.
- No utilizar BuildContext.
- No depender de widgets.
- No implementar navegación.
- No mostrar diálogos ni notificaciones.
- No mezclar lógica HTTP con componentes.
- No almacenar secretos privados de proveedores dentro de la aplicación.

Nota: los archivos dentro de `providers/` son clientes de API, distintos de los providers utilizados internamente por Riverpod.

### 4. Store: gestión de estado con Riverpod
Utiliza Riverpod como mecanismo principal de estado reactivo.

Responsabilidades:
- Administrar el estado de cada funcionalidad.
- Coordinar los providers de API.
- Mantener estados de carga, éxito y error.
- Ejecutar acciones de usuario.
- Actualizar el estado de forma reactiva.
- Mantener sesiones y preferencias cuando corresponda.
- Coordinar operaciones asíncronas.
- Invalidar y actualizar datos según sea necesario.

Reglas:
- Utilizar `Notifier` o `AsyncNotifier` para estados modificables cuando corresponda.
- Utilizar `Provider`, `FutureProvider` y `StreamProvider` según la naturaleza de los datos.
- Preferir estados inmutables.
- Evitar estados globales innecesarios.
- No mantener BuildContext dentro del store.
- No crear widgets desde el store.
- No utilizar setState para estados de negocio compartidos.
- Evitar duplicar estados derivados.
- Utilizar `ref.watch`, `ref.read` y `ref.listen` correctamente.
- Liberar recursos al destruir los estados que los utilizan.
- Mantener las operaciones asíncronas seguras frente a cambios de pantalla y cancelaciones.

### 5. Pages: pantallas
Las pages representan las pantallas completas de la aplicación.

Responsabilidades:
- Definir la composición del contenido propio de cada pantalla dentro del layout asignado.
- Componer componentes reutilizables.
- Conectarse al estado de Riverpod.
- Presentar datos provenientes del store.
- Gestionar navegación e interacciones de la pantalla.
- Mostrar estados vacíos, loading y error.

Reglas:
- No realizar llamadas HTTP directamente.
- No implementar lógica de negocio compleja.
- No duplicar componentes existentes.
- No utilizar estilos visuales arbitrarios.
- Mantener las pantallas pequeñas, legibles y fáciles de modificar.
- Extraer componentes cuando exista reutilización real o complejidad visual significativa.

### 6. Components: sistema de diseño propio

Antes de crear un control, busca su implementación compartida y sus usos, incluidas diferencias de mayúsculas, nombres y rutas. Reutiliza el componente canónico en páginas, layouts, formularios, diálogos y demás componentes. Si falta, crea una sola implementación compartida y úsala desde el primer consumidor. Conserva el nombre canónico existente. Si ya hay duplicados como `Button` y `button`, elige la implementación compatible con el sistema de diseño, unifica las referencias afectadas y retira duplicados únicamente cuando se confirme que dejaron de usarse. Para diferencias de estilo o comportamiento, extiende el componente mediante variantes, tamaños y estados tipados. Centraliza estilos y tokens en el sistema de diseño.

En proyectos nuevos, crea `AppButton` y `AppInput` en `lib/components/ui/` cuando la interfaz los necesite, con archivos `app_button.dart` y `app_input.dart`. En proyectos existentes usa la carpeta compartida equivalente. Construye los controles con primitivas de Flutter y conserva foco, teclado y semántica.

Define estados coherentes de foco, deshabilitado, carga y error según corresponda. Al verificar los cambios, revisa que los controles de las pantallas afectadas importen los componentes canónicos y mantengan accesibilidad y comportamiento.
Construye una librería de componentes visuales totalmente personalizada.

No utilizar componentes visuales de Material Design ni Cupertino.

Evitar como base visual:
- MaterialApp.
- Scaffold de Material.
- AppBar de Material.
- ElevatedButton y TextButton de Material.
- TextField de Material.
- Card de Material.
- AlertDialog de Material.
- BottomNavigationBar de Material.
- CupertinoButton y CupertinoTextField.

Utilizar preferentemente:
- WidgetsApp.
- Container.
- DecoratedBox.
- Padding.
- Align.
- Center.
- Row y Column.
- Stack y Positioned.
- Flex y Expanded.
- LayoutBuilder.
- CustomPaint.
- GestureDetector.
- MouseRegion.
- Focus.
- Semantics.
- EditableText cuando se requieran inputs personalizados.
- Widgets fundamentales de animación, scrolling y navegación.

Implementar componentes propios como:
- AppButton.
- AppInput.
- AppSelect.
- AppCheckbox.
- AppSwitch.
- AppRadio.
- AppCard.
- AppModal.
- AppSheet.
- AppToast.
- AppTabs.
- AppDropdown.
- AppTooltip.
- AppSpinner.
- AppScaffold.
- AppNavigationBar.
- AppSidebar.

Cada componente debe:
- Ser reutilizable.
- Permitir personalización mediante parámetros tipados.
- Tener estilos coherentes con el tema.
- Implementar estados visuales apropiados.
- Permitir composición mediante widgets hijos.
- Ser accesible mediante teclado y lectores de pantalla.
- Adaptarse a diferentes tamaños de pantalla.
- Evitar dependencias visuales de Material o Cupertino.

No reemplazar funcionalidades complejas por GestureDetector cuando existan primitivas más apropiadas para foco, semántica, teclado y gestos.

### 7. Theme y design system

Centraliza colores, tipografía (familia, tamaño, peso e interlineado), espaciados (escala de 4 u 8 px) y bordes (color, grosor y radio) en tokens semánticos. Todos los componentes, páginas y layouts deben consumirlos. Los valores concretos se declaran solo en la capa central de tokens. Si falta un token, reutiliza uno equivalente o añádelo a esa capa antes de usarlo.

La paleta debe exponer estos pares en cada tema: `primary` / `onPrimary`, `secondary` / `onSecondary`, `accent` / `onAccent`, `background` / `onBackground`, `surface` / `onSurface`, `muted` / `onMuted`, `success` / `onSuccess`, `danger` / `onDanger`, `warning` / `onWarning`, `info` / `onInfo`. Cada `on*` es el color de primer plano para texto, iconos e indicadores sobre su fondo correspondiente. Comprueba el contraste WCAG AA de cada par.

Expón los tokens tipados en `lib/theme/` o su equivalente y consúmelos a través del tema de la aplicación. Conserva los nombres semánticos lowerCamelCase, por ejemplo `primary` y `onPrimary`. Usa tokens en `TextStyle`, `EdgeInsets`, `Gap` si existe, `Border` y `BorderRadius` en lugar de pasarles valores visuales literales.

Centraliza también sombras, opacidad, duraciones, breakpoints y tamaños de controles. Si ya hay un sistema de diseño, mapea o migra sus tokens a los roles requeridos en la capa central. Verifica que actualizar un token se refleje en todos sus consumidores y revisa que los archivos de interfaz modificados usen los tokens para colores, tipografía, espaciados y bordes.

#### Colores de interacción

Todos los colores de la interfaz deben proceder del tema efectivo de la app. Define tokens semánticos para borde e indicador de foco, cursor, selección de texto y sus controles, interacción al pasar el puntero o pulsar, estado seleccionado, deshabilitado, error y carga. Deriva el foco y el cursor del color de marca apropiado para cada tema y comprueba el contraste sobre la superficie. Usa un acento distinto solo si forma parte del diseño aprobado. Un token centralizado con un valor ajeno a la identidad visual también debe corregirse.

Configura explícitamente en `EditableText` los colores del cursor normal, cursor de fondo y selección. Aplica los tokens también a bordes, iconos, controles de selección, botones, menús, overlays y barreras que renderice la app. Si una primitiva o dependencia aporta estilos visuales propios, configúralos desde el tema de la app o encapsula el control en un componente compartido. Evita introducir Material o Cupertino como sistema visual y evita sus paletas o estilos predeterminados. Conserva un indicador de foco visible para teclado y accesibilidad. Comprueba en Claro, Oscuro y Sistema que el foco, la escritura, la selección, la interacción por teclado y los estados deshabilitado y error resuelven los tokens correctos.

#### Apariencia y preferencia

Antes de definir un tema, revisa los tokens, estilos globales y recursos de marca del proyecto. Si ya hay un tema definido, reutilízalo y conserva su identidad visual salvo que el usuario pida cambiarla. Si falta el tema, usa la dirección visual que el usuario ya haya definido o una imagen de referencia del frontend que haya compartido. Si aún no hay una referencia suficiente, pregunta si prefiere describir la dirección visual, proporcionar una captura o un mockup, o delegar la elección. Espera la respuesta antes de fijar los valores visuales del tema.

Al generar el tema desde una imagen, identifica la paleta, la jerarquía tipográfica, los ritmos de espaciado y el tratamiento de bordes y radios. Traduce esos rasgos a los tokens semánticos del proyecto. Si la imagen muestra un solo modo, deriva el otro conservando los mismos roles y verifica el contraste WCAG AA de los pares de fondo y primer plano en ambos. Si la tipografía exacta no se puede identificar, usa una familia disponible que respete la dirección visual.

Implementa las opciones `system`, `light` y `dark`, con `system` como valor inicial cuando no haya una preferencia válida. Los temas claro y oscuro deben exponer exactamente los mismos tokens semánticos, incluidos todos los pares de fondo y primer plano. Persiste la opción elegida localmente y restáurala al iniciar. En modo `system` sigue los cambios de apariencia del dispositivo en tiempo real. Una elección explícita tiene prioridad hasta que el usuario vuelva a elegir `system`. Los componentes consumen el tema efectivo a través de los mismos tokens.

Define ambos temas con el mismo tipo de tokens y expón el tema efectivo desde la raíz de `WidgetsApp` mediante el sistema de tema propio. Usa Riverpod para administrar una única preferencia y derivar el tema efectivo a partir del brillo de la plataforma, observado desde la raíz. Restaura la preferencia con el almacenamiento local de configuración existente antes de mostrar la interfaz con tema. Si el valor falta o la lectura falla, usa el modo del sistema.

Crea un único selector de tema reutilizable por aplicación, con las etiquetas **Sistema**, **Claro** y **Oscuro** y los valores `system`, `light` y `dark`. Reutiliza el selector existente si ya cumple este contrato. Muestra el mismo selector en el layout público que envuelve el login y en el layout privado que envuelve el dashboard, directamente o a través de sus cabeceras. Si el login pertenece a un grupo de autenticación independiente, compón allí el layout público o reutiliza el mismo selector en su layout de autenticación. Si un layout ancestro ya muestra el selector, hereda ese control y mantén una sola instancia visible por ruta. Comparte el estado y la persistencia de la preferencia entre ambos layouts para conservar la selección al iniciar o cerrar sesión. El selector muestra la preferencia elegida, incluso si `system` resuelve al mismo tema que una opción explícita, y delega los cambios al estado global que aplica y persiste la preferencia. Usa los tokens del sistema de diseño y conserva una etiqueta accesible, la selección anunciada y los estados de foco.

Ubica `ThemeSelector` en `lib/components/ui/theme_selector.dart` o su equivalente. Usa el control de selección propio y reutilízalo desde `lib/layouts/`. Lee y actualiza la preferencia mediante el provider de Riverpod compartido.

Verifica que el selector aparezca una sola vez en el login y una sola vez en el dashboard. Cambia el tema desde ambas pantallas y comprueba que la preferencia se mantenga al iniciar sesión, cerrar sesión y reiniciar la aplicación.

Verifica el arranque sin preferencia, la restauración de una elección explícita, el retorno al modo del sistema y los cambios del dispositivo en ambos casos. Comprueba el contraste en ambos temas.

### 8. Layouts compartidos y diseño responsive

- Coloca los layouts en `lib/layouts/` en proyectos nuevos y conserva una separación equivalente en proyectos existentes.
- Recibe el contenido de la ruta mediante `child` o el mecanismo de composición del router. Configura la asociación de rutas y layouts en `core/`.
- Reutiliza los layouts entre pantallas con la misma estructura. Centraliza allí la cabecera, la navegación, `SafeArea` y los márgenes compartidos cuando correspondan.
- En rutas privadas, el layout o su guard consulta el estado de sesión de Riverpod. El store coordina la validación, los providers gestionan el acceso a la API y el servidor autoriza cada operación.

Utiliza un enfoque adaptativo, no simplemente interfaces escaladas.

- Utilizar LayoutBuilder y MediaQuery cuando corresponda.
- Adaptar la estructura según el espacio disponible.
- Utilizar layouts fluidos.
- Implementar grids y columnas responsivas.
- Evitar tamaños fijos innecesarios.
- Adaptar navegación móvil, tablet y escritorio.
- Utilizar SafeArea para respetar las zonas del dispositivo.
- Respetar el teclado virtual.
- Evitar desbordamientos horizontales.
- Mantener áreas táctiles accesibles.
- Considerar mouse, teclado, touch y trackpad.

#### Iconos de marca y de lanzamiento

Usa los SVG de marca del proyecto como fuente de los iconos. Para el icono de lanzamiento, prioriza `icon.svg` o el símbolo aprobado, como `logos/icon.svg`. Conserva el SVG original y genera los recursos necesarios para las plataformas habilitadas. Si solo existe un logotipo horizontal, busca el símbolo oficial o pide confirmación antes de recortarlo. Para iconos de interfaz reutiliza los SVG existentes mediante componentes compartidos y conserva las variantes de tema aprobadas.

Genera las variantes a partir del mismo SVG con el flujo existente o una conversión reproducible. Conserva proporciones, colores de marca y márgenes ópticos. Para Android prepara las capas del icono adaptativo y verifica la zona segura, además del recurso de compatibilidad cuando corresponda. En iOS y macOS actualiza el catálogo `AppIcon` con el formato y tamaños de cada destino. En Flutter Web actualiza el favicon y los iconos que referencia `manifest.json`, incluida la variante `maskable` cuando corresponda. Actualiza las referencias de cada plataforma y comprueba que ningún destino configurado conserve el icono de plantilla. Revisa legibilidad en tamaños pequeños y recortes de máscaras antes de darlo por terminado.

### 9. Navegación

Usa `go_router` y `WidgetsApp.router` para la navegación declarativa. Centraliza las rutas en `lib/core/` y asigna los layouts compartidos desde el router. En Flutter Web, agrega `flutter_web_plugins` como dependencia del SDK y llama a `usePathUrlStrategy()` de `package:flutter_web_plugins/url_strategy.dart` antes de `runApp`. Usa rutas como `/login` y `/dashboard`, con URLs como `https://host/login` y `https://host/dashboard`, sin `#`.

Configura el hosting para servir `index.html` en accesos directos y recargas de rutas Flutter. Conserva las rutas de API y archivos estáticos fuera de esa reescritura. Si la app se publica bajo un subdirectorio, ajusta el `<base href>` al prefijo. Comprueba entrada directa, recarga, navegación atrás y redirección al login cuando la sesión no sea válida.

- Centralizar la configuración de rutas.
- Mantener la navegación separada de los providers de API.
- Soportar parámetros de ruta.
- Permitir deep links cuando corresponda.
- Proteger las rutas que requieren autenticación.
- Mantener el estado correcto al navegar.
- Respetar los botones de retroceso y comportamientos del sistema.
- Utilizar transiciones coherentes con el diseño propio.
- No introducir MaterialPageRoute por defecto si incorpora transiciones o comportamientos visuales no deseados.

### 10. Formularios
- Construir inputs personalizados utilizando primitivas de Flutter.
- Implementar validación de formularios.
- Gestionar correctamente foco y teclado.
- Permitir autocompletado y gestores de contraseñas.
- Utilizar los tipos de teclado adecuados.
- Mostrar errores cerca del campo correspondiente.
- Implementar estados disabled, focus, loading y error.
- Evitar reconstrucciones innecesarias durante la escritura.
- Utilizar TextEditingController y FocusNode con gestión correcta del ciclo de vida.
- Proporcionar interacciones accesibles y previsibles.

### 11. Seguridad
- Utilizar almacenamiento seguro del sistema para credenciales sensibles cuando esté disponible.
- No almacenar secretos de servicios externos dentro del cliente.
- No registrar tokens ni datos personales sensibles.
- Gestionar expiración de sesiones.
- Implementar renovación segura de credenciales cuando corresponda.
- Validar certificados TLS normalmente, sin desactivar verificaciones en producción.
- Evitar confiar únicamente en validaciones realizadas por Flutter.
- Delegar las reglas críticas de seguridad al backend.

### 12. Rendimiento
- Utilizar widgets const cuando sea posible.
- Evitar reconstrucciones innecesarias.
- Limitar el alcance de los consumidores de Riverpod.
- Utilizar listas virtualizadas mediante constructores lazy.
- Implementar paginación para colecciones grandes.
- Optimizar imágenes y recursos.
- Evitar trabajo pesado en el hilo principal.
- Utilizar isolates cuando el procesamiento lo justifique.
- Gestionar correctamente controllers, streams y listeners.
- Evitar animaciones excesivamente costosas.
- Medir el rendimiento antes de introducir optimizaciones complejas.

### 13. Estados y experiencia de usuario
Cada pantalla debe contemplar los estados que correspondan:

- Initial.
- Loading.
- Success.
- Empty.
- Error.
- Refreshing.
- Offline.

Requisitos:
- Proporcionar feedback visual inmediato.
- Mantener información anterior durante una actualización cuando sea apropiado.
- Evitar pantallas vacías sin explicación.
- Mostrar mensajes comprensibles.
- Permitir reintentar operaciones fallidas.
- Evitar bloquear toda la interfaz por operaciones locales.
- Implementar animaciones sutiles y funcionales.
- No utilizar loading global cuando solo una sección está actualizando.

### 14. Testing
- Crear pruebas unitarias para models y store.
- Probar las operaciones asíncronas.
- Utilizar providers falsos o simulados en pruebas.
- Crear widget tests para los componentes propios.
- Probar estados de error, carga y éxito.
- Validar layouts responsive.
- Probar navegación y accesibilidad.
- Evitar dependencias de servicios externos reales durante las pruebas.
- Ejecutar flutter analyze y flutter test.

### 15. Calidad del código
- Seguir las convenciones oficiales de Dart y Flutter.
- Mantener clases y widgets enfocados.
- Utilizar nombres claros.
- Preferir composición sobre herencia innecesaria.
- No crear capas adicionales sin una necesidad real.
- Evitar lógica de negocio dentro de widgets.
- Evitar estado duplicado entre pages y store.
- Reutilizar componentes existentes.
- Mantener dependencias organizadas.
- Utilizar comentarios únicamente cuando expliquen decisiones importantes.
- Priorizar código legible, tipado y fácil de mantener.

### 16. Flujo de implementación
Cuando desarrolles una funcionalidad:

1. Define o actualiza el model correspondiente.
2. Implementa el provider de API si necesita comunicación externa.
3. Implementa el store con Riverpod.
4. Reutiliza o desarrolla los componentes visuales necesarios.
5. Construye la page utilizando los componentes.
6. Registra la navegación si corresponde.
7. Maneja estados loading, empty, error y success.
8. Implementa pruebas.
9. Verifica funcionamiento responsive.
10. Ejecuta el analizador y las pruebas.

No crees archivos, interfaces ni abstracciones que no sean necesarias.

### Resultado esperado
Una aplicación Flutter moderna, rápida, escalable y profesional, con arquitectura clara, estado centralizado en Riverpod, comunicación externa encapsulada en providers y un sistema de componentes visuales propio, independiente de Material Design y Cupertino.

**Principio fundamental: providers para comunicación, store para estado, pages para composición, components para UI y theme para identidad visual.**
