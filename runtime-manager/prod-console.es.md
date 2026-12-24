# Consola de Runtime Manager PROD

Revisado en Runtime Manager el 23 de diciembre de 2026. El selector de organización muestra Ericsson. El ambiente es PROD. Las capturas con fecha incluyen el reloj de Windows, que marca 12/23/2026.

Esta página es el respaldo del punto 5 para el punto 7. El grupo de servidores de PROD está Disconnected, así que el Status `Unknown` en vivo y los conteos de mensajes en cero registran lo que Anypoint todavía muestra. La evidencia del punto 7 sale de los dos nodos de PROD. No se entregó acceso a los servidores Mule. La captura del dashboard en el navegador es `runtime-manager/dashboard-traffic.es.md`.

El inventario de servidores es `runtime-manager/servers.es.md`. Las Properties de servidor del grupo están en `runtime-manager/server-properties.es.md`.

## Aplicaciones

La página Applications es `https://anypoint.mulesoft.com/cloudhub/#/console/home/applications`. PROD lista seis aplicaciones. Cada fila muestra Target Name `mule-enterprise-4.4`, Target Type Server Group, Status `Unknown` y Runtime Version 4.4.0-20230724.

| Aplicación | Date Modified |
|---|---|
| `e-amplia-adapter-api` | 2023-10-09 04:25:18 |
| `e-fusion-hcm-proxy-api` | 2023-10-09 06:21:31 |
| `e-fusion-inv-proxy-api` | 2023-10-09 06:22:22 |
| `e-minerva-proxy-api` | 2023-10-09 06:23:23 |
| `e-pplsoft-inv-proxy-api` | 2023-10-06 14:00:41 |
| `e-sl-adapter-api` | 2025-10-03 01:01:41 |

`tstt-customer-management`, `tstt-portability-management` y `tstt-service-management-security-services` no están listadas.

Los avisos de esa página dicen Action Required para TLS 1.1 y anteriores, y que Mule 4.4 llega a su End of Life el 6 de octubre de 2025.

## Grupo de servidores

La página Servers es `https://anypoint.mulesoft.com/cloudhub/#/console/home/servers`. PROD lista un target: `mule-enterprise-4.4`, Status Disconnected, Type Group, Version 4.4.0-20230724, Java 11.

El dashboard del grupo es `https://anypoint.mulesoft.com/cloudhub/#/console/home/servers/serverGroup/31593521/dashboard`. Status es Disconnected. Type es Server Group. Mule Version es 4.4.0-20230724. Agent Version es 2.5.3. Java Version es Java 11.

Una captura anterior del 23 de diciembre de 2026 de la pestaña Applications de ese dashboard listó las mismas seis aplicaciones. Cada fila mostró Status `Unknown`, Mule Messages 0, Errors 0 y Response Time (ms) 0 para Last 3 Hours.

Una captura posterior del 23 de diciembre de 2026 de esa misma pestaña Applications mostró `No data to show` para 3 Hours, 24 Hours, 7 Days y 2 Weeks. Last updated en la recaptura de 3 Hours marcaba 1:46:54 PM.

La pestaña Servers de ese dashboard lista dos nodos. Los dos muestran Status Disconnected, Agent 2.5.3, Port `N/A` e IP `N/A`.

## Nodos

| Nodo | Id | Dashboard |
|---|---|---|
| `mule-enterprise-4.4-node1` | `31589891` | `https://anypoint.mulesoft.com/cloudhub/#/console/home/servers/server/31589891/dashboard` |
| `mule-enterprise-4.4-node2` | `31593367` | `https://anypoint.mulesoft.com/cloudhub/#/console/home/servers/server/31593367/dashboard` |

El dashboard de cada nodo muestra Status Disconnected, Type Server, Mule Version 4.4.0-20230724, Agent Version 2.5.3, License expiration date Jan 18th 2027, Certificate expiration date Sep 15th 2025 y Java Version Java 11. Heap Memory (Mb) y CPU (%) muestran `No data to show`.

Cada nodo lista las mismas seis aplicaciones que el grupo. Las filas capturadas muestran Status `Unknown`, Mule Messages 0, Errors 0 y Response Time (ms) 0. El nodo 2 se capturó para 3 Hours, 24 Hours, 7 Days y 2 Weeks. El nodo 1 se capturó para 3 Hours, para 24 Hours salvo `e-sl-adapter-api`, y para 2 Weeks en amplia, hcm e inv. El 7 Days del nodo 1 no se capturó. El inventario de rangos es `runtime-manager/dashboard-traffic.es.md`.
