# Tráfico del dashboard de Runtime Manager

Revisado en Runtime Manager el 23 de diciembre de 2026. El selector de organización muestra Ericsson. Cada dashboard abierto se leyó en la tabla Applications: Name, Status, Mule Messages, Errors y Response Time (ms). Los rangos son 3 Hours, 24 Hours, 7 Days y 2 Weeks.

Esta página es la captura en el navegador del punto 7. El punto 7 de la solicitud pide evidencia de proceso, listeners, conexiones y logs en cada nodo de PROD. No se entregó acceso a los servidores Mule, así que esos comandos no se ejecutaron. Runtime Manager híbrido no tiene archivos de log de aplicación en la consola. La tabla del dashboard es lo que el navegador todavía puede mostrar.

El respaldo de consola de PROD es `runtime-manager/prod-console.es.md`. El inventario de servidores es `runtime-manager/servers.es.md`.

## Cómo leer la tabla

En un target Running las aplicaciones muestran Started y Heap y CPU dibujan gráficas. Un cero en esa tabla significa que Runtime Manager no registró mensajes Mule en esa ventana.

En un target Disconnected las aplicaciones muestran Unknown, Heap y CPU muestran `No data to show`, y Mule Messages, Errors y Response Time están en 0. Esos ceros registran que no llega telemetría. Son respaldo para el punto 7. No prueban que el nodo no recibió requests.

La pestaña Applications del dashboard del grupo de PROD mostró `No data to show` para 3 Hours, 24 Hours, 7 Days y 2 Weeks. Una captura anterior del 23 de diciembre de 2026 de ese mismo dashboard del grupo listó las seis aplicaciones `e-*` con Status Unknown y 0 / 0 / 0 para Last 3 Hours. Las dos vistas quedan registradas.

## UAT2 `mule-enterprise-4.4` (`54626185`), Running

UAT2 lista ocho aplicaciones. `e-pplsoft-inv-proxy-api` no está en este target.

| Rango | `e-sl-adapter-api` | Otras aplicaciones listadas |
|---|---|---|
| 3 Hours | Started, 0 / 0 / 0 | Started, 0 / 0 / 0 |
| 24 Hours | Started, 2 / 4 / 182 | Started, 0 / 0 / 0 |
| 7 Days | Started, 1 / 4 / 182 | amplia, hcm, inv, minerva, customer y portability: Started, 0 / 0 / 0. `tstt-service-management-security-services` en 7 Days no estaba en los recortes capturados |
| 2 Weeks | no capturado | no capturado |

En 24 Hours `e-sl-adapter-api` mostró Mule Messages 2, Errors 4 y Response Time 182. En 7 Days mostró Mule Messages 1, Errors 4 y Response Time 182. En 3 Hours esa fila estaba en 0 / 0 / 0. Heap y CPU dibujaron gráficas del 22 de diciembre de 2026 al 23 de diciembre de 2026.

## UAT1 `mule-enterprise-4.4` (`31101442`), Running

| Rango | Filas capturadas |
|---|---|
| 3 Hours | no capturado |
| 24 Hours | no capturado |
| 7 Days | `e-amplia-adapter-api`, `e-fusion-hcm-proxy-api`, `e-fusion-inv-proxy-api` y las tres aplicaciones `tstt-*`: Started, 0 / 0 / 0. `e-minerva-proxy-api`, `e-pplsoft-inv-proxy-api` y `e-sl-adapter-api` no estaban en los recortes capturados |
| 2 Weeks | las tres aplicaciones `tstt-*`: Started, 0 / 0 / 0. Las filas `e-*` no estaban en el recorte capturado |

## Targets standalone Disconnected

SIT2 `31114420` y PREPROD `31118117` listan las seis aplicaciones `e-*`. Cada fila capturada en esos dos dashboards mostró Status Unknown, Mule Messages 0, Errors 0 y Response Time 0 para 3 Hours, 24 Hours, 7 Days y 2 Weeks. Heap y CPU mostraron `No data to show`. Un recorte de SIT2 en 24 Hours todavía tenía Heap y CPU cargando; la tabla de aplicaciones ya mostraba 0.

SIT1 `31114394` lista las nueve aplicaciones.

| Rango | Filas capturadas |
|---|---|
| 3 Hours | las nueve aplicaciones: Unknown, 0 / 0 / 0 |
| 24 Hours | `e-amplia-adapter-api`, `e-fusion-hcm-proxy-api`, `e-fusion-inv-proxy-api` y las tres aplicaciones `tstt-*`: Unknown, 0 / 0 / 0. `e-minerva-proxy-api`, `e-pplsoft-inv-proxy-api` y `e-sl-adapter-api` en 24 Hours no estaban en los recortes capturados. Un recorte de amplia todavía tenía Heap y CPU cargando |
| 7 Days | amplia, hcm, inv, pplsoft, sl y las tres aplicaciones `tstt-*`: Unknown, 0 / 0 / 0. `e-minerva-proxy-api` en 7 Days no estaba en los recortes capturados |
| 2 Weeks | inv, minerva, pplsoft y sl: Unknown, 0 / 0 / 0. amplia, hcm y las tres aplicaciones `tstt-*` en 2 Weeks no estaban en los recortes capturados |

El dashboard de DEV2 `31114431` y el dashboard de UAT2 `mule-enterprise-4.9` `52816192` no se capturaron.

## PROD

El dashboard del grupo es `https://anypoint.mulesoft.com/cloudhub/#/console/home/servers/serverGroup/31593521/dashboard`. Status es Disconnected. La pestaña Applications mostró `No data to show` para 3 Hours, 24 Hours, 7 Days y 2 Weeks.

Los dos nodos estaban Disconnected. Las filas capturadas de los nodos mostraron Status Unknown, Mule Messages 0, Errors 0 y Response Time 0. Heap y CPU mostraron `No data to show`.

| Nodo | Id | Rangos capturados |
|---|---|---|
| `mule-enterprise-4.4-node1` | `31589891` | 3 Hours: las seis aplicaciones `e-*` Unknown, 0 / 0 / 0. 24 Hours: amplia, hcm, inv, minerva y pplsoft Unknown, 0 / 0 / 0. `e-sl-adapter-api` en 24 Hours no estaba en el recorte capturado. 7 Days: no capturado. 2 Weeks: amplia, hcm e inv Unknown, 0 / 0 / 0. minerva, pplsoft y sl en 2 Weeks no estaban en los recortes capturados |
| `mule-enterprise-4.4-node2` | `31593367` | 3 Hours, 24 Hours, 7 Days y 2 Weeks: las seis aplicaciones `e-*` Unknown, 0 / 0 / 0 |

El corte de producción a Camel del 29 y 30 de octubre de 2026 es el cambio de tráfico de producción. La evidencia del punto 7 sigue saliendo de los dos nodos de PROD. Esta tabla de consola es el respaldo de lo que Anypoint todavía muestra mientras el grupo está Disconnected.

## Todavía sin capturar

- UAT1: 3 Hours, 24 Hours, aplicaciones `e-*` en 2 Weeks, y minerva / pplsoft / sl en 7 Days
- UAT2: 2 Weeks, y `tstt-service-management-security-services` en 7 Days
- Dashboard del Gateway UAT2 4.9
- Dashboard de DEV2
- SIT1: minerva / pplsoft / sl en 24 Hours; minerva en 7 Days; amplia / hcm y las tres aplicaciones `tstt-*` en 2 Weeks
- Nodo 1 de PROD: 7 Days; sl en 24 Hours; minerva / pplsoft / sl en 2 Weeks
