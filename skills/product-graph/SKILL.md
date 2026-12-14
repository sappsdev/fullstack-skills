---
name: product-graph
description: Crea y mantén el mapa de producto de un repositorio cuando se define un proyecto o cambian sus flujos, contratos, módulos, permisos, datos o integraciones.
---

# Mapa de producto

Al iniciar un proyecto con alcance definido o implementar un cambio relevante, mantiene el mapa en el mismo repositorio. Busca primero un mapa equivalente y actualízalo con sus convenciones. Si no existe, crea `docs/product-graph.md` desde la raíz que contiene el producto. Respeta las instrucciones locales y las solicitudes de una respuesta sin cambios en archivos.

## Contenido

- Resume el propósito del producto, los actores y los flujos implementados. Distingue los planes, supuestos y puntos pendientes de lo verificado en el proyecto.
- Identifica los módulos, pantallas o rutas, servicios, API, roles, entidades, persistencia e integraciones que hagan falta para entender cada flujo. Omite elementos sin relación con el alcance conocido.
- Usa identificadores estables y relaciones con verbo, por ejemplo `login -> valida con -> API de sesiones` y `API de sesiones -> guarda sesiones activas en -> Redis`. Enlaza cada nodo con sus rutas o archivos relevantes y con su documentación existente cuando corresponda.
- Prefiere una tabla compacta de nodos y relaciones. Usa Mermaid cuando un diagrama facilite seguir dependencias o flujos, con etiquetas consistentes con el mapa. Conserva los detalles de cada contrato en su fuente y enlázalos desde el mapa.

## Mantenimiento

- Antes de implementar, consulta la parte del mapa que corresponda a la tarea y contrástala con el código, las configuraciones o las decisiones explícitas del usuario.
- Tras un cambio material, añade o corrige solo los nodos y relaciones afectados, incluidos cambios de nombre y eliminaciones. Mantén la revisión junto al cambio de producto. Los ajustes visuales menores, de formato o refactorizaciones internas sin efecto en el mapa no requieren una actualización.
- Verifica que las relaciones apunten a nodos identificados, que las referencias sigan resolviendo y que los estados reflejen lo comprobado. Evita registrar secretos, tokens, credenciales, datos personales o detalles sensibles de producción.
