# e-fusion-inv-proxy-api

| Field | Value |
|---|---|
| Application | e-fusion-inv-proxy-api |
| Role | JSON availability check in front of Oracle Integration `AVAILONHAND_SINGLEBU` |
| Mule runtime | 4.4 |
| Application version | 1.0.0 |
| Description | Mule application with one flow, `tstt-resourcemanagmentadapterFlow`. A caller posts JSON to `/TSTT/resource/resourceAvailability/get`. The flow turns that JSON into the SOAP operation `QueryOnHandSingleBUService` and returns JSON. It registers that listener with API Manager through API Autodiscovery. Conkord is recording it as part of the MuleSoft snapshot taken so the integration layer can be restored. |

## What it does

The application has one inbound call and one backend call.

A caller posts JSON `availabilityCheck_request` to `/TSTT/resource/resourceAvailability/get`. The flow maps that body to `QueryOnHandSingleBURequest`, calls Oracle Integration Cloud, and maps `QueryOnHandSingleBUResponse` back to JSON `availabilityCheck_response`.

The listener port is 8515 in every environment file. The path is `/TSTT/resource/resourceAvailability/get` in every file. The HTTP method is not in the YAML. `main.xml` sets `allowedMethods="POST"` on the listener. There is no RAML, no OpenAPI, and no `api/` folder. There is no APIkit router. The contract is that path, the three DataWeave files, and the outbound WSDL `oracleFusion.wsdl`.

`oracleFusion.wsdl` is the contract Mule consumes. It is not a service this application publishes. The WSDL service is `QueryOnHandSingleBU`. The port is `QueryOnHandSingleBUServicePort_EricssonOnHand_REQUEST_pt`. The operation is `QueryOnHandSingleBUService`, and the SOAP action is the same string. The integration path in every environment file is `AVAILONHAND_SINGLEBU` version `1.0`. The flow name `tstt-resourcemanagmentadapterFlow` is the name in the XML. The address inside the WSDL is the production integration URL. At runtime `fusion.path` replaces it.

The caller JSON uses `CPE` for the equipment on the order: a type and a quantity. The SOAP element names (`T_RESERVE_REQ`, `T_ACTION_FLAG`, `T_CPE_TYPE`) are the Oracle Integration schema `http://xmlns.oracle.com/tstt/schema/QueryOnHandSingleBU`.

The listener properties are under `mule` and `availability`. The Oracle client properties are under `fusion`.

## Operation

Timeout on the listener and on the SOAP call is 30 seconds. The SOAP call is not wrapped in `until-successful`. Each incoming request performs one consume.

| Flow | Port | Path | Caller payload | Backend |
|---|---|---|---|---|
| `tstt-resourcemanagmentadapterFlow` | 8515 | `/TSTT/resource/resourceAvailability/get` | JSON `availabilityCheck_request` | SOAP `QueryOnHandSingleBUService` |

The listener host for an environment is in the environment-host table. `global.xml` is connector configuration. It is not an entry point.

### Resource availability

On-hand check for one business unit, answered by Oracle Integration `AVAILONHAND_SINGLEBU`.

Example, using the UAT1 listener host: `http://maumuladm1.corp.tstt.local:8515/TSTT/resource/resourceAvailability/get`. The same port and path apply in every environment. Substitute the listener host from the environment-host table. Prod and preprod listen on all interfaces.

`json-to-xml.dwl` reads this JSON:

| JSON field | SOAP element | XSD |
|---|---|---|
| `availabilityCheck_request.customerOrder.businessUnit` | `BUSINESS_UNIT` | Required string |
| `availabilityCheck_request.actionId` | `T_ACTION_FLAG` | Required string |
| `availabilityCheck_request.customerOrder.orderId` | `ORDER_NO` | Optional string |
| `availabilityCheck_request.customerOrder.CPE.typeCPE` | `T_CPE_TYPE` | Optional string |
| `availabilityCheck_request.customerOrder.CPE.quantityCPE` | `T_CPE_TYPE_QTY` | Optional string |

The SOAP body is `QueryOnHandSingleBURequest` / `T_RESERVE_REQ`. A missing JSON field is written as a null element. The transform does not check that `businessUnit` or `actionId` is present.

The Web Service Consumer uses `Web_Service_Consumer_Config`. That config loads `oracleFusion.wsdl`, service `QueryOnHandSingleBU`, port `QueryOnHandSingleBUServicePort_EricssonOnHand_REQUEST_pt`, and address `${secure::fusion.path}`. The call is signed with a WS-Security username token. The username is `INTEGRATION_USER`. The password is the Blowfish property `fusion.password`. `addCreated` and `addNonce` are both true. The WSDL policy allows either an HTTP JWT or a username token. This flow sends the username token. The consumer sets no custom TLS store, so the Oracle certificate is checked with the runtime trust store.

`xml-to-json.dwl` runs when the SOAP call returns without a fault. It always writes `isSuccess` as `Y`. It does not read `T_SUCCESS_FLAG`.

| JSON field | SOAP element |
|---|---|
| `availabilityCheck_response.errorHanlder.isSuccess` | The literal `Y` |
| `availabilityCheck_response.customerOrder.orderId` | `ORDER_NO` |
| `availabilityCheck_response.customerOrder.orderDescription` | `DESCR2000` |

`errorHanlder` is spelled that way in the mapping. That spelling is the contract. `DESCR2000` is the description field in the Oracle schema.

A response looks like this:

```json
{
  "availabilityCheck_response": {
    "errorHanlder": { "isSuccess": "Y" },
    "customerOrder": {
      "orderId": "<ORDER_NO>",
      "orderDescription": "<DESCR2000>"
    }
  }
}
```

The success listener response does not set a status code. The HTTP status is 200.

The flow error handler catches only `WSC:SOAP_FAULT`. `error-response.dwl` reads `error.exception.cause.detail` as XML and copies `errorMessage`. It does not copy `errorcode`. The handler is `on-error-propagate`, so the error continues after the transform. The listener error response writes that payload as JSON and does not set a status code. The HTTP status on that path is 500.

| JSON field | Value |
|---|---|
| `availabilityCheck_response.errorHanlder.isSuccess` | `N` |
| `availabilityCheck_response.errorHanlder.messageDescription` | `errorMessage` from the SOAP fault detail |

A fault response has no `customerOrder`. If `detail` is not the XML shape `error-response.dwl` reads, that transform fails and the caller does not receive this JSON.

Any other error, including a timeout or a connection failure, is outside that handler. `error-response.dwl` does not run. The listener error response still writes the current payload as JSON.

The flow logs the incoming JSON, the SOAP request, the SOAP response, and the JSON given back to the caller, all at DEBUG. The SOAP-fault handler logs its payload at DEBUG. `log4j2.xml` leaves `org.mule.runtime.core.internal.processor.LoggerMessageProcessor` at INFO. UAT1 and PROD raise that logger to DEBUG, so those lines are written there. The application has no scheduler.

## Configuration

`global.xml` holds the connector configs. The flow in `main.xml` does not repeat the host, the Oracle URL, or the password. It points at these configs with `config-ref`. `Secure_Properties_Config` loads `config/${mule.env}-config.yaml` and decrypts it with `${mule.key}` (Blowfish). A property written as `${secure::...}` is read from that file after decryption. The files in the application are `local`, `dev2`, `sit1`, `sit2`, `uat1`, `uat2`, `preprod`, and `prod`. `mule.env` and `mule.key` are not inside the application. They are set on the runtime.

| Config in `global.xml` | What it is | Where `main.xml` uses it |
|---|---|---|
| `HTTP_Listener_config` | Inbound HTTP connection: host, port, read timeout | `config-ref` on the listener |
| `Web_Service_Consumer_Config` | Outbound SOAP connection: WSDL, service, port, address, timeout, username token | `config-ref` on `wsc:consume` |
| `Secure_Properties_Config` | Which YAML file to load, and the Blowfish key | Every `${secure::...}` value |
| API Autodiscovery | Registers the flow with API Manager | `flowRef="tstt-resourcemanagmentadapterFlow"` |

### HTTP_Listener_config

This is the socket the caller connects to. The path and the POST method are not part of it. The path is `${secure::availability.path}` on the listener element, and `allowedMethods="POST"` is written on that same element.

| Setting | Property | UAT1 value |
|---|---|---|
| Host | `secure::mule.host` | `maumuladm1.corp.tstt.local` |
| Port | `secure::mule.port` | `8515` |
| Read timeout | `secure::tstt.esb.timeout` | `30000` ms |

`0.0.0.0` means all interfaces on that runtime. The listener has no TLS context and no authentication of its own. API Manager policies, if any, attach through Autodiscovery.

### Web_Service_Consumer_Config

This is the Oracle Integration client. `wsc:consume` only names the operation `QueryOnHandSingleBUService`. The connection below is shared by that call.

| Setting | Where it is set | Value |
|---|---|---|
| WSDL | `wsdlLocation` | `oracleFusion.wsdl` |
| Service | `service` | `QueryOnHandSingleBU` |
| Port | `port` | `QueryOnHandSingleBUServicePort_EricssonOnHand_REQUEST_pt` |
| Address | `secure::fusion.path` | The `AVAILONHAND_SINGLEBU` URL for that environment. This replaces the address inside the WSDL. |
| Timeout | `secure::fusion.timeout` | `30000` ms |
| Username | `secure::fusion.username` | `INTEGRATION_USER` |
| Password | `secure::fusion.password` | Blowfish ciphertext in the YAML |

The password is read with `Mule::p('secure::fusion.password')` so the decrypted value is sent on the wire. The username token sets `addCreated="true"` and `addNonce="true"`. The actor is `http://schemas.xmlsoap.org/soap/actor/next`. The consumer sets no custom TLS store, so the Oracle certificate is checked with the runtime trust store.

### Environment hosts

The listener binds to `mule.host` and `mule.port`. `0.0.0.0` means all interfaces on that runtime. This application does not publish a separate hostname. The caller URL is the host that can reach that bind address.

| Environment | Listener host | Port |
|---|---|---|
| uat1 | `maumuladm1.corp.tstt.local` | 8515 |
| uat2 | `maumuladm2.corp.tstt.local` | 8515 |
| sit1 | `maumultst1.corp.tstt.local` | 8515 |
| sit2 | `maumults2app.corp.tstt.local` | 8515 |
| dev2 | `MUL-NDEV-APP` | 8515 |
| preprod | `0.0.0.0` | 8515 |
| prod | `0.0.0.0` | 8515 |
| local | `localhost` | 8515 |

A caller URL is `http://{listener host}:{port}/TSTT/resource/resourceAvailability/get`.

UAT1, from `uat1-config.yaml`: `http://maumuladm1.corp.tstt.local:8515/TSTT/resource/resourceAvailability/get`.

Prod listens on all interfaces on port 8515. The YAML does not name a load-balancer host.

`dev2` sets the listener host to `MUL-NDEV-APP`, a computer name rather than a `corp.tstt.local` name. The same string is the dev2 listener host in the other UAT1 applications. The HTTP listener binds to that name, so the dev2 runtime has to resolve it to one of its own addresses.

Preprod listens on all interfaces.

### Backend

The username is `INTEGRATION_USER` in every environment file. The path is the Oracle Integration SOAP endpoint for `AVAILONHAND_SINGLEBU` version `1.0`. The timeout is `30000` ms on `fusion.timeout` and on `tstt.esb.timeout`.

| Environments | Oracle Integration URL |
|---|---|
| uat1, uat2, sit1, sit2, dev2, preprod | `https://uat-tstt-tsttcloud.integration.ocp.oraclecloud.com/ic/ws/integration/v1/flows/soap/AVAILONHAND_SINGLEBU/1.0/` |
| prod, local | `https://prod-tstt-tsttcloud.integration.ocp.oraclecloud.com/ic/ws/integration/v1/flows/soap/AVAILONHAND_SINGLEBU/1.0/` |

`local-config.yaml` calls the production integration. It does not call the UAT integration.

The encrypted password is `![fhVpzxwVz7E8uVGf9mte2A==]` on uat1, uat2, sit1, sit2, dev2, preprod, and local. Prod is `![zfxCQUN48YTPztjqKGG0tg==]`. Local uses the non-prod ciphertext and the production URL.

Runtime Manager properties override those files where they are set. UAT1 and SIT1 set `secure::fusion.path` to the production URL, so those two running copies call `prod-tstt-tsttcloud` even though their YAML files name `uat-tstt-tsttcloud`. The running overrides are in the deployments section.

### API Manager

`global.xml` registers `tstt-resourcemanagmentadapterFlow` with API Autodiscovery, `ignoreBasePath="true"`. The id is `secure::api.id` and it differs by environment. `local` uses the UAT1 id.

Reviewed in API Manager on 22 Dec 2026. Organisation `f944ce9c-dc41-445b-a40c-dba29b61dc68`. Each environment list shows this API with Runtime Mule 4, version v1, endpoint type Http, and Client Applications 0. Error Rate and Total Requests show No data. On the SIT1 list those two cells appear blank.

Every opened summary shows Type HTTP, Asset Version 2.0.0 (Latest), Implementation URI N/A, API Label `-`, API Version v1, API Status Unregistered, Consumer Endpoint N/A, and Mule Version 4.4.0. The banner says the API still has to be connected to the Mule application with Autodiscovery. Key Metrics only offers a link to the enhanced experience. Settings pages were not opened.

| Environment | Instance | Created | Policies | SLA tiers | Contracts | Alerts |
|---|---|---|---|---|---|---|
| UAT1 | `19002170` | 09-28-2023 09:58 | none | none | page still loading | none |
| UAT2 | `19018976` | 10-05-2023 12:20 | none | none | none | none |
| SIT1 | `19018987` | 10-05-2023 12:21 | none | none | none | none |
| SIT2 | `19019032` | 10-08-2023 12:32 | none | none | none | none |
| DEV2 | `19018965` | 10-05-2023 12:18 | none | none | none | none |
| PREPROD | `19019038` | 10-05-2023 12:33 | none | none | none | none |
| PROD | `19004929` | 09-29-2023 10:03 | none | none | none | none |

UAT1 instance `19002170` contracts page was still loading when it was captured. The header shows `Api instance contracts` without a count and `Group contracts (0)`. The table is skeleton rows and the pager shows `Loading...`. Contracts for that instance are not recorded as none. The UAT1 list still shows Client Applications 0.

The other contracts pages show `Api instance contracts (0)` and `Group contracts (0)`, with `There are no contracts for this instance`. No client application name or owner is recorded because no contract is listed. Policy pages show no automated policies and no instance policies. SLA pages show `There are no SLA tiers for this instance`. Alert pages show `No alerts available for this instance`.

Analytics of the last 90 days was not captured. The classic summary and the instance lists show no request counts. PROD Runtime Manager is Disconnected, so `No data` on the PROD list does not prove there is no traffic.

### Exchange

Reviewed in Exchange on 22 Dec 2026. This application is the HTTP API asset `e-fusion-inv-proxy-api` in business group Ericsson (`f944ce9c-dc41-445b-a40c-dba29b61dc68`). Asset version `2.0.0` is Stable and Not Validated. API version is `v1 Private`. Christian Harris published it. Home documentation is empty. The three-dot menu shows Search for content and Delete versions. Download is absent, and the asset holds no RAML, OAS, or WSDL file. Manage versions lists one patch, `2.0.0` Stable, with the seven API Manager instances in the table above. The organisation Exchange record is `exchange/exchange.md`.

### Access Management

Reviewed in Access Management on 22 Dec 2026. Audit Logs were exported for business groups TSTT and Ericsson. The organisation record is `access-management/access-management.md`.

### Runtime Manager Servers

Reviewed in Runtime Manager Servers on 22 Dec 2026. The organisation record is `runtime-manager/servers.md`. This application is on `mule-enterprise-4.4` in UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD, and the PROD server group. It is not on UAT2 `mule-enterprise-4.9`.

### Runtime Manager server Properties

Reviewed in Runtime Manager server Properties on 23 Dec 2026. The organisation record is `runtime-manager/server-properties.md`. Custom Properties is empty on every opened target. Discovered Properties is off. `mule.key` and `mule.env` are absent from those pages. The `mule.key` value is delivered separately.

### Runtime Manager dashboard traffic

Reviewed in Runtime Manager dashboards on 23 Dec 2026. The organisation record is `runtime-manager/dashboard-traffic.md`. Captured UAT2 rows for this application showed Started and 0 / 0 / 0 on 3 Hours, 24 Hours, and 7 Days. Captured SIT2 and PREPROD rows showed Unknown and 0 / 0 / 0 on all four ranges. PROD node rows that were captured showed Unknown and 0 / 0 / 0. Those Disconnected zeros are backup for point 7. They are not proof that the node received no requests.

### Runtime Manager Alerts

Reviewed in Runtime Manager Alerts on 23 Dec 2026. The organisation record is `runtime-manager/alerts.md`. UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD, and PROD each show `You currently do not have any alerts.` There is no alert definition and no recipient. This list is separate from the API Manager instance alerts in the table above, and from the Alerts History tab on the application.

## Deployments

There is no `local` environment. Every opened copy is the same archive: SHA-1 `4c86d65cac9e306fca944ba620768f980eaa19de`. Runtime Manager names it `e-fusion-inv-proxy-api.jar`. The file in this folder is `app_17285022_artifact.zip`, and that SHA-1 was checked against it. Runtime 4.4.0-20230724, agent 2.5.3, Java 11. The pom was built for 4.4.0-20230320. `log4j2.xml` writes `$MULE_HOME/logs/e-fusion-inv-proxy-api.log` at 10 MB, 10 files. `exchange-docs/home.md` is empty.

`Unknown` on the 22 Dec 2026 Servers page means the target was Disconnected. The App status column is the last status Runtime Manager reported for that deployment. DEV2 last reported Started, and its desired status is `UPDATED`.

| Environment | Application id | Target | Target status | App status | Last updated | Listener host from YAML |
|---|---|---|---|---|---|---|
| UAT1 | 17285022 | `mule-enterprise-4.4`, Gateway | Running | Started | 2024-03-13 | `maumuladm1.corp.tstt.local` |
| UAT2 | 26931325 | `mule-enterprise-4.4`, Mule | Running | Started | 2026-01-09 | `maumuladm2.corp.tstt.local` |
| DEV2 | 17647004 | `mule-enterprise-4.4`, Gateway | Disconnected | Started | 2024-10-02 | `MUL-NDEV-APP` |
| SIT1 | 17647536 | `mule-enterprise-4.4`, Mule | Disconnected | Started | 2024-04-24 | `maumultst1.corp.tstt.local` |
| SIT2 | 17647350 | `mule-enterprise-4.4`, Mule | Disconnected | Started | 2025-04-02 | `maumults2app.corp.tstt.local` |
| PREPROD | 17647246 | `mule-enterprise-4.4`, Gateway | Disconnected | Started | 2023-10-06 | `0.0.0.0` |
| PROD | 17555966 | `mule-enterprise-4.4`, server group | Disconnected | Started | 2024-04-25 | `0.0.0.0` |

The UAT1 flows page lists `tstt-resourcemanagmentadapterFlow` as Started and not managed.

UAT2 also has a disconnected server `mule-enterprise-4.9` (Java 17). This application is not deployed on it.

PROD is a server group of two nodes, `mule-enterprise-4.4-node1` and `mule-enterprise-4.4-node2`. On 22 Dec 2026 both nodes were Disconnected. This application last reported Started on both nodes.

Reviewed in Runtime Manager PROD on 23 Dec 2026. The organisation record is `runtime-manager/prod-console.md`. The Applications page and both node dashboards showed this application as `Unknown`. Date Modified was 2023-10-09 06:22:22. Captured node rows showed Mule Messages, Errors, and Response Time 0. A later group dashboard capture showed `No data to show`. That console view is backup for the point 7 traffic check on the nodes.

The server detail for every environment is in `runtime-manager/servers.md`.

Runtime Manager properties override the YAML. A property set here is what the running app uses for that key.

| Environment | `secure::fusion.path` | `secure::fusion.password` |
|---|---|---|
| UAT1 | Production URL. Overrides the UAT URL in `uat1-config.yaml`. | Clear value. Not the Blowfish ciphertext in the YAML. |
| SIT1 | Same production URL. Overrides the UAT URL in `sit1-config.yaml`. | Same clear value as UAT1. |
| SIT2 | Set. The value was not opened. | Same clear value as UAT1. Value delivered separately. |
| PROD | Not set. The prod YAML URL is used. | Same clear value as UAT1. Not the prod ciphertext `![zfxCQUN48YTPztjqKGG0tg==]`. |
| UAT2 | Not set. | Not set. |
| DEV2 | Not set. | Not set. |
| PREPROD | Not set. | Not set. |

SIT2 also sets `secure::availability.path` to `/TSTT/resource/resourceAvailability/get`, `secure::mule.port` to `8515`, `secure::mule.host` to `10.85.13.18`, and `secure::fusion.user` to `INTEGRATION_USER`. The listener reads `secure::mule.host`, so SIT2 binds `10.85.13.18`. The flow reads `secure::fusion.username`, so `secure::fusion.user` does not replace the YAML username. Both values are `INTEGRATION_USER`.

The production URL those properties send is:

`https://prod-tstt-tsttcloud.integration.ocp.oraclecloud.com/ic/ws/integration/v1/flows/soap/AVAILONHAND_SINGLEBU/1.0/`

The clear password is the same on UAT1, SIT1, SIT2, and PROD. It is not copied into this note. Application properties were empty on DEV2.

Reviewed in Runtime Manager Settings on 23 Dec 2026. Flow Monitoring is Disabled on UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD, and PROD, with the text `Do not store any metadata.` Alerts History on every deployment shows `There are no related alerts triggered.` UAT1 and PROD Logging add DEBUG for `org.mule.runtime.core.internal.processor.LoggerMessageProcessor`, `org.mule.service.http`, and `org.mule.extension.http`. Each saved Logging row has a close button. UAT2, DEV2, SIT1, SIT2, and PREPROD have no additional Logging categories. The Logging tab still shows the unused add-row, with level INFO and the placeholder `package.name`. A UAT1 or PROD restore has to set those three DEBUG categories.

## Restoring this application

There is no scheduler, no object store, and no keystore. The JSON contract is the three DataWeave files. UAT1 and SIT1 do not run the Oracle URL in their YAML. Both set `secure::fusion.path` to the production integration. UAT1, SIT1, SIT2, and PROD also set `secure::fusion.password` to one shared clear value.

1. Install Mule EE 4.4.0-20230724 on Java 11 and apply a current license. The pom was built for 4.4.0-20230320.
2. Deploy `app_17285022_artifact.zip` as-is. Its SHA-1 is `4c86d65cac9e306fca944ba620768f980eaa19de`, the same archive Runtime Manager lists as `e-fusion-inv-proxy-api.jar` on UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD, and PROD. Do not unpack it and zip it again.
3. Set `mule.env` to the YAML prefix: `prod`, `uat1`, `uat2`, `sit1`, `sit2`, `preprod`, or `dev2`. The Anypoint name PREPROD is the value `preprod`. Set `mule.key` to the original Blowfish key. UAT2, DEV2, and PREPROD have no runtime property overrides. SIT2 sets the six properties in the deployments section.
4. On prod, deploy to the server group so `mule-enterprise-4.4-node1` and `mule-enterprise-4.4-node2` both run the jar. The listener binds `0.0.0.0`. Port 8515 must be free on both nodes. The YAML does not name a load-balancer host. Set `secure::fusion.password` to the clear value used on the current PROD deployment. Do not rely on the prod ciphertext `![zfxCQUN48YTPztjqKGG0tg==]`.
5. On UAT1 the listener binds `maumuladm1.corp.tstt.local` on port 8515. UAT2 binds `maumuladm2` and SIT1 binds `maumultst1`, both on 8515. SIT2 sets `secure::mule.host` to `10.85.13.18` and `secure::mule.port` to `8515`. The app starts on that host only when the name resolves to an address on the runtime. On any other machine, set `mule.host` to `0.0.0.0` before starting.
6. On UAT1 and SIT1, set `secure::fusion.path` to the production `AVAILONHAND_SINGLEBU` URL above, and set `secure::fusion.password` to the same clear value as PROD. Without the path property, those environments call `uat-tstt-tsttcloud` from the YAML.
7. On dev2 the listener host is `MUL-NDEV-APP`. On preprod the listener is `0.0.0.0` and no runtime properties are set.
8. Open outbound HTTPS to the Oracle Integration host the running config actually calls. UAT1, SIT1, and prod call `prod-tstt-tsttcloud.integration.ocp.oraclecloud.com`. UAT2 and preprod call `uat-tstt-tsttcloud.integration.ocp.oraclecloud.com` from the YAML.
9. API Autodiscovery registers `tstt-resourcemanagmentadapterFlow` with the `api.id` in the API Manager table. The runtime has to reach Anypoint Platform for that id, or `api.id` has to be changed to an instance that exists.

| Item | Already recorded | Still required to start |
|---|---|---|
| Deployable | One archive. SHA-1 `4c86d65cac9e306fca944ba620768f980eaa19de`. Version 1.0.0. `requiredProduct` is `MULE_EE`, `minMuleVersion` is 4.4.0. Same jar on UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD, and PROD. | `app_17285022_artifact.zip` in this folder. Deploy that file. Unpacking it and zipping it again changes the SHA-1. |
| `mule.env` | File prefix listed above. | `-M-Dmule.env=prod` on the runtime being restored. |
| `mule.key` | Not present in the application. Runtime Manager server Properties on 23 Dec 2026 do not list it. YAML ciphertext is `![fhVpzxwVz7E8uVGf9mte2A==]` on the non-prod files and `![zfxCQUN48YTPztjqKGG0tg==]` on prod. | The original key, value delivered separately. UAT2 and PREPROD authenticate with the YAML password, so they need the key or the clear password written back into the YAML. |
| Runtime password | UAT1, SIT1, SIT2, and PROD set the same clear `secure::fusion.password`. It replaces the YAML ciphertext on those four. | That clear value, copied from the current Runtime Manager property. It is not written in this note. |
| Runtime path | UAT1 and SIT1 set `secure::fusion.path` to the production `AVAILONHAND_SINGLEBU` URL. SIT2 sets `secure::fusion.path`. The SIT2 value was not opened. | That property on UAT1 and SIT1. Without it, the YAML sends them to the UAT integration. The opened SIT2 value, once it is read. |
| Runtime | Mule EE 4.4.0-20230724, Java 11, agent 2.5.3. Pom target 4.4.0-20230320. | A current Mule EE license. Anypoint is required while API Autodiscovery stays in `global.xml`. |
| Entry path | Prod and preprod bind `0.0.0.0:8515`. UAT1 is `http://maumuladm1.corp.tstt.local:8515/TSTT/resource/resourceAvailability/get`. Prod is the server group `mule-enterprise-4.4-node1` and `mule-enterprise-4.4-node2`. | The load balancer, DNS, and firewall in front of port 8515. Outbound HTTPS to the Oracle host named in the step above. |

`mule.key`, the clear runtime password for UAT1, SIT1, SIT2, and PROD, and a current license are required to start the same behaviour. If the Mule hosts are gone, the load balancer has to be pointed at the new nodes as well.

## Source files

Paths below are inside `app_17285022_artifact.zip`.

| File | Role |
|---|---|
| `global.xml` | HTTP listener, Web Service Consumer, secure-property config, API Autodiscovery |
| `main.xml` | `tstt-resourcemanagmentadapterFlow`: listener, JSON to SOAP, SOAP to JSON, SOAP-fault mapping |
| `config/*-config.yaml` | One file per environment |
| `dwl/json-to-xml.dwl` | `availabilityCheck_request` to `QueryOnHandSingleBURequest` |
| `dwl/xml-to-json.dwl` | `QueryOnHandSingleBUResponse` to `availabilityCheck_response` |
| `dwl/error-response.dwl` | SOAP fault to `availabilityCheck_response` with `isSuccess` `N` |
| `oracleFusion.wsdl` | Outbound WSDL consumed by the Web Service Consumer. Not an API this application publishes |
