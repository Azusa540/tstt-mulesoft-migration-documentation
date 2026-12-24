# e-minerva-proxy-api

| Field | Value |
|---|---|
| Application | e-minerva-proxy-api |
| Role | Customer device list in front of Minerva `md_dev.get_device_list` |
| Mule runtime | 4.4 |
| Application version | 1.0.0 |
| Description | Mule application with one flow, `minervaserviceFlow`. A caller requests `/minervadevice` with query parameter `customerID`. The flow logs into Minerva, calls `md_dev.get_device_list`, and returns that XML in the namespace `http://msv.tstt.co.tt/minervaService`. It registers that listener with API Manager through API Autodiscovery. Conkord is recording it as part of the MuleSoft snapshot taken so the integration layer can be restored. |

## What it does

The application has one inbound call and two backend calls.

A caller hits `/minervadevice?customerID={id}`. The flow logs into Minerva with `md_adm.login_with_session`, then asks Minerva data services for that customer's devices with `md_dev.get_device_list`. The login response is discarded. The device-list XML is rewritten into the namespace `http://msv.tstt.co.tt/minervaService` and returned as `application/xml`.

The listener port is 8083 in every environment file. The path is `/minervadevice` in every file. `main.xml` does not set `allowedMethods` on the listener, so the listener accepts every method. The body is logged and not read. There is no RAML, no OpenAPI, and no `api/` folder. There is no APIkit router. The contract is that path, the `customerID` query parameter, and the XSLT in `main.xml`.

Minerva is called over plain HTTP on port 7780. The path is `dataservices/cdk`. Both backend calls are GET. The stored-procedure text is sent as the `SP` argument. The login call appends that text to the path. The device-list call sends it as a query parameter.

The listener properties are under `tstt.esb`. The Minerva client properties are under `tstt.minerva`.

## Operation

The listener read timeout is 30 seconds. The Minerva HTTP client sets `connectionIdleTimeout` to 30 seconds. Neither Minerva request sets `responseTimeout`, and neither call is wrapped in `until-successful`. Each incoming request performs the login GET and then the device-list GET.

| Flow | Port | Path | Caller input | Backend |
|---|---|---|---|---|
| `minervaserviceFlow` | 8083 | `/minervadevice` | Query parameter `customerID` | Minerva `dataservices/cdk`: `md_adm.login_with_session`, then `md_dev.get_device_list` |

The listener host for an environment is in the environment-host table. `global.xml` is connector configuration. It is not an entry point.

### Device list

Device list for one customer, answered by Minerva `md_dev.get_device_list`.

Example, using the UAT1 listener host: `http://maumuladm1.corp.tstt.local:8083/minervadevice?customerID=12345`. The same port and path apply in every environment. Substitute the listener host from the environment-host table.

The flow builds the device-list call before it calls Minerva:

```
md_dev.get_device_list('7','2','{customerID}','Y','1','100',?,?,?int status)
```

`{customerID}` is `attributes.queryParams.customerID`, cast with `as String`. A missing value fails on that cast, and the Minerva calls do not run.

The login request uses `HTTP_Request_configuration1`. The path is built in the request:

`/dataservices/cdk?SP=md_adm.login_with_session('{username}','{password}','7',?int status)`

`tstt.minerva.login.path` supplies `/dataservices/cdk?SP=md_adm.login_with_session`. The username, the password, and the literal `7` are concatenated after it. The username in every environment file is `emamule`. The password is read with `Mule::p('secure::tstt.minerva.login.password')`, so the decrypted value is placed in the query string. The login response is not read. The next request replaces the payload. Headers and cookies from the login response are not copied onto the device-list request.

The device-list request uses the same HTTP configuration. Its path is `dataservices/cdk`, with no leading slash. The query parameter `SP` is the call string stored in `vars.customMap`.

When the device-list call returns, an XSLT 1.0 stylesheet writes every element in the namespace `http://msv.tstt.co.tt/minervaService` and omits the XML declaration. The transform output type is `application/xml`.

The listener success response sets `Content-Type` to `application/xml`. It does not set a status code. The HTTP status is 200.

The flow has no error handler. The listener has no error response. A failed Minerva call, a timeout, or a failed transform is the runtime's default error.

The flow logs the customer id at INFO. It logs the incoming payload, the Minerva device-list XML, and the XML given back to the caller at DEBUG. `log4j2.xml` leaves `org.mule.runtime.core.internal.processor.LoggerMessageProcessor` at INFO. UAT1 and PROD raise that logger, `org.mule.extension.http`, and `org.mule.service.http` to DEBUG, so those DEBUG lines are written on UAT1 and PROD. The other environments have no additional Logging categories. The application has no scheduler.

## Configuration

`global.xml` holds the connector configs. The flow in `main.xml` does not repeat the host or the Minerva address. It points at these configs with `config-ref`. `Secure_Properties_Config` loads `config/${mule.env}-config.yaml` and decrypts it with `${mule.key}` (Blowfish). A property written as `${secure::...}` is read from that file after decryption. The files in the application are `local`, `dev2`, `sit1`, `sit2`, `uat1`, `uat2`, `preprod`, and `prod`. `mule.env` and `mule.key` are not inside the application. They are set on the runtime.

| Config in `global.xml` | What it is | Where `main.xml` uses it |
|---|---|---|
| `HTTP_Listener_config` | Inbound HTTP connection: host, port, idle timeout, read timeout | `config-ref` on the listener |
| `HTTP_Request_configuration1` | Outbound HTTP connection to Minerva: host, port, idle timeout, pool | `config-ref` on both GET requests |
| `XML_Config` | XSLT module config, with no extra settings | `config-ref` on the transform |
| `Secure_Properties_Config` | Which YAML file to load, and the Blowfish key | Every `${secure::...}` value |
| API Autodiscovery | Registers the flow with API Manager | `flowRef="minervaserviceFlow"` |

### HTTP_Listener_config

This is the socket the caller connects to. The path is not part of it. The path is `${secure::tstt.esb.hostname.minerva.path}` on the listener element.

| Setting | Property | UAT1 value |
|---|---|---|
| Host | `secure::tstt.esb.hostname.server` | `maumuladm1.corp.tstt.local` |
| Port | `secure::tstt.esb.port` | `8083` |
| Connection idle timeout | Written on the connection | `30000` ms |
| Read timeout | `secure::tstt.esb.timeout` | `30000` ms |

`0.0.0.0` means all interfaces on that runtime. The listener has no TLS context and no authentication of its own. API Manager policies, if any, attach through Autodiscovery.

### HTTP_Request_configuration1

This is the Minerva client. Both GET requests share it. The login path and the device-list path are set on the request elements, not on this connection.

| Setting | Property | Value in every environment file |
|---|---|---|
| Port | `secure::tstt.minerva.port` | `7780` |
| Connection idle timeout | `secure::tstt.minerva.timeout` | `30000` ms. The YAML key is named `timeout`. It is wired to `connectionIdleTimeout`. |
| Max connections | `secure::tstt.minerva.maxConnections` | `-1` |
| Response buffer size | `secure::tstt.minerva.bufferSize` | `1024` |
| Device-list path | `secure::tstt.minerva.path` | `dataservices/cdk` |
| Login path prefix | `secure::tstt.minerva.login.path` | `/dataservices/cdk?SP=md_adm.login_with_session` |
| Username | `secure::tstt.minerva.login.username` | `emamule` |
| Password | `secure::tstt.minerva.login.password` | Blowfish ciphertext in the YAML |

The host is `secure::tstt.minerva.hostname.server`. It differs by environment and is in the backend table.

### Environment hosts

The listener binds to `tstt.esb.hostname.server` and `tstt.esb.port`. `0.0.0.0` means all interfaces on that runtime. This application does not publish a separate hostname. The caller URL is the host that can reach that bind address.

| Environment | Listener host | Port |
|---|---|---|
| uat1 | `maumuladm1.corp.tstt.local` | 8083 |
| uat2 | `maumuladm2.corp.tstt.local` | 8083 |
| sit1 | `maumultst1.corp.tstt.local` | 8083 |
| sit2 | `maumults2app.corp.tstt.local` | 8083 |
| dev2 | `MUL-NDEV-APP` | 8083 |
| preprod | `0.0.0.0` | 8083 |
| prod | `0.0.0.0` | 8083 |
| local | `localhost` | 8083 |

A caller URL is `http://{listener host}:{port}/minervadevice?customerID={id}`.

Prod listens on all interfaces on port 8083. The YAML does not name a load-balancer host.

`dev2` sets the listener host to `MUL-NDEV-APP`, a computer name rather than a `corp.tstt.local` name. The same string is the dev2 listener host in the other UAT1 applications. The HTTP listener binds to that name, so the dev2 runtime has to resolve it to one of its own addresses.

### Backend

The username is `emamule` in every environment file. Minerva is plain HTTP on port 7780. The lab comment in the YAML is `Minerva_Lab.corp.tstt.local`. The prod comment is `Minerva_Prod.corp.tstt.local`. The flow calls the IP, not the name.

| Environments | Minerva host | YAML comment |
|---|---|---|
| uat1, uat2, sit1, sit2, dev2, preprod | `10.90.14.114` | `Minerva_Lab.corp.tstt.local` |
| prod, local | `10.90.14.101` | `Minerva_Prod.corp.tstt.local` |

`local-config.yaml` calls the production Minerva host. It does not call the lab host.

The encrypted password is `![JfiRsV+Rz1c=]` on uat1, uat2, sit1, sit2, dev2, preprod, and local. Prod is `![NzcM1IFwu1E=]`. Local uses the non-prod ciphertext and the production host.

### API Manager

`global.xml` registers `minervaserviceFlow` with API Autodiscovery, `ignoreBasePath="true"`. The id is `secure::api.id` and it differs by environment. `local` uses the UAT1 id.

Reviewed in API Manager on 22 Dec 2026. Organisation `f944ce9c-dc41-445b-a40c-dba29b61dc68`. Each environment list shows this API with Runtime Mule 4, version v1, endpoint type Http, and Client Applications 0. Error Rate and Total Requests show No data. On the SIT1 list those two cells appear blank.

Every opened summary shows Type HTTP, Asset Version 2.0.0 (Latest), Implementation URI N/A, API Label `-`, API Version v1, API Status Unregistered, Consumer Endpoint N/A, and Mule Version 4.4.0. The banner says the API still has to be connected to the Mule application with Autodiscovery. Key Metrics only offers a link to the enhanced experience. Settings pages were not opened.

| Environment | Instance | Created | Policies | SLA tiers | Contracts | Alerts |
|---|---|---|---|---|---|---|
| UAT1 | `19002912` | 09-28-2023 14:57 | none | none | none | none |
| UAT2 | `19018978` | 10-06-2023 12:20 | none | none | none | none |
| SIT1 | `19019008` | 10-05-2023 12:27 | none | none | none | none |
| SIT2 | `19019033` | 10-08-2023 12:32 | none | none | none | none |
| DEV2 | `19018968` | 10-05-2023 12:18 | none | none | none | none |
| PREPROD | `19019042` | 10-06-2023 12:54 | none | none | none | none |
| PROD | `19004945` | 09-29-2023 10:05 | none | none | none | none |

Policy pages show no automated policies and no instance policies. SLA pages show `There are no SLA tiers for this instance`. Contracts pages show `Api instance contracts (0)` and `Group contracts (0)`, with `There are no contracts for this instance`. No client application name or owner is recorded because no contract is listed. Alert pages show `No alerts available for this instance`.

Analytics of the last 90 days was not captured. The classic summary and the instance lists show no request counts. PROD Runtime Manager is Disconnected, so `No data` on the PROD list does not prove there is no traffic.

### Exchange

Reviewed in Exchange on 22 Dec 2026. This application is the HTTP API asset `e-minerva-proxy-api` in business group Ericsson (`f944ce9c-dc41-445b-a40c-dba29b61dc68`). Asset version `2.0.0` is Stable and Not Validated. API version is `v1 Private`. Christian Harris published it. Home documentation is empty. The three-dot menu shows Search for content and Delete versions. Download is absent, and the asset holds no RAML, OAS, or WSDL file. Manage versions lists one patch, `2.0.0` Stable, with the seven API Manager instances in the table above. The organisation Exchange record is `exchange/exchange.md`.

### Access Management

Reviewed in Access Management on 22 Dec 2026. Audit Logs were exported for business groups TSTT and Ericsson. The organisation record is `access-management/access-management.md`.

### Runtime Manager Servers

Reviewed in Runtime Manager Servers on 22 Dec 2026. The organisation record is `runtime-manager/servers.md`. This application is on `mule-enterprise-4.4` in UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD, and the PROD server group. It is not on UAT2 `mule-enterprise-4.9`.

### Runtime Manager server Properties

Reviewed in Runtime Manager server Properties on 23 Dec 2026. The organisation record is `runtime-manager/server-properties.md`. Custom Properties is empty on every opened target. Discovered Properties is off. `mule.key` and `mule.env` are absent from those pages. The `mule.key` value is delivered separately.

### Runtime Manager dashboard traffic

Reviewed in Runtime Manager dashboards on 23 Dec 2026. The organisation record is `runtime-manager/dashboard-traffic.md`. Captured UAT2 rows for this application showed Started and 0 / 0 / 0 on 3 Hours, 24 Hours, and 7 Days. Captured SIT2 and PREPROD rows showed Unknown and 0 / 0 / 0 on all four ranges. PROD node2 rows showed Unknown and 0 / 0 / 0 on all four ranges. PROD node1 3 Hours and 24 Hours showed Unknown and 0 / 0 / 0. Those Disconnected zeros are backup for point 7. They are not proof that the node received no requests.

### Runtime Manager Alerts

Reviewed in Runtime Manager Alerts on 23 Dec 2026. The organisation record is `runtime-manager/alerts.md`. UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD, and PROD each show `You currently do not have any alerts.` There is no alert definition and no recipient. This list is separate from the API Manager instance alerts in the table above, and from the Alerts History tab on the application.

## Deployments

There is no `local` environment. Every deployed copy is the same archive: SHA-1 `26c4fc6778207cd2455e9dbf5d0a6e2e7ffdbefa`. Runtime Manager names it `e-minerva-proxy-api.jar`. The file in this folder is `app_17284828_artifact.zip`, and that SHA-1 was checked against it. Runtime 4.4.0-20230724, agent 2.5.3, Java 11. The pom was built for 4.4.0-20230320. Maven coordinates are `f944ce9c-dc41-445b-a40c-dba29b61dc68:e-minerva-proxy-api:1.0.0`. `log4j2.xml` writes `$MULE_HOME/logs/e-minerva-proxy-api.log` at 10 MB, 10 files.

`Unknown` on the 22 Dec 2026 Servers page means the target was Disconnected. The App status column is the last status Runtime Manager reported for that deployment.

| Environment | Application id | Target | Target status | App status | Last updated | Listener host from YAML |
|---|---|---|---|---|---|---|
| UAT1 | 17284828 | `mule-enterprise-4.4`, Gateway | Running | Started | 2023-10-06 | `maumuladm1.corp.tstt.local` |
| UAT2 | 26931337 | `mule-enterprise-4.4`, Mule | Running | Started | 2026-01-09 | `maumuladm2.corp.tstt.local` |
| DEV2 | 17647078 | `mule-enterprise-4.4`, Gateway | Disconnected | Started | 2023-10-06 | `MUL-NDEV-APP` |
| SIT1 | 17647558 | `mule-enterprise-4.4`, Mule | Disconnected | Started | 2023-10-06 | `maumultst1.corp.tstt.local` |
| SIT2 | 17647353 | `mule-enterprise-4.4`, Mule | Disconnected | Started | 2023-10-06 | `maumults2app.corp.tstt.local` |
| PREPROD | 17647277 | `mule-enterprise-4.4`, Gateway | Disconnected | Started | 2023-10-06 | `0.0.0.0` |
| PROD | 17556178 | `mule-enterprise-4.4`, server group | Disconnected | Started | 2023-10-09 | `0.0.0.0` |

The server detail for every environment is in `runtime-manager/servers.md`.

The UAT2 application list also shows other applications on `mule-enterprise-4.9` (runtime 4.9.9). This application is deployed only on `mule-enterprise-4.4`.

PROD is a server group of two nodes, `mule-enterprise-4.4-node1` and `mule-enterprise-4.4-node2`. On 22 Dec 2026 both nodes were Disconnected. This application last reported Started on both nodes.

Reviewed in Runtime Manager PROD on 23 Dec 2026. The organisation record is `runtime-manager/prod-console.md`. The Applications page and both node dashboards showed this application as `Unknown`. Date Modified was 2023-10-09 06:23:23. Captured node rows showed Mule Messages, Errors, and Response Time 0. A later group dashboard capture showed `No data to show`. That console view is backup for the point 7 traffic check on the nodes.

Application properties were empty on UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD, and PROD.

Reviewed in Runtime Manager Settings on 23 Dec 2026. Flow Monitoring is Disabled on UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD, and PROD, with the text `Do not store any metadata.` Alerts History on every deployment shows `There are no related alerts triggered.` UAT1 and PROD Logging add DEBUG for `org.mule.runtime.core.internal.processor.LoggerMessageProcessor`, `org.mule.service.http`, and `org.mule.extension.http`. Each saved Logging row has a close button. UAT2, DEV2, SIT1, SIT2, and PREPROD have no additional Logging categories. The Logging tab still shows the unused add-row, with level INFO and the placeholder `package.name`. A UAT1 or PROD restore has to set those three DEBUG categories.

## Restoring this application

There is no scheduler, no object store, and no keystore. Application properties were empty on every environment.

1. Install Mule EE 4.4.0-20230724 on Java 11 and apply a current license. The pom was built for 4.4.0-20230320.
2. Deploy `app_17284828_artifact.zip` as-is. Its SHA-1 is `26c4fc6778207cd2455e9dbf5d0a6e2e7ffdbefa`, the same archive Runtime Manager lists as `e-minerva-proxy-api.jar` on UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD, and PROD. Do not unpack it and zip it again.
3. Set `mule.env` to the YAML prefix: `prod`, `uat1`, `uat2`, `sit1`, `sit2`, `preprod`, or `dev2`. The Anypoint name PREPROD is the value `preprod`. Set `mule.key` to the original Blowfish key.
4. On prod, deploy to the server group so `mule-enterprise-4.4-node1` and `mule-enterprise-4.4-node2` both run the jar. The listener binds `0.0.0.0`. Port 8083 must be free on both nodes. The YAML does not name a load-balancer host. Prod calls Minerva at `10.90.14.101:7780` and uses the ciphertext `![NzcM1IFwu1E=]`.
5. On UAT1 the listener binds `maumuladm1.corp.tstt.local` on port 8083. UAT2 binds `maumuladm2`, SIT1 binds `maumultst1`, and SIT2 binds `maumults2app`, all on 8083. The app starts on that host only when the name resolves to an address on the runtime. On any other machine, set `tstt.esb.hostname.server` to `0.0.0.0` before starting. Those environments call Minerva at `10.90.14.114:7780`.
6. On dev2 the listener host is `MUL-NDEV-APP`. On preprod the listener is `0.0.0.0`. Both call the lab host `10.90.14.114`.
7. Open outbound HTTP to the Minerva host for that environment, port 7780. Lab is `10.90.14.114`. Prod and the `local` YAML are `10.90.14.101`.
8. API Autodiscovery registers `minervaserviceFlow` with the `api.id` in the API Manager table. The runtime has to reach Anypoint Platform for that id, or `api.id` has to be changed to an instance that exists.

| Item | Already recorded | Still required to start |
|---|---|---|
| Deployable | One archive. SHA-1 `26c4fc6778207cd2455e9dbf5d0a6e2e7ffdbefa`. Version 1.0.0. `requiredProduct` is `MULE_EE`, `minMuleVersion` is 4.4.0. Same jar on UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD, and PROD. | `app_17284828_artifact.zip` in this folder. Deploy that file. Unpacking it and zipping it again changes the SHA-1. |
| `mule.env` | File prefix listed above. | `-M-Dmule.env=prod` on the runtime being restored. |
| `mule.key` | Not present in the application. Runtime Manager server Properties on 23 Dec 2026 do not list it. YAML ciphertext is `![JfiRsV+Rz1c=]` on the non-prod files and `![NzcM1IFwu1E=]` on prod. UAT1 sets no runtime password property. | The original key, value delivered separately. The login GET places the decrypted password in the query string. |
| Runtime | Mule EE 4.4.0-20230724, Java 11, agent 2.5.3. Pom target 4.4.0-20230320. | A current Mule EE license. Anypoint is required while API Autodiscovery stays in `global.xml`. |
| Entry path | Prod is the server group `mule-enterprise-4.4-node1` and `mule-enterprise-4.4-node2`, both binding `0.0.0.0:8083`. Preprod binds `0.0.0.0:8083`. UAT1 is `http://maumuladm1.corp.tstt.local:8083/minervadevice`. | The load balancer, DNS, and firewall in front of port 8083. Outbound HTTP to Minerva on port 7780. |

`mule.key` and a current license are required to start. If the Mule hosts are gone, the load balancer has to be pointed at the new nodes as well.

## Source files

Paths below are inside `app_17284828_artifact.zip`.

| File | Role |
|---|---|
| `global.xml` | HTTP listener, Minerva HTTP client, XSLT config, secure-property config, API Autodiscovery |
| `main.xml` | `minervaserviceFlow`: listener, login GET, device-list GET, namespace XSLT |
| `config/*-config.yaml` | One file per environment |
| `log4j2.xml` | Rolling file `$MULE_HOME/logs/e-minerva-proxy-api.log`, 10 MB, 10 files |
