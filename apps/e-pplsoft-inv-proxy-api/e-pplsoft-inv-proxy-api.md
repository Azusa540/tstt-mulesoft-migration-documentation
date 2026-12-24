# e-pplsoft-inv-proxy-api

| Field               | Value                                                                                                                                                                                                                                                                                                                                                    |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Application         | e-pplsoft-inv-proxy-api                                                                                                                                                                                                                                                                                                                                  |
| Role                | PeopleSoft CPE reservation pass-through for `reserveCPE`                                                                                                                                                                                                                                                                                                 |
| Mule runtime        | 4.4                                                                                                                                                                                                                                                                                                                                                      |
| Application version | 1.0.0                                                                                                                                                                                                                                                                                                                                                    |
| Description         | Mule application with two flows, `api-main` and `reserveCPE:\soapkit-config`. A caller posts the PeopleSoft operation `reserveCPE` to `/PeopleSoftInvReserveWS`. The flow forwards that SOAP envelope to PeopleSoft Inventory `T_RESERVE` and returns PeopleSoft's response. It registers the operation flow with API Manager through API Autodiscovery. |

## What it does

The application has one inbound call and one backend call.

A caller posts the PeopleSoft Integration Broker operation `reserveCPE` to `/PeopleSoftInvReserveWS`. The flow keeps the original SOAP envelope, POSTs that envelope to PeopleSoft Inventory, and returns the PeopleSoft body. CPE here is the equipment on the order: a type and a quantity. The service documentation in the WSDL is `CPE Reservation`.

The listener port is 18085 in every environment file. The path is `/PeopleSoftInvReserveWS` in every file. `main.xml` does not set `allowedMethods` on the listener. There is no RAML and no OpenAPI. The contract this application publishes is `api/T_RESERVE.1.wsdl`, loaded by APIkit SOAP.

`T_RESERVE.1.wsdl` is both the published contract and the shape of the call PeopleSoft receives. The flow does not map fields. The service is `reserveCPE`. The port is `T_RESERVE_Port`. The operation is `reserveCPE`, and the SOAP action is `reserveCPE.v1`. The target namespace is `http://xmlns.oracle.com/Enterprise/Tools/services/reserveCPE.1`. The address inside the WSDL is `http://192.168.29.60:10000/PSIGW/PeopleSoftServiceListeningConnector`. APIkit replaces the published address at runtime with `http://{loadBalancer.hostname}:{port}`. The POST to PeopleSoft uses `tstt.peoplesoft.hostname`, `tstt.peoplesoft.port`, and `tstt.peoplesoft.path`. That path is `PSIGW/PeopleSoftServiceListeningConnector/T_RESERVE`.

The listener properties are under `tstt.esb`. The PeopleSoft client properties are under `tstt.peoplesoft`. The host APIkit writes into the WSDL address is `loadBalancer.hostname`.

`api/T_ASSIGN.1.wsdl` is packaged in the application. The SOAP router does not load it. The operation `assignCPE` has no flow.

## Operation

The listener sets no read timeout. The PeopleSoft HTTP request sets no `responseTimeout`. The call is not wrapped in `until-successful`. Each incoming request performs one POST.

| Flow | Port | Path | Caller payload | Backend |
|---|---|---|---|---|
| `api-main` and `reserveCPE:\soapkit-config` | 18085 | `/PeopleSoftInvReserveWS` | SOAP `reserveCPE` | HTTP POST `PSIGW/PeopleSoftServiceListeningConnector/T_RESERVE` |

`api-main` is the HTTP listener and the SOAP router. `reserveCPE:\soapkit-config` is the implementation APIkit calls for that operation. The listener host for an environment is in the environment-host table. `global.xml` is connector configuration. It is not an entry point.

### Reserve CPE

Reservation of customer-premises equipment, answered by PeopleSoft Inventory `T_RESERVE`.

Example, using the UAT1 listener host: `http://maumuladm1.corp.tstt.local:18085/PeopleSoftInvReserveWS`. The same port and path apply in every environment. Substitute the listener host from the environment-host table. Prod and preprod listen on all interfaces and publish `http://maumulmgr1.corp.tstt.local:18085/PeopleSoftInvReserveWS`.

APIkit SOAP exposes `reserveCPE` on service `reserveCPE`, port `T_RESERVE_Port`. The SOAP action in the WSDL is `reserveCPE.v1`.

Before the router runs, `api-main` stores the listener payload in `originalPayload`. The PeopleSoft POST sends that variable as the body. The bytes PeopleSoft receives are the envelope the caller posted. A WS-Security header inside that envelope is forwarded with it. The HTTP request sets no `SOAPAction` header and no authentication of its own.

The request element is `reserveCPE_Req` / `reserveCPE_Req_Part` / `T_RESERVE_REQ`. The wrapper namespace is `http://xmlns.oracle.com/Enterprise/Tools/schemas/reserveCPE_Req.VERSION_1`. The part namespace is `http://dvpsfsnt.tstt.co.tt:10000/PeopleSoftServiceListeningConnector/reserveCPE_Req_Part.VERSION_1`. That namespace is the schema name. It is not the host the flow calls. The flow forwards these fields inside the original envelope.

| Field | XSD |
|---|---|
| `BUSINESS_UNIT` | 5 characters. Uppercase letters, digits, spaces, and punctuation |
| `T_ACTION_FLAG` | 1 character, same character set |
| `T_RESERVE_ARRAY` | Zero or more rows |
| `T_RESERVE_ARRAY` / `T_CPE_TYPE` | 32 characters, same character set |
| `T_RESERVE_ARRAY` / `T_CPE_TYPE_QTY` | Integer, 15 digits |

`T_RESERVE_REQ` and each `T_RESERVE_ARRAY` require the attribute `class="R"`, the PeopleSoft rowset marker. The flow does not add that attribute.

The PeopleSoft URL the request builds is:

`http://{tstt.peoplesoft.hostname}:{tstt.peoplesoft.port}/{tstt.peoplesoft.path}`

On UAT1 that is:

`http://mau-dvpsfsnt.corp.tstt.local:10500/PSIGW/PeopleSoftServiceListeningConnector/T_RESERVE`

On prod the host is `psmauhcm.corp.tstt.local`. The port and path are the same. The call is plain HTTP. The client sets no TLS context.

When PeopleSoft returns, the listener success response writes that payload as the body. The status is `attributes.additionalTransportData.statusCode`, or 200 when that value is absent. Response headers are `attributes.protocolHeaders`, or an empty map when that value is absent.

The response element is `reserveCPE_Res` / `reserveCPE_Res_Part` / `T_RESERVE_RES`. The part namespace is `http://xmlns.oracle.com/Enterprise/Tools/schemas/reserveCPE_Res_Part.VERSION_1`. The flow does not read these fields.

| Field | XSD |
|---|---|
| `T_SUCCESS_FLAG` | 1 character. Uppercase letters, digits, spaces, and punctuation |
| `T_RESERVE_ARRAY` | Zero or more rows, each with `class="R"` |
| `T_RESERVE_ARRAY` / `T_CPE_TYPE` | 32 characters |
| `T_RESERVE_ARRAY` / `T_CPE_TYPE_QTY` | Integer, 15 digits |

`reserveCPE:\soapkit-config` has no error handler. A failed PeopleSoft call is handled by the error response on the `api-main` listener. That response returns the error payload. The status is `attributes.additionalTransportData.statusCode`, or 500 when that value is absent. The body is not a `reserveCPE_Res` built by this application.

The WSDL declares a WS-Security username token on `reserveCPE`. The password on that token is optional. The flow does not check the token. A token in the caller's envelope reaches PeopleSoft because the original body is forwarded.

The flow logs the payload inside `reserveCPE:\soapkit-config` at DEBUG, with the text `Incoming request:`, and logs the PeopleSoft response at DEBUG, with the text `Response given to API consumer:`. The incoming log runs after the router, so it writes the payload APIkit passed into the flow. The POST body is `originalPayload`, saved before the router. `log4j2.xml` leaves `org.mule.runtime.core.internal.processor.LoggerMessageProcessor` at INFO. UAT1 and PROD raise that logger, `org.mule.service.http`, and `org.mule.extension.http` to DEBUG, so those DEBUG lines are written on UAT1 and PROD. DEV2, SIT1, SIT2, and PREPROD have no additional Logging categories. The application has no scheduler.

### Packaged assign contract

`T_ASSIGN.1.wsdl` describes `assignCPE`, SOAP action `assignCPE.v1`, service `assignCPE`, port `T_ASSIGN_Port`. The WSDL documentation is `CPE Assign`. Its soap address is the same `http://192.168.29.60:10000/PSIGW/PeopleSoftServiceListeningConnector` as the reserve WSDL. The SOAP router config names only `T_RESERVE.1.wsdl`.

The assign request is `T_ASSIGN_REQ`: `BUSINESS_UNIT` (5), `T_ACTION_FLAG` (1), `ORDER_NO` (10), `T_BRM_ACCT_NBR` (16), `T_FIRST_NAME` (40), `T_LAST_NAME` (40), and zero or more `T_ASSIGN_ARRAY` rows. Each row has `T_CPE_TYPE` (32), `T_SERIAL_NO` (32), `T_MAC_ADDRESS` (32), and `T_CPE_MODEL` (30). `T_ASSIGN_REQ` and each row require `class="R"`. The assign response sequence is `T_SUCCESS_FLAG`. `DESCR2000_TypeDef` is declared in `assignCPE_Res_Part.VERSION_1.xsd` and is not an element of `T_ASSIGN_RES`.

## Configuration

`global.xml` loads `config/${mule.env}-config.yaml` with `configuration-properties`. The values are plaintext. The file does not use a secure-properties config, and the YAML contains no `secure::` placeholders and no Blowfish ciphertext. The files in the application are `local`, `dev2`, `sit1`, `sit2`, `uat1`, `uat2`, `preprod`, and `prod`. `mule.env` is not inside the application. It is set on the runtime. `mule.key` is not used.

| Config in `global.xml` | What it is | Where `main.xml` uses it |
|---|---|---|
| `api-httpListenerConfig` | Inbound HTTP connection: host and port | `config-ref` on the listener |
| `soapkit-config` | APIkit SOAP: WSDL, service, port, published address | `config-ref` on the SOAP router |
| `HTTP_Request_configuration` | Outbound HTTP connection to PeopleSoft: host and port | `config-ref` on the POST |
| Configuration properties | Which YAML file to load | Every `${...}` value |
| API Autodiscovery | Registers the operation flow with API Manager | `flowRef="reserveCPE:\soapkit-config"` |

### api-httpListenerConfig

This is the socket the caller connects to. The path is not part of it. The path is `${tstt.esb.hostname.path}` on the listener element.

| Setting | Property | UAT1 value |
|---|---|---|
| Host | `tstt.esb.hostname.server` | `maumuladm1.corp.tstt.local` |
| Port | `tstt.esb.hostname.port` | `18085` |

`0.0.0.0` means all interfaces on that runtime. The listener has no TLS context and no authentication of its own. API Manager policies, if any, attach through Autodiscovery.

### soapkit-config

This is the contract the caller sees. `wsdlLocation` is `T_RESERVE.1.wsdl`. The service is `reserveCPE`. The port is `T_RESERVE_Port`. The address is `http://` plus `loadBalancer.hostname` plus `tstt.esb.hostname.port`. That address replaces the soap address inside the WSDL. It is not the listener bind address, and it is not the PeopleSoft URL.

### HTTP_Request_configuration

This is the PeopleSoft client. The POST path is `${tstt.peoplesoft.path}` on the request element. The connection sets the host and the port only.

| Setting | Property | Value in every environment file |
|---|---|---|
| Port | `tstt.peoplesoft.port` | `10500` |
| Path | `tstt.peoplesoft.path` | `PSIGW/PeopleSoftServiceListeningConnector/T_RESERVE` |

The host is `tstt.peoplesoft.hostname`. It differs by environment and is in the backend table.

### Environment hosts

The listener binds to `tstt.esb.hostname.server` and `tstt.esb.hostname.port`. `0.0.0.0` means all interfaces on that runtime. The SOAP address APIkit publishes uses `loadBalancer.hostname` and the same port.

| Environment | Listener host | Port | Published SOAP host |
|---|---|---|---|
| uat1 | `maumuladm1.corp.tstt.local` | 18085 | `maumuladm1.corp.tstt.local` |
| uat2 | `maumuladm2.corp.tstt.local` | 18085 | `maumuladm2.corp.tstt.local` |
| sit1 | `maumultst1.corp.tstt.local` | 18085 | `maumultst1.corp.tstt.local` |
| sit2 | `maumults2app.corp.tstt.local` | 18085 | `maumults2app.corp.tstt.local` |
| dev2 | `MUL-NDEV-APP` | 18085 | `maumulmgr1.corp.tstt.local` |
| preprod | `0.0.0.0` | 18085 | `maumulmgr1.corp.tstt.local` |
| prod | `0.0.0.0` | 18085 | `maumulmgr1.corp.tstt.local` |
| local | `localhost` | 18085 | `maumulmgr1.corp.tstt.local` |

A caller URL is `http://{listener host}:{port}/PeopleSoftInvReserveWS`.

`maumulmgr1.corp.tstt.local` is the prod Mule tier. Prod, preprod, dev2, and local publish `http://maumulmgr1.corp.tstt.local:18085/PeopleSoftInvReserveWS`. Prod and preprod listen on all interfaces. Dev2 listens on `MUL-NDEV-APP`. Local listens on `localhost`.

`dev2` sets the listener host to `MUL-NDEV-APP`, a computer name rather than a `corp.tstt.local` name. The same string is the dev2 listener host in the other UAT1 applications. The HTTP listener binds to that name, so the dev2 runtime has to resolve it to one of its own addresses.

### Backend

PeopleSoft is plain HTTP on port 10500. The path is `PSIGW/PeopleSoftServiceListeningConnector/T_RESERVE` in every environment file.

| Environments | PeopleSoft host |
|---|---|
| uat1, uat2, sit1, sit2, dev2, preprod, local | `mau-dvpsfsnt.corp.tstt.local` |
| prod | `psmauhcm.corp.tstt.local` |

`local-config.yaml` calls `mau-dvpsfsnt.corp.tstt.local`, the same host as the other non-prod files.

`dev2-config.yaml`, `sit1-config.yaml`, `sit2-config.yaml`, `uat2-config.yaml`, and `preprod-config.yaml` carry the comment `hostname cannot have "-" in name` on `tstt.peoplesoft.hostname`. The value on that line is `mau-dvpsfsnt.corp.tstt.local`.

The YAML files contain no username and no password.

### API Manager

`global.xml` registers `reserveCPE:\soapkit-config` with API Autodiscovery, `ignoreBasePath="true"`. The id is `api.id` and it differs by environment. `local` uses the UAT1 id.

Reviewed in API Manager on 22 Dec 2026. Organisation `f944ce9c-dc41-445b-a40c-dba29b61dc68`. Each environment list shows this API with Runtime Mule 4, version v1, and Client Applications 0. Error Rate and Total Requests show No data. On the SIT1 list those two cells appear blank. The DEV2 list shows endpoint type `http` in lowercase; the other lists show `Http`.

Every opened summary shows Type HTTP, Asset Version 2.0.0 (Latest), Implementation URI N/A, API Label `-`, API Version v1, API Status Unregistered, Consumer Endpoint N/A, and Mule Version 4.4.0. The banner says the API still has to be connected to the Mule application with Autodiscovery. Key Metrics only offers a link to the enhanced experience. Settings pages were not opened.

| Environment | Instance | Created | Policies | SLA tiers | Contracts | Alerts |
|---|---|---|---|---|---|---|
| UAT1 | `18996594` | 09-28-2023 09:45 | none | none | none | none |
| UAT2 | `19022313` | 10-06-2023 13:47 | none | none | none | none |
| SIT1 | `19022310` | 10-06-2023 13:46 | none | none | none | none |
| SIT2 | `19022312` | 10-08-2023 13:46 | none | none | none | none |
| DEV2 | `19022308` | 10-06-2023 15:44 | none | none | none | none |
| PREPROD | `19022309` | 10-06-2023 13:45 | none | none | none | none |
| PROD | `19004960` | 09-29-2023 10:12 | none | none | none | none |

UAT2 instance `19022313` exists in API Manager. Runtime Manager UAT2 has no deployment of this application. The instance is Unregistered, Implementation URI N/A, Consumer Endpoint N/A, and Client Applications 0.

Policy pages show no automated policies and no instance policies. SLA pages show `There are no SLA tiers for this instance`. Contracts pages show `Api instance contracts (0)` and `Group contracts (0)`, with `There are no contracts for this instance`. No client application name or owner is recorded because no contract is listed. Alert pages show `No alerts available for this instance`.

Analytics of the last 90 days was not captured. The classic summary and the instance lists show no request counts. PROD Runtime Manager is Disconnected, so `No data` on the PROD list does not prove there is no traffic.

### Exchange

Reviewed in Exchange on 22 Dec 2026. This application is the HTTP API asset `e-pplsoft-inv-proxy-api` in business group Ericsson (`f944ce9c-dc41-445b-a40c-dba29b61dc68`). Asset version `2.0.0` is Stable and Not Validated. API version is `v1 Private`. Christian Harris published it. Home documentation is empty. The three-dot menu shows Search for content and Delete versions. Download is absent, and the asset holds no RAML, OAS, or WSDL file. Manage versions lists one patch, `2.0.0` Stable, with the seven API Manager instances in the table above, including UAT2 `19022313`. The organisation Exchange record is `exchange/exchange.md`.

### Access Management

Reviewed in Access Management on 22 Dec 2026. Audit Logs were exported for business groups TSTT and Ericsson. The organisation record is `access-management/access-management.md`.

### Runtime Manager Servers

Reviewed in Runtime Manager Servers on 22 Dec 2026. The organisation record is `runtime-manager/servers.md`. This application is on `mule-enterprise-4.4` in UAT1, DEV2, SIT1, SIT2, PREPROD, and the PROD server group. It last reported Stopped on every one of those targets. UAT2 does not list it on `mule-enterprise-4.4` or on `mule-enterprise-4.9`.

### Runtime Manager server Properties

Reviewed in Runtime Manager server Properties on 23 Dec 2026. The organisation record is `runtime-manager/server-properties.md`. Custom Properties is empty on every opened target. Discovered Properties is off. `mule.env` is absent from those pages. This application does not use `mule.key`.

### Runtime Manager dashboard traffic

Reviewed in Runtime Manager dashboards on 23 Dec 2026. The organisation record is `runtime-manager/dashboard-traffic.md`. This application is not listed on UAT2. Captured SIT2 and PREPROD rows showed Unknown and 0 / 0 / 0 on all four ranges. PROD node2 rows showed Unknown and 0 / 0 / 0 on all four ranges. PROD node1 3 Hours and 24 Hours showed Unknown and 0 / 0 / 0. Those Disconnected zeros are backup for point 7. They are not proof that the node received no requests.

### Runtime Manager Alerts

Reviewed in Runtime Manager Alerts on 23 Dec 2026. The organisation record is `runtime-manager/alerts.md`. UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD, and PROD each show `You currently do not have any alerts.` There is no alert definition and no recipient. This list is separate from the API Manager instance alerts in the table above, and from the Alerts History tab on the application.

## Deployments

There is no `local` environment. Every opened copy is the same archive: SHA-1 `f54472515326770611eb7ae72879c134459b8fc6`. Runtime Manager names it `e-pplsoft-inv-proxy-api.jar`. The file in this folder is `app_17284851_artifact.zip`, and that SHA-1 was checked against it. Runtime 4.4.0-20230724, agent 2.5.3, Java 11. The pom was built for 4.4.0-20230320. Maven coordinates are `f944ce9c-dc41-445b-a40c-dba29b61dc68:e-pplsoft-inv-proxy-api:1.0.0`. `log4j2.xml` writes `$MULE_HOME/logs/e-pplsoft-inv-proxy-api.log` at 10 MB, 10 files. `exchange-docs/home.md` is empty.

`Unknown` on the 22 Dec 2026 Servers page means the target was Disconnected. The App status column is the last status Runtime Manager reported for that deployment. This application last reported Stopped in every environment where it is deployed.

| Environment | Application id | Target | Target status | App status | Last updated | Listener host from YAML |
|---|---|---|---|---|---|---|
| UAT1 | 17284851 | `mule-enterprise-4.4`, Gateway | Running | Stopped | 2023-10-06 | `maumuladm1.corp.tstt.local` |
| DEV2 | 17666397 | `mule-enterprise-4.4`, Gateway | Disconnected | Stopped | 2023-10-06 | `MUL-NDEV-APP` |
| SIT1 | 17666419 | `mule-enterprise-4.4`, Mule | Disconnected | Stopped | 2023-10-06 | `maumultst1.corp.tstt.local` |
| SIT2 | 17666444 | `mule-enterprise-4.4`, Mule | Disconnected | Stopped | 2023-10-06 | `maumults2app.corp.tstt.local` |
| PREPROD | 17666381 | `mule-enterprise-4.4`, Gateway | Disconnected | Stopped | 2023-10-06 | `0.0.0.0` |
| PROD | 17556198 | `mule-enterprise-4.4`, server group | Disconnected | Stopped | 2023-10-06 | `0.0.0.0` |

UAT2 has no deployment of this application. The UAT2 application list, sorted by name, shows `e-minerva-proxy-api` and then `e-sl-adapter-api`. This application is not between them. `uat2-config.yaml` is still in the archive. UAT2 also has a disconnected server `mule-enterprise-4.9` (Java 17, runtime 4.9.9). On the 11 Dec 2026 review the applications on `mule-enterprise-4.4` showed Started. This application is on neither target.

PROD is a server group of two nodes, `mule-enterprise-4.4-node1` and `mule-enterprise-4.4-node2`. On 22 Dec 2026 both nodes were Disconnected. This application last reported Stopped on both nodes. That matches the architecture: prod Mule is two nodes behind `maumulmgr1.corp.tstt.local`.

Reviewed in Runtime Manager PROD on 23 Dec 2026. The organisation record is `runtime-manager/prod-console.md`. The Applications page and both node dashboards showed this application as `Unknown`. Date Modified was 2023-10-06 14:00:41. Captured node rows showed Mule Messages, Errors, and Response Time 0. A later group dashboard capture showed `No data to show`. That console view is backup for the point 7 traffic check on the nodes.

The server detail for every environment is in `runtime-manager/servers.md`. The Flows page was not opened.

Application properties were empty on UAT1, DEV2, SIT1, SIT2, PREPROD, and PROD.

Reviewed in Runtime Manager Settings on 23 Dec 2026. Flow Monitoring is Disabled on UAT1, DEV2, SIT1, SIT2, PREPROD, and PROD, with the text `Do not store any metadata.` Alerts History on every deployment shows `There are no related alerts triggered.` UAT1 and PROD Logging add DEBUG for `org.mule.runtime.core.internal.processor.LoggerMessageProcessor`, `org.mule.service.http`, and `org.mule.extension.http`. Each saved Logging row has a close button. DEV2, SIT1, SIT2, and PREPROD have no additional Logging categories. The Logging tab still shows the unused add-row, with level INFO and the placeholder `package.name`. UAT2 has no deployment of this application. A UAT1 or PROD restore has to set those three DEBUG categories.

## Restoring this application

There is no scheduler, no object store, no keystore, and no encrypted property. Application properties were empty on every deployed environment.

1. Install Mule EE 4.4.0-20230724 on Java 11 and apply a current license. The pom was built for 4.4.0-20230320.
2. Deploy `app_17284851_artifact.zip` as-is. Its SHA-1 is `f54472515326770611eb7ae72879c134459b8fc6`, the same archive Runtime Manager lists as `e-pplsoft-inv-proxy-api.jar` on UAT1, DEV2, SIT1, SIT2, PREPROD, and PROD. Do not unpack it and zip it again. UAT2 has no deployment of this application. Every deployed copy last reported Stopped. The UAT1 gateway `mule-enterprise-4.4` is Running.
3. Set `mule.env` to the YAML prefix: `prod`, `uat1`, `uat2`, `sit1`, `sit2`, `preprod`, or `dev2`. The Anypoint name PREPROD is the value `preprod`. No `mule.key` is required. The properties are plaintext.
4. On prod, deploy to the server group so `mule-enterprise-4.4-node1` and `mule-enterprise-4.4-node2` both run the jar. The listener binds `0.0.0.0`. Port 18085 must be free on both nodes. Point `maumulmgr1.corp.tstt.local` at those nodes. The published SOAP address is `http://maumulmgr1.corp.tstt.local:18085/PeopleSoftInvReserveWS`. Prod calls PeopleSoft at `psmauhcm.corp.tstt.local:10500`.
5. On UAT1 the listener binds `maumuladm1.corp.tstt.local` on port 18085. SIT1 binds `maumultst1` and SIT2 binds `maumults2app`, both on 18085. The app starts on that host only when the name resolves to an address on the runtime. On any other machine, set `tstt.esb.hostname.server` to `0.0.0.0` before starting. Those environments call PeopleSoft at `mau-dvpsfsnt.corp.tstt.local:10500`. `uat2-config.yaml` binds `maumuladm2` on 18085. Runtime Manager UAT2 does not list this application.
6. On dev2 the listener host is `MUL-NDEV-APP`. On preprod the listener is `0.0.0.0`. Both publish `http://maumulmgr1.corp.tstt.local:18085/PeopleSoftInvReserveWS` and call `mau-dvpsfsnt.corp.tstt.local:10500`.
7. Open outbound HTTP to the PeopleSoft host for that environment, port 10500. Prod is `psmauhcm.corp.tstt.local`. Every other YAML file in this application is `mau-dvpsfsnt.corp.tstt.local`.
8. API Autodiscovery registers `reserveCPE:\soapkit-config` with the `api.id` in the API Manager table. The runtime has to reach Anypoint Platform for that id, or `api.id` has to be changed to an instance that exists.

| Item | Already recorded | Still required to start |
|---|---|---|
| Deployable | One archive. SHA-1 `f54472515326770611eb7ae72879c134459b8fc6`. Version 1.0.0. `requiredProduct` is `MULE_EE`, `minMuleVersion` is 4.4.0. Same jar on UAT1, DEV2, SIT1, SIT2, PREPROD, and PROD. Every deployed copy last reported Stopped. UAT2 has no deployment. | `app_17284851_artifact.zip` in this folder. Deploy that file. Unpacking it and zipping it again changes the SHA-1. |
| `mule.env` | File prefix listed above. | `-M-Dmule.env=prod` on the runtime being restored. |
| `mule.key` | Not used. `global.xml` loads the YAML with `configuration-properties`. `secureProperties` is empty. UAT1 and PROD set no runtime properties. | Nothing for this application. The PeopleSoft call carries no password from this app. |
| Runtime | Mule EE 4.4.0-20230724, Java 11, agent 2.5.3. Pom target 4.4.0-20230320. | A current Mule EE license. Anypoint is required while API Autodiscovery stays in `global.xml`. |
| Entry path | Prod is the server group `mule-enterprise-4.4-node1` and `mule-enterprise-4.4-node2`, both binding `0.0.0.0:18085`, and publishes `http://maumulmgr1.corp.tstt.local:18085/PeopleSoftInvReserveWS`. Preprod binds `0.0.0.0:18085`. UAT1 is `http://maumuladm1.corp.tstt.local:18085/PeopleSoftInvReserveWS`. | The load balancer, DNS, and firewall in front of port 18085. Outbound HTTP to PeopleSoft on port 10500. |

A current license is required to start. If the Mule hosts are gone, the load balancer has to be pointed at the new nodes as well.

## Source files

Paths below are inside `app_17284851_artifact.zip`.

| File | Role |
|---|---|
| `global.xml` | HTTP listener, APIkit SOAP config, PeopleSoft HTTP client, plain YAML properties, API Autodiscovery |
| `main.xml` | `api-main` and `reserveCPE:\soapkit-config`: listener, saved envelope, SOAP router, POST to `T_RESERVE` |
| `config/*-config.yaml` | One file per environment |
| `api/T_RESERVE.1.wsdl` | WSDL loaded by the SOAP router. Service `reserveCPE`, operation `reserveCPE` |
| `api/reserveCPE_Req.VERSION_1.xsd` | Request wrapper `reserveCPE_Req` |
| `api/reserveCPE_Req_Part.VERSION_1.xsd` | `BUSINESS_UNIT`, `T_ACTION_FLAG`, `T_CPE_TYPE`, `T_CPE_TYPE_QTY` |
| `api/reserveCPE_Res.VERSION_1.xsd` | Response wrapper `reserveCPE_Res` |
| `api/reserveCPE_Res_Part.VERSION_1.xsd` | `T_SUCCESS_FLAG`, `T_CPE_TYPE`, `T_CPE_TYPE_QTY` |
| `api/T_ASSIGN.1.wsdl` | Packaged, not loaded. Service `assignCPE`, operation `assignCPE` |
| `api/assignCPE_Req.VERSION_1.xsd` | Assign request wrapper, not loaded |
| `api/assignCPE_Req_Part.VERSION_1.xsd` | Order, account, name, serial, MAC, model. Not loaded |
| `api/assignCPE_Res.VERSION_1.xsd` | Assign response wrapper, not loaded |
| `api/assignCPE_Res_Part.VERSION_1.xsd` | `T_SUCCESS_FLAG`. Not loaded |
| `log4j2.xml` | Rolling file `$MULE_HOME/logs/e-pplsoft-inv-proxy-api.log`, 10 MB, 10 files |
