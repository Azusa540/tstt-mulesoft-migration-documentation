# tstt-portability-management

| Field | Value |
|---|---|
| Application | tstt-portability-management |
| Role | Number-portability facade. Four JSON calls to the Quadon gateway, and a file job that reimports ported-out numbers in BSCS |
| Mule runtime | 4.4 |
| Application version | 1.0.0-SNAPSHOT |
| Description | Mule application on Anypoint Runtime Manager. Four HTTP listeners accept JSON and call the number-portability gateway over SOAP. A file listener reads a drop folder and, for each ported-out number, calls Ericsson BSCS. A SOAP listener on port 8081 answers every Quadon operation with a not-implemented fault. Conkord is recording it as part of the MuleSoft snapshot taken so the integration layer can be restored. |

## What it does

Number portability is the move of a telephone number from one operator to another. The SOAP contract for that exchange is `api/teletech.wsdl`. The namespace is `http://portability.tt`. The service is `portabilityService`, the port is `portabilityPort`, and the port type is `quadonPortability`. The WSDL comments call these Quadon services. Every outbound call to that gateway sets sender `ERIC`, receiver `QNPG`, process `voice`, `pcsversion` `1.0`, and `msgversion` `1.0`. The archive does not name the system that calls the JSON listeners.

BSCS (Billing and Customer Service System) is Ericsson's billing system. CIL 5 (Customer Information Layer 5) is the SOAP API on BSCS. A directory number is the phone number: `dirnum` is the dialable value, `dnId` is BSCS's internal id. `E.164` is the numbering plan the directory-number call sends. It is a fixed value in the script. `dnStatus` `o` means the number is ported out. `dnStatus` `r` means the number is partially reserved. Those two letters are the ones this application tests and writes.

The JSON flows and the file flow do not call each other. A portability order that has to be validated, instructed, answered, or terminated is a JSON call. The BSCS reimport starts when a file appears in the drop folder.

Every JSON listener is plain HTTP. The base path is `/portabilityManagement`. The listener read timeout is 30 seconds. The SOAP consumers do not set a response timeout. Listeners set no `allowedMethods`, so each port accepts every HTTP method. A successful JSON response is `application/json` because the response script sets that output. Terminate is the exception: its success script writes an empty object as `application/java`. The SOAP request scripts set `application/xml`.

There is no RAML or OpenAPI. There is no API Autodiscovery. The contract is the listener path, the DataWeave mapping, and the WSDL packed in the application.

The gateway binding is SOAP document/literal. Each Quadon operation has its own SOAP action, `http://portability.tt/` plus the operation name. The three BSCS bindings are SOAP document/literal with an empty SOAP action.

## Operations

| Flow | Port | Path | Caller payload | Backend operation |
|---|---|---|---|---|
| `create-portability-order` | 7690 | `/portabilityManagement/createPortabilityOrder` | JSON `createPortabilityOrder_request` | Quadon `instructionRequest` |
| `validate-portability-order` | 7690 | `/portabilityManagement/validatePortabilityOrder` | JSON `validatePortabilityOrder_request` | Quadon `authorisationRequest` |
| `publish-portability-order` | 7691 | `/portabilityManagement/publishPortabilityOrder` | JSON `publishPortabilityOrder_request` | Quadon `authorisationResponse` or `instructionResponse` |
| `terminate-portability-order` | 7692 | `/portabilityManagement/terminatePortabilityOrder` | JSON `terminatePortabilityOrder_request` | Quadon `terminated` |
| `split-portability-orderFlow` | file | `/apps/mule-enterprise-standalone-4.4.0/logs/portability/input` | file content | BSCS `genericDirectoryNumberRead`, then `phoneNumberReimport` and `posfDirectorynumbermodifyWrite` when the status is `o` |
| `api-main` | 8081 | `/portabilityService/portabilityPort` | SOAP | none. Every operation returns a fault |

Validate uses the create listener config, so it binds port 7690 and base path `/portabilityManagement`. The YAML keys `validatePortabilityOrder.port` (`7692`) and `validatePortabilityOrder.basePath` are not read. The path `/validatePortabilityOrder` is read.

The SOAP listener binds `0.0.0.0` on port 8081 in every environment. It does not use the YAML listener host.

Ports, base path, and listener paths are the same in every environment file. Only the JSON listener host changes. The listener host for an environment is in the environment-host table.

Example, using the UAT1 listener host: `http://maumuladm1.corp.tstt.local:7690/portabilityManagement/createPortabilityOrder`. Substitute the host from the environment-host table. The prod file binds the JSON listeners to all interfaces (`0.0.0.0`). The SOAP listener already binds all interfaces.

A successful Quadon reply is `AcknowledgeMessage`. Create, validate, and publish copy the header into JSON: `errorcode`, `errorcodedescription`, `sender`, `receiver`, `msgtype`, `msgversion`, `msgidentifier`, `process`, `pcsversion`, and `msgdatetime`. Validate also copies `messagebody.originalmessage`.

Create, validate, and publish have no error handler. A SOAP fault, a timeout, a connection failure, or a mapping failure leaves the flow. The listeners do not define `http:error-response`. The HTTP connector's default error response is status 500 and a body of `error.description`. The client receives that description.

Telephone-number ranges on validate, publish, and terminate are passed through `substring(value, 4, 11)`. DataWeave keeps the characters at indexes 4 through 10 and drops the first four characters. An 11-character value becomes 7 characters. The contact telephone number on validate is sent as the caller wrote it.

### Create (7690)

Sends an instruction request to the Quadon gateway. The WSDL body of `InstructionRequest` is two optional notes, `note1` and `note2`. The script sends those two notes and no telephone numbers.

The JSON request uses `createPortabilityOrder_request.header.msgidentifier`, `header.msgdatetime`, `portabilityOrder.note1`, and `portabilityOrder.note2`. `msgdatetime` is cast to DateTime.

The WSDL is `api/teletech.wsdl`. The endpoint is `${teletech.address.location}`.

The JSON response is:

```json
{
  "createPortabilityOrder_response": {
    "header": {
      "errorCode": "",
      "errorDescription": "",
      "sender": "",
      "receiver": "",
      "msgType": "",
      "msgversion": "",
      "msgidentifier": "",
      "process": "",
      "pcsversion": "",
      "msgdatetime": ""
    }
  }
}
```

`errorCode` is the gateway `errorcode`, coerced with `as String`. `msgdatetime` is coerced with `as String`.

This flow has no logger.

### Validate (7690)

Sends an authorisation request to the Quadon gateway. This is the portability check: recipient operator, donor operator, routing code, number type, contact number, and the number ranges.

The JSON request is `validatePortabilityOrder_request`:

| JSON | SOAP |
|---|---|
| `header.msgidentifier` | `msgidentifier` and `requestid` |
| `header.msgdatetime` | `msgdatetime`, cast to DateTime |
| `portabilityOrder.recipientNetworkOperator` | `recipientnetworkoperator` |
| `portabilityOrder.donorNetworkOperator` | `donornetworkoperator` |
| `portabilityOrder.routingCode` | `routingcode` |
| `portabilityOrder.typeofnumbers` | `typeofnumbers` |
| `portabilityOrder.customerInformation.contactMethod.contacttelephonenumber` | `contacttelephonenumber` |
| `portabilityOrder.checkspassed` | `checkspassed`, cast to Boolean |
| `portabilityOrder.overridecooloff` | `overridecooloff`, cast to Boolean |
| `portabilityOrder.item` | one `item` per range |

Each item sends `telephonenumberseriestart`, `telephonenumberserieend`, and `accounttype` cast to Number. The request header also writes `errorcode` `0` and `errorcodedescription` `Ok`. Customer name, address, SIM, and the other optional authorisation fields in the WSDL are not mapped. The WSDL allows up to 250 items.

The JSON response is `validatePortabilityOrder_response`. The header is the same shape as create. The extra field is `originalmessage`, taken from `AcknowledgeMessage.messagebody.originalmessage`.

This flow has no logger.

### Publish (7691)

Sends the operator's answer back to the Quadon gateway. `publishPortabilityOrder_request.header.msgtype` selects the SOAP operation.

When `msgtype` is `authorisation_response`, the flow builds `AuthorisationResponse` and calls `authorisationResponse`.

When `msgtype` is `instruction_response`, the flow builds `InstructionResponse` and calls `instructionResponse`.

Both bodies send `body.note1`, `body.note2`, and each `body.item`: start, end, `responsecode`, and `responsenote`. Start and end are substring'd. The authorisation script casts those two fields to String before the substring. The instruction script does not. The header copies `errorCode` and `errorDescription` from the caller. `msgdatetime` comes from the caller and is cast to DateTime.

When `msgtype` is any other value, the choice does nothing. The response script then runs on the original JSON and reads `AcknowledgeMessage`. That mapping fails, and the listener returns status 500.

The JSON response is `publishPortabilityOrder_response.header`, the same header shape as create.

The incoming request is logged at DEBUG. With the packaged `log4j2.xml`, that line is not written.

This is the only Quadon consumer that declares `<wsc:web-service-security>` with actor `http://schemas.xmlsoap.org/soap/actor/next` and no username, password, or token. Create, validate, and terminate do not declare web-service security. The WSDL contains no WS-Policy.

### Terminate (7692)

Sends a terminated message to the Quadon gateway.

The JSON request is `terminatePortabilityOrder_request`. `msgidentifier` comes from `header.msgidentifier` and is also written as `requestid`. `msgdatetime` is `now` on the Mule server. `errorcode` is `0`. `errorcodedescription` is `ok`.

The body reads three JSON keys whose names start with a space: `" originalnetworkoperator"`, `" currentnetworkoperator"`, and `" typeofnumbers"`. Each `body.item` sends the substring of `telephonenumberseriestart` and `telephonenumberserieend`. The WSDL requires `typeofnumbers`.

The success script is `output application/java` and an empty object:

```json
{}
```

The listener does not set a JSON response type on this flow.

The error handler is `on-error-continue`. It sets this payload, logs the error, and then evaluates `vars.counter as Number - 1`:

```json
{ "Error Message": { "Erromessage": "" } }
```

`Erromessage` is `error.description`. The key is spelled that way. This flow never sets `counter`. A null value fails the `as Number` cast, so the handler fails after it has built that JSON. The error then leaves the flow, and the listener returns the default status 500.

### File reimport

`split-portability-orderFlow` polls the input directory. The scheduler is `<fixed-frequency />` with no frequency attribute. The listener sets no matcher, so every file in that directory is eligible. The packaged File connector 1.5.0 defaults are recursive `true`, watermark `DISABLED`, and `applyPostActionWhenFailed` `true`. A file in a subdirectory of the input folder is also picked up. A flow that fails still moves the file.

After the flow, the file is moved to `/apps/mule-enterprise-standalone-4.4.0/logs/portability/archive` and renamed `TSTT_arcFile_` plus `now()` plus `.json`.

The flow reads `payload.numberofTelephoneNumbers` and `payload.telephonenumberseriestart`. `counter` is the count, cast to Number. `initialnumber` is the start. It then calls `looping-portability-order`.

The loop runs while `counter >= 0`. The directory number for that pass is `initialnumber as Number + counter as Number`. A count of 3 processes start+3, start+2, start+1, and start+0. A count of 0 still processes the start once. After each pass, `counter` is decremented and the same flow calls itself. When `counter` is below 0, the loop logs `All numbers were proccessed` at INFO. That spelling is the one in the flow.

For each number the loop:

1. Calls `genericDirectoryNumberRead` with `dirnum` set to that number and `npcodePub` set to `E.164`. The session item is `BU_ID` = `"3"`.
2. Rewrites the SOAP response as JSON and stores `dnId` and `dnStatus`.
3. When `dnStatus` is the string `o`, calls `phoneNumberReimport` and then `posfDirectorynumbermodifyWrite`.
4. For any other status, including a missing status, sets `{ "message": "TelephoneNumber is not ported" }` and continues. The next pass does not use that payload.

`phoneNumberReimport` sends `phoneNumber` from the directory-number `dirnum`, `npcode` `1`, `srcPlcodePub` `MNPE`, `portingDate` `now()`, `externalRequestId` `1`, and `errorCodeInd` `"false"`. The WSDL type of `portingDate` is `xs:date`. The session item is `BU_ID_PUB` = `TSTT`. The archive does not expand `MNPE`.

`posfDirectorynumbermodifyWrite` sends one item: `dnId` from the read, `dnAction` `BU`, `dnStatus` `r`, and `buId` `1`. The session item is `BU_ID` = `3`. The WSDL documents those three fields as `DN ACTION`, `DN_STATUS`, and `BU ID`.

The directory-number consumer declares the same empty web-service-security actor as publish. Reimport and modify do not.

A `WSC` error is `on-error-continue`. The handler stores `error.description` in `errorBSCS` and appends this JSON:

```json
{
  "Error Message": {
    "date": "",
    "TelephoneNumber": 0,
    "Erromessage": ""
  }
}
```

`date` is `now()`. `TelephoneNumber` is the same start-plus-counter value. `Erromessage` is `errorBSCS`. The write path is `file.loopingPortabilityOrder.path`, the directory `/apps/mule-enterprise-standalone-4.4.0/logs/portability/errors`. That value has no file name. The processor label is `TSTT_ErrorFile.json`. The write mode is append. After the write, the handler decrements `counter` and calls the loop again, so the remaining numbers still run.

Any other error is `on-error-propagate`. The handler logs it, and the remaining numbers stop. Because `applyPostActionWhenFailed` defaults to true, that failed file is still moved to the archive folder.

The payload logger, the counter logger, and the BSCS request and response loggers are DEBUG. The completion logger is INFO.

### SOAP listener (8081)

`tstt-portability-management.xml` is an APIKit for SOAP scaffold. The listener path is `/portabilityService/portabilityPort`. The SOAPKit config loads `teletech.wsdl`, service `portabilityService`, port `portabilityPort`. The archive stores that WSDL as `api/teletech.wsdl`. There is no `teletech.wsdl` at the application root.

Each operation flow returns a SOAP fault, `faultcode` `soap:Server`, and `faultstring` `Operation [<operation>:\soapkit-config] not implemented`. The eleven operations are `authorisationRequest`, `initialResponse`, `authorisationResponse`, `instructionRequest`, `instructionResponse`, `ported`, `abort`, `timedout`, `terminated`, `reactivate`, and `nrInfoRequest`. The success status defaults to 200. The error status defaults to 500. Both responses send the payload and `attributes.protocolHeaders`.

## Configuration

`global.xml` loads `config/${mule.env}-config.yaml` with `configuration-properties`. It does not use the secure-properties module. `mule-artifact.json` lists no secure properties. A `global-property` sets `mule.env` to `local` when the runtime does not set it. An unset `mule.env` loads `local-config.yaml` and binds the JSON listeners to `localhost`. The SOAP listener still binds `0.0.0.0:8081`.

The files in the application are `local`, `dev2`, `sit1`, `sit2`, `uat1`, `uat2`, `preprod`, and `prod`. The eight files differ only in `tstt.esb.hostname.server`. Ports, paths, the Quadon URL, the BSCS URL, and the file paths are the same in every file, including `prod`. There is no keystore. There is no object store.

`log4j2.xml` writes `$MULE_HOME/logs/TSTT-portabilityManagement.log` at 10 MB, 10 files. Logger processors are INFO. HTTP loggers are WARN. The commented wire logger stays commented. DEBUG loggers in the flows do not write under this file. `exchange-docs/home.md` is empty. `src/test` contains `log4j2-test.xml` and no MUnit suite.

`archive_file` is `TSTT_arcFile` in every YAML file. No flow reads that key. The archive rename uses `file.splitPortabilityOrder.pattern`.

### Environment hosts

Every JSON listener in one environment binds to the listener host. `0.0.0.0` means all interfaces on that runtime. Port 8081 binds all interfaces in every environment.

| Environment | Listener host |
|---|---|
| uat1 | `maumuladm1.corp.tstt.local` |
| uat2 | `maumuladm2.corp.tstt.local` |
| sit1 | `maumultst1.corp.tstt.local` |
| sit2 | `maumults2app.corp.tstt.local` |
| dev2 | `MUL-NDEV-APP` |
| preprod | `MUL-PPROD-APP` |
| prod | `0.0.0.0` |
| local | `localhost` |

The `local` row is `local-config.yaml`. Runtime Manager has no local target. That file loads when `mule.env` is unset, and the JSON listeners bind `localhost`.

A caller URL is `http://{listener host}:{port}{path}`. `{path}` is the Path column in the operations table. That column already includes `/portabilityManagement`, for example `/portabilityManagement/createPortabilityOrder`. The YAML `path` is only the last segment: `/createPortabilityOrder`, `/validatePortabilityOrder`, `/publishPortabilityOrder`, or `/terminatePortabilityOrder`.

`dev2` sets the listener host to `MUL-NDEV-APP`, a computer name. `preprod` sets `MUL-PPROD-APP`. The HTTP listener binds that name, so that runtime has to resolve it to one of its own addresses. Prod binds the JSON listeners to all interfaces. The prod file does not comment a host name on that line.

### Quadon gateway

Every environment file, including `prod` and `local`, sets `teletech.address.location` to `http://mau-np-test.corp.tstt.local:80/webservice-service/gateway`.

The WSDL `soap:address` is `https://np-test.tstt.co.tt/webservice-service/gateway`. The consumer `address` overrides that location at runtime. Changing the WSDL address does not move the calls. Changing the YAML does.

UAT1 also stores `secure::teletech.address.location` as `https://10.85.43.93/webservice-service/gateway`. The four Quadon consumers read `${teletech.address.location}`. The Runtime Manager key includes the `secure::` prefix, and this application has no secure-properties configuration. The flows keep the YAML address. The deployments section records that property.

### BSCS

Every environment file sets `bscs.wsdl.location` to `http://10.85.8.46:5508/wsi/services`. All three BSCS consumers use that property.

Each BSCS WSDL `soap:address` is `http://10.85.13.19:40008/wsi/services`. The consumer `address` overrides that location at runtime. The customer-management copy of the directory-number WSDL points at `10.85.8.46:5508`. This archive's three BSCS WSDLs point at `10.85.13.19:40008`.

The path `/wsi/services` is the BSCS web-service interface. The CIL 5 namespaces are under `http://ericsson.com/services/ws_CIL_5/`.

### File paths

These paths are the same in every YAML file.

| Property | Value |
|---|---|
| `file.splitPortabilityOrder.path` | `/apps/mule-enterprise-standalone-4.4.0/logs/portability/input` |
| `file.splitPortabilityOrder.moveTo` | `/apps/mule-enterprise-standalone-4.4.0/logs/portability/archive` |
| `file.splitPortabilityOrder.pattern` | `TSTT_arcFile_` |
| `file.splitPortabilityOrder.format` | `.json` |
| `file.loopingPortabilityOrder.path` | `/apps/mule-enterprise-standalone-4.4.0/logs/portability/errors` |

The File config sets no working directory. These absolute paths are the ones the listener and the error write use. The application does not create the input or archive directories.

### Exchange

Reviewed in Exchange on 22 Dec 2026. All TSTT lists nine assets. Ericsson lists the five HTTP APIs that All TSTT also lists. This application is not in either list. The organisation Exchange record is `exchange/exchange.md`.

### Access Management

Reviewed in Access Management on 22 Dec 2026. Audit Logs were exported for business groups TSTT and Ericsson. The organisation record is `access-management/access-management.md`.

### Runtime Manager Servers

Reviewed in Runtime Manager Servers on 22 Dec 2026. The organisation record is `runtime-manager/servers.md`. This application is on `mule-enterprise-4.4` in UAT1, UAT2, and SIT1, and on UAT2 `mule-enterprise-4.9`. It is not listed on SIT2, DEV2, PREPROD, or the PROD server group. The 23 Dec 2026 PROD Applications page still does not list it. That capture is `runtime-manager/prod-console.md`.

### Runtime Manager Alerts

Reviewed in Runtime Manager Alerts on 23 Dec 2026. The organisation record is `runtime-manager/alerts.md`. UAT1, UAT2, and SIT1 each show `You currently do not have any alerts.` DEV2, SIT2, PREPROD, and PROD show the same empty list. There is no alert definition and no recipient. This list is separate from the Alerts History tab on the application.

### Runtime Manager server Properties

Reviewed in Runtime Manager server Properties on 23 Dec 2026. The organisation record is `runtime-manager/server-properties.md`. Custom Properties is empty on every opened target. Discovered Properties is off. `mule.env` is absent from those server pages. UAT2 application `25857944` still sets the application property `mule.env` to `uat2`. This application does not use `mule.key`.

### Runtime Manager dashboard traffic

Reviewed in Runtime Manager dashboards on 23 Dec 2026. The organisation record is `runtime-manager/dashboard-traffic.md`. Captured UAT2 `mule-enterprise-4.4` rows for this application showed Started and 0 / 0 / 0 on 3 Hours, 24 Hours, and 7 Days. Captured UAT1 rows showed Started and 0 / 0 / 0 on 7 Days and 2 Weeks. Captured SIT1 rows showed Unknown and 0 / 0 / 0 on 3 Hours, 24 Hours, and 7 Days. The UAT2 4.9 dashboard was not captured. Those Disconnected zeros are backup for point 7. They are not proof that the node received no requests.

## Deployments

The `local` row in the host table is the YAML file, not a deployed environment. Runtime Manager names the deployed file `TSTT-portabilityManagement.jar`. The file in this folder is `app_24273357_artifact.zip`. Its SHA-1 is `cfb6e35fbb082e5a46c3344ccd338af9da9577c2`, and that hash is the one on the UAT1 and SIT1 settings pages. UAT1 and SIT1 report runtime 4.4.0-20230724, agent 2.5.3, Java 11. The pom was built for 4.4.0-20230320. Maven coordinates are `com.mycompany:TSTT-portabilityManagement:1.0.0-SNAPSHOT`. `requiredProduct` is `MULE_EE`. `minMuleVersion` is 4.4.0. The packaged connectors are HTTP 1.7.3, Sockets 1.2.3, Web Service Consumer 1.8.1, File 1.5.0, and SOAPKit 1.3.3. `log4j2.xml` writes `$MULE_HOME/logs/TSTT-portabilityManagement.log` at 10 MB, 10 files. `exchange-docs/home.md` is empty.

`Unknown` on the 22 Dec 2026 Servers page means the target was Disconnected. The App status column is the last status Runtime Manager reported for that deployment.

| Environment | Application id | Target | Target status | App status | Last updated | Listener host from YAML |
|---|---|---|---|---|---|---|
| UAT1 | 24273357 | `mule-enterprise-4.4`, Gateway | Running | Started | 2025-06-23 | `maumuladm1.corp.tstt.local` |
| UAT2 | 26932216 | `mule-enterprise-4.4`, Mule | Running | Started | 2026-06-29 | `maumuladm2.corp.tstt.local` |
| UAT2 | 25857944 | `mule-enterprise-4.9`, Gateway | Disconnected | Stopped | 2025-12-23 | `maumuladm2.corp.tstt.local` |
| SIT1 | 17647595 | `mule-enterprise-4.4`, Mule | Disconnected | Started | 2023-10-06 | `maumultst1.corp.tstt.local` |
| DEV2 | not deployed, verified on 21-Dec-2026 | — | — | — | — | `MUL-NDEV-APP` |
| SIT2 | not deployed, verified on 21-Dec-2026 | — | — | — | — | `maumults2app.corp.tstt.local` |
| PREPROD | not deployed, verified on 21-Dec-2026 | — | — | — | — | `MUL-PPROD-APP` |
| PROD | not deployed, verified on 21-Dec-2026 | — | — | — | — | `0.0.0.0` |

Runtime Manager properties override a YAML key when the property name is the key the flow reads.

UAT1 sets one property. The value was opened.

| Property | UAT1 runtime value | `uat1-config.yaml` |
|---|---|---|
| `secure::teletech.address.location` | `https://10.85.43.93/webservice-service/gateway` | `teletech.address.location` is `http://mau-np-test.corp.tstt.local:80/webservice-service/gateway` |

UAT1 has both values at the same time. A Runtime Manager property overrides the YAML value when its name is the key the flow reads. The flows read `${teletech.address.location}`. The UAT1 key is `secure::teletech.address.location`. This application has no secure-properties configuration, so those names do not match and UAT1 calls `http://mau-np-test.corp.tstt.local:80/webservice-service/gateway` from `uat1-config.yaml`. The runtime value `https://10.85.43.93/webservice-service/gateway` is used after that key is set as `teletech.address.location`, the name in `global.xml`.

UAT2 has two copies of `tstt-portability-management-api`. Application 26932216 is on `mule-enterprise-4.4`, Started, last updated 2026-06-29. Its SHA-1 is `d65af8125bf00cc00739067620bb26c177acdb23`, checked against `app_26932216_artifact.zip`. Its properties were not opened. Application 25857944 is on `mule-enterprise-4.9`, last reported Stopped. Its SHA-1 is `1fd0ec64e7b4fa68c1e259b3fcfd0cbbbceafa99`, checked against `app_25857944_artifact.zip`. Neither hash is `app_24273357_artifact.zip`.

The UAT2 application `tstt-portability-management-api` on `mule-enterprise-4.9` sets one property.

| Property | UAT2 runtime value |
|---|---|
| `mule.env` | `uat2` |

That property selects `uat2-config.yaml` when that jar reads `${mule.env}`. The properties page does not set a gateway address. The jar is not the archive in this folder, so this note does not describe that jar's mappings.

Application properties were empty on SIT1.

Reviewed in Runtime Manager Settings on 23 Dec 2026. Flow Monitoring is Enabled on UAT2 application 25857944 on `mule-enterprise-4.9`, with the text `Send Flow Monitoring data to the management plane to view.` It is Disabled on UAT1, UAT2 application 26932216 on `mule-enterprise-4.4`, and SIT1, with the text `Do not store any metadata.` Alerts History on every deployment shows `There are no related alerts triggered.` UAT2 applications 26932216 and 25857944 add DEBUG for `org.mule.service.http.impl.service.HttpMessageLogger`. Each saved Logging row has a close button. UAT1 and SIT1 have no additional Logging categories. The Logging tab still shows the unused add-row, with level INFO and the placeholder `package.name`. DEV2, SIT2, PREPROD, and PROD are not deployed. A restore of either UAT2 copy has to set the HttpMessageLogger DEBUG category. A restore of application 25857944 also has to enable Flow Monitoring.

## Restoring this application

Deploy `app_24273357_artifact.zip` as-is for UAT1 and SIT1. Do not unpack it and zip it again. There is no object store, no keystore, and no `mule.key`. The file listener is a scheduler. The input, archive, and errors paths have to exist on the runtime, or the runtime user has to be able to use those paths.

1. Install Mule EE 4.4.0-20230724 on Java 11 and apply a current license. The pom was built for 4.4.0-20230320. `minMuleVersion` is 4.4.0. UAT1 and SIT1 report agent 2.5.3. The UAT2 copy on 4.4 is application 26932216, also a different jar. The UAT2 copy on 4.9 reports gateway 4.9.9, agent 2.7.7, and Java 17. That copy is a third jar.
2. For UAT1 or SIT1, deploy `app_24273357_artifact.zip`. Its SHA-1 is `cfb6e35fbb082e5a46c3344ccd338af9da9577c2`, the same archive Runtime Manager lists as `TSTT-portabilityManagement.jar` on UAT1 (application 24273357) and SIT1 (application 17647595). DEV2, SIT2, PREPROD, and PROD: not deployed, verified on 21-Dec-2026. For the UAT2 4.4 application 26932216, deploy `app_26932216_artifact.zip`, SHA-1 `d65af8125bf00cc00739067620bb26c177acdb23`. For the UAT2 4.9 application 25857944, deploy `app_25857944_artifact.zip`, SHA-1 `1fd0ec64e7b4fa68c1e259b3fcfd0cbbbceafa99`.
3. Set `mule.env` to the YAML prefix of the environment being restored: `prod`, `uat1`, `uat2`, `sit1`, `sit2`, `preprod`, or `dev2`. The Anypoint name PREPROD is the value `preprod`. The UAT2 4.9 application sets `mule.env` to `uat2`. The process also starts with `mule.env` unset. The packaged default is then `local`, the JSON listeners bind `localhost`, and the gateway and BSCS addresses stay the ones in the YAML.
4. With `mule.env=prod`, `prod-config.yaml` binds the JSON listeners to `0.0.0.0`. Ports 7690, 7691, and 7692 must be free. Port 8081 must be free in every environment. PROD is not deployed, so this step describes that file. The file does not name a load-balancer host. The prod YAML still calls the test gateway and `10.85.8.46:5508`, and the file listener still watches the 4.4 standalone log path.
5. On UAT1, UAT2, SIT1, and SIT2 the JSON listener binds a machine name (`maumuladm1`, `maumuladm2`, `maumultst1`, `maumults2app`). On dev2 it binds `MUL-NDEV-APP`. On preprod it binds `MUL-PPROD-APP`. The app starts only when that name resolves to an address on the runtime. On any other machine, set `tstt.esb.hostname.server` to `0.0.0.0` before starting.
6. Create the three directories under `/apps/mule-enterprise-standalone-4.4.0/logs/portability/`: `input`, `archive`, and `errors`. The listener polls `input`. Processed files move to `archive`. The error write uses the `errors` path.
7. Open outbound HTTP to `mau-np-test.corp.tstt.local` port 80 and to `10.85.8.46` port 5508. The four JSON flows call the gateway at the YAML address. The file job calls BSCS. UAT1 stores `https://10.85.43.93/webservice-service/gateway` under `secure::teletech.address.location`. The flows read `teletech.address.location`, so they keep the YAML host. SIT1 properties were not opened.
8. Validate is reached on port 7690, at `/portabilityManagement/validatePortabilityOrder`. Port 7692 is terminate.
9. The SOAPKit config names `teletech.wsdl`. The archive contains `api/teletech.wsdl`. A restore that has to serve port 8081 has to confirm that SOAPKit can load the WSDL from the path in `tstt-portability-management.xml`.

| Item | Already recorded | Still required to start |
|---|---|---|
| Deployable | UAT1 and SIT1: SHA-1 `cfb6e35fbb082e5a46c3344ccd338af9da9577c2`. UAT1 application id 24273357. SIT1 application id 17647595. UAT2 4.4 application 26932216, SHA-1 `d65af8125bf00cc00739067620bb26c177acdb23`. UAT2 4.9 application 25857944, SHA-1 `1fd0ec64e7b4fa68c1e259b3fcfd0cbbbceafa99`. Version on the UAT1 jar is `1.0.0-SNAPSHOT`. `requiredProduct` is `MULE_EE`, `minMuleVersion` is 4.4.0. | `app_24273357_artifact.zip` for UAT1 and SIT1. UAT2 4.4 is `app_26932216_artifact.zip`. UAT2 4.9 is `app_25857944_artifact.zip`. Unpacking a zip and zipping it again changes the SHA-1. |
| `mule.env` | File prefix listed above. The UAT2 4.9 application sets `mule.env` to `uat2`. Runtime Manager server Properties on 23 Dec 2026 do not list it. Unset, the packaged default `local` loads, the JSON listeners bind `localhost`, and the process still starts. | `-M-Dmule.env=prod` when the restore should use `prod-config.yaml`. Leave it unset only when `localhost` is the intended bind. On the UAT2 4.9 application, set `mule.env` to `uat2` again. |
| `mule.key` | Not used. No secure-properties config and no encrypted YAML values. | Nothing for this key. The listeners bind without it. |
| Gateway address | UAT1 stores `secure::teletech.address.location` as `https://10.85.43.93/webservice-service/gateway`. The flows read `teletech.address.location`, which the YAML sets to `http://mau-np-test.corp.tstt.local:80/webservice-service/gateway`. | The property name `teletech.address.location` when the restore should call `10.85.43.93`. The `secure::` key on the UAT1 page does not change the address the flows call. |
| Runtime | UAT1 and SIT1: Mule EE 4.4.0-20230724, Java 11, agent 2.5.3. UAT2 4.9: gateway 4.9.9, Java 17, agent 2.7.7. Pom target 4.4.0-20230320. | A current Mule EE license. Anypoint is optional. `mule.env` can be set in `wrapper.conf`. |
| Entry path | Prod binds the JSON listeners to `0.0.0.0` on 7690, 7691, and 7692. PROD is not deployed. Port 8081 binds `0.0.0.0` in every environment. | The load balancer, DNS, and firewall in front of those ports when that file is the one started. All of them are HTTP. Outbound HTTP to the gateway on port 80 and to `10.85.8.46:5508`. The three portability directories on the runtime. |

A current license is what the process needs in order to start. Set `mule.env` to the environment being restored. Left unset, the packaged default is `local` and the JSON listeners bind `localhost`. If the Mule hosts are gone, the load balancer has to be pointed at the new nodes as well. Application properties were empty on SIT1. A property whose name matches a YAML key overrides that key, including the BSCS URL, the listener host, and the file paths. The UAT1 gateway property does not match the key the flows read.

## Source files

Paths below are inside `app_24273357_artifact.zip`.

| File | Role |
|---|---|
| `global.xml` | Three JSON HTTP listeners, four Quadon SOAP consumers, three BSCS SOAP consumers, file config, `mule.env` default `local` |
| `create-portability-order.xml` | Port 7690, SOAP `instructionRequest` |
| `validate-portability-order.xml` | Port 7690, SOAP `authorisationRequest` |
| `publish-portability-order.xml` | Port 7691, SOAP `authorisationResponse` or `instructionResponse` |
| `terminate-portability-order.xml` | Port 7692, SOAP `terminated` |
| `split-portability-order.xml` | File listener and the call into the number loop |
| `looping-portability-order.xml` | One directory number per pass, BSCS read, reimport, and status write |
| `tstt-portability-management.xml` | Port 8081 SOAPKit scaffold. Every operation returns a not-implemented fault |
| `config/*-config.yaml` | One file per environment. Host is the only difference. |
| `dwl/create-portabilty-order-prepare-request.dwl` | JSON to `InstructionRequest`. The file name spells portability as `portabilty`. |
| `dwl/create-portability-order-response.dwl` | `AcknowledgeMessage` to JSON |
| `dwl/validate-portability-order-prepare-request.dwl` | JSON to `AuthorisationRequest` |
| `dwl/validate-portability-order-response.dwl` | `AcknowledgeMessage` to JSON, including `originalmessage` |
| `dwl/publish-portability-order-prepare-request-authorisation.dwl` | JSON to `AuthorisationResponse` |
| `dwl/publish-portability-order-prepare-request-instruction.dwl` | JSON to `InstructionResponse` |
| `dwl/publish-portability-order-prepare-response.dwl` | `AcknowledgeMessage` to JSON |
| `dwl/terminate-portability-order-prepare-request.dwl` | JSON to `Terminated` |
| `dwl/terminate-portability-order-response.dwl` | Empty object |
| `dwl/terminate-portability-order-error-response.dwl` | `Error Message.Erromessage` |
| `dwl/looping-portability-order-prepare-request-generic-directory.dwl` | Directory-number read request |
| `dwl/looping-portability-order-xml-to-json.dwl` | SOAP response to JSON |
| `dwl/looping-portability-order-prepare-next-invoke.dwl` | `phoneNumberReimport` request |
| `dwl/looping-portability-order-prepare-request-directory-number.dwl` | `posfDirectorynumbermodifyWrite` request |
| `dwl/looping-portability-order-default.dwl` | `TelephoneNumber is not ported` |
| `dwl/looping-portability-order-error-response.dwl` | Error JSON written for a BSCS failure |
| `api/teletech.wsdl` | Quadon `portabilityService` |
| `api/genericDirectoryRead.wsdl` | `genericDirectoryNumberRead` |
| `api/phoneNumberReimport.wsdl` | `phoneNumberReimport` |
| `api/posfDirectorynumbermodifyWrite.wsdl` | `posfDirectorynumbermodifyWrite` |
| `api/receivePortabilityResponse.wsdl` | Packed and unused. 2015 TSTT contract `receiveValidationService` |
| `log4j2.xml` | Rolling file `$MULE_HOME/logs/TSTT-portabilityManagement.log`, 10 MB, 10 files |
