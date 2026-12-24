# e-amplia-adapter-api

| Field | Value |
|---|---|
| Application | e-amplia-adapter-api |
| Role | TSTT service-management adapter |
| Mule runtime | 4.4 |
| Application version | 1.0.0 |
| Description | Hybrid application on Anypoint Runtime Manager. It exposes the TSTT service-management operations and calls Ericsson Granite, Ericsson Order Care (CWF), the EAI assignment service, and Amplia. Conkord is recording it as part of the MuleSoft snapshot taken so the integration layer can be restored. TSTT cut production traffic from MuleSoft to Apache Camel on 29–30 Oct 2026 because of the MuleSoft licence cost. The Mule production nodes have carried no consumer traffic since that cutover. This application is the record of the Amplia and Ericsson behaviour the Camel APIs preserve. |

## What it does

The application sits between TSTT order consumers and two backend groups:

- Ericsson, for network design, activation details, feasibility, and order-care workflow.
- Amplia, for VoIP activation status and order-closure confirmation.

Consumers on the TSTT side are Streamline, Ericsson Order Care, Amplia CRM, and Ericsson UWS. They keep calling the same service-management paths. Each operation has its own port. There is no RAML or OpenAPI. The contract is the listener path, the DataWeave mapping, and the WSDL packed in the application.

## Operations

Timeout on every listener and every outbound call is 30 seconds. The Order Care, Granite, and Amplia calls are wrapped in `until-successful` with `maxRetries="5"`. The assignment POST on port 4771 is not. The wait between retries is not set, so it stays at the Mule 4 default of 60 seconds.

| Flow | Port | Path | Caller payload | Backend |
|---|---|---|---|---|
| `customerOrderInformationFlow` | 4764 | `/serviceManagement/customerOrderInformation` | JSON `customerOrderInformation_request` | Ericsson Order Care SOAP `configStatus` |
| `publishCustomerOrder` | 4789 | `/serviceManagement/publishCustomerOrder` | JSON `publishCustomerOrder_request` | Ericsson Order Care SOAP `installationStatus` |
| `publishCustomerOrderFlow` | 7223 | `/serviceManagement/publishCustomerOrder` | JSON `publishCustomerOrder_request` | Amplia REST |
| `api-main` and `implementationAssignDesignResourceFlow` | 4771 | `/serviceManagement/assigndesignNetworkResource` | SOAP `AsgnMgmt_SVC` | EAI SOAP `AsgnMgmt_Service` |
| `getActivationsDetailsFlow` | 4153 | `/serviceManagement/getActivationDetails` | JSON `getActivationDetails_request` | Ericsson Granite SOAP `getActivation` |
| `validateNetworkResourceFeasabilityFlow` | 3565 | `/serviceManagement/validateNetworkResourceFeasibility` | JSON `validateNetworkResourceFeasibility_request` | Ericsson Granite SOAP `submitFC` |

Ports and paths are the same in every environment. The listener host for an environment is in the environment-host table.

### Customer order information (4764)

Amplia service-configuration status going into Ericsson Order Care.

Example, using the UAT1 listener host: `http://maumuladm1.corp.tstt.local:4764/serviceManagement/customerOrderInformation`. The same port and path apply in every environment. Substitute the listener host from the environment-host table.

The JSON request is mapped to an `ampliaServiceConfig` XML document: customer id and name, order id, directory number (`dn`), OSP type, Amplia bundle id, and the flags `isBBIPTVActivated`, `isProceedVoIPActivation`, `isVoIPActivated`, `isVoIPDeactivated`, `isProceedVoIPDeactivation`. The inbound flags are read from `isVoIpActivated` and `isVoIpDeactivated` and sent as `isVoIPActivated` and `isVoIPDeactivated`.

The SOAP operation is `configStatus` on `receiveServiceConfigInfo`. Order Care answers with `ampliaAsyncAck`. The JSON response is `customerOrderInformation_response` with `message`, `description`, `customerId`, `customerName`, `orderId`, and `dn`.

Before the SOAP call, an idempotent-message validator stores the request path plus the XML body. A repeat inside the retention window does not call Order Care. See the shared rules below.

### Publish customer order (4789)

Installation and work-order result going into Ericsson Order Care.

The JSON request is mapped to `WorkOrderInformation`: customer id and name, order id, directory number, BSCS contract id, service installed or uninstalled with dates, work-order completion with date, and the SIP block (SO number, LCC/ACC, LATA, LEN/LTID, SIP URI, client type, location, SIP password, `option`, `sipOption`). Installation and uninstallation dates are cast to `Date`.

The SOAP operation is `installationStatus` on `receiveServiceInstallationConfirmation`. The response is the same `ampliaAsyncAck` shape, under `publishCustomerOrder_response`.

This flow uses the same idempotent store as customer order information. The key includes the request path, so the two operations do not collide.

### Publish customer order, PEOC (7223)

The return path, into Amplia. The path is the same string as port 4789. The port decides the direction.

`workOrderCompletionStatus` selects the Amplia API:

- Empty or missing: POST JSON `serviceProvisioningStatus` to `/api/voipActivationStatus`. Body carries customer, order, directory number, BSCS contract id, `isVoIPActivated`, `isVoIPDeactivated`, and the full SIP block.
- Present: POST JSON `WorkOrderInformation` to `/api/orderClosureConfirmation`. Body carries customer, order, directory number, BSCS contract id, completion flag and date, and only SIP `option` and `sipOption`.

Amplia replies with `voipActivationStatus_response` or `orderClosureConfirmation_response`. Both are mapped back to `publishCustomerOrder_response` (`message`, `description`, customer, order, `dn`).

Amplia is called with HTTP basic authentication. The YAML username is `api`. The password is a Blowfish secure property. The hostname is an IP because the DNS name contains an underscore, which this HTTP connector rejects. The UAT1 comment names that host `Amplia_DLO_Test`. The prod comment names it `Amplia_DLO_Prod`.

The third branch writes `message: "message this in an error"`. The choice is a boolean emptiness check, so that branch does not run for a normal request.

### Assign / design network resource (4771)

SOAP pass-through of Ericsson Assignment Management.

APIkit SOAP exposes the 19 operations in `AsgnMgmt_SVC.wsdl`: `submit`, `complete`, `cancel`, `reExecute`, `getReqData`, `getReqList`, `getReqStatus`, `getSvcLoc`, `getPrimaryObject`, `getPrimaryObjectDependencies`, `getReqCount`, `getSitePaths`, `findReqs`, `findPrimaryObjects`, `testSubmit`, `getModifiedInput`, `submitOperationList`, `testSubmitOperationList`, `getModifiedOperationList`.

Every operation posts the original SOAP envelope to `POST /ADsoa/services/AsgnMgmt_Service` and returns the SOAP body. The caller's `SOAPAction` header is forwarded. Each generated flow also sets a variable named `SOAPAction` to the literal `submit`. The implementation never reads that variable.

On any error the flow returns XML `{ message: "Pls review your request, it is not possible to process your transaction at this moment." }`.

`AsgnMgmt_Service.remote.sit1.wsdl` and `cal3g.wsdl` are packaged and unused. The running WSDL is `AsgnMgmt_SVC.wsdl`. Addresses inside the WSDL files are not the runtime addresses. The YAML `address` and `tstt.eai` values override them.

### Get activation details (4153)

Order and customer details going to Ericsson Granite, so Granite can return the network elements assigned to the service.

The request originator is hardcoded to `EOC`, with a timestamp and `webAuthenticationToken` `0000`. `customerServiceInfo` selects the request shape:

- Present: order, customer, and service are sent. The service type is read from the field `serviceTye`.
- Absent: order and customer only. This is the new-activation path.

Both branches call SOAP `getActivation` on `ActivationDetailsService`. The JSON response is `getActivationDetails_response`:

- `networkElementInfo`: equipment, node, shelf, slot, port, channel, network, region, Calix OLT type, FDH site and port, NAP site, equipment, port, count, latitude and longitude, splitter and splitter port.
- `circuitInfo`: circuit id and type, A and Z elements and sites, path name, `isLastCustomerOverMDUONT`.
- `cpeInfo`: copied from the SOAP body.
- `serviceInfo`: `data`, `voice`, and a `video` list (ethernet port, VLAN, vb, IPTV path, circuit path id, ONT slot, service code, multicast profile, tag action).
- `locationInfo`: geographical block, building, host/rem, exchange, customer location name.
- `ErrorHandler`: current timestamp, `retunrCode`, `returnMessae`.

The SOAP element the mapping reads is spelled `getActivactionResponse`. Those spellings are the contract.

### Validate network resource feasibility (3565)

Address feasibility going to Ericsson Granite, which answers with the Amplia access network that can serve the address.

The JSON request carries address name and number, city, country, customer line of business, latitude and longitude, serving terminal id, and four booleans: `fetchONTList`, `fetchServingTermPorts`, `fetchTechnologyDetails`, `fetchVendorDetails`. The originator is `EOC`. The SOAP operation is `submitFC` on `FCService`.

The JSON response is `validateNetworkResourceFeasibility_response`, a list of FAT sites. Each site includes serving-terminal ports, splitter ports, access technology, vendor, OLT model, CPE/ONT models, and `ampliaNetwork`. `isMDUUnit`, `isSecondaryCustomer`, and `ampliaNetwork` are returned as strings. `ErrorHandler` carries the Granite header timestamp, `returnCode`, and `returnMessage`. The mapping reads the backend element `serviceFeasbility`.

## Shared behaviour

Customer order information and publish-on-4789 share one in-memory object store named `Object_store`. It is not persistent. The entry TTL is `objectStore.entryTTL` (120000 ms) and the expiration scan is `objectStore.expirationInterval` (180000 ms) in every environment file. A restart clears it. A second Mule node does not see it.

A duplicate returns HTTP error JSON:

```json
{ "customerOrderInformation_response": { "message": "ERROR", "description": "Looks like the order has been already proceesed, pls review it on SL" } }
```

Publish-on-4789 uses the same sentence under `publishCustomerOrder_response`. "SL" is Streamline.

A SOAP timeout on those two flows returns `message: "ERROR"` and `description: "Looks like the server is taking to long to respond, this can be caused by either poor connectivity or an error with our servers. Please try again in a while"`. The error body is still written on the HTTP error response.

There are no schedulers in the application.

## Configuration

`global.xml` loads `config/${mule.env}-config.yaml` and decrypts it with `${mule.key}` (Blowfish). The files in the application are `local`, `dev2`, `sit1`, `sit2`, `uat1`, `uat2`, `preprod`, and `prod`. Ports, paths, and backend addresses below come from those YAML files. `mule.env` and `mule.key` are not inside the application.

### Environment hosts

Every listener in one environment binds to the listener host. `0.0.0.0` means all interfaces on that runtime. The assignment SOAP host is the hostname the application publishes for port 4771 (`loadBalancer.hostname`).

| Environment | Listener host | Assignment SOAP host |
|---|---|---|
| uat1 | `maumuladm1.corp.tstt.local` | `maumuladm1.corp.tstt.local` |
| uat2 | `maumuladm2.corp.tstt.local` | `maumuladm2.corp.tstt.local` |
| sit1 | `maumultst1.corp.tstt.local` | `maumultst1.corp.tstt.local` |
| sit2 | `0.0.0.0` | `maumults2app.corp.tstt.local` |
| dev2 | `MUL-NDEV-APP` | `0.0.0.0` |
| preprod | `0.0.0.0` | `0.0.0.0` |
| prod | `0.0.0.0` | `maumulmgr1.corp.tstt.local` |
| local | `0.0.0.0` | `maumulmgr1.corp.tstt.local` |

A caller URL is `http://{listener host}:{port}{path}`.

UAT1 customer order, from `uat1-config.yaml`: `http://maumuladm1.corp.tstt.local:4764/serviceManagement/customerOrderInformation`.

Prod listens on all interfaces, so `prod-config.yaml` does not name a caller hostname for port 4764. The assignment-management SOAP address it does publish is `http://maumulmgr1.corp.tstt.local:4771`. `maumulmgr1.corp.tstt.local` is the prod Mule tier. The Camel balancer on the 2 Dec 2026 architecture slide is `meaum1mgr1.corp.tstt.local`.

`dev2` is the exception. `dev2-config.yaml` sets the listener host to `MUL-NDEV-APP`, a computer name rather than a `corp.tstt.local` name. The same string is the dev2 listener host in the other UAT1 applications. It does not resolve from this network. The HTTP listener binds to that name, so the dev2 runtime has to resolve it to one of its own addresses. The assignment SOAP host in this file is `0.0.0.0`, so the address published for port 4771 is `http://0.0.0.0:4771`.

### Backends

| Environment | Granite activation | Granite feasibility | EAI assignment | Customer order information | Publish customer order | Amplia |
|---|---|---|---|---|---|---|
| uat1, uat2, sit1, dev2, preprod | `http://10.85.119.183:8570/ActivationDetailsBean/ActivationDetailsService` | `http://10.85.119.183:8580/FeasibilityCheck/FCService` | `http://10.85.119.183:7280/ADsoa/services/AsgnMgmt_Service` | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/receiveServiceConfigInfo` | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/receiveServiceInstallationConfirmation` | `http://192.168.55.47:8012` |
| sit2, as last running | `http://10.85.119.183:8570/ActivationDetailsBean/ActivationDetailsService` | `http://10.85.119.183:8580/FeasibilityCheck/FCService` | `http://10.85.119.183:7280/ADsoa/services/AsgnMgmt_Service` | `http://10.85.13.16:9002/cwf/services/receiveServiceConfigInfo` | `http://10.85.13.16:9002/cwf/services/receiveServiceInstallationConfirmation` | `http://192.168.87.37:8012` |
| prod | `http://maueaiappf.corp.tstt.local:8570/ActivationDetailsBean/ActivationDetailsService` | `http://maueaiappf.corp.tstt.local:8570/FeasibilityCheck/FCService` | `http://maueaiappf.corp.tstt.local:7280/ADsoa/services/AsgnMgmt_Service` | `http://uws.corp.tstt.local:7003/cwf/services/receiveServiceConfigInfo` | `http://uws.corp.tstt.local:7003/cwf/services/receiveServiceInstallationConfirmation` | `http://192.168.87.35:8012` |
| local | `http://10.85.119.183:8570/ActivationDetailsBean/ActivationDetailsService` | `http://10.85.119.183:8580/FeasibilityCheck/FCService` | `http://localhost:7280/ADsoa/services/AsgnMgmt_Service` | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/receiveServiceConfigInfo` | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/receiveServiceInstallationConfirmation` | `http://192.168.87.35:8012` |

Amplia is two POSTs on that host: `/api/voipActivationStatus` and `/api/orderClosureConfirmation`. Basic auth user is `api`. The YAML comment on `10.85.119.183` is `maueaiadm3_mgmt.corp.tstt.local`. Prod Order Care uses `uws.corp.tstt.local`, which is the Ericsson UWS host on the architecture slide. Prod feasibility uses port 8570 on the same host as activation. Every non-prod file uses port 8580 for feasibility. The SIT2 row is the last running configuration. `sit2-config.yaml` still contains the shared non-prod Order Care host and Amplia `192.168.55.47`. The running values come from the three Runtime Manager properties in the deployments section. Copying the YAML without those properties restores the wrong backends.

`local-config.yaml` points Amplia at the prod IP and uses the prod password value. Its comment still says `Amplia_DLO_Test`.

### Exchange

Reviewed in Exchange on 22 Dec 2026. This application is the HTTP API asset `e-amplia-adapter-api` in business group Ericsson (`f944ce9c-dc41-445b-a40c-dba29b61dc68`). Asset version `2.0.0` is Stable and Not Validated. API version is `v1 Private`. Christian Harris published it. Home documentation is empty. The three-dot menu shows Search for content and Delete versions. Download is absent, and the asset holds no RAML, OAS, or WSDL file. Manage versions lists one patch, `2.0.0` Stable. The Instances column is empty. The organisation Exchange record is `exchange/exchange.md`.

### Access Management

Reviewed in Access Management on 22 Dec 2026. Audit Logs were exported for business groups TSTT and Ericsson. The organisation record is `access-management/access-management.md`.

### Runtime Manager Servers

Reviewed in Runtime Manager Servers on 22 Dec 2026. The organisation record is `runtime-manager/servers.md`. This application is on `mule-enterprise-4.4` in UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD, and the PROD server group. It is not on UAT2 `mule-enterprise-4.9`.

### Runtime Manager Alerts

Reviewed in Runtime Manager Alerts on 23 Dec 2026. The organisation record is `runtime-manager/alerts.md`. UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD, and PROD each show `You currently do not have any alerts.` There is no alert definition and no recipient. This list is separate from the Alerts History tab on the application.

### Runtime Manager server Properties

Reviewed in Runtime Manager server Properties on 23 Dec 2026. The organisation record is `runtime-manager/server-properties.md`. Custom Properties is empty on every opened target. Discovered Properties is off. `mule.key` and `mule.env` are absent from those pages. The `mule.key` value is delivered separately.

### Runtime Manager dashboard traffic

Reviewed in Runtime Manager dashboards on 23 Dec 2026. The organisation record is `runtime-manager/dashboard-traffic.md`. Captured UAT2 rows for this application showed Started and 0 / 0 / 0 on 3 Hours, 24 Hours, and 7 Days. Captured SIT2 and PREPROD rows showed Unknown and 0 / 0 / 0 on all four ranges. PROD node rows that were captured showed Unknown and 0 / 0 / 0. Those Disconnected zeros are backup for point 7. They are not proof that the node received no requests.

## Deployments

Reviewed in Runtime Manager on 10 Dec 2026. There is no `local` environment. Every deployed copy is the same archive: SHA-1 `8b9414da6bef9774d12ab3d2be91b446572a2a0f`. Runtime Manager names it `e-amplia-adapter-api.jar`. The file in this folder is `app_17269628_artifact.zip`, and that SHA-1 was checked against it. Runtime 4.4.0-20230724, agent 2.5.3, Java 11. The pom was built for 4.4.0-20230320. `log4j2.xml` writes `$MULE_HOME/logs/e-amplia-adapter-api.log` at 10 MB, 10 files.

`Unknown` on the 22 Dec 2026 Servers page means the target was Disconnected. The App status column is the last status Runtime Manager reported for that deployment.

| Environment | Application id | Target | Target status | App status | Last updated | Listener host from YAML |
|---|---|---|---|---|---|---|
| UAT1 | 17269628 | `mule-enterprise-4.4`, Gateway | Running | Started | 2023-10-06 | `maumuladm1.corp.tstt.local` |
| UAT2 | 26931104 | `mule-enterprise-4.4`, Mule | Running | Started | 2026-01-09 | `maumuladm2.corp.tstt.local` |
| DEV2 | 17646722 | `mule-enterprise-4.4`, Gateway | Disconnected | Started | 2023-10-06 | `MUL-NDEV-APP` |
| SIT1 | 17647529 | `mule-enterprise-4.4`, Mule | Disconnected | Started | 2023-10-06 | `maumultst1.corp.tstt.local` |
| SIT2 | 17648740 | `mule-enterprise-4.4`, Mule | Disconnected | Started | 2025-02-13 | `0.0.0.0` |
| PREPROD | 17647213 | `mule-enterprise-4.4`, Gateway | Disconnected | Started | 2023-10-06 | `0.0.0.0` |
| PROD | 17554170 | `mule-enterprise-4.4`, server group | Disconnected | Started | 2023-10-09 | `0.0.0.0` |

UAT2 also has a disconnected server `mule-enterprise-4.9` (Java 17). This application is not deployed on it. UAT2 uptime on 10 Dec 2026 was 10 months 29 days.

PROD is a server group of two nodes, `mule-enterprise-4.4-node1` and `mule-enterprise-4.4-node2`. On 22 Dec 2026 both nodes were Disconnected. This application last reported Started on both nodes. That matches the architecture: prod Mule is two nodes behind `maumulmgr1.corp.tstt.local`.

Reviewed in Runtime Manager PROD on 23 Dec 2026. The organisation record is `runtime-manager/prod-console.md`. The Applications page and both node dashboards showed this application as `Unknown`. Date Modified was 2023-10-09 04:25:18. Captured node rows showed Mule Messages, Errors, and Response Time 0. A later group dashboard capture showed `No data to show`. That console view is backup for the point 7 traffic check on the nodes.

The server detail for every environment is in `runtime-manager/servers.md`.

Application properties were empty in UAT1, UAT2, DEV2, SIT1, PREPROD, and PROD. SIT2 overrides three YAML values:

| Property | SIT2 runtime value | `sit2-config.yaml` |
|---|---|---|
| `secure::tstt.esb.request.customerOrderInformation.address` | `http://10.85.13.16:9002/cwf/services/receiveServiceConfigInfo` | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/receiveServiceConfigInfo` |
| `secure::tstt.esb.request.publishCustomerOrder.address` | `http://10.85.13.16:9002/cwf/services/receiveServiceInstallationConfirmation` | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/receiveServiceInstallationConfirmation` |
| `secure::amplia.hostname.server` | `192.168.87.37` | `192.168.55.47` |

A SIT2 restore has to set those three properties again. The YAML alone points Order Care and Amplia at the shared non-prod hosts.

Reviewed in Runtime Manager Settings on 23 Dec 2026. Flow Monitoring is Enabled on UAT1, with the text `Send Flow Monitoring data to the management plane to view.` It is Disabled on UAT2, DEV2, SIT1, SIT2, PREPROD, and PROD, with the text `Do not store any metadata.` Alerts History on every deployment shows `There are no related alerts triggered.` UAT1 and PROD Logging add DEBUG for `org.mule.runtime.core.internal.processor.LoggerMessageProcessor`, `org.mule.service.http`, and `org.mule.extension.http`. Each saved Logging row has a close button. UAT2, DEV2, SIT1, SIT2, and PREPROD have no additional Logging categories. The Logging tab still shows the unused add-row, with level INFO and the placeholder `package.name`. A UAT1 restore has to enable Flow Monitoring and set those three DEBUG categories. A PROD restore has to set those same three DEBUG categories.

## Restoring this application

Restore prod. It is the rollback for the Camel cutover. Deploy `app_17269628_artifact.zip` from this folder. Do not rebuild it, and do not unpack it and zip it again. The object store is in memory, so there is no data to restore. There are no schedulers and no keystore.

1. Install Mule EE 4.4.0-20230724 on Java 11 and apply a current license. The license date recorded on the UAT1 runtime is 18 Jan 2024.
2. Deploy `app_17269628_artifact.zip` as-is. Its SHA-1 is `8b9414da6bef9774d12ab3d2be91b446572a2a0f`, the same archive Runtime Manager lists as `e-amplia-adapter-api.jar` on UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD, and PROD.
3. Set `mule.env` to the YAML prefix: `prod`, `uat1`, `uat2`, `sit1`, `sit2`, `preprod`, or `dev2`. The Anypoint name PREPROD is the value `preprod`. Set `mule.key` to the original Blowfish key.
4. On prod, deploy to the server group so `mule-enterprise-4.4-node1` and `mule-enterprise-4.4-node2` both run the jar. The listeners bind `0.0.0.0`. Ports 4153, 3565, 4764, 4771, 4789, and 7223 must be free on both nodes. Point `maumulmgr1.corp.tstt.local` at those nodes.
5. On UAT1, UAT2, and SIT1 the listener binds a machine name (`maumuladm1`, `maumuladm2`, `maumultst1`). The app starts only when that name resolves to an address on the runtime. On any other machine, set `tstt.esb.hostname.server` to `0.0.0.0` before starting.
6. On SIT2, set the three Runtime Manager properties in the deployments section. Without them the app calls `maueocadmpe1.corp.tstt.local:7001` and Amplia `192.168.55.47`.
7. Open outbound access to the backend row for that environment. Granite is ports 8570 and 8580, EAI is 7280, Order Care is 7001, 7003, or 9002, and Amplia is 8012.

| Item | Already recorded | Still required to start |
|---|---|---|
| Deployable | One archive. SHA-1 `8b9414da6bef9774d12ab3d2be91b446572a2a0f`. `requiredProduct` is `MULE_EE`, `minMuleVersion` is 4.4.0. | `app_17269628_artifact.zip` in this folder. Deploy that file. Unpacking it and zipping it again changes the SHA-1. |
| `mule.env` | File prefix listed above. | `-M-Dmule.env=prod` on the runtime being restored. |
| `mule.key` | Not present in the application. Runtime Manager server Properties on 23 Dec 2026 do not list it. Encrypted `amplia.security.password` is `![AdgiOj55nVA=]` on uat1, uat2, sit1, sit2, dev2, and preprod, and `![10oLCXeXjyU=]` on prod and local. | The original key, value delivered separately, or the clear Amplia password written back into the YAML. Without one of those, port 7223 cannot authenticate. The other five operations do not use this password. |
| Runtime | Mule EE 4.4.0-20230724, Java 11. | A current Mule EE license. Anypoint is optional when `mule.env` and `mule.key` are set in `wrapper.conf`. |
| Entry path | Prod binds `0.0.0.0` and publishes `http://maumulmgr1.corp.tstt.local:4771`. | The load balancer, DNS, and firewall in front of the six ports. |

The archive and this document do not start the application by themselves. `mule.key` and a current license are required. If the Mule hosts are gone, the load balancer has to be pointed at the new nodes as well.

## Source files

| File | Role |
|---|---|
| `global.xml` | Listeners, SOAP consumers, Amplia HTTP client, secure-property config |
| `customer-order-information.xml` | Port 4764 |
| `publish-customer-order.xml` | Ports 4789 and 7223 |
| `assign-design-resource-flow.xml` | Port 4771 |
| `get-activations-details.xml` | Port 4153 |
| `validate-network-resource-feasability.xml` | Port 3565 |
| `config/*-config.yaml` | One file per environment |
| `dwl/*.dwl` | Request and response mappings |
| `api/*.wsdl` | Granite, Order Care, and Assignment Management contracts |
