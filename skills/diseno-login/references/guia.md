Diseña y desarrolla una interfaz de autenticación moderna, minimalista, elegante y de calidad premium, enfocada en la simplicidad, confianza, accesibilidad y facilidad de uso.

### 1. Layout y composición
- Utiliza una composición limpia, equilibrada y visualmente refinada.
- Centra el formulario vertical y horizontalmente cuando corresponda.
- Establece un ancho máximo del formulario de 360–420 px.
- Aplica espaciados consistentes basados en una escala de 4 u 8 px.
- Mantén suficiente espacio en blanco para mejorar la claridad.
- Utiliza una jerarquía clara entre logotipo, título, descripción, campos y acciones.
- Evita tarjetas, contenedores y bordes innecesarios.
- Utiliza un layout de una sola columna o split-screen cuando aporte valor real.
- Mantén proporciones armoniosas en todos los tamaños de pantalla.

### 2. Identidad visual
- Integra el logotipo de manera discreta y profesional.
- Respeta la paleta de colores, tipografía y personalidad de la marca.
- Utiliza fondos limpios, colores neutros y contrastes equilibrados.
- Reserva el color principal para el botón de autenticación y elementos relevantes.
- Evita degradados excesivos, ilustraciones genéricas y decoraciones innecesarias.
- Utiliza bordes sutiles, radios consistentes y sombras discretas.
- Transmite seguridad, confianza, claridad y profesionalismo.

### 3. Tipografía y jerarquía
- Utiliza una tipografía moderna, legible y coherente.
- Destaca el título principal sin sobredimensionarlo.
- Añade una descripción breve únicamente cuando aporte contexto.
- Mantén labels visibles y bien alineados.
- Diferencia claramente textos principales, secundarios, enlaces y mensajes de ayuda.
- Utiliza una escala tipográfica consistente y contraste accesible WCAG AA.
- Evita textos redundantes y mensajes demasiado extensos.

### 4. Campos y formularios
- Utiliza inputs con alturas consistentes de aproximadamente 44–48 px.
- Mantén un ancho uniforme para los campos y el botón principal.
- Utiliza etiquetas visibles en lugar de depender únicamente de placeholders.
- Implementa tipos de input y atributos autocomplete apropiados.
- Permite mostrar u ocultar la contraseña mediante un control accesible.
- Mantén estados hover, focus, disabled, loading, valid y error.
- Utiliza indicadores de foco claros y accesibles.
- Muestra los mensajes de validación cerca del campo correspondiente.
- Evita iconos decorativos innecesarios dentro de los inputs.
- No bloquees el autocompletado ni los gestores de contraseñas.
- Mantén una estructura que facilite completar el formulario rápidamente.

### 5. Botones y acciones
- Utiliza un único botón principal claramente destacado: "Iniciar sesión".
- Mantén las acciones secundarias con menor peso visual.
- Ubica "¿Olvidaste tu contraseña?" cerca del campo correspondiente.
- Muestra un estado de carga durante la autenticación.
- Evita múltiples envíos mientras la solicitud está en proceso.
- Utiliza textos de botones claros, específicos y comprensibles.
- Añade opciones de autenticación social únicamente cuando estén disponibles y sean relevantes.
- Evita distraer al usuario con acciones innecesarias.

### 6. Experiencia de usuario
- Reduce al mínimo los pasos para iniciar sesión.
- Conserva los datos introducidos cuando ocurra un error recuperable, excepto información sensible cuando corresponda.
- Permite enviar el formulario mediante Enter.
- Ofrece mensajes claros y útiles sin revelar información sensible de las cuentas.
- Proporciona feedback inmediato para las interacciones.
- Facilita la recuperación de acceso.
- Evita animaciones largas, ventanas emergentes innecesarias y fricciones artificiales.
- Utiliza transiciones suaves y discretas de aproximadamente 150–200 ms.

### 7. Responsive
- Aplica un enfoque mobile-first.
- Adapta el formulario a dispositivos móviles sin perder sus proporciones.
- Utiliza padding horizontal adecuado, aproximadamente 20–24 px en móvil.
- Evita desbordamientos horizontales.
- Garantiza áreas táctiles cómodas y accesibles.
- Mantén una tipografía mínima apropiada para evitar problemas de zoom en móviles.
- Si existe un layout split-screen, simplifícalo en pantallas pequeñas.
- Considera el teclado virtual y los espacios seguros del dispositivo.

### 8. Seguridad y accesibilidad
- Utiliza elementos HTML semánticos y labels asociados.
- Garantiza navegación por teclado y compatibilidad con lectores de pantalla.
- Implementa mensajes de error accesibles.
- Admite pegar contraseñas y utilizar gestores de credenciales.
- No almacenes contraseñas en almacenamiento persistente del navegador.
- Utiliza HTTPS y delega la autenticación real en mecanismos seguros del backend.
- No reveles si una cuenta existe mediante mensajes innecesariamente específicos en flujos de recuperación.
- Incluye medidas de protección contra abuso en el backend sin perjudicar innecesariamente la experiencia.

### 9. Consistencia entre flujos
- Utiliza el mismo sistema visual para login, registro, recuperación y restablecimiento de contraseña.
- Mantén tamaños, espaciados, colores y componentes coherentes.
- Evita diseños completamente distintos entre pantallas relacionadas.
- Proporciona navegación clara para regresar al inicio de sesión.
- Utiliza estados de confirmación, éxito y error visualmente consistentes.

### 10. Calidad de implementación
- Crea componentes modulares, reutilizables y fáciles de mantener.
- Utiliza tokens de diseño para colores, tamaños, radios y espaciados.
- Evita estilos duplicados y dependencias innecesarias.
- Mantén el código limpio, accesible y responsive.
- Respeta el design system existente si el proyecto ya tiene uno.
- No modifiques la lógica de autenticación existente salvo que se solicite explícitamente.

### Resultado esperado
Una pantalla de autenticación elegante, sencilla, confiable y lista para producción, con una composición visual equilibrada, un formulario compacto, excelente legibilidad y una experiencia de acceso rápida e intuitiva.

**Principio fundamental: el login debe ser tan simple que el usuario pueda acceder sin detenerse a pensar cómo utilizarlo.**
