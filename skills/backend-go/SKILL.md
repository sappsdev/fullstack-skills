---
name: backend-go
description: Aplica al backend Go con Fiber v3, Bun ORM y PostgreSQL cuando la tarea modifica esa capa.
---

# backend-go

Desarrolla el backend utilizando Go, GoFiber v3, Bun ORM y PostgreSQL, con una arquitectura modular por capas y separación estricta de responsabilidades. Organiza el proyecto en models, dto, repositories, providers, services, handlers, routes, middleware, config, database y migrations. Los handlers gestionan exclusivamente HTTP y validación; los services implementan reglas de negocio y coordinan repositories y providers; los repositories encapsulan consultas Bun ORM y transacciones; los providers gestionan integraciones externas como Meta, WhatsApp y otras APIs; los models representan las entidades de persistencia. Implementa migraciones versionadas con bun/migrate, comandos independientes para migrate, status y rollback, inyección de dependencias mediante constructores, errores tipados, respuestas JSON consistentes, autenticación y autorización seguras, consultas parametrizadas, timeouts, context propagation, logging estructurado y tests unitarios y de integración. Sigue las convenciones idiomáticas de Go, evita archivos monolíticos, dependencias circulares, abstracciones innecesarias y lógica de negocio en handlers. Prioriza seguridad, rendimiento, mantenibilidad y simplicidad. El resultado debe estar preparado para producción.

## Identificadores ULID

Usa ULID como clave primaria para nuevas entidades persistidas en PostgreSQL. Genera el identificador en Go antes de insertar con Bun, mediante el generador ULID del proyecto o una biblioteca ULID con entropía criptográfica. Usa la representación canónica en mayúsculas de 26 caracteres y conserva los identificadores como strings en modelos y DTO. Evita `SERIAL`, columnas `IDENTITY`, secuencias y contadores incrementales para claves de entidad.

Declara la clave primaria y sus claves foráneas con el mismo tipo PostgreSQL, por ejemplo `varchar(26)`, y define explícitamente las restricciones e índices. Valida los ULID recibidos antes de consultar. Impón la forma canónica en la base de datos cuando corresponda, incluidos el alfabeto Crockford y el primer carácter entre `0` y `7`. Si necesitas orden lexicográfico por ULID, usa una colación determinista compatible con el alfabeto ASCII. Mantén la autorización por recurso aunque el identificador sea un ULID.

En tablas existentes, conserva los IDs y sus contratos mientras no se solicite migrarlos. Si se autoriza una migración, usa pasos versionados para asignar IDs, conservar la correspondencia, migrar referencias y comprobar integridad antes del cambio definitivo. Verifica generación, validación, inserción con Bun y relaciones entre tablas.

Para cambios de sesión autenticada o caché Redis de consultas, aplica [sesiones-redis](../sesiones-redis/SKILL.md) a esta capa.

Consulta las secciones pertinentes de la [guía detallada](references/guia.md) cuando el resumen no cubra la decisión o implementación. Aplica sus pautas al alcance solicitado y a las convenciones del proyecto. Conserva la identidad visual existente o desarrolla una propia cuando corresponda.

Para cambios en rutas, middleware, permisos o acceso a recursos, aplica [seguridad-autorizacion](../seguridad-autorizacion/SKILL.md).
