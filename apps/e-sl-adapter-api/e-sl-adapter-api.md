# e-sl-adapter-api

| Field | Value |
|---|---|
| Application | e-sl-adapter-api |
| Role | Streamline / Ericsson Order Care adapter |
| Mule runtime | 4.4 |
| Application version | 1.0.0 |
| Description | Hybrid application on Anypoint Runtime Manager. It translates customer-order traffic between Streamline and Ericsson Order Care (ConceptWave CWF). Conkord is recording it as part of the MuleSoft snapshot taken so the integration layer can be restored. TSTT cut production traffic from MuleSoft to Apache Camel on 29–30 Oct 2026 because of the MuleSoft licence cost. The Mule production nodes have carried no consumer traffic since that cutover. This application is the record of the Streamline and Order Care behaviour the Camel APIs preserve. |

## What it does

The application sits between Streamline and Ericsson Order Care. One customer order has to travel both ways:

- Order Care owns the order: customer, products, order id, SIP details, the equipment that should be installed, and the provisioning result.
- Streamline owns the field job: schedule, technician, site visit, and what was actually installed or completed.

Order Care speaks SOAP. Streamline speaks JSON. Each operation has its own port. There is no RAML or OpenAPI. There is no API Autodiscovery. The contract is the listener path, the DataWeave mapping, and the WSDL packed in the application.

The five flows are independent. The application does not run a workflow that forces the order of the calls. Order Care and Streamline decide when to call.

## Operations

Timeout on every listener and every outbound call is 30 seconds. The three Order Care SOAP calls are wrapped in `until-successful` with `maxRetries="3"` and `millisBetweenRetries="0"`. The two Streamline HTTP POSTs are not retried.

| Flow | Port | Path | Protocol | Caller payload | Backend |
|---|---|---|---|---|---|
| `CustomerOrderFlow` | 9083 | `/CustomerOrder` | HTTPS | JSON `data` | Order Care SOAP `replyCustomerOrder` |
| `CustomerOrderStatusFlow` | 9092 | `/CustomerOrderStatus` | HTTPS | JSON `data` | Order Care SOAP `replyCustomerOrderStatus` |
| `PublishCustomerOrderFlow` | 9081 | `/publishCustomerOrder` | HTTPS | JSON `data` | Order Care SOAP `receiveSLNotificationOperation` |
| `SLCustomerOrderFlow` | 8061 | `/SLCustomerOrder` | HTTP | JSON `customerOrderRequest` | Streamline POST `eoc_customer_order/push.json` |
| `SLCustomerOrderStatusFlow` | 8062 | `/SLCustomerOrderStatus` | HTTP | JSON `data` | Streamline POST `eoc_customer_order_status/push.json` |

Every environment file uses the same ports, the same listener paths, and the same Streamline POST paths. Only the listener host, the Order Care host, the Streamline host, and the Streamline token change. The listener host for an environment is in the environment-host table. Listeners set no `allowedMethods`.

The HTTPS listeners (9083, 9092, 9081) use `ampliasvr.jks`. The HTTP listeners (8061, 8062) do not.

### Customer order (9083)

Streamline reports the equipment result of a field job into Order Care.

Example, using the UAT1 listener host: `https://maumuladm1.corp.tstt.local:9083/CustomerOrder`. The same port and path apply in every environment. Substitute the listener host from the environment-host table. Prod and preprod listen on all interfaces.

The JSON request is `data`: `customerId`, `processId`, `transactionId`, `orderId`, `simPackageNumber`, a list of `antenna`, and `equipmentAndResourceUpdateInfo` (`isSIMPackageRescanRequired`, `isCPEReScanRequired`, `isSIMChanged`, `isAntennaReplaced`, `reasonForRescan`). The mapping writes `TasInputData`. Each antenna is copied with `antennaCode` trimmed. `equipmentAndResourceUpdateInfo` is written inside that antenna loop, so it is repeated once per antenna. If the antenna list is empty, that block is left out.

The SOAP operation is `replyCustomerOrder` on `replyCustomerOrderService` / `replyCustomerOrderPort`. The WSDL is `replyCustomerOrderInterface.wsdl`. The SOAP action is `replyCustomerOrder`. The address is `eoc.wsdl.location.customer.order`.

Order Care answers with `TasOutputData`. The JSON response is:

```json
{ "data": { "transactionId": "", "message": "", "imsi": "", "cpeSerialNumber": "", "simPackageNumber": "", "kiValue": "" } }
```

`data.transactionId` is Order Care’s `processId`, not the transaction id Streamline sent.

Before the SOAP call, an idempotent-message validator stores the request path plus the XML body in `Object_store`. A repeat inside 180 seconds does not call Order Care. The object store does not set `persistent="false"`. Amplia does. The connector default is persistent, so the store is on disk and a restart does not clear it. A second Mule node still does not see it. The key includes the request path, so `/CustomerOrder` and `/CustomerOrderStatus` do not collide.

Timeout and SOAP fault both return `message: "FAILURE"`, `errorCode: "ERR9999"`, and the timeout sentence. The SOAP-fault mapping does not copy the fault Order Care returned. Duplicate returns `errorCode: "ERR0000"` and “Duplicated Request , Looks like the order has been already processed, pls review it on SL”.

The timeout and SOAP-fault mappings read `payload.Envelope.Body.TasInputData.transactionId`. After the JSON-to-XML transform the payload is `TasInputData`, not a SOAP envelope, so that `transactionId` is empty on those two errors. The duplicate mapping reads `payload.TasInputData.transactionId` and does return the id.

### Customer order status (9092)

Streamline reports work-order completion into Order Care.

Example, using the UAT1 listener host: `https://maumuladm1.corp.tstt.local:9092/CustomerOrderStatus`.

The JSON request is `data`: `customerId`, `status`, `serviceNumber`, `transactionId`, `orderId`, `isAntennaDamagedOrMissing`, and a list of `setTopBox` (`setTopBoxCode`, `setTopBoxType`, `setTopBoxModel`, `setTopBoxState`, `setTopBoxMacAddress`, `setTopBoxSerialNumber`). The mapping writes `WorkOrderInformation`. `workOrderCompletionDate` is `now()` on the Mule server. It is not a date from Streamline. Null set-top-box fields are omitted (`skipNullOn="everywhere"`).

The SOAP operation is `replyCustomerOrderStatus` on `replyCustomerOrderStatusService` / `replyCustomerOrderStatusPort`. The WSDL is `replyCustomerOrderStatusInterface.wsdl`. The SOAP action is `replyCustomerOrderStatus`. The address is `eoc.wsdl.location.customer.status`. The WSDL also declares `replyCustomerOrderStatusVigilance`. This flow does not call it.

Order Care answers with `WorkOrderInformationOutput`. The JSON response is `data.transactionId` and `data.message`. `data.transactionId` is Order Care’s `correlationId`.

The idempotent-message validator runs on the inbound JSON, before the XML mapping. The key is still `attributes.requestPath` plus `write(payload, "application/xml")`. Duplicate returns `payload.data.transactionId` with `ERR0000`. Timeout returns `ERR9999`. There is no SOAP-fault handler on this flow.

### Publish customer order (9081)

Streamline reports installation progress into Order Care: Streamline order id and status, schedule, and technician.

Example, using the UAT1 listener host: `https://maumuladm1.corp.tstt.local:9081/publishCustomerOrder`.

The JSON request is `data`: `customerId`, `transactionId`, `serviceNumber`, `orderId`, `streamlineOrderId`, `streamlineOrderStatus`, `installationInfo` (installation date, notes, reschedule flag and date, time slot, technician assigned date), and `technicianInfo` (name, phone, company). The mapping writes `OrderNotificationInput`.

The SOAP operation is `receiveSLNotificationOperation` on `receiveSLNotificationService` / `receiveSLNotificationSOAPPort`. The WSDL is `dos.wsdl`. The SOAP action is `receiveSLNotificationOperation`. The address is `eoc.wsdl.location.publishCustomerOrder`. The WSDL also carries a ConceptWave milestone type `tsttEOCSLMilestones`. The mapping does not write that type.

Order Care answers with `receiveSLNotificationOutput`. The JSON response is:

```json
{ "result": "", "message": "" }
```

`result` is Order Care’s `status`. `message` is Order Care’s `description`.

This flow has no idempotent-message validator. It still has a `MULE:DUPLICATE_MESSAGE` handler. That handler does not run. Timeout returns `{ "result": "ERROR", "message": "Looks like the server is taking to long to respond, this can be caused by either poor connectivity or an error with our servers. Please try again in a while" }`.

### SL customer order (8061)

Order Care pushes a new or updated field job into Streamline.

Example, using the UAT1 listener host: `http://maumuladm1.corp.tstt.local:8061/SLCustomerOrder`. This listener is HTTP, not HTTPS.

The inbound JSON is `customerOrderRequest`: customer id and names, service number and old service number, service address, `oldServiceAddressInformatation` (that spelling), emails, contacts, account number, order type, `isSIMSCANRequired`, order id, SIP user and password, order start date, product offerings, set-top-box quantity, service information, eNodeB and LTE cell (current and old), antennas, set-top boxes, and installation date.

The mapping copies those fields and adds `token` from `streamline.serverToken`. The token is a JSON field. It is not an HTTP header.

One special case: if `orderType` is `CHC` and the first two antennas have the same serial number, Mule sends a single antenna taken from the first row, with `antennaState: "KEEP"`. Otherwise every antenna is sent as received, including `antennaState`.

The POST is HTTPS to `{streamline.hostname.location}:{streamline.hostname.port}/{streamline.hostname.path.SLCustomerOrder}`. On UAT1 that is `https://staging3-streamline.tstt.co.tt:443/api/v1/custom_objects/eoc_customer_order/push.json`. The TLS trust store on that client is `insecure="true"`. There is no retry and no error handler. The listener returns Streamline’s body unchanged.

### SL customer order status (8062)

Order Care pushes a later status into Streamline.

Example, using the UAT1 listener host: `http://maumuladm1.corp.tstt.local:8062/SLCustomerOrderStatus`. This listener is HTTP, not HTTPS.

The mapping wraps the inbound `data` and adds `token`. Nothing else is mapped.

The POST path is `api/v1/custom_objects/eoc_customer_order_status/push.json` on the same Streamline HTTPS client as port 8061. There is no retry and no error handler. The listener returns Streamline’s body unchanged.

## Configuration

`global.xml` loads `config/${mule.env}-config.yaml` and decrypts it with `${mule.key}` (Blowfish). The files in the application are `local`, `dev2`, `sit1`, `sit2`, `uat1`, `uat2`, `preprod`, and `prod`. Ports, paths, and backend addresses below come from those YAML files. `mule.env` and `mule.key` are not inside the application. There are no schedulers. There is no API Autodiscovery.

`CustomerOrderFlow` and `CustomerOrderStatusFlow` share one object store named `Object_store`. Entry TTL and expiration interval are both `180000` ms in every environment file. `persistent` is not set, so the store follows the connector default and is on disk. Publish-on-9081 does not use the store.

The three HTTPS listeners write `#[output application/json --- payload]` on the HTTP error response, so those JSON error bodies still go out on failure.

The inbound HTTPS keystore is not a YAML property. `global.xml` sets type `jks`, path `${mule.home}/apps/${app.name}/ampliasvr.jks`, and `keyPassword` / `password` `amplia2020`. The trust store on that TLS context is `insecure="true"`.

### Environment hosts

Every listener in one environment binds to the listener host. `0.0.0.0` means all interfaces on that runtime.

| Environment | Listener host |
|---|---|
| uat1 | `maumuladm1.corp.tstt.local` |
| uat2 | `maumuladm2.corp.tstt.local` |
| sit1 | `maumultst1.corp.tstt.local` |
| sit2 | `maumults2app.corp.tstt.local` |
| dev2 | `MUL-NDEV-APP` |
| preprod | `0.0.0.0` |
| prod | `0.0.0.0` |
| local | `localhost` |

A Streamline-to-Order-Care URL is `https://{listener host}:{port}{path}`. An Order-Care-to-Streamline URL is `http://{listener host}:{port}{path}`.

UAT1 customer order, from `uat1-config.yaml`: `https://maumuladm1.corp.tstt.local:9083/CustomerOrder`.

Prod listens on all interfaces. `prod-config.yaml` comments `maumults1.corp.tstt.local` and `maumults2.corp.tstt.local` on that line. Those names are not the bind address.

`dev2` is the exception. `dev2-config.yaml` sets the listener host to `MUL-NDEV-APP`, a computer name rather than a `corp.tstt.local` name. The same string is the dev2 listener host in the other UAT1 applications. The HTTP listener binds to that name, so the dev2 runtime has to resolve it to one of its own addresses.

### Backends

The YAML URLs are the same in every non-prod file, including `local`. Prod is the other set. Ports, listener paths, and Streamline POST paths never change.

| | Non-prod YAML (`local`, `dev2`, `sit1`, `sit2`, `uat1`, `uat2`, `preprod`) | Prod YAML |
|---|---|---|
| Order Care customer order | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/replyCustomerOrderInterface` | `http://uws.corp.tstt.local:7003/cwf/services/replyCustomerOrderInterface` |
| Order Care customer order status | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/replyCustomerOrderStatusInterface` | `http://uws.corp.tstt.local:7003/cwf/services/replyCustomerOrderStatusInterface` |
| Order Care publish | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/receiveSLNotification` | `http://uws.corp.tstt.local:7003/cwf/services/receiveSLNotification` |
| Streamline host | `https://staging3-streamline.tstt.co.tt:443` | `https://streamline.corp.tstt.local:443` |
| Streamline customer order | `api/v1/custom_objects/eoc_customer_order/push.json` | same path |
| Streamline customer order status | `api/v1/custom_objects/eoc_customer_order_status/push.json` | same path |

The Streamline client sets `maxConnections` `-1` and `responseBufferSize` `1024`. Prod Order Care uses `uws.corp.tstt.local`, the Ericsson UWS host on the architecture slide.

UAT2 and SIT2 do not have different YAML URLs. Runtime Manager properties on those two copies override the shared non-prod hosts. Those overrides are in the deployments section. Copying the YAML without those properties restores `maueocadmpe1.corp.tstt.local:7001` and `staging3-streamline.tstt.co.tt`.

The encrypted Streamline token is `![2r9RIGT7Lh47YbXp3LNbjHNntOhkE1wk]` on uat1 and local, `![uUgHZGob/7TZ670RB/2p4rTLnWObwr6U]` on uat2, sit1, sit2, dev2, and preprod, and `![Znvz9BpL1etvIJWXrIaxNw7cMHb72/bE]` on prod. UAT2 overrides that ciphertext with a clear token. The clear value is not copied into this note.

Addresses inside the WSDL files are empty. The YAML `eoc.wsdl.location` values override them at runtime, and Runtime Manager properties override the YAML where they are set.

`SLuno.wsdl` is packaged and unused. `receiveSLNotification.wsdl` is packaged and unused; it is a sample SOAP envelope, not a WSDL. The running publish contract is `dos.wsdl`.

### Exchange

Reviewed in Exchange on 22 Dec 2026. All TSTT lists nine assets. Ericsson lists the five HTTP APIs that All TSTT also lists. This application is not in either list. The organisation Exchange record is `exchange/exchange.md`.

### Access Management

Reviewed in Access Management on 22 Dec 2026. Audit Logs were exported for business groups TSTT and Ericsson. The organisation record is `access-management/access-management.md`.

### Runtime Manager Servers

Reviewed in Runtime Manager Servers on 22 Dec 2026. The organisation record is `runtime-manager/servers.md`. This application is on `mule-enterprise-4.4` in UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD, and the PROD server group. It is also on UAT2 `mule-enterprise-4.9`.

### Runtime Manager Alerts

Reviewed in Runtime Manager Alerts on 23 Dec 2026. The organisation record is `runtime-manager/alerts.md`. UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD, and PROD each show `You currently do not have any alerts.` There is no alert definition and no recipient. This list is separate from the Alerts History tab on the application.

### Runtime Manager server Properties

Reviewed in Runtime Manager server Properties on 23 Dec 2026. The organisation record is `runtime-manager/server-properties.md`. Custom Properties is empty on every opened target. Discovered Properties is off. `mule.key` and `mule.env` are absent from those pages. The `mule.key` value is delivered separately.

### Runtime Manager dashboard traffic

Reviewed in Runtime Manager dashboards on 23 Dec 2026. The organisation record is `runtime-manager/dashboard-traffic.md`. UAT2 `mule-enterprise-4.4` showed this application Started with 0 / 0 / 0 on 3 Hours, 2 / 4 / 182 on 24 Hours, and 1 / 4 / 182 on 7 Days. Captured SIT2 and PREPROD rows showed Unknown and 0 / 0 / 0 on all four ranges. PROD node2 rows showed Unknown and 0 / 0 / 0 on all four ranges. PROD node1 3 Hours showed Unknown and 0 / 0 / 0. Those Disconnected zeros are backup for point 7. They are not proof that the node received no requests.

## Deployments

There is no `local` environment. Runtime Manager names the deployed file `e-sl-adapter-api.jar`. The file in this folder is `app_17304097_artifact.zip`. Its SHA-1 is `bbed8e250ce5855e5342544b6b5cfcd970a6a697`. Runtime 4.4.0-20230724, agent 2.5.3, Java 11. The pom was built for 4.4.0-20230320. Maven coordinates are `f944ce9c-dc41-445b-a40c-dba29b61dc68:e-sl-adapter-api:1.0.0`. `log4j2.xml` writes `$MULE_HOME/logs/e-sl-adapter-api.log` at 10 MB, 10 files. `exchange-docs/home.md` is empty.

That SHA-1 is the jar on UAT1, UAT2 (4.4), DEV2, SIT2, and PREPROD. SIT1 and PROD are different jars. They are not `app_17304097_artifact.zip`.

`Unknown` on the 22 Dec 2026 Servers page means the target was Disconnected. The App status column is the last status Runtime Manager reported for that deployment.

| Environment | Application id | Target | Target status | App status | Last updated | SHA-1 | Listener host from YAML |
|---|---|---|---|---|---|---|---|
| UAT1 | 17304097 | `mule-enterprise-4.4`, Gateway | Running | Started | 2023-10-06 | `bbed8e250ce5855e5342544b6b5cfcd970a6a697` | `maumuladm1.corp.tstt.local` |
| UAT2 | 26929299 | `mule-enterprise-4.4`, Mule | Running | Started | 2026-01-20 | `bbed8e250ce5855e5342544b6b5cfcd970a6a697` | `maumuladm2.corp.tstt.local` |
| DEV2 | 17647109 | `mule-enterprise-4.4`, Gateway | Disconnected | Started | 2023-10-06 | `bbed8e250ce5855e5342544b6b5cfcd970a6a697` | `MUL-NDEV-APP` |
| SIT1 | 17647569 | `mule-enterprise-4.4`, Mule | Disconnected | Started | 2023-12-07 | `c2855a8ab8d2a47264ddd12eb68ea854c7c407ec` | `maumultst1.corp.tstt.local` |
| SIT2 | 17647363 | `mule-enterprise-4.4`, Mule | Disconnected | Started | 2025-02-28 | `bbed8e250ce5855e5342544b6b5cfcd970a6a697` | `maumults2app.corp.tstt.local` |
| PREPROD | 17647291 | `mule-enterprise-4.4`, Gateway | Disconnected | Started | 2023-10-06 | `bbed8e250ce5855e5342544b6b5cfcd970a6a697` | `0.0.0.0` |
| PROD | 17553488 | `mule-enterprise-4.4`, server group | Disconnected | Started | 2025-09-29 | `d2f46d61ffd376d90cb712290abde5a5b6b7f809` | `0.0.0.0` |

PROD SHA-1 `d2f46d61ffd376d90cb712290abde5a5b6b7f809` was checked against `app_17553488_artifact.zip`, downloaded on 21-Dec-2026. SIT1 SHA-1 `c2855a8ab8d2a47264ddd12eb68ea854c7c407ec` was checked against `app_17647569_artifact.zip`, downloaded the same day.

UAT1 uptime on 14 Dec 2026 was 2 years 9 months 6 days. UAT2 uptime on the 4.4 target was 10 months 23 days.

UAT2 also has a second copy on `mule-enterprise-4.9`, application 26783531. Runtime Manager lists SHA-1 `bbed8e250ce5855e5342544b6b5cfcd970a6a697`, last updated 2026-01-06, status DEPLOYMENT_FAILED. That SHA-1 is `app_17304097_artifact.zip`, so that copy was not downloaded again. Flow Monitoring, Alerts History, and Logging were opened on both UAT2 copies.

PROD is a server group of two nodes, `mule-enterprise-4.4-node1` and `mule-enterprise-4.4-node2`. On 22 Dec 2026 both nodes were Disconnected. This application last reported Started on both nodes. That matches the architecture: prod Mule is two nodes behind `maumulmgr1.corp.tstt.local`. The server detail for every environment is in `runtime-manager/servers.md`.

Reviewed in Runtime Manager PROD on 23 Dec 2026. The organisation record is `runtime-manager/prod-console.md`. The Applications page and both node dashboards showed this application as `Unknown`. Date Modified was 2025-10-03 01:01:41. Captured node rows showed Mule Messages, Errors, and Response Time 0. A later group dashboard capture showed `No data to show`. That console view is backup for the point 7 traffic check on the nodes.

Runtime Manager properties override the YAML. A property set here is what the running app uses for that key.

UAT2 sets five properties. All five clear values were opened.

| Property | UAT2 runtime value | `uat2-config.yaml` |
|---|---|---|
| `secure::eoc.wsdl.location.customer.order` | `http://10.85.13.35:9002/cwf/services/replyCustomerOrderInterface` | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/replyCustomerOrderInterface` |
| `secure::eoc.wsdl.location.customer.status` | `http://10.85.13.35:9002/cwf/services/replyCustomerOrderStatusInterface` | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/replyCustomerOrderStatusInterface` |
| `secure::eoc.wsdl.location.publishCustomerOrder` | `http://10.85.13.35:9002/cwf/services/receiveSLNotification` | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/receiveSLNotification` |
| `secure::streamline.hostname.location` | `staging6-streamline.tstt.co.tt` | `staging3-streamline.tstt.co.tt` |
| `secure::streamline.serverToken` | Clear value. Not the Blowfish ciphertext in the YAML. | `![uUgHZGob/7TZ670RB/2p4rTLnWObwr6U]` |

A UAT2 restore has to set those five properties again. The YAML alone points Order Care at `maueocadmpe1.corp.tstt.local:7001` and Streamline at `staging3-streamline.tstt.co.tt`.

SIT1 sets four properties. All four clear values were opened. SIT1 does not set `secure::streamline.serverToken`.

| Property | SIT1 runtime value | `sit1-config.yaml` |
|---|---|---|
| `secure::eoc.wsdl.location.customer.order` | `http://maueoctstpe1.corp.tstt.local:7001/cwf/services/replyCustomerOrderInterface` | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/replyCustomerOrderInterface` |
| `secure::eoc.wsdl.location.customer.status` | `http://maueoctstpe1.corp.tstt.local:7001/cwf/services/replyCustomerOrderStatusInterface` | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/replyCustomerOrderStatusInterface` |
| `secure::eoc.wsdl.location.publishCustomerOrder` | `http://maueoctstpe1.corp.tstt.local:7001/cwf/services/receiveSLNotification` | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/receiveSLNotification` |
| `secure::streamline.hostname.location` | `staging-streamline.tstt.co.tt` | `staging3-streamline.tstt.co.tt` |

A SIT1 restore has to set those four properties again. The YAML alone points Order Care at `maueocadmpe1.corp.tstt.local:7001` and Streamline at `staging3-streamline.tstt.co.tt`. SIT1 is a different jar from the archive in this folder, so that YAML comparison is the recorded `sit1-config.yaml`, not a reading of the SIT1 jar.

SIT2 sets five properties. All five clear values were opened.

| Property | SIT2 runtime value | `sit2-config.yaml` |
|---|---|---|
| `secure::eoc.wsdl.location.customer.order` | `http://eoc-emm-cld-pe.corp.tstt.local:9002/cwf/services/replyCustomerOrderInterface` | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/replyCustomerOrderInterface` |
| `secure::eoc.wsdl.location.customer.status` | `http://eoc-emm-cld-pe.corp.tstt.local:9002/cwf/services/replyCustomerOrderStatusInterface` | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/replyCustomerOrderStatusInterface` |
| `secure::eoc.wsdl.location.publishCustomerOrder` | `http://eoc-emm-cld-pe.corp.tstt.local:9002/cwf/services/receiveSLNotification` | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/receiveSLNotification` |
| `secure::streamline.hostname.location` | `staging2-streamline.tstt.co.tt` | `staging3-streamline.tstt.co.tt` |
| `secure::streamline.serverToken` | Clear value. Not the Blowfish ciphertext in the YAML. Value delivered separately. | `![uUgHZGob/7TZ670RB/2p4rTLnWObwr6U]` |

A SIT2 restore has to set those five properties again. The YAML alone points Order Care at `maueocadmpe1.corp.tstt.local:7001` and Streamline at `staging3-streamline.tstt.co.tt`.

Application properties were empty on UAT1, DEV2, PREPROD, and PROD.

Reviewed in Runtime Manager Settings on 23 Dec 2026. Flow Monitoring is Enabled on UAT2 application 26929299 on `mule-enterprise-4.4`, with the text `Send Flow Monitoring data to the management plane to view.` It is Disabled on UAT1, UAT2 application 26783531 on `mule-enterprise-4.9`, DEV2, SIT1, SIT2, PREPROD, and PROD, with the text `Do not store any metadata.` Alerts History on every deployment shows `There are no related alerts triggered.` UAT1 Logging adds DEBUG for `org.mule.runtime.core.internal.processor.LoggerMessageProcessor`, `org.mule.extension.http`, and `org.mule.service.http`. UAT2 application 26929299 adds DEBUG for `org.mule.service.http.impl.service.HttpMessageLogger`. SIT1 adds DEBUG for `org.mule.runtime.core.internal.processor.LoggerMessageProcessor` and `org.mule.service.http.impl.service.HttpMessageLogger`. PROD adds DEBUG for `org.mule.runtime.core.internal.processor.LoggerMessageProcessor`, `org.mule.service.http`, and `org.mule.extension.http`. Each saved Logging row has a close button. UAT2 application 26783531, DEV2, SIT2, and PREPROD have no additional Logging categories. The Logging tab still shows the unused add-row, with level INFO and the placeholder `package.name`. A restore of UAT2 application 26929299 has to enable Flow Monitoring and set the HttpMessageLogger DEBUG category. A UAT1 or PROD restore has to set the three DEBUG categories recorded for that environment. A SIT1 restore has to set the two DEBUG categories recorded for SIT1.

## Restoring this application

Restore prod. It is the rollback for the Camel cutover. There are no schedulers. The object store is on disk. Duplicate keys from the previous run can still be there after a restart until the 180 second TTL expires.

`app_17304097_artifact.zip` is the UAT1 jar. Prod is `app_17553488_artifact.zip`, SHA-1 `d2f46d61ffd376d90cb712290abde5a5b6b7f809`, last updated 29 Sep 2025. SIT1 is `app_17647569_artifact.zip`, SHA-1 `c2855a8ab8d2a47264ddd12eb68ea854c7c407ec`. Deploying the UAT1 zip onto prod or SIT1 replaces those jars.

1. Install Mule EE 4.4.0-20230724 on Java 11 and apply a current license. The license date recorded on the UAT1 runtime for the sibling applications is 18 Jan 2024.
2. For UAT1, UAT2, DEV2, SIT2, or PREPROD, deploy `app_17304097_artifact.zip` as-is. Its SHA-1 is `bbed8e250ce5855e5342544b6b5cfcd970a6a697`. Do not unpack it and zip it again. For prod, deploy `app_17553488_artifact.zip`. For SIT1, deploy `app_17647569_artifact.zip`.
3. Set `mule.env` to the YAML prefix: `prod`, `uat1`, `uat2`, `sit1`, `sit2`, `preprod`, or `dev2`. The Anypoint name PREPROD is the value `preprod`. Set `mule.key` to the original Blowfish key.
4. On prod, deploy to the server group so `mule-enterprise-4.4-node1` and `mule-enterprise-4.4-node2` both run the jar. The listeners bind `0.0.0.0`. Ports 9083, 9092, 9081, 8061, and 8062 must be free on both nodes.
5. On UAT1, UAT2, SIT1, and SIT2 the listener binds a machine name (`maumuladm1`, `maumuladm2`, `maumultst1`, `maumults2app`). The app starts only when that name resolves to an address on the runtime. On any other machine, set `tstt.esb.hostname.server` to `0.0.0.0` before starting.
6. On UAT2, set the five Runtime Manager properties in the deployments section. Without them the app calls `maueocadmpe1.corp.tstt.local:7001` and Streamline `staging3-streamline.tstt.co.tt`.
7. On SIT2, set the five Runtime Manager properties in the deployments section. Without them the app calls the same shared non-prod Order Care host and staging3. The opened SIT2 Order Care host is `eoc-emm-cld-pe.corp.tstt.local:9002`. The opened Streamline host is `staging2-streamline.tstt.co.tt`.
8. The keystore `ampliasvr.jks` has to be at `${mule.home}/apps/${app.name}/ampliasvr.jks`. It is already inside the archive. Ports 9083, 9092, and 9081 will not accept TLS without it.
9. Open outbound access to the backend row for that environment. Order Care is ports 7001, 7003, or 9002. Streamline is HTTPS 443.

| Item | Already recorded | Still required to start |
|---|---|---|
| Deployable | UAT1 / UAT2 / DEV2 / SIT2 / PREPROD: SHA-1 `bbed8e250ce5855e5342544b6b5cfcd970a6a697`. SIT1: `c2855a8ab8d2a47264ddd12eb68ea854c7c407ec`. PROD: `d2f46d61ffd376d90cb712290abde5a5b6b7f809`. `requiredProduct` is `MULE_EE`, `minMuleVersion` is 4.4.0. | `app_17304097_artifact.zip` for the UAT1 jar. Prod is `app_17553488_artifact.zip`. SIT1 is `app_17647569_artifact.zip`. Unpacking a zip and zipping it again changes the SHA-1. |
| `mule.env` | File prefix listed above. | `-M-Dmule.env=prod` on the runtime being restored. |
| `mule.key` | Not present in the application. Runtime Manager server Properties on 23 Dec 2026 do not list it. The only encrypted YAML value is `streamline.serverToken` (`![...]`). Hosts, ports, and paths are plaintext in the same file. | The original key, value delivered separately. The secure-properties config still needs it to start, so the listeners do not bind without it. UAT2 and SIT2 still need the Runtime Manager token property if that override is kept. |
| Runtime | Mule EE 4.4.0-20230724, Java 11, agent 2.5.3. Pom target 4.4.0-20230320. | A current Mule EE license. Anypoint is optional when `mule.env` and `mule.key` are set in `wrapper.conf`. |
| Entry path | Prod binds `0.0.0.0` on 9083, 9092, 9081, 8061, and 8062. | The load balancer, DNS, and firewall in front of those five ports. HTTPS on 9083, 9092, and 9081. HTTP on 8061 and 8062. |

The archive and this document do not start the application by themselves. `mule.key` and a current license are required. If the Mule hosts are gone, the load balancer has to be pointed at the new nodes as well. A UAT2 or SIT2 restore also needs the Runtime Manager properties in the deployments section.

## Source files

Paths below are inside `app_17304097_artifact.zip`.

| File | Role |
|---|---|
| `global.xml` | HTTPS and HTTP listeners, Order Care SOAP consumers, Streamline HTTP client, object store, TLS context, secure-property config |
| `customer-order.xml` | Port 9083 |
| `customer-order-status.xml` | Port 9092 |
| `publish-customer-order.xml` | Port 9081 |
| `sl-customer-order.xml` | Port 8061 |
| `sl-customer-status.xml` | Port 8062 |
| `config/*-config.yaml` | One file per environment |
| `dwl/*.dwl` | Request and response mappings |
| `replyCustomerOrderInterface.wsdl` | Order Care `replyCustomerOrder` |
| `replyCustomerOrderStatusInterface.wsdl` | Order Care `replyCustomerOrderStatus` |
| `dos.wsdl` | Order Care `receiveSLNotificationOperation` |
| `ampliasvr.jks` | Inbound HTTPS keystore for 9083, 9092, and 9081 |
| `log4j2.xml` | Rolling file `$MULE_HOME/logs/e-sl-adapter-api.log`, 10 MB, 10 files |
