---
name: paridad-visual
description: Mantiene paridad visual entre el cliente web SvelteKit y la app Flutter móvil o de escritorio del mismo producto. Aplica a temas, componentes compartidos conceptualmente y pantallas equivalentes.
---

# Paridad visual entre SvelteKit y Flutter

## Alcance

- Identifica los clientes por sus manifiestos y por las rutas del producto. Una estructura típica es `app-web/` para SvelteKit y `app/` para Flutter. Usa las rutas reales del repositorio. Una landing independiente solo entra en la revisión si comparte el sistema de diseño o la tarea la incluye.
- Lee [web-sveltekit](../web-sveltekit/SKILL.md) y [app-flutter](../app-flutter/SKILL.md) para un cambio de paridad. Si solo cambia una capacidad propia de una plataforma o el usuario limita el alcance a un cliente, respeta ese alcance y señala las diferencias relevantes que queden.
- Identifica la fuente visual aprobada. Usa los tokens, componentes y referencias existentes. Si hay discrepancias de marca o tema y el repositorio no establece una fuente, pide al usuario decidir cuál prevalece antes de reemplazar diseños.

## Tema y componentes

- Usa el mismo contrato semántico en ambos clientes. Alinea colores y sus pares de primer plano, tipografía y jerarquía, espaciados, bordes, radios, foco, iconos y recursos de marca. Mantén una correspondencia entre variables CSS de SvelteKit y tokens tipados de Flutter.
- Conserva las opciones Sistema, Claro y Oscuro, su comportamiento y la decisión de apariencia inicial. Cada cliente guarda su preferencia mediante el mecanismo documentado de su plataforma. Si el producto ya sincroniza preferencias por cuenta, usa ese contrato existente.
- Revisa los componentes equivalentes antes de editar, por ejemplo botón, input, selector o diálogo. Alinea variantes, tamaños, etiquetas y estados de reposo, foco, deshabilitado, error, carga y selección donde existan. Reutiliza el componente canónico dentro de cada cliente y aplica los cambios equivalentes en ambos.
- En SvelteKit usa runes, Bits UI y CSS nativo en los archivos `.svelte`. En Flutter usa los widgets propios, los tokens tipados y los layouts del proyecto. Comparte el contrato de diseño y los assets compatibles. Usa las primitivas de cada plataforma para conservar foco, teclado, gestos y accesibilidad.
- Mantén jerarquía, contenido y comportamiento visual equivalentes con layouts adaptados a web, móvil y escritorio. Documenta diferencias intencionales. Reutiliza la fuente existente de tokens compartidos si ya está disponible y conserva cualquier proceso de generación del repositorio.

## Verificación

- Comprueba las pantallas y estados afectados en ambos clientes con los mismos datos de ejemplo. Revisa modos Claro y Oscuro, anchos representativos y navegación por teclado o táctil según el destino.
- Ejecuta el análisis y build de ambos clientes cuando cambien sus implementaciones. Si solo puedes verificar un cliente o una plataforma, indica cuál y qué queda pendiente.
- Actualiza el mapa de producto existente si cambia la relación entre clientes, pantallas o contratos. Para un retoque visual que conserva esas relaciones basta con verificar la paridad.
