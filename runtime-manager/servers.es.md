# Runtime Manager Servers

Revisado en Runtime Manager el 22 de diciembre de 2026. El selector de organización muestra Ericsson. Se abrió Servers en cada ambiente. Los servidores standalone tienen Dashboard y Settings. Los nodos de PROD pertenecen a un grupo de servidores y tienen solo Dashboard.

El 22 de diciembre de 2026 las páginas de Servers mostraron `Unknown` para las aplicaciones de un target Disconnected. Esa es la vista en vivo mientras el agente está desconectado. El estado de aplicación de abajo es el último estado que Runtime Manager informó para ese despliegue, leído el 22 de diciembre de 2026 con `anypoint-cli-v4 runtime-mgr standalone-application list`.

Heap y CPU mostraron `No data to show` en cada target Disconnected. UAT1 y UAT2 `mule-enterprise-4.4` estaban Running el 23 de diciembre de 2026 y dibujaron gráficas de Heap y CPU.

Las Properties de servidor se abrieron el 23 de diciembre de 2026. Custom Properties está vacía en cada target abierto. Discovered Properties está apagada. `mule.key` y `mule.env` no están en esas páginas. El registro de la organización es `runtime-manager/server-properties.es.md`.

Las tablas Applications del dashboard se abrieron el 23 de diciembre de 2026 para Name, Status, Mule Messages, Errors y Response Time. El registro de la organización es `runtime-manager/dashboard-traffic.es.md`.

La pestaña Servers del grupo de PROD mostró Port `N/A` e IP `N/A` mientras los nodos estaban Disconnected. Las direcciones, el sistema operativo y Java de los nodos son los últimos valores que Runtime Manager guardó, leídos con `anypoint-cli-v4 runtime-mgr server describe` el 22 de diciembre de 2026. El Dashboard de cada nodo en la consola mostró el mismo nombre, estado, versión de Mule, versión del agente, fecha de licencia, fecha de certificado y versión de Java.

## Targets

| Ambiente | Target | Id | Tipo | Estado | Mule | Agente | Java |
|---|---|---|---|---|---|---|---|
| UAT1 | `mule-enterprise-4.4` | `31101442` | Gateway | Running | 4.4.0-20230724 | 2.5.3 | 11 |
| UAT2 | `mule-enterprise-4.4` | `54626185` | Mule | Running | 4.4.0-20230724 | 2.5.3 | 11 |
| UAT2 | `mule-enterprise-4.9` | `52816192` | Gateway | Disconnected | 4.9.9 | 2.7.7 | 17 |
| SIT1 | `mule-enterprise-4.4` | `31114394` | Mule | Disconnected | 4.4.0-20230724 | 2.5.3 | 11 |
| SIT2 | `mule-enterprise-4.4` | `31114420` | Mule | Disconnected | 4.4.0-20230724 | 2.5.3 | 11 |
| DEV2 | `mule-enterprise-4.4` | `31114431` | Gateway | Disconnected | 4.4.0-20230724 | 2.5.3 | 11 |
| PREPROD | `mule-enterprise-4.4` | `31118117` | Gateway | Disconnected | 4.4.0-20230724 | 2.5.3 | 11 |
| PROD | `mule-enterprise-4.4` | `31593521` | grupo de servidores | Disconnected | 4.4.0-20230724 | 2.5.3 | 11 |
| PROD | `mule-enterprise-4.4-node1` | `31589891` | Mule, en el grupo `31593521` | Disconnected | 4.4.0-20230724 | 2.5.3 | 11 |
| PROD | `mule-enterprise-4.4-node2` | `31593367` | Mule, en el grupo `31593521` | Disconnected | 4.4.0-20230724 | 2.5.3 | 11 |

UAT1, UAT2, SIT1, SIT2, DEV2 y PREPROD no tienen grupo de servidores. PROD tiene un grupo de servidores y ningún servidor standalone.

## Detalle del host

| Target | SO | VM | Licencia | Certificado | Direcciones |
|---|---|---|---|---|---|
| UAT1 `mule-enterprise-4.4` | Linux `3.10.0-862.el7.x86_64` amd64 | Eclipse Adoptium 11.0.20+8 | 18 de enero de 2024 | 29 de agosto de 2025 | `10.85.13.22` (`ens32`), `10.85.119.186` (`ens33`) |
| UAT2 `mule-enterprise-4.4` | Linux `3.10.0-862.el7.x86_64` amd64 | Eclipse Adoptium 11.0.20+8 | 18 de enero de 2027 | 9 de enero de 2028 | `10.85.13.26` (`ens33`) |
| UAT2 `mule-enterprise-4.9` | Linux `3.10.0-862.el7.x86_64` amd64 | Eclipse Adoptium 17.0.17+10 | 18 de enero de 2026 | 12 de noviembre de 2027 | `10.85.13.26` (`ens33`) |
| SIT1 `mule-enterprise-4.4` | Linux `3.10.0-862.el7.x86_64` amd64 | Eclipse Adoptium 11.0.20+8 | 18 de enero de 2027 | 29 de agosto de 2025 | `10.85.8.22` (`ens32`), `10.85.127.171` (`ens33`) |
| SIT2 `mule-enterprise-4.4` | Linux `3.10.0-862.el7.x86_64` amd64 | Eclipse Adoptium 11.0.20+8 | 18 de enero de 2027 | 29 de agosto de 2025 | `10.85.13.18` (`ens192`), `192.168.122.1` (`virbr0`) |
| DEV2 `mule-enterprise-4.4` | Linux `3.10.0-862.el7.x86_64` amd64 | Eclipse Adoptium 11.0.20+8 | 18 de enero de 2024 | 29 de agosto de 2025 | `10.85.8.57` (`ens32`) |
| PREPROD `mule-enterprise-4.4` | Linux `3.10.0-862.el7.x86_64` amd64 | Eclipse Adoptium 11.0.20+8 | 18 de enero de 2024 | 29 de agosto de 2025 | `10.85.30.83` (`ens192`) |
| PROD `mule-enterprise-4.4-node1` | Linux `5.14.0-284.11.1.el9_2.x86_64` amd64 | Eclipse Adoptium 11.0.20+8 | 18 de enero de 2027 | 15 de septiembre de 2025 | `10.112.3.42` (`ens192`) |
| PROD `mule-enterprise-4.4-node2` | Linux `5.14.0-284.11.1.el9_2.x86_64` amd64 | Eclipse Adoptium 11.0.20+8 | 18 de enero de 2027 | 15 de septiembre de 2025 | `10.112.3.43` (`ens192`) |

La página del grupo de servidores de PROD no tiene campo de IP, SO, licencia ni certificado. Esos valores están en los dos nodos.

UAT2 `mule-enterprise-4.4` y UAT2 `mule-enterprise-4.9` informan la misma dirección, `10.85.13.26` (`ens33`).

## Aplicaciones en cada target

| Aplicación | UAT1 | UAT2 4.4 | UAT2 4.9 | SIT1 | SIT2 | DEV2 | PREPROD | Grupo PROD |
|---|---|---|---|---|---|---|---|---|
| `e-amplia-adapter-api` | Started | Started | no listada | Started | Started | Started | Started | Started |
| `e-fusion-hcm-proxy-api` | Started | Started | no listada | Started | Started | Started | Started | Started |
| `e-fusion-inv-proxy-api` | Started | Started | no listada | Started | Started | Started | Started | Started |
| `e-minerva-proxy-api` | Started | Started | no listada | Started | Started | Started | Started | Started |
| `e-pplsoft-inv-proxy-api` | Stopped | no listada | no listada | Stopped | Stopped | Stopped | Stopped | Stopped |
| `e-sl-adapter-api` | Started | Started | Deployment Failed | Started | Started | Started | Started | Started |
| `tstt-customer-management` | Started | Started | no listada | Started | no listada | no listada | no listada | no listada |
| `tstt-portability-management` | Started | Started | Stopped | Started | no listada | no listada | no listada | no listada |
| `tstt-service-management-security-services` | Started | Started | no listada | Started | no listada | no listada | no listada | no listada |

UAT2 `mule-enterprise-4.9` lista `e-sl-adapter-api` y `tstt-portability-management-api`. SIT1 lista las nueve aplicaciones. SIT2, DEV2, PREPROD y el grupo de PROD listan las seis aplicaciones `e-*`.

En PROD, `mule-enterprise-4.4-node1` y `mule-enterprise-4.4-node2` informaron por última vez el mismo estado que la fila del grupo. `e-pplsoft-inv-proxy-api` informó Stopped en los dos nodos. Las otras cinco aplicaciones de PROD informaron Started en los dos nodos.

Revisado de nuevo el 23 de diciembre de 2026. La página Applications de PROD y los dashboards de los dos nodos mostraron Status `Unknown` para esas seis aplicaciones. Mule Messages, Errors y Response Time estaban en 0. El grupo y los dos nodos estaban Disconnected. Heap y CPU en cada nodo mostraron `No data to show`. Una captura posterior de la pestaña Applications del dashboard del grupo mostró `No data to show` para 3 Hours, 24 Hours, 7 Days y 2 Weeks. Esa vista en vivo está en `runtime-manager/prod-console.es.md` y `runtime-manager/dashboard-traffic.es.md`. Es respaldo para la revisión de tráfico del punto 7 en los nodos.

UAT2 `e-sl-adapter-api` en `mule-enterprise-4.9`, aplicación `26783531`, informó por última vez Deployment Failed. El mensaje guardado es `Failed to deploy artifact [e-sl-adapter-api]. IllegalSourceException: Extension 'HTTP' version 1.7.3 does not support Mule 4.6+ on Java 17. Supported Java versions are: [11, 1.8].`

DEV2 `e-fusion-inv-proxy-api` informó por última vez Started. Su estado deseado es `UPDATED`.
