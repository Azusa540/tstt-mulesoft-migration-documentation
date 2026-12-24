# tstt-customer-management

| Field | Value |
|---|---|
| Application | tstt-customer-management |
| Role | JSON facade over Ericsson BSCS. Four CIL 5 reads and one financial-transaction write |
| Mule runtime | 4.4 |
| Application version | 1.0.0-SNAPSHOT |
| Description | Mule application on Anypoint Runtime Manager. Five independent HTTP listeners accept JSON and call Ericsson BSCS Customer Information Layer 5 (CIL 5) over SOAP. Conkord is recording it as part of the MuleSoft snapshot taken so the integration layer can be restored. |

## What it does

BSCS (Billing and Customer Service System) is Ericsson's billing system. It holds the customer, the contract, the phone number, the balance, and the cash postings. CIL 5 (Customer Information Layer 5) is the SOAP API on BSCS. The packed WSDLs are `ws_CIL_5_*`. A directory number is that phone number: `dirnum` is the dialable value, `dnId` is BSCS's internal id. `E.164` is the numbering plan the directory-number call sends. It is a fixed value in the script, not a field from the caller.

The payment operation is `financialTransactionWrite` on port 7684. It posts one cash amount onto a customer account in the billing ledger. It does not authorize a card. The GL account is the general-ledger account that posting uses. `1121404000` is the cash account, sent on every payment as `glAccount`. `docGlAccount` is the account BSCS uses for the open items, the invoice lines the payment is applied to. `BU_ID` is the business unit. Every SOAP call sends it as a session value.

The application sits in front of BSCS. Callers send JSON. The archive does not name the calling system. BSCS answers SOAP, document/literal, with an empty SOAP action. Each operation has its own port. There is no RAML or OpenAPI. There is no API Autodiscovery. The contract is the listener path, the DataWeave mapping, and the WSDL packed in the application.

The five flows do not call each other. A phone number has to be resolved to a directory-number id on port 7682 before contract history on port 7681 can use that id. This application does not chain those calls. The caller does.

Every listener is plain HTTP. The base path is `/customerManagement`. The listener read timeout is 30 seconds. The SOAP consumers do not set a response timeout. Listeners set no `allowedMethods`, so each port accepts every HTTP method. A successful response is `application/json` because the response script sets that output. The SOAP request scripts set `application/xml`.

Every SOAP call sends a session-change item `BU_ID`. The four read operations take that value from `customerInformation_request.header.businessUnit`. The payment operation takes it from `request_payment_request.header.businessId`.

Address read and contract history declare `<wsc:web-service-security>` with actor `http://schemas.xmlsoap.org/soap/actor/next` and no username, password, or token. Directory-number read, account balance, and payment do not declare web-service security. None of the WSDLs contain a WS-Policy.

## Operations

| Flow | Port | Path | Caller payload | BSCS operation |
|---|---|---|---|---|
| `customer-information-address-read-service-flow` | 7680 | `/customerManagement/addressRead` | JSON `customerInformation_request` | `addressRead` |
| `contract-history-read-flow` | 7681 | `/customerManagement/contractHistoryReadFlow` | JSON `customerInformation_request` | `dnContractHistoryRead` |
| `generic-directory-number-read-flow` | 7682 | `/customerManagement/genericDirectoryNumberRead` | JSON `customerInformation_request` | `genericDirectoryNumberRead` |
| `get-account-balanceFlow` | 7683 | `/customerManagement/customerAccountBalance/get` | JSON `customerInformation_request` | `customerRead` |
| `make-transactions` | 7684 | `/customerManagement/requestPayment/create` | JSON `request_payment_request` | `financialTransactionWrite` |

Ports, base path, and listener paths are the same in every environment file. Only the listener host changes. The listener host for an environment is in the environment-host table.

Example, using the UAT1 listener host: `http://maumuladm1.corp.tstt.local:7680/customerManagement/addressRead`. Substitute the host from the environment-host table. The prod file binds all interfaces (`0.0.0.0`).

Each flow has one error handler, `on-error-propagate`, with no type filter. SOAP faults, timeouts, connection failures, mapping failures, and a duplicate payment all enter it. The handler logs the error and sets this JSON:

```json
{ "customerInformation_response": { "Erromessage": "" } }
```

`Erromessage` is `error.description`. The key is spelled that way in all five error scripts, including payment. The payment success body is `request_payment_response`. The payment error script still builds `customerInformation_response`.

The listeners do not define `http:error-response`. The handler sets the JSON above and then propagates the error. The HTTP connector's default error response is status 500 and a body of `error.description`. The client receives that description. The `Erromessage` JSON is the event payload when the error leaves the flow, and the listener is not configured to send it.

The handler does not read the SOAP fault detail, so a fault and a connection failure both arrive as that same `error.description`.

### Address read (7680)

Reads the postal address and the party name for a public customer id.

The JSON request uses `customerInformation_request.header.csIdPub` and `header.businessUnit`. `csIdPub` is written to `addressReadRequest.inputAttributes.csIdPub`. `businessUnit` is the session `BU_ID`.

The WSDL is `ws_CIL_5_AddressReadService.wsdl`, service `AddressReadService`, port `AddressReadServiceSoap11`, operation `addressRead`. The endpoint is `${bscs.wsdl.location}`.

BSCS returns `addressReadResponse`. The JSON response is:

```json
{
  "customerInformation_response": {
    "customerInfo": { "customerFullName": "", "customerAccount": "" },
    "customerAddress": {
      "street": "", "streetNo": "", "city": "", "country": "", "postalCode": "", "homePhone": ""
    }
  }
}
```

| JSON | BSCS field |
|---|---|
| `customerInfo.customerAccount` | `csIdPub`, the customer public key |
| `customerAddress.street` | `adrStreet` |
| `customerAddress.streetNo` | `adrStreetno`, empty string when absent |
| `customerAddress.city` | `adrCity` |
| `customerAddress.country` | `countryIdPub` |
| `customerAddress.postalCode` | `adrZip`, empty string when absent |
| `customerAddress.homePhone` | `adrPhn1`, phone number 1, empty string when absent |

`customerFullName` is the expression `adrFname default "" ++ " " ++ adrLname default ""`. In DataWeave, `default` binds looser than `++`, so this is `adrFname default (" " ++ adrLname) default ""`. A present first name is returned alone. A missing first name returns a leading space plus the last name. The last `default ""` applies when that concatenation fails, which is the case when the last name is also missing.

Street, city, and country are copied as BSCS returned them, including null. The rest of the customer and address record in the WSDL is not mapped. The incoming request and the SOAP body are logged at INFO. The response logger is DEBUG.

### Contract history (7681)

Reads the contract holder for a directory-number id.

The JSON request uses `customerInformation_request.header.dnId` and `header.businessUnit`. `dnId` is written to `directoryNumberId`. The WSDL annotation on that element is empty. The schema type is `xs:long`. `businessUnit` is the session `BU_ID`.

The WSDL is `ws_CIL_5_DnContractHistoryReadService.wsdl`, service `DnContractHistoryReadService`, port `DnContractHistoryReadServiceSoap11`, operation `dnContractHistoryRead`. The endpoint is `${bscs.wsdl.location}`.

The JSON response is one field:

```json
{ "customerInformation_response": { "csIdPub": 0 } }
```

The JSON key is `csIdPub`. The value is `contracts.item.csId`, the internal customer id of the contract holder (`xs:long`), not the contract's `csIdPub`. One `item` yields one number. Several `item` elements yield a list. Contract id, dates, and the public customer key are not mapped.

Request, transformed body, and response are logged at DEBUG. With the packaged `log4j2.xml`, those lines are not written. The error logger is ERROR.

### Directory number (7682)

Resolves a resource number to the BSCS directory-number id.

The JSON request uses `customerInformation_request.header.dirnumber` and `header.businessUnit`. `dirnumber` is written to `dirnum` (resource number). `npcodePub` is the literal `E.164`. `npcode` is not sent. `businessUnit` is the session `BU_ID`.

The WSDL is `ws_CIL_5_GenericDirectoryNumberReadService.wsdl`, service `GenericDirectoryNumberReadService`, port `GenericDirectoryNumberReadServiceSoap11`, operation `genericDirectoryNumberRead`. The endpoint is `${bscs.wsdl.location}`.

The JSON response is:

```json
{ "customerInformation_response": { "dnId": "" } }
```

`dnId` is the directory-number primary key, coerced with `as String`. A missing `dnId` fails that coercion and the error handler runs. The rest of the directory-number record is not mapped.

The incoming request and the response are logged at DEBUG. There is no logger on the transformed SOAP body. The error logger is ERROR.

### Account balance (7683)

Reads the current balance of a customer. The SOAP operation is `customerRead`. The flow does not return the rest of the customer record.

The JSON request uses `customerInformation_request.header.customerAccount` and `header.businessUnit`. `customerAccount` is written to `csIdPub` (public BSCS customer id). This is a different JSON field from address read, which uses `header.csIdPub` for the same SOAP element. `businessUnit` is cast with `as String` and written as the session `BU_ID`. A null `businessUnit` fails that cast before the SOAP call.

Before the mapping, the flow stores `header.businessUnit` in the variable `businessUnit`, defaulting a missing value to `""`. The response script does not read that variable.

The WSDL is `ws_CIL_5_CustomerReadService.wsdl`, service `CustomerReadService`, port `CustomerReadServiceSoap11`, operation `customerRead`. The endpoint is the literal `http://10.85.8.46:5508/wsi/services` in `global.xml`. It does not use `bscs.wsdl.location`.

`csCscurbalance` is the current balance, type `money` in the namespace `http://lhsgroup.com/lhsws/money` (`amount` as `xs:double`, `currency` as `xs:string`). The JSON response is:

```json
{ "customerInformation_response": { "customerAccount": { "currentAmount": "0.00 TTD" } } }
```

`currentAmount` is `amount as String`, a space, and `currency as String`. Either missing value fails the cast and the error handler runs. Party roles, assignments, and the customer ids on `customerReadResponse` are not mapped.

The incoming request and the SOAP body are logged at INFO. The response logger is DEBUG. The error logger is INFO.

### Payment (7684)

Posts one financial transaction to BSCS. This is the only flow with an idempotent-message validator, and the only flow that reads the payment constants in the YAML.

The validator runs on the inbound JSON, before the SOAP mapping. The id expression is `#[payload]`. The object store is `Object_store`. A repeat of that payload inside the store TTL does not call BSCS. `MULE:DUPLICATE_MESSAGE` falls through to the same error handler as every other error.

The JSON request is `request_payment_request`:

| JSON | SOAP |
|---|---|
| `header.transactionId` | `transactionRefnum`, the transaction reference code |
| `body.customerAccount` | `csIdPub`, the customer public key |
| `body.paymentReferenceDate` | `refDate` |
| `body.paymentMethodId` | `payMethodId` |
| `body.paymentAmount` and `body.paymentCurrency` | `amountCashPay` (`money`) |
| `header.businessId` | `buId`, and the session `BU_ID` |

`transDocumentId` is null. `entryDate` is `now` on the Mule server. The WSDL type of `entryDate` is `xs:date`. `postingPeriod` is the server's current year and month, formatted `yyyyMM`. `handlingReasonId` is the property `handlingReasonId` (`1`). `glAccount` is the property `glAccount` (`1121404000`), the cash GL account. `creditDebit` is `C` on every call. The WSDL describes that flag as `D` or `C`.

`transItems` is written as an empty `item`. `details.item.assAmountCashPay` is the amount string `1` and the currency `TTD` on every call. It is not `paymentAmount` or `paymentCurrency`.

`docGlAccount` is the literal string `${glAccount}`. DataWeave does not expand that token. The cash GL account is written only to `glAccount`. The WSDL describes `docGlAccount` as the GL account used for the created open items.

`useCaseCode` and `documentId` depend on `body.paymentType`, compared to the string `PARTIAL`.

When `paymentType` is `PARTIAL`, `useCaseCode` is the property `useCase2` (`CE2CO`) and `documentId` is null.

When `paymentType` is anything else, including absent, the `otherwise` branch is an object. `useCaseCode` becomes `{ useCaseCode: "CE2DD" }` and `documentId` becomes `{ documentId: <invoiceId> }`. The XML writer nests those elements. The WSDL types are `xs:string` for `useCaseCode` and the document id taken from `body.invoiceId`. `CE2DD` is the property `useCase`.

The WSDL is `ws_CIL_5_FinancialTransactionWriteService.wsdl`, service `FinancialTransactionWriteService`, port `FinancialTransactionWriteServiceSoap11`, operation `financialTransactionWrite`. The endpoint is the literal `http://10.85.8.46:5508/wsi/services` in `global.xml`. It does not use `bscs.wsdl.location`.

BSCS returns `resultList.item`. The JSON response is:

```json
{
  "request_payment_response": {
    "header": { "transactionId": "" },
    "body": { "transactionDocumentNo": "" }
  }
}
```

`header.transactionId` is BSCS `transactionId`, the internal transaction id (`xs:long`), coerced with `as String`. A missing internal id fails that cast and the error handler runs. `body.transactionDocumentNo` is BSCS `transactionRefnum`, the reference this flow sent from the caller's `transactionId`. Several `item` elements yield a list for each field.

The incoming request and the SOAP body are logged at INFO. The response logger is DEBUG. The error logger is INFO.

## Configuration

`global.xml` loads `config/${mule.env}-config.yaml` with `configuration-properties`. It does not use the secure-properties module. `mule-artifact.json` lists no secure properties. A `global-property` sets `mule.env` to `local` when the runtime does not set it. An unset `mule.env` loads `local-config.yaml` and binds `localhost`.

The files in the application are `local`, `dev2`, `sit1`, `sit2`, `uat1`, `uat2`, `preprod`, and `prod`. Ports, paths, the BSCS URL, and the payment constants are the same in every file. The listener host is the only difference. There are no schedulers. There is no API Autodiscovery. There is no keystore.

`log4j2.xml` writes `$MULE_HOME/logs/TSTT-customerManagement.log` at 10 MB, 10 files. Logger processors are INFO. HTTP loggers are WARN. The commented wire logger stays commented. DEBUG loggers in the flows do not write under this file. `exchange-docs/home.md` is empty. `src/test` contains `log4j2-test.xml` and no MUnit suite.

### Environment hosts

Every listener in one environment binds to the listener host. `0.0.0.0` means all interfaces on that runtime.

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

The `local` row is `local-config.yaml`. Runtime Manager has no local target. That file loads when `mule.env` is unset, and the listeners bind `localhost`.

A caller URL is `http://{listener host}:{port}{path}`. `{path}` is the Path column in the operations table. That column already includes `/customerManagement`, for example `/customerManagement/addressRead`. The YAML `path` is only the last segment: `/addressRead`, `/contractHistoryReadFlow`, `/genericDirectoryNumberRead`, `/customerAccountBalance/get`, or `/requestPayment/create`.

`dev2` sets the listener host to `MUL-NDEV-APP`, a computer name. `preprod` sets `MUL-PPROD-APP`. The HTTP listener binds that name, so that runtime has to resolve it to one of its own addresses. Prod binds all interfaces. The prod file does not comment a host name on that line.

### BSCS

Every environment file, including `prod` and `local`, sets `bscs.wsdl.location` to `http://10.85.8.46:5508/wsi/services/` with the trailing slash. Address read, contract history, and directory-number read use that property.

Account balance and payment do not. Both consumers in `global.xml` set the address to `http://10.85.8.46:5508/wsi/services` with no trailing slash. Changing the YAML does not move those two calls.

Each WSDL `soap:address` is `http://10.85.8.46:5508/wsi/services`, the same host and port, without the trailing slash. The consumer `address` overrides that location at runtime.

The path `/wsi/services` is the BSCS web-service interface. The CIL 5 namespaces are under `http://ericsson.com/services/ws_CIL_5/`. Money values use `http://lhsgroup.com/lhsws/money`.

### Payment constants

These four keys sit at the root of every YAML file. The values do not change by environment. Only the payment flow reads them.

| Property | Value | Written to |
|---|---|---|
| `useCase` | `CE2DD` | `useCaseCode` when `paymentType` is not `PARTIAL`. The script nests it inside another `useCaseCode` element. |
| `useCase2` | `CE2CO` | `useCaseCode` when `paymentType` is `PARTIAL` |
| `handlingReasonId` | `1` | `handlingReasonId` |
| `glAccount` | `1121404000` | `glAccount` (cash GL account). `docGlAccount` receives the literal `${glAccount}` instead of this value. |

### Object store

`Object_store` is in memory (`persistent="false"`). Entry TTL and expiration interval are both `1000000` milliseconds, which is 1000 seconds. Only `make-transactions` uses it. A restart clears it. A second Mule node does not see it.

### Exchange

Reviewed in Exchange on 22 Dec 2026. All TSTT lists nine assets. Ericsson lists the five HTTP APIs that All TSTT also lists. This application is not in either list. The organisation Exchange record is `exchange/exchange.md`.

### Access Management

Reviewed in Access Management on 22 Dec 2026. Audit Logs were exported for business groups TSTT and Ericsson. The organisation record is `access-management/access-management.md`.

### Runtime Manager Servers

Reviewed in Runtime Manager Servers on 22 Dec 2026. The organisation record is `runtime-manager/servers.md`. This application is on `mule-enterprise-4.4` in UAT1, UAT2, and SIT1. It is not listed on UAT2 `mule-enterprise-4.9`, SIT2, DEV2, PREPROD, or the PROD server group. The 23 Dec 2026 PROD Applications page still does not list it. That capture is `runtime-manager/prod-console.md`.

### Runtime Manager Alerts

Reviewed in Runtime Manager Alerts on 23 Dec 2026. The organisation record is `runtime-manager/alerts.md`. UAT1, UAT2, and SIT1 each show `You currently do not have any alerts.` DEV2, SIT2, PREPROD, and PROD show the same empty list. There is no alert definition and no recipient. This list is separate from the Alerts History tab on the application.

### Runtime Manager server Properties

Reviewed in Runtime Manager server Properties on 23 Dec 2026. The organisation record is `runtime-manager/server-properties.md`. Custom Properties is empty on every opened target. Discovered Properties is off. `mule.env` is absent from those pages. This application does not use `mule.key`.

### Runtime Manager dashboard traffic

Reviewed in Runtime Manager dashboards on 23 Dec 2026. The organisation record is `runtime-manager/dashboard-traffic.md`. Captured UAT2 rows for this application showed Started and 0 / 0 / 0 on 3 Hours, 24 Hours, and 7 Days. Captured UAT1 rows showed Started and 0 / 0 / 0 on 7 Days and 2 Weeks. Captured SIT1 rows showed Unknown and 0 / 0 / 0 on 3 Hours, 24 Hours, and 7 Days. Those Disconnected zeros are backup for point 7. They are not proof that the node received no requests.

## Deployments

Reviewed in Runtime Manager on 14 Dec 2026. Runtime Manager has no local target. The `local` row in the host table is the YAML file, not a deployed environment. Runtime Manager names the deployed file `TSTT-customerManagement.jar`. The file in this folder is `app_24273363_artifact.zip`. Its SHA-1 is `e11f893106d8318b1df700d5338f6df7f92bc739`, and that hash is the one on the UAT1, UAT2, and SIT1 settings pages. Runtime 4.4.0-20230724, agent 2.5.3, Java 11. The pom was built for 4.4.0-20230320. Maven coordinates are `com.mycompany:TSTT-customerManagement:1.0.0-SNAPSHOT`. `requiredProduct` is `MULE_EE`. `minMuleVersion` is 4.4.0. The packaged connectors are HTTP 1.7.3, Sockets 1.2.3, Web Service Consumer 1.8.3, and Object Store 1.2.1. `log4j2.xml` writes `$MULE_HOME/logs/TSTT-customerManagement.log` at 10 MB, 10 files. `exchange-docs/home.md` is empty.

`Unknown` on the 22 Dec 2026 Servers page means the target was Disconnected. The App status column is the last status Runtime Manager reported for that deployment.

| Environment | Application id | Target | Target status | App status | Last updated | Listener host from YAML |
|---|---|---|---|---|---|---|
| UAT1 | 24273363 | `mule-enterprise-4.4`, Gateway | Running | Started | 2025-06-23 | `maumuladm1.corp.tstt.local` |
| UAT2 | 26982068 | `mule-enterprise-4.4`, Mule | Running | Started | 2026-01-12 | `maumuladm2.corp.tstt.local` |
| SIT1 | 17647576 | `mule-enterprise-4.4`, Mule | Disconnected | Started | 2023-10-06 | `maumultst1.corp.tstt.local` |
| DEV2 | not deployed, verified on 21-Dec-2026 | — | — | — | — | `MUL-NDEV-APP` |
| SIT2 | not deployed, verified on 21-Dec-2026 | — | — | — | — | `maumults2app.corp.tstt.local` |
| PREPROD | not deployed, verified on 21-Dec-2026 | — | — | — | — | `MUL-PPROD-APP` |
| PROD | not deployed, verified on 21-Dec-2026 | — | — | — | — | `0.0.0.0` |

UAT1, UAT2, and SIT1 are the same archive. The settings SHA-1 on all three is `e11f893106d8318b1df700d5338f6df7f92bc739`.

UAT1 uptime, read on 14 Dec 2026, was 1 year 5 months 21 days, counted from the 23 Jun 2025 update. The UAT2 settings page showed 11 months 1 day 3 hours, counted from the 12 Jan 2026 update. That interval ends on 13 Dec 2026, one day before the UAT1 reading.

The UAT2 application list shows this application once, on `mule-enterprise-4.4`. The same screen shows `e-sl-adapter-api` and `tstt-portability-management` a second time on `mule-enterprise-4.9` (runtime 4.9.9). This application has no 4.9 row on that list.

DEV2, SIT2, PREPROD, and PROD: not deployed, verified on 21-Dec-2026.

Application properties were empty on UAT1, UAT2, and SIT1.

Reviewed in Runtime Manager Settings on 23 Dec 2026. Flow Monitoring is Disabled on UAT1, UAT2, and SIT1, with the text `Do not store any metadata.` Alerts History on every deployment shows `There are no related alerts triggered.` UAT1, UAT2, and SIT1 have no additional Logging categories. The Logging tab still shows the unused add-row, with level INFO and the placeholder `package.name`. DEV2, SIT2, PREPROD, and PROD are not deployed.

## Restoring this application

Deploy `app_24273363_artifact.zip` as-is. Do not unpack it and zip it again. The object store is in memory, so there is no store to restore. There is no scheduler and no keystore. There is no secure property and no `mule.key`.

1. Install Mule EE 4.4.0-20230724 on Java 11 and apply a current license. The pom was built for 4.4.0-20230320. `minMuleVersion` is 4.4.0. UAT1, UAT2, and SIT1 report agent 2.5.3.
2. Deploy `app_24273363_artifact.zip`. Its SHA-1 is `e11f893106d8318b1df700d5338f6df7f92bc739`, the same archive Runtime Manager lists as `TSTT-customerManagement.jar` on UAT1, UAT2, and SIT1. DEV2, SIT2, PREPROD, and PROD: not deployed, verified on 21-Dec-2026.
3. Set `mule.env` to the YAML prefix of the environment being restored: `prod`, `uat1`, `uat2`, `sit1`, `sit2`, `preprod`, or `dev2`. The Anypoint name PREPROD is the value `preprod`. The process also starts with `mule.env` unset. The packaged default is then `local`, the listeners bind `localhost`, and BSCS is still `10.85.8.46:5508`.
4. With `mule.env=prod`, `prod-config.yaml` binds the listeners to `0.0.0.0`. Ports 7680, 7681, 7682, 7683, and 7684 must be free. PROD is not deployed, so this step describes that file. The file does not name a load-balancer host.
5. On UAT1, UAT2, SIT1, and SIT2 the listener binds a machine name (`maumuladm1`, `maumuladm2`, `maumultst1`, `maumults2app`). On dev2 it binds `MUL-NDEV-APP`. On preprod it binds `MUL-PPROD-APP`. The app starts only when that name resolves to an address on the runtime. On any other machine, set `tstt.esb.hostname.server` to `0.0.0.0` before starting.
6. Open outbound HTTP to `10.85.8.46` port 5508. Address read, contract history, and directory-number read call `http://10.85.8.46:5508/wsi/services/`. Account balance and payment call `http://10.85.8.46:5508/wsi/services`. Both strings are in this archive. The YAML property does not move the balance or payment calls.
7. Payment behaviour follows the constants and the `PARTIAL` branch described above. Restoring the archive restores those values with it. `docGlAccount` stays the literal `${glAccount}` unless the DataWeave script is changed.

| Item | Already recorded | Still required to start |
|---|---|---|
| Deployable | One archive on UAT1, UAT2, and SIT1. SHA-1 `e11f893106d8318b1df700d5338f6df7f92bc739`. Version `1.0.0-SNAPSHOT`. `requiredProduct` is `MULE_EE`, `minMuleVersion` is 4.4.0. UAT1 application id is 24273363. | `app_24273363_artifact.zip` in this folder. Deploy that file. Unpacking it and zipping it again changes the SHA-1. |
| `mule.env` | File prefix listed above. Runtime Manager server Properties on 23 Dec 2026 do not list it. Unset, the packaged default `local` loads, the listeners bind `localhost`, and the process still starts. | `-M-Dmule.env=prod` when the restore should use `prod-config.yaml`. Leave it unset only when `localhost` is the intended bind. |
| `mule.key` | Not used. No secure-properties config and no encrypted YAML values. | Nothing for this key. The listeners bind without it. |
| Runtime | Mule EE 4.4.0-20230724, Java 11, agent 2.5.3 on UAT1, UAT2, and SIT1. Pom target 4.4.0-20230320. | A current Mule EE license. Anypoint is optional. `mule.env` can be set in `wrapper.conf`. |
| Entry path | `prod-config.yaml` binds `0.0.0.0` on 7680 through 7684. PROD is not deployed. | The load balancer, DNS, and firewall in front of those five ports when that file is the one started. All five are HTTP. Outbound HTTP to `10.85.8.46:5508`. |

A current license is what the process needs in order to start. Set `mule.env` to the environment being restored. Left unset, the packaged default is `local` and the listeners bind `localhost`. If the Mule hosts are gone, the load balancer has to be pointed at the new nodes as well. Application properties were empty on UAT1, UAT2, and SIT1. A property of the same name as a YAML key would override that key on the three consumers that read `bscs.wsdl.location`. It would not change the two hardcoded addresses in `global.xml`.

## Source files

Paths below are inside `app_24273363_artifact.zip`.

| File | Role |
|---|---|
| `global.xml` | Five HTTP listeners, five BSCS SOAP consumers, in-memory object store, `mule.env` default `local` |
| `customer-information.xml` | Ports 7680, 7681, and 7682 |
| `get-account-balance.xml` | Port 7683, SOAP `customerRead` |
| `make-transactions.xml` | Port 7684, idempotent validator, SOAP `financialTransactionWrite` |
| `config/*-config.yaml` | One file per environment. Host is the only difference. |
| `dwl/*-prepare-request.dwl` | JSON to CIL 5 SOAP |
| `dwl/*-response.dwl` | CIL 5 SOAP to JSON |
| `dwl/*-response-error.dwl` and `dwl/generic-directory-number-read-error-response.dwl` | `customerInformation_response.Erromessage` |
| `api/ws_CIL_5_AddressReadService.wsdl` | `addressRead` |
| `api/ws_CIL_5_DnContractHistoryReadService.wsdl` | `dnContractHistoryRead` |
| `api/ws_CIL_5_GenericDirectoryNumberReadService.wsdl` | `genericDirectoryNumberRead` |
| `api/ws_CIL_5_CustomerReadService.wsdl` | `customerRead` |
| `api/ws_CIL_5_FinancialTransactionWriteService.wsdl` | `financialTransactionWrite` |
| `log4j2.xml` | Rolling file `$MULE_HOME/logs/TSTT-customerManagement.log`, 10 MB, 10 files |
