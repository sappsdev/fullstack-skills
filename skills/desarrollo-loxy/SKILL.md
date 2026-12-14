---
name: desarrollo-loxy
description: Configura Makefiles y scripts de desarrollo para proyectos que usan Loxy como proxy de dominios .localhost. Aplica al arranque, registro de rutas locales, estado, logs y parada.
---

# Desarrollo local con Loxy

Aplica esta guía cuando el usuario elija Loxy o el proyecto ya lo use. Inspecciona el Makefile, los scripts, los servicios y el contrato de la versión instalada de Loxy. Adapta el flujo de RecargaMax a los nombres, comandos y dependencias del proyecto.

- Define `LOXY_BIN` y `LOXY_PORT` como variables configurables. Separa el puerto del proxy de los puertos internos y vincula estos últimos a `127.0.0.1`. Usa un dominio `.localhost` por servicio cuando haga falta, con un nombre de proyecto estable. Incluye el puerto del proxy en la URL pública local si difiere del puerto HTTP por defecto.
- Mantén Make como interfaz. Ofrece `help`, `domains` o `domains-status`, y `dev`. En proyectos con supervisor, ofrece también `dev-foreground`, `status`, `logs`, `stop` y un objetivo de pruebas cuando corresponda.
- Valida que el ejecutable y el proxy estén disponibles. Registra rutas con `loxy register --project <proyecto> --domain <dominio.localhost> --port <puerto-interno>` y `LOXY_PORT` en el entorno. Ante conflictos de propiedad, reporta el dominio y sugiere escoger uno propio. Usa las interfaces de Loxy para modificar rutas.
- Adapta URLs de cliente, CORS, hosts y HMR al entorno local según el framework. Conserva las listas de orígenes y hosts explícitas y separadas de producción.
- Consulta la [guía de Make y scripts](references/make-y-scripts.md) al implementar o revisar el flujo.
