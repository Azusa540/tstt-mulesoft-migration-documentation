# Runtime Manager dashboard traffic

Reviewed in Runtime Manager on 23 Dec 2026. The organisation switcher shows Ericsson. Each opened dashboard was read on the Applications table: Name, Status, Mule Messages, Errors, and Response Time (ms). The ranges are 3 Hours, 24 Hours, 7 Days, and 2 Weeks.

This page is the browser capture for point 7. Solicitud point 7 asks for process, listener, connection, and log evidence on each PROD node. Mule server access was not provided, so those commands were not run. Hybrid Runtime Manager has no application log files in the console. The dashboard table is what the browser can still show.

The PROD console backup is `runtime-manager/prod-console.md`. The server inventory is `runtime-manager/servers.md`.

## How to read the table

On a Running target the applications show Started and Heap and CPU draw charts. A zero on that table means Runtime Manager recorded no Mule messages in that window.

On a Disconnected target the applications show Unknown, Heap and CPU show `No data to show`, and Mule Messages, Errors, and Response Time are 0. Those zeros record that telemetry is not arriving. They are backup for point 7. They are not proof that the node received no requests.

The PROD server group dashboard Applications tab showed `No data to show` for 3 Hours, 24 Hours, 7 Days, and 2 Weeks. An earlier 23 Dec 2026 capture of that same group dashboard listed the six `e-*` applications with Status Unknown and 0 / 0 / 0 for Last 3 Hours. Both views are recorded.

## UAT2 `mule-enterprise-4.4` (`54626185`), Running

UAT2 lists eight applications. `e-pplsoft-inv-proxy-api` is not on this target.

| Range | `e-sl-adapter-api` | Other listed applications |
|---|---|---|
| 3 Hours | Started, 0 / 0 / 0 | Started, 0 / 0 / 0 |
| 24 Hours | Started, 2 / 4 / 182 | Started, 0 / 0 / 0 |
| 7 Days | Started, 1 / 4 / 182 | amplia, hcm, inv, minerva, customer, and portability: Started, 0 / 0 / 0. `tstt-service-management-security-services` 7 Days was not in the captured crops |
| 2 Weeks | not captured | not captured |

On 24 Hours `e-sl-adapter-api` showed Mule Messages 2, Errors 4, and Response Time 182. On 7 Days it showed Mule Messages 1, Errors 4, and Response Time 182. On 3 Hours that row was 0 / 0 / 0. Heap and CPU drew charts for 22 Dec 2026 through 23 Dec 2026.

## UAT1 `mule-enterprise-4.4` (`31101442`), Running

| Range | Captured rows |
|---|---|
| 3 Hours | not captured |
| 24 Hours | not captured |
| 7 Days | `e-amplia-adapter-api`, `e-fusion-hcm-proxy-api`, `e-fusion-inv-proxy-api`, and the three `tstt-*` applications: Started, 0 / 0 / 0. `e-minerva-proxy-api`, `e-pplsoft-inv-proxy-api`, and `e-sl-adapter-api` were not in the captured crops |
| 2 Weeks | the three `tstt-*` applications: Started, 0 / 0 / 0. The `e-*` rows were not in the captured crop |

## Disconnected standalone targets

SIT2 `31114420` and PREPROD `31118117` list the six `e-*` applications. Every captured row on those two dashboards showed Status Unknown, Mule Messages 0, Errors 0, and Response Time 0 for 3 Hours, 24 Hours, 7 Days, and 2 Weeks. Heap and CPU showed `No data to show`. One SIT2 24 Hours crop still had Heap and CPU loading; the application table already showed 0.

SIT1 `31114394` lists all nine applications.

| Range | Captured rows |
|---|---|
| 3 Hours | all nine applications: Unknown, 0 / 0 / 0 |
| 24 Hours | `e-amplia-adapter-api`, `e-fusion-hcm-proxy-api`, `e-fusion-inv-proxy-api`, and the three `tstt-*` applications: Unknown, 0 / 0 / 0. `e-minerva-proxy-api`, `e-pplsoft-inv-proxy-api`, and `e-sl-adapter-api` 24 Hours were not in the captured crops. One amplia crop still had Heap and CPU loading |
| 7 Days | amplia, hcm, inv, pplsoft, sl, and the three `tstt-*` applications: Unknown, 0 / 0 / 0. `e-minerva-proxy-api` 7 Days was not in the captured crops |
| 2 Weeks | inv, minerva, pplsoft, and sl: Unknown, 0 / 0 / 0. amplia, hcm, and the three `tstt-*` applications 2 Weeks were not in the captured crops |

DEV2 dashboard `31114431` and UAT2 `mule-enterprise-4.9` dashboard `52816192` were not captured.

## PROD

The group dashboard is `https://anypoint.mulesoft.com/cloudhub/#/console/home/servers/serverGroup/31593521/dashboard`. Status is Disconnected. The Applications tab showed `No data to show` for 3 Hours, 24 Hours, 7 Days, and 2 Weeks.

Both nodes were Disconnected. Captured node rows showed Status Unknown, Mule Messages 0, Errors 0, and Response Time 0. Heap and CPU showed `No data to show`.

| Node | Id | Captured ranges |
|---|---|---|
| `mule-enterprise-4.4-node1` | `31589891` | 3 Hours: all six `e-*` applications Unknown, 0 / 0 / 0. 24 Hours: amplia, hcm, inv, minerva, and pplsoft Unknown, 0 / 0 / 0. `e-sl-adapter-api` 24 Hours was not in the captured crop. 7 Days: not captured. 2 Weeks: amplia, hcm, and inv Unknown, 0 / 0 / 0. minerva, pplsoft, and sl 2 Weeks were not in the captured crops |
| `mule-enterprise-4.4-node2` | `31593367` | 3 Hours, 24 Hours, 7 Days, and 2 Weeks: all six `e-*` applications Unknown, 0 / 0 / 0 |

The 29–30 Oct 2026 Camel cutover is the production traffic change. Point 7 evidence still comes from the two PROD nodes. This console table is the backup that Anypoint still displays while the group is Disconnected.

## Still not captured

- UAT1: 3 Hours, 24 Hours, 2 Weeks `e-*` applications, and 7 Days minerva / pplsoft / sl
- UAT2: 2 Weeks, and 7 Days `tstt-service-management-security-services`
- UAT2 4.9 Gateway dashboard
- DEV2 dashboard
- SIT1: 24 Hours minerva / pplsoft / sl; 7 Days minerva; 2 Weeks amplia / hcm and the three `tstt-*` applications
- PROD node1: 7 Days; 24 Hours sl; 2 Weeks minerva / pplsoft / sl
