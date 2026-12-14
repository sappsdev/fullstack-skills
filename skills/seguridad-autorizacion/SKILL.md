---
name: seguridad-autorizacion
description: Revisa defensivamente rutas protegidas, middleware, roles, permisos y acceso a recursos en API, SvelteKit y bindings de escritorio. Detecta accesos alternativos y valida el rechazo por defecto.
---

# Revisión defensiva de autorización

## Rutas y puntos de entrada

- Inventaría operaciones y clasifícalas explícitamente como públicas o protegidas. Revisa el registro efectivo de rutas y métodos, grupos, alias, versiones, endpoints heredados y puntos de entrada alternativos. Identifica el middleware y la política que se ejecutan antes de cada handler protegido en la configuración de producción.
- Revisa el orden de middleware, grupos y montaje. Elimina excepciones sin justificación, accesos de depuración o prueba activos en producción, credenciales de prueba integradas, rutas internas expuestas y mecanismos alternativos de autenticación que omitan la política normal.
- Asegura que cada operación protegida valide autenticación y autorización antes de leer o modificar datos, crear efectos o devolver información. En SvelteKit revisa también endpoints, acciones y cargas de servidor. En Wails revisa cada método expuesto por bindings que acceda a recursos protegidos.

## Identidad, parámetros y roles

- Obtén la identidad, el tenant y los permisos de una sesión validada o de otra fuente confiable del servidor. Los valores de roles, identidad, tenant o propietario remitidos por el cliente se tratan como datos de entrada y jamás conceden autoridad. Los fallos al validar la sesión o resolver permisos deben denegar el acceso.
- Valida tipos, formatos, cardinalidad, límites y campos permitidos de los parámetros de ruta, consultas y cuerpo. Rechaza valores ambiguos o incompatibles con el contrato. Mantén una interpretación explícita y consistente del identificador que se autoriza y del que usa la operación.
- Comprueba el permiso para la acción y para el recurso concreto. Aplica pertenencia al tenant, propiedad o membresía según la política. Restringe consultas y escrituras por esos criterios, incluso en búsquedas, listados, exportaciones y operaciones en lote. En actualizaciones, define qué campos puede cambiar cada rol y limita los cambios de rol, propietario o tenant a sus operaciones autorizadas.
- Usa privilegios mínimos y rechazo por defecto. Define una matriz de operación, permiso y alcance. Usa 401 para identidad ausente o inválida y 403 para identidad válida sin permiso, o 404 si el contrato oculta la existencia de recursos ajenos. Distingue un servicio de autenticación no disponible según el contrato y conserva el rechazo.

## Verificación

- Revisa el código y las declaraciones de producción. Compara las rutas protegidas con la matriz de permisos y verifica que la prueba pase por el router y middleware reales.
- Cubre mediante pruebas de contrato con datos de prueba un caso permitido, ausencia de sesión, sesión inválida o revocada, rol insuficiente, recurso de otro usuario o tenant, entradas inválidas y un fallo de dependencias. Para cambios de rol o revocaciones, comprueba el efecto según la política de sesión. En operaciones denegadas, comprueba el estado y la ausencia de efectos.
- Repite las comprobaciones en los puntos de entrada afectados. Corrige los hallazgos dentro del alcance y reporta la operación afectada, la política esperada, la corrección y qué quedó sin verificar.
