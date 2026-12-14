---
name: backend-typescript-hono
description: Crea o modifica APIs y servicios backend en TypeScript con Hono. Aplica a rutas, middleware, lógica, persistencia e integraciones de ese backend. Excluye clientes RPC y frontend que solo consumen la API.
---

# Backend TypeScript con Hono

Identifica el paquete servidor, su adaptador, entorno de ejecución, gestor de paquetes, tsconfig y acceso a datos. Conserva las elecciones del proyecto. Para un servicio nuevo usa TypeScript estricto y elige el adaptador según el destino de despliegue. Si hace falta persistencia relacional y no hay otra elección, propone PostgreSQL como en el backend Go.

- Separa la construcción de la aplicación Hono del arranque. Inyecta dependencias mediante fábricas o constructores. Organiza por módulo y responsabilidad según el tamaño del cambio.
- Las rutas conectan middleware y handlers. Valida parámetros, consulta y cuerpo en ejecución antes de construir DTO. Mantén el contexto Hono dentro de la capa HTTP. Los servicios aplican reglas de negocio y permisos por recurso, los repositorios encapsulan consultas parametrizadas y los proveedores aíslan APIs externas.
- Conserva el contrato HTTP. Centraliza errores tipados y respuestas JSON. Propaga cancelación, plazos e identificadores de solicitud. Usa registros estructurados sin secretos.
- Para nuevas entidades PostgreSQL genera ULID en TypeScript antes del INSERT con entropía criptográfica. Usa strings canónicos, PK y FK compatibles y migraciones versionadas. Conserva IDs existentes salvo migración solicitada.
- Para rutas protegidas, middleware o permisos aplica [seguridad-autorizacion](../seguridad-autorizacion/SKILL.md). Para sesiones o caché Redis aplica [sesiones-redis](../sesiones-redis/SKILL.md).
- Comprueba tipos, formato, pruebas unitarias y de integración y compilación con los comandos del paquete. Prueba el contrato HTTP con la app real y verifica el adaptador si cambia el despliegue.

Consulta la [guía de implementación](references/guia.md) según el cambio, especialmente para composición de rutas, transacciones, ULID y pruebas.
