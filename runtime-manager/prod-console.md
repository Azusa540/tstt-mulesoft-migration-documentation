# Runtime Manager PROD console

Reviewed in Runtime Manager on 23 Dec 2026. The organisation switcher shows Ericsson. The environment is PROD. The dated screenshots include the Windows clock, which reads 12/23/2026.

This page is the Point 5 backup for point 7. The PROD server group is Disconnected, so the live Status `Unknown` and the zero message counts record what Anypoint still displays. Point 7 evidence comes from the two PROD nodes. Mule server access was not provided. The browser dashboard capture is `runtime-manager/dashboard-traffic.md`.

The server inventory is `runtime-manager/servers.md`. Server Properties for the group are in `runtime-manager/server-properties.md`.

## Applications

The Applications page is `https://anypoint.mulesoft.com/cloudhub/#/console/home/applications`. PROD lists six applications. Each row shows Target Name `mule-enterprise-4.4`, Target Type Server Group, Status `Unknown`, and Runtime Version 4.4.0-20230724.

| Application | Date Modified |
|---|---|
| `e-amplia-adapter-api` | 2023-10-09 04:25:18 |
| `e-fusion-hcm-proxy-api` | 2023-10-09 06:21:31 |
| `e-fusion-inv-proxy-api` | 2023-10-09 06:22:22 |
| `e-minerva-proxy-api` | 2023-10-09 06:23:23 |
| `e-pplsoft-inv-proxy-api` | 2023-10-06 14:00:41 |
| `e-sl-adapter-api` | 2025-10-03 01:01:41 |

`tstt-customer-management`, `tstt-portability-management`, and `tstt-service-management-security-services` are not listed.

The banners on that page say Action Required for TLS 1.1 and earlier, and that Mule 4.4 will reach its End of Life on October 6th, 2025.

## Server group

The Servers page is `https://anypoint.mulesoft.com/cloudhub/#/console/home/servers`. PROD lists one target: `mule-enterprise-4.4`, Status Disconnected, Type Group, Version 4.4.0-20230724, Java 11.

The group dashboard is `https://anypoint.mulesoft.com/cloudhub/#/console/home/servers/serverGroup/31593521/dashboard`. Status is Disconnected. Type is Server Group. Mule Version is 4.4.0-20230724. Agent Version is 2.5.3. Java Version is Java 11.

An earlier 23 Dec 2026 capture of the Applications tab on that dashboard listed the same six applications. Each row showed Status `Unknown`, Mule Messages 0, Errors 0, and Response Time (ms) 0 for Last 3 Hours.

A later 23 Dec 2026 capture of that same Applications tab showed `No data to show` for 3 Hours, 24 Hours, 7 Days, and 2 Weeks. Last updated on the 3 Hours recapture read 1:46:54 PM.

The Servers tab on that dashboard lists two nodes. Both show Status Disconnected, Agent 2.5.3, Port `N/A`, and IP `N/A`.

## Nodes

| Node | Id | Dashboard |
|---|---|---|
| `mule-enterprise-4.4-node1` | `31589891` | `https://anypoint.mulesoft.com/cloudhub/#/console/home/servers/server/31589891/dashboard` |
| `mule-enterprise-4.4-node2` | `31593367` | `https://anypoint.mulesoft.com/cloudhub/#/console/home/servers/server/31593367/dashboard` |

Each node dashboard shows Status Disconnected, Type Server, Mule Version 4.4.0-20230724, Agent Version 2.5.3, License expiration date Jan 18th 2027, Certificate expiration date Sep 15th 2025, and Java Version Java 11. Heap Memory (Mb) and CPU (%) show `No data to show`.

Each node lists the same six applications as the group. Captured rows show Status `Unknown`, Mule Messages 0, Errors 0, and Response Time (ms) 0. Node2 was captured for 3 Hours, 24 Hours, 7 Days, and 2 Weeks. Node1 was captured for 3 Hours, for 24 Hours except `e-sl-adapter-api`, and for 2 Weeks on amplia, hcm, and inv. Node1 7 Days was not captured. The range inventory is `runtime-manager/dashboard-traffic.md`.
