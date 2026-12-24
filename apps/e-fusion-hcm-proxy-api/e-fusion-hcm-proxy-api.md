# e-fusion-hcm-proxy-api

| Field | Value |
|---|---|
| Application | e-fusion-hcm-proxy-api |
| Role | PeopleSoft Employee HR facade over Oracle Fusion HCM |
| Mule runtime | 4.4 |
| Application version | 1.0.1 |
| Description | Mule application that keeps the PeopleSoft `EmployeeHR` SOAP operation `getEmployeeStatus` and answers it from Oracle Fusion Cloud HCM `publicWorkers`. It registers that listener with API Manager through API Autodiscovery. Conkord is recording it as part of the MuleSoft snapshot taken so the integration layer can be restored. |

## What it does

The application has one inbound contract and one backend call.

A caller posts the PeopleSoft Integration Broker operation `getEmployeeStatus` to `/PeopleSoftHRWS`. The flow reads `EMPLID`, looks that person up in Fusion `publicWorkers`, and returns a PeopleSoft `Employee_Res`. The service name, the message shape, and the path stay PeopleSoft. The worker data comes from Fusion.

The listener port is 18086 in `uat1-config.yaml` and 8086 in every other environment file. The path is `/PeopleSoftHRWS` in every file. There is no RAML or OpenAPI. The contract is that path, the DataWeave mapping, and `api/T_EMPLOYEE.1.wsdl`.

Oracle Fusion Cloud HCM holds the workers, assignments, and grades. Every environment file uses the pod `ekla.fa.ca2.oraclecloud.com` (`fa` is Fusion Applications, `ca2` is the Canada region). The REST resource is `publicWorkers` on catalog version `11.13.18.05`. `PersonNumber` is the worker's employee number. An assignment is one job row, and the grade sits on that assignment.

The listener properties are under `mule.peoplesoft_hr`. The Fusion client properties are under `peoplesoft`. Both names are configuration keys. The host in `peoplesoft.host` is the Fusion pod.

## Operation

| Flow | Port | Path | Caller payload | Backend |
|---|---|---|---|---|
| `api-main` and `getEmployeeStatus:\soapkit-config` | 18086 on UAT1, 8086 elsewhere | `/PeopleSoftHRWS` | SOAP `EmployeeHR.getEmployeeStatus` | Fusion HCM REST `publicWorkers` |

`api-main` is the HTTP listener and the SOAP router. `getEmployeeStatus:\soapkit-config` is the implementation APIkit calls for that operation. The listener host for an environment is in the environment-host table.

### Get employee status

PeopleSoft employee lookup answered from Fusion `publicWorkers`.

Example, using the UAT1 listener host: `http://maumuladm1.corp.tstt.local:18086/PeopleSoftHRWS`. Prod listens on all interfaces and publishes `http://maumulmgr1.corp.tstt.local:8086/PeopleSoftHRWS`. Substitute the listener host and port from the environment-host table.

APIkit SOAP exposes `getEmployeeStatus` on service `EmployeeHR`, port `T_EMPLOYEE_Port`. The SOAP action in the WSDL is `EmployeeHR.v1`.

The request element is `Employee_Req` / `T_EMPLOYEE_REQ`:

| Field | XSD | What the flow does |
|---|---|---|
| `EMPLID` | Employee ID, up to 11 characters | Stored as `employeeID` and sent as `PersonNumber` |
| `EMPL_RCD` | Employment record, integer of 3 digits | Left unread. The grade is taken from `assignments[0]` |

The flow then GETs Fusion over HTTPS with basic authentication. The URL it builds is:

`https://{peoplesoft.host}:{peoplesoft.port}/{peoplesoft.path}?q=PersonNumber={EMPLID}&expand=assignments`

With the values in every environment file, that is:

`https://ekla.fa.ca2.oraclecloud.com:443/hcmRestApi/resources/11.13.18.05/publicWorkers?q=PersonNumber={EMPLID}&expand=assignments`

The HTTP request also sets a query parameter `q` to `PersonNumber={EMPLID}`, so the call carries `q` twice. `expand=assignments` is only on the URL string. That expansion is what returns `assignments`, and the grade is read from there.

The request headers are `Content-Type: application/vnd.oracle.adf.resourceitem+json` and `REST-Framework-Version: 4`. The username is `mulesoftapp`. The password is the Blowfish property `peoplesoft.password`. The TLS trust store is `insecure="true"`, so the Fusion certificate is not checked.

The HTTP connection pool uses `maxConnections` `-1`, `connectionIdleTimeout` `30000` ms, and `responseBufferSize` `1024`. The request element does not set `responseTimeout`. It does not use `until-successful`. Each incoming request performs this GET.

The choice expression is `payload.items != []`:

- When that expression is true, `dwl/response-ok.dwl` runs. An empty list does not take this branch. A missing `items` field does, because the comparison with `[]` is true, and the transform then fails on `items[0]`.
- Otherwise `dwl/response-no-employee.dwl` runs. The listener still returns HTTP 200.

When `response-ok.dwl` runs it reads only `items[0]`. A Fusion payload with more than one worker still returns the first.

| SOAP field | Value |
|---|---|
| `T_SUCCESS_FLAG` | `Y` |
| `NAME` | `items[0].ListName`. The PeopleSoft XSD for `NAME` allows 50 characters and its pattern requires a comma. The mapping copies `ListName` with no length or pattern check. |
| `HR_STATUS` | The literal `A`. No Fusion status field is read. |
| `PAYGROUP` | `gradeCodes.{items[0].assignments[0].GradeCode[0]}` |

`T_EMPLOYEE_RES` is written with `class="R"`, the PeopleSoft rowset marker.

`GradeCode[0]` is the lookup key. On a list, that is the first entry. On a string, DataWeave returns the first character. The YAML keys are full codes (`CLM`, `JS1_35`, `SS2`). A key with no `gradeCodes` entry is written as the literal `GradeCode Not Mapped`. If `assignments` is missing or empty, `assignments[0]` fails the transform.

The PeopleSoft XSD defines `PAYGROUP` as 3 characters. The mapping writes the label from the table below, for example `Junior Staff` or `C-Level Management`. The response XML is built by DataWeave, and that label is the value the caller receives.

The grade table is the same in every environment file.

| Fusion `GradeCode` | Value written to `PAYGROUP` |
|---|---|
| `CLM` | C-Level Management |
| `EXE` | Executive Management |
| `XMP` | Exempt Management |
| `SMG` | Senior Management |
| `SEC` | Section Management |
| `SS1`, `SS2`, `SS3`, `SS4` | Senior Staff |
| `JS1`, `J1A`, `JS2`, `JS3`, `JS4`, `JS5`, `JS6`, `JS7`, `JS8`, `JS9` | Junior Staff |
| `JS1_35`, `JS1_40`, `J1A_35`, `J1A_40`, and the `_35` / `_40` pair for `JS2` through `JS9` | Junior Staff |
| `NEM` | Non Employee |

When `response-no-employee.dwl` runs, the same four fields go back as:

| SOAP field | Value |
|---|---|
| `T_SUCCESS_FLAG` | `N` |
| `NAME` | empty |
| `HR_STATUS` | empty |
| `PAYGROUP` | empty |

`getEmployeeStatus:\soapkit-config` has no error handler. A failed Fusion call, or a failed transform, is handled by the error response on the `api-main` listener. That response returns the error payload. The status is `attributes.additionalTransportData.statusCode`, or 500 when that value is absent. The body is not an `Employee_Res`.

`T_EMPLOYEE.1.wsdl` is the WSDL the router loads. Its soap address is `http://192.168.29.57:10050/PSIGW/PeopleSoftServiceListeningConnector`. APIkit replaces that at runtime with `http://{loadBalancer.hostname}:{port}`. `T_EMPLOYEE.1.remote.wsdl` points at `http://psmauhcm.tstt.co.tt:10400/PSIGW/PeopleSoftServiceListeningConnector` and is not loaded. Addresses inside the WSDL files are not the runtime addresses.

The WSDL declares an optional WS-Security username token on `getEmployeeStatus`. The flow does not check that token.

The flow logs the incoming payload and the SOAP response at DEBUG. `log4j2.xml` leaves `org.mule.runtime.core.internal.processor.LoggerMessageProcessor` at INFO. UAT1 and PROD raise that logger to DEBUG, so those two lines are written there. The application has no scheduler.

## Configuration

`global.xml` loads `config/${mule.env}-config.yaml` and decrypts it with `${mule.key}` (Blowfish). The files in the application are `local`, `dev2`, `sit1`, `sit2`, `uat1`, `uat2`, `preprod`, and `prod`. The listener, the published SOAP host, and the Fusion client below come from those YAML files. `mule.env` and `mule.key` are not inside the application.

### Environment hosts

The listener binds to `mule.peoplesoft_hr.http.host` and `mule.peoplesoft_hr.http.port`. `0.0.0.0` means all interfaces on that runtime. The SOAP address APIkit publishes uses `loadBalancer.hostname` and the same port.

| Environment | Listener host | Port | Published SOAP host |
|---|---|---|---|
| uat1 | `maumuladm1.corp.tstt.local` | 18086 | `maumuladm1.corp.tstt.local` |
| uat2 | `maumuladm2.corp.tstt.local` | 8086 | `maumuladm2.corp.tstt.local` |
| sit1 | `maumultst1.corp.tstt.local` | 8086 | `maumultst1.corp.tstt.local` |
| sit2 | `maumults2app.corp.tstt.local` | 8086 | `maumults2app.corp.tstt.local` |
| dev2 | `MUL-NDEV-APP` | 8086 | `MUL-NDEV-APP` |
| preprod | `0.0.0.0` | 8086 | `MUL-PPROD-APP` |
| prod | `0.0.0.0` | 8086 | `maumulmgr1.corp.tstt.local` |
| local | `localhost` | 8086 | `maumulmgr1.corp.tstt.local` |

A caller URL is `http://{listener host}:{port}/PeopleSoftHRWS`.

UAT1, from `uat1-config.yaml`: `http://maumuladm1.corp.tstt.local:18086/PeopleSoftHRWS`.

Prod listens on all interfaces. The SOAP address it publishes is `http://maumulmgr1.corp.tstt.local:8086/PeopleSoftHRWS`. `maumulmgr1.corp.tstt.local` is the prod Mule tier.

`dev2` sets the listener host to `MUL-NDEV-APP`, a computer name rather than a `corp.tstt.local` name. The same string is the dev2 listener host in the other UAT1 applications. The HTTP listener binds to that name, so the dev2 runtime has to resolve it to one of its own addresses.

Preprod listens on all interfaces and publishes `http://MUL-PPROD-APP:8086/PeopleSoftHRWS`.

### Backend

Every environment file calls the same Fusion resource with the same user. UAT, SIT, preprod, prod, and local do not point at different pods in this snapshot.

| Setting | Value in every environment file |
|---|---|
| Host | `ekla.fa.ca2.oraclecloud.com` |
| Port | `443` |
| Path | `hcmRestApi/resources/11.13.18.05/publicWorkers` |
| User | `mulesoftapp` |

The encrypted password is `![NQVmyY5zWKkYHAQs/7jL0g==]` on uat1, uat2, sit1, sit2, dev2, preprod, and local. Prod is `![6T2JcDhFQzM7Psqm4ioFDA==]`.

### API Manager

`global.xml` registers `api-main` with API Autodiscovery, `ignoreBasePath="true"`. The id is `secure::api.id` and it differs by environment. `local` uses the UAT1 id.

Reviewed in API Manager on 22 Dec 2026. Organisation `f944ce9c-dc41-445b-a40c-dba29b61dc68`. Each environment list shows this API with Runtime Mule 4, version v1, endpoint type Http, and Client Applications 0. Error Rate and Total Requests show No data. On the SIT1 list those two cells appear blank.

Every opened summary shows Type HTTP, Asset Version 2.0.0 (Latest), Implementation URI N/A, API Label `-`, API Version v1, API Status Unregistered, Consumer Endpoint N/A, and Mule Version 4.4.0. The banner says the API still has to be connected to the Mule application with Autodiscovery. Key Metrics only offers a link to the enhanced experience. Settings pages were not opened.

| Environment | Instance | Created | Policies | SLA tiers | Contracts | Alerts |
|---|---|---|---|---|---|---|
| UAT1 | `18996845` | 09-28-2023 11:30 | none | none | none | none |
| UAT2 | `19018973` | 10-05-2023 12:19 | `Rate limiting - SLA based` | none | none | none |
| SIT1 | `19018983` | 10-05-2023 12:21 | none | none | none | none |
| SIT2 | `19019025` | 10-08-2023 12:31 | none | none | none | none |
| DEV2 | `19018594` | 10-05-2023 11:58 | none | none | none | none |
| PREPROD | `19019034` | 10-06-2023 12:33 | none | none | none | none |
| PROD | `19004924` | 09-29-2023 10:00 | none | none | none | none |

UAT2 instance `19018973` has one instance policy, `Rate limiting - SLA based`, applied to all requests. The tooltip on the policy icon reads `QUALITY OF SERVICE`. No automated policies are applied. The policy row was not opened, so the version, the numeric limits, and any extra configuration are not recorded. It is the only instance policy on the page, so the execution order is that single policy. SLA tiers on the same instance are empty: `There are no SLA tiers for this instance`.

Contracts pages show `Api instance contracts (0)` and `Group contracts (0)`, with `There are no contracts for this instance`. No client application name or owner is recorded because no contract is listed. Alert pages show `No alerts available for this instance`.

Analytics of the last 90 days was not captured. The classic summary and the instance lists show no request counts. PROD Runtime Manager is Disconnected, so `No data` on the PROD list does not prove there is no traffic.

### Exchange

Reviewed in Exchange on 22 Dec 2026. This application is the HTTP API asset `e-fusion-hcm-proxy-api` in business group Ericsson (`f944ce9c-dc41-445b-a40c-dba29b61dc68`). Asset version `2.0.0` is Stable and Not Validated. API version is `v1 Private`. Christian Harris published it. Home documentation is empty. The three-dot menu shows Search for content and Delete versions. Download is absent, and the asset holds no RAML, OAS, or WSDL file. Manage versions lists one patch, `2.0.0` Stable, with the seven API Manager instances in the table above. The organisation Exchange record is `exchange/exchange.md`.

### Access Management

Reviewed in Access Management on 22 Dec 2026. Audit Logs were exported for business groups TSTT and Ericsson. The organisation record is `access-management/access-management.md`. The Ericsson export records the UAT2 create of `rate-limiting-sla-based` version `1.2.9` on instance `19018973`.

### Runtime Manager Servers

Reviewed in Runtime Manager Servers on 22 Dec 2026. The organisation record is `runtime-manager/servers.md`. This application is on `mule-enterprise-4.4` in UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD, and the PROD server group. It is not on UAT2 `mule-enterprise-4.9`.

### Runtime Manager server Properties

Reviewed in Runtime Manager server Properties on 23 Dec 2026. The organisation record is `runtime-manager/server-properties.md`. Custom Properties is empty on every opened target. Discovered Properties is off. `mule.key` and `mule.env` are absent from those pages. The `mule.key` value is delivered separately.

### Runtime Manager dashboard traffic

Reviewed in Runtime Manager dashboards on 23 Dec 2026. The organisation record is `runtime-manager/dashboard-traffic.md`. Captured UAT2 rows for this application showed Started and 0 / 0 / 0 on 3 Hours, 24 Hours, and 7 Days. Captured SIT2 and PREPROD rows showed Unknown and 0 / 0 / 0 on all four ranges. PROD node rows that were captured showed Unknown and 0 / 0 / 0. Those Disconnected zeros are backup for point 7. They are not proof that the node received no requests.

### Runtime Manager Alerts

Reviewed in Runtime Manager Alerts on 23 Dec 2026. The organisation record is `runtime-manager/alerts.md`. UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD, and PROD each show `You currently do not have any alerts.` There is no alert definition and no recipient. This list is separate from the API Manager instance alerts in the table above, and from the Alerts History tab on the application.

## Deployments

Reviewed in Runtime Manager on 10 Dec 2026. There is no `local` environment. Every deployed copy is the same archive: SHA-1 `8d6d3b66ba4327807aa8cf08cf1d50d3f0d8ebcb`. Runtime Manager names it `e-fusion-hcm-proxy-api.jar`. The file in this folder is `app_17285147_artifact.zip`, and that SHA-1 was checked against it. Runtime 4.4.0-20230724, agent 2.5.3, Java 11. The pom was built for 4.4.0-20230320. `log4j2.xml` writes `$MULE_HOME/logs/e-fusion-hcm-proxy-api.log` at 10 MB, 10 files. `exchange-docs/home.md` is empty.

`Unknown` on the 22 Dec 2026 Servers page means the target was Disconnected. The App status column is the last status Runtime Manager reported for that deployment.

| Environment | Application id | Target | Target status | App status | Last updated | Listener host from YAML |
|---|---|---|---|---|---|---|
| UAT1 | 17285147 | `mule-enterprise-4.4`, Gateway | Running | Started | 2023-10-06 | `maumuladm1.corp.tstt.local` |
| UAT2 | 26931318 | `mule-enterprise-4.4`, Mule | Running | Started | 2026-01-09 | `maumuladm2.corp.tstt.local` |
| DEV2 | 17646875 | `mule-enterprise-4.4`, Gateway | Disconnected | Started | 2023-10-06 | `MUL-NDEV-APP` |
| SIT1 | 17647535 | `mule-enterprise-4.4`, Mule | Disconnected | Started | 2023-10-06 | `maumultst1.corp.tstt.local` |
| SIT2 | 17664686 | `mule-enterprise-4.4`, Mule | Disconnected | Started | 2023-10-06 | `maumults2app.corp.tstt.local` |
| PREPROD | 17647234 | `mule-enterprise-4.4`, Gateway | Disconnected | Started | 2023-10-06 | `0.0.0.0` |
| PROD | 17555106 | `mule-enterprise-4.4`, server group | Disconnected | Started | 2023-10-09 | `0.0.0.0` |

UAT1 uptime on 10 Dec 2026 was 2 years 11 months 5 days. UAT2 uptime was 11 months 0 days 1 hour.

UAT2 also has a disconnected server `mule-enterprise-4.9` (Java 17). This application is not deployed on it.

PROD is a server group of two nodes, `mule-enterprise-4.4-node1` and `mule-enterprise-4.4-node2`. On 22 Dec 2026 both nodes were Disconnected. This application last reported Started on both nodes. That matches the architecture: prod Mule is two nodes behind `maumulmgr1.corp.tstt.local`.

Reviewed in Runtime Manager PROD on 23 Dec 2026. The organisation record is `runtime-manager/prod-console.md`. The Applications page and both node dashboards showed this application as `Unknown`. Date Modified was 2023-10-09 06:21:31. Captured node rows showed Mule Messages, Errors, and Response Time 0. A later group dashboard capture showed `No data to show`. That console view is backup for the point 7 traffic check on the nodes.

The server detail for every environment is in `runtime-manager/servers.md`.

UAT1 sets one application property. The value is the same ciphertext as `uat1-config.yaml`, so the running password is the YAML password.

| Property | UAT1 runtime value | `uat1-config.yaml` |
|---|---|---|
| `secure::peoplesoft.password` | `![NQVmyY5zWKkYHAQs/7jL0g==]` | `![NQVmyY5zWKkYHAQs/7jL0g==]` |

Application properties were empty on UAT2, DEV2, SIT1, SIT2, PREPROD, and PROD.

Reviewed in Runtime Manager Settings on 23 Dec 2026. Flow Monitoring is Disabled on UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD, and PROD, with the text `Do not store any metadata.` Alerts History on every deployment shows `There are no related alerts triggered.` UAT1 Logging adds DEBUG for `org.mule.runtime.core.internal.processor.LoggerMessageProcessor`. PROD Logging adds DEBUG for that same logger, `org.mule.service.http`, and `org.mule.extension.http`. Each saved Logging row has a close button. UAT2, DEV2, SIT1, SIT2, and PREPROD have no additional Logging categories. The Logging tab still shows the unused add-row, with level INFO and the placeholder `package.name`. A UAT1 restore has to set the LoggerMessageProcessor DEBUG category. A PROD restore has to set those three DEBUG categories.

## Restoring this application

There is no scheduler, no object store, and no keystore. The grade table is in the YAML. The UAT1 runtime property repeats the YAML password and does not change it.

1. Install Mule EE 4.4.0-20230724 on Java 11 and apply a current license.
2. Deploy `app_17285147_artifact.zip` as-is. Its SHA-1 is `8d6d3b66ba4327807aa8cf08cf1d50d3f0d8ebcb`, the same archive Runtime Manager lists as `e-fusion-hcm-proxy-api.jar` on UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD, and PROD. Do not unpack it and zip it again.
3. Set `mule.env` to the YAML prefix: `prod`, `uat1`, `uat2`, `sit1`, `sit2`, `preprod`, or `dev2`. The Anypoint name PREPROD is the value `preprod`. Set `mule.key` to the original Blowfish key.
4. On prod, deploy to the server group so `mule-enterprise-4.4-node1` and `mule-enterprise-4.4-node2` both run the jar. The listener binds `0.0.0.0`. Port 8086 must be free on both nodes. Point `maumulmgr1.corp.tstt.local` at those nodes. The published SOAP address is `http://maumulmgr1.corp.tstt.local:8086/PeopleSoftHRWS`.
5. On UAT1 the listener binds `maumuladm1.corp.tstt.local` on port 18086. UAT2 binds `maumuladm2`, SIT1 binds `maumultst1`, and SIT2 binds `maumults2app`, all on 8086. The app starts on that host only when the name resolves to an address on the runtime. On any other machine, set `mule.peoplesoft_hr.http.host` to `0.0.0.0` before starting.
6. On dev2 the listener host is `MUL-NDEV-APP`. On preprod the listener is `0.0.0.0` and the published host is `MUL-PPROD-APP`.
7. Open outbound HTTPS to `ekla.fa.ca2.oraclecloud.com` port 443.
8. API Autodiscovery registers `api-main` with the `api.id` in the API Manager table. The runtime has to reach Anypoint Platform for that id, or `api.id` has to be changed to an instance that exists.

| Item | Already recorded | Still required to start |
|---|---|---|
| Deployable | One archive. SHA-1 `8d6d3b66ba4327807aa8cf08cf1d50d3f0d8ebcb`. Version 1.0.1. `requiredProduct` is `MULE_EE`, `minMuleVersion` is 4.4.0. | `app_17285147_artifact.zip` in this folder. Deploy that file. Unpacking it and zipping it again changes the SHA-1. |
| `mule.env` | File prefix listed above. | `-M-Dmule.env=prod` on the runtime being restored. |
| `mule.key` | Not present in the application. Runtime Manager server Properties on 23 Dec 2026 do not list it. Encrypted `peoplesoft.password` is `![NQVmyY5zWKkYHAQs/7jL0g==]` on uat1, uat2, sit1, sit2, dev2, preprod, and local, and `![6T2JcDhFQzM7Psqm4ioFDA==]` on prod. UAT1 also sets that same non-prod ciphertext as a runtime property. | The original key, value delivered separately, or the clear Fusion password written back into the YAML. Without one of those, the `publicWorkers` call cannot authenticate. |
| Runtime | Mule EE 4.4.0-20230724, Java 11, agent 2.5.3. Pom target 4.4.0-20230320. | A current Mule EE license. Anypoint is required while API Autodiscovery stays in `global.xml`. |
| Entry path | Prod binds `0.0.0.0:8086` and publishes `http://maumulmgr1.corp.tstt.local:8086/PeopleSoftHRWS`. UAT1 is port 18086. | The load balancer, DNS, and firewall in front of that port. Outbound access to `ekla.fa.ca2.oraclecloud.com:443`. |

`mule.key` and a current license are required to start. If the Mule hosts are gone, the load balancer has to be pointed at the new nodes as well.

## Source files

Paths below are inside `app_17285147_artifact.zip`.

| File | Role |
|---|---|
| `global.xml` | Fusion HTTP client, secure-property config, API Autodiscovery |
| `main.xml` | Listener, SOAP router, `getEmployeeStatus` |
| `config/*-config.yaml` | One file per environment, including the grade table |
| `dwl/response-ok.dwl` | `items` comparison true |
| `dwl/response-no-employee.dwl` | `items` is `[]` |
| `api/T_EMPLOYEE.1.wsdl` | WSDL loaded by the SOAP router |
| `api/T_EMPLOYEE.1.remote.wsdl` | Packaged, not loaded |
| `api/Employee_Req.VERSION_1.xsd` | Request wrapper |
| `api/Employee_Req_Part.VERSION_1.xsd` | `EMPLID`, `EMPL_RCD` |
| `api/Employee_Res.VERSION_1.xsd` | Response wrapper |
| `api/Employee_Res_Part.VERSION_1.xsd` | `T_SUCCESS_FLAG`, `NAME`, `HR_STATUS`, `PAYGROUP` |
