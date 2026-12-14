# Makefile y scripts para Loxy

La referencia de RecargaMax usa un Makefile delgado y scripts Node ESM para configurar dominios, arrancar los servicios y supervisarlos. Reutiliza la estructura y adapta solo los objetivos que necesite el proyecto.

| Pieza | Responsabilidad |
| --- | --- |
| `Makefile` | Exponer comandos de desarrollo, declarar objetivos `.PHONY` y exportar variables configurables. |
| `scripts/dev-config.mjs` | Definir nombre del proyecto, dominios, orígenes, puertos preferidos y configuración de Loxy. |
| `scripts/dev-domains.mjs` | Comprobar el proxy y registrar los dominios con el puerto real de cada servicio. |
| `scripts/dev.mjs` | Coordinar arranque, estado, logs y parada del entorno local. |
| `scripts/dev-supervisor.mjs` | Supervisar procesos y comprobar disponibilidad cuando haya varios servicios o se requiera ejecución en segundo plano. |

Con un solo servicio usa el flujo más sencillo que cubra la tarea. Con varios, selecciona puertos disponibles, registra cada dominio con su puerto real y arranca cada proceso con puerto estricto o equivalente. Si el puerto cambia o queda ocupado durante el arranque, vuelve a resolverlo y sincroniza el registro. En el Makefile usa `?=` para valores configurables y entrecomilla rutas al ejecutar scripts o Loxy.

El objetivo `domains-status` debe hacer una comprobación de solo lectura. En la versión usada por RecargaMax, una petición a la raíz de `127.0.0.1:${LOXY_PORT}` con timeout reconoce el 404 de Loxy cuyo cuerpo comienza por «Loxy: dominio no registrado». Confirma esa señal contra la versión instalada. Distingue proxy disponible, rutas registradas y servicios saludables en el estado.

Para un supervisor en segundo plano, conserva estado y logs locales en un directorio ignorado por Git, como `.dev/`. Evita arrancar sesiones duplicadas. Verifica identidad además de PID antes de enviar señales y limita las paradas a procesos propios del proyecto. Gestiona fallos parciales con tiempos de espera acotados. Conserva el proxy compartido activo al detener un proyecto. Si la CLI vigente permite limpiar rutas propias, hazlo sin alterar rutas de otros proyectos.

Verifica con `make -n`, comprobaciones de sintaxis y pruebas con un ejecutable Loxy simulado. Si el proxy está disponible y está autorizado probar el arranque, usa servicios ficticios o de desarrollo, comprueba que el dominio llega al servicio esperado y verifica la parada. Mantén fuera de esa prueba comandos de despliegue, migraciones de producción y operaciones comerciales.
