# Runtime Manager Servers

Reviewed in Runtime Manager on 22 Dec 2026. The organisation switcher shows Ericsson. Each environment was opened on Servers. Standalone servers have Dashboard and Settings. The PROD nodes belong to a server group and have Dashboard only.

On 22 Dec 2026 the Servers pages showed `Unknown` for applications on a Disconnected target. That is the live view while the agent is disconnected. The application status below is the last status Runtime Manager reported for that deployment, read on 22 Dec 2026 with `anypoint-cli-v4 runtime-mgr standalone-application list`.

Heap and CPU showed `No data to show` on every Disconnected target. UAT1 and UAT2 `mule-enterprise-4.4` were Running on 23 Dec 2026 and drew Heap and CPU charts.

Server Properties were opened on 23 Dec 2026. Custom Properties is empty on every opened target. Discovered Properties is off. `mule.key` and `mule.env` are absent from those pages. The organisation record is `runtime-manager/server-properties.md`.

Dashboard Applications tables were opened on 23 Dec 2026 for Name, Status, Mule Messages, Errors, and Response Time. The organisation record is `runtime-manager/dashboard-traffic.md`.

The PROD group Servers tab showed Port `N/A` and IP `N/A` while the nodes were Disconnected. The node addresses, OS, and Java below are the last values Runtime Manager stored for those nodes, read with `anypoint-cli-v4 runtime-mgr server describe` on 22 Dec 2026. The console Dashboard for each node showed the same name, status, Mule version, agent version, licence date, certificate date, and Java version.

## Targets

| Environment | Target | Id | Kind | Status | Mule | Agent | Java |
|---|---|---|---|---|---|---|---|
| UAT1 | `mule-enterprise-4.4` | `31101442` | Gateway | Running | 4.4.0-20230724 | 2.5.3 | 11 |
| UAT2 | `mule-enterprise-4.4` | `54626185` | Mule | Running | 4.4.0-20230724 | 2.5.3 | 11 |
| UAT2 | `mule-enterprise-4.9` | `52816192` | Gateway | Disconnected | 4.9.9 | 2.7.7 | 17 |
| SIT1 | `mule-enterprise-4.4` | `31114394` | Mule | Disconnected | 4.4.0-20230724 | 2.5.3 | 11 |
| SIT2 | `mule-enterprise-4.4` | `31114420` | Mule | Disconnected | 4.4.0-20230724 | 2.5.3 | 11 |
| DEV2 | `mule-enterprise-4.4` | `31114431` | Gateway | Disconnected | 4.4.0-20230724 | 2.5.3 | 11 |
| PREPROD | `mule-enterprise-4.4` | `31118117` | Gateway | Disconnected | 4.4.0-20230724 | 2.5.3 | 11 |
| PROD | `mule-enterprise-4.4` | `31593521` | server group | Disconnected | 4.4.0-20230724 | 2.5.3 | 11 |
| PROD | `mule-enterprise-4.4-node1` | `31589891` | Mule, in group `31593521` | Disconnected | 4.4.0-20230724 | 2.5.3 | 11 |
| PROD | `mule-enterprise-4.4-node2` | `31593367` | Mule, in group `31593521` | Disconnected | 4.4.0-20230724 | 2.5.3 | 11 |

UAT1, UAT2, SIT1, SIT2, DEV2, and PREPROD have no server group. PROD has one server group and no standalone server.

## Host detail

| Target | OS | VM | Licence | Certificate | Addresses |
|---|---|---|---|---|---|
| UAT1 `mule-enterprise-4.4` | Linux `3.10.0-862.el7.x86_64` amd64 | Eclipse Adoptium 11.0.20+8 | 18 Jan 2024 | 29 Aug 2025 | `10.85.13.22` (`ens32`), `10.85.119.186` (`ens33`) |
| UAT2 `mule-enterprise-4.4` | Linux `3.10.0-862.el7.x86_64` amd64 | Eclipse Adoptium 11.0.20+8 | 18 Jan 2027 | 9 Jan 2028 | `10.85.13.26` (`ens33`) |
| UAT2 `mule-enterprise-4.9` | Linux `3.10.0-862.el7.x86_64` amd64 | Eclipse Adoptium 17.0.17+10 | 18 Jan 2026 | 12 Nov 2027 | `10.85.13.26` (`ens33`) |
| SIT1 `mule-enterprise-4.4` | Linux `3.10.0-862.el7.x86_64` amd64 | Eclipse Adoptium 11.0.20+8 | 18 Jan 2027 | 29 Aug 2025 | `10.85.8.22` (`ens32`), `10.85.127.171` (`ens33`) |
| SIT2 `mule-enterprise-4.4` | Linux `3.10.0-862.el7.x86_64` amd64 | Eclipse Adoptium 11.0.20+8 | 18 Jan 2027 | 29 Aug 2025 | `10.85.13.18` (`ens192`), `192.168.122.1` (`virbr0`) |
| DEV2 `mule-enterprise-4.4` | Linux `3.10.0-862.el7.x86_64` amd64 | Eclipse Adoptium 11.0.20+8 | 18 Jan 2024 | 29 Aug 2025 | `10.85.8.57` (`ens32`) |
| PREPROD `mule-enterprise-4.4` | Linux `3.10.0-862.el7.x86_64` amd64 | Eclipse Adoptium 11.0.20+8 | 18 Jan 2024 | 29 Aug 2025 | `10.85.30.83` (`ens192`) |
| PROD `mule-enterprise-4.4-node1` | Linux `5.14.0-284.11.1.el9_2.x86_64` amd64 | Eclipse Adoptium 11.0.20+8 | 18 Jan 2027 | 15 Sep 2025 | `10.112.3.42` (`ens192`) |
| PROD `mule-enterprise-4.4-node2` | Linux `5.14.0-284.11.1.el9_2.x86_64` amd64 | Eclipse Adoptium 11.0.20+8 | 18 Jan 2027 | 15 Sep 2025 | `10.112.3.43` (`ens192`) |

The PROD server group page has no IP, OS, licence, or certificate field. Those values are on the two nodes.

UAT2 `mule-enterprise-4.4` and UAT2 `mule-enterprise-4.9` report the same address, `10.85.13.26` (`ens33`).

## Applications on each target

| Application | UAT1 | UAT2 4.4 | UAT2 4.9 | SIT1 | SIT2 | DEV2 | PREPROD | PROD group |
|---|---|---|---|---|---|---|---|---|
| `e-amplia-adapter-api` | Started | Started | not listed | Started | Started | Started | Started | Started |
| `e-fusion-hcm-proxy-api` | Started | Started | not listed | Started | Started | Started | Started | Started |
| `e-fusion-inv-proxy-api` | Started | Started | not listed | Started | Started | Started | Started | Started |
| `e-minerva-proxy-api` | Started | Started | not listed | Started | Started | Started | Started | Started |
| `e-pplsoft-inv-proxy-api` | Stopped | not listed | not listed | Stopped | Stopped | Stopped | Stopped | Stopped |
| `e-sl-adapter-api` | Started | Started | Deployment Failed | Started | Started | Started | Started | Started |
| `tstt-customer-management` | Started | Started | not listed | Started | not listed | not listed | not listed | not listed |
| `tstt-portability-management` | Started | Started | Stopped | Started | not listed | not listed | not listed | not listed |
| `tstt-service-management-security-services` | Started | Started | not listed | Started | not listed | not listed | not listed | not listed |

UAT2 `mule-enterprise-4.9` lists `e-sl-adapter-api` and `tstt-portability-management-api`. SIT1 lists all nine applications. SIT2, DEV2, PREPROD, and the PROD group list the six `e-*` applications.

On PROD, both `mule-enterprise-4.4-node1` and `mule-enterprise-4.4-node2` last reported the same status as the group row. `e-pplsoft-inv-proxy-api` last reported Stopped on both nodes. The other five PROD applications last reported Started on both nodes.

Reviewed again on 23 Dec 2026. The PROD Applications page and both node dashboards showed Status `Unknown` for those six applications. Mule Messages, Errors, and Response Time were 0. The group and both nodes were Disconnected. Heap and CPU on each node showed `No data to show`. A later capture of the group dashboard Applications tab showed `No data to show` for 3 Hours, 24 Hours, 7 Days, and 2 Weeks. That live view is recorded in `runtime-manager/prod-console.md` and `runtime-manager/dashboard-traffic.md`. It is backup for the point 7 traffic check on the nodes.

UAT2 `e-sl-adapter-api` on `mule-enterprise-4.9`, application `26783531`, last reported Deployment Failed. The stored message is `Failed to deploy artifact [e-sl-adapter-api]. IllegalSourceException: Extension 'HTTP' version 1.7.3 does not support Mule 4.6+ on Java 17. Supported Java versions are: [11, 1.8].`

DEV2 `e-fusion-inv-proxy-api` last reported Started. Its desired status is `UPDATED`.
