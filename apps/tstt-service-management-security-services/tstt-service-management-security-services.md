# tstt-service-management-security-services

| Field | Value |
|---|---|
| Application | tstt-service-management-security-services |
| Role | Fixed JSON acknowledgement for seven service-order operations. No backend call |
| Mule runtime | 4.4 |
| Application version | 1.0.0-SNAPSHOT |
| Description | Mule application on Anypoint Runtime Manager. Seven HTTP listeners accept a request and return a fixed JSON success body. `serviceOperation` names the operation. The archive contains no backend call. Conkord is recording it as part of the MuleSoft snapshot taken so the integration layer can be restored. |

## What it does

A service order here is the caller's request to activate, cancel, change, deactivate, reconnect, or suspend a service. Each flow replaces the incoming payload with a fixed JSON success body. The scripts contain no field from that payload and no call to another system. The artifact name is `TSTT-serviceManagement-SecurityServices`. The archive contains no authentication, no TLS context, and no security system.

The seven flows do not call each other. The caller sends one HTTP request per operation. The archive does not name the calling system.

Every listener is plain HTTP. The base path is `/serviceManagement/serviceOrder`. The listeners do not set `readTimeout`. HTTP connector 1.7.3 defaults that value to 30000 milliseconds. Listeners set no `allowedMethods`, so each port accepts every HTTP method. A successful response is `application/json` because the response script sets that output. The HTTP status is 200 because the flow finishes. The flow does not set a status code. The string `200` in the body is the field `statusCode`.

There is no RAML or OpenAPI. There is no API Autodiscovery. The contract is the listener path and the fixed JSON body.

None of the flows has an error handler. Under the packaged `log4j2.xml` the request and response loggers are DEBUG and do not run. The transform is a constant object. A failure that still leaves the flow meets the HTTP connector's default error response: status 500 and a body of `error.description`. The listeners do not define `http:error-response`.

## Operations

| Flow | Port | Path | `serviceOperation` |
|---|---|---|---|
| `activation` | 8420 | `/serviceManagement/serviceOrder/activation` | `activation` |
| `cancellation` | 8421 | `/serviceManagement/serviceOrder/cancelation` | `cancellation` |
| `changePackage` | 8422 | `/serviceManagement/serviceOrder/changePackage` | `changeSOPackage` |
| `deactivation` | 8423 | `/serviceManagement/serviceOrder/deactivation` | `de-activation` |
| `change-customer-info` | 8424 | `/serviceManagement/serviceOrder/changeCustomerInfo` | `changeCustomerInfo` |
| `reconnect` | 8425 | `/serviceManagement/serviceOrder/reconnect` | `re-connection` |
| `suspension` | 8425 | `/serviceManagement/serviceOrder/suspension` | `suspension` |

Ports, base path, and listener paths are the same in every environment file. Only the listener host changes. The listener host for an environment is in the environment-host table.

Suspension is on port 8425. The YAML key `tstt.esb.hostname.suspension.port` is `8426`. The suspension flow does not read that key. See Suspension below.

Example, using the UAT1 listener host: `http://maumuladm1.corp.tstt.local:8420/serviceManagement/serviceOrder/activation`. Substitute the host from the environment-host table. The prod file binds all interfaces (`0.0.0.0`).

Every flow returns this JSON. `serviceOperation` is the only value that changes. It is the value in the table.

```json
{
  "serviceOrder_response": {
    "status": "success",
    "statusCode": "200",
    "statusMessage": "Message was successfully submitted"
  },
  "serviceOperation": ""
}
```

`status`, `statusCode`, and `statusMessage` are literals in every script. `statusCode` is the string `200`.

Six flows load that object from a DataWeave file. Reconnect writes the same object inline in `service-management-security-services.xml`. The response scripts read no field from the request. The incoming logger writes the whole payload when that DEBUG logger runs. An empty body and a JSON body produce the same response.

The cancellation path is `/cancelation`, one `l`. The response field is `cancellation`. `changePackage` returns `changeSOPackage`. `deactivation` returns `de-activation`. `reconnect` returns `re-connection`.

Each flow logs the incoming payload and the response at DEBUG. The incoming message is `Incoming Request: ` joined with `++` to `write(payload)`. The response message is `Response given to the API Consumer: ` joined with `+` to `write(payload)`. With the packaged `log4j2.xml`, those lines are not written.

### Suspension

The suspension listener uses `reconnect_HTTP_Listener_config`. That config binds port 8425 and the base path `/serviceManagement/serviceOrder`. The listener path is `${tstt.esb.hostname.suspension.path}`, which is `/suspension`.

The UAT1 URL is `http://maumuladm1.corp.tstt.local:8425/serviceManagement/serviceOrder/suspension`. Reconnect is the other path on that same port: `/serviceManagement/serviceOrder/reconnect`.

`suspension_HTTP_Listener_config` is declared in `global.xml` on port 8426. No flow references that config, so this archive registers no path on 8426. The YAML still contains `tstt.esb.hostname.suspension.port` with the value `8426`, and `tstt.esb.hostname.suspension.basePath` with `/serviceManagement/serviceOrder`. The suspension flow reads the path key only.

## Configuration

`global.xml` loads `config/${mule.env}-config.yaml` with `configuration-properties`. It does not use the secure-properties module. `mule-artifact.json` lists no secure properties. A `global-property` sets `mule.env` to `local` when the runtime does not set it. An unset `mule.env` loads `local-config.yaml` and binds `localhost`.

The files in the application are `local`, `dev2`, `sit1`, `sit2`, `uat1`, `uat2`, `preprod`, and `prod`. Ports, paths, and the base path are the same in every file. The listener host is the only difference. There are no schedulers. There is no API Autodiscovery. There is no keystore. There is no object store. There is no outbound URL.

`log4j2.xml` writes `$MULE_HOME/logs/TSTT-serviceManagement-SecurityServices.log` at 10 MB, 10 files. Logger processors are INFO. HTTP loggers are WARN. The commented wire logger stays commented. DEBUG loggers in the flows do not write under this file. `exchange-docs/home.md` is empty. `src/test` contains `log4j2-test.xml` and no MUnit suite. The packaged source contains no Java classes and no API files.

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

A caller URL is `http://{listener host}:{port}{path}`. `{path}` is the Path column in the operations table. That column already includes `/serviceManagement/serviceOrder`, for example `/serviceManagement/serviceOrder/activation`. The YAML `path` is only the last segment: `/activation`, `/cancelation`, `/changePackage`, `/deactivation`, `/changeCustomerInfo`, `/reconnect`, or `/suspension`.

`dev2` sets the listener host to `MUL-NDEV-APP`, a computer name. `preprod` sets `MUL-PPROD-APP`. The HTTP listener binds that name, so that runtime has to resolve it to one of its own addresses. Prod binds all interfaces. The prod file does not comment a host name on that line.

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

Reviewed in Runtime Manager dashboards on 23 Dec 2026. The organisation record is `runtime-manager/dashboard-traffic.md`. Captured UAT2 rows for this application showed Started and 0 / 0 / 0 on 3 Hours and 24 Hours. The UAT2 7 Days crop for this application was not captured. Captured UAT1 rows showed Started and 0 / 0 / 0 on 7 Days and 2 Weeks. Captured SIT1 rows showed Unknown and 0 / 0 / 0 on 3 Hours, 24 Hours, and 7 Days. Those Disconnected zeros are backup for point 7. They are not proof that the node received no requests.

## Deployments

Runtime Manager names the deployed file `TSTT-serviceManagement-SecurityServices.jar`. The backup copy in this folder is `app_24273366_artifact.zip`. UAT1, UAT2, and SIT1 report runtime 4.4.0-20230724, agent 2.5.3, and Java 11.

`Unknown` on the 22 Dec 2026 Servers page means the target was Disconnected. The App status column is the last status Runtime Manager reported for that deployment.

| Environment | Application id | Target | Target status | App status | Last updated | Listener host from YAML |
|---|---|---|---|---|---|---|
| UAT1 | 24273366 | `mule-enterprise-4.4`, Gateway | Running | Started | 2025-06-23 | `maumuladm1.corp.tstt.local` |
| UAT2 | 26982083 | `mule-enterprise-4.4`, Mule | Running | Started | 2026-01-12 | `maumuladm2.corp.tstt.local` |
| SIT1 | 17647602 | `mule-enterprise-4.4`, Mule | Disconnected | Started | 2023-10-06 | `maumultst1.corp.tstt.local` |
| DEV2 | not deployed, verified on 21-Dec-2026 | — | — | — | — | `MUL-NDEV-APP` |
| SIT2 | not deployed, verified on 21-Dec-2026 | — | — | — | — | `maumults2app.corp.tstt.local` |
| PREPROD | not deployed, verified on 21-Dec-2026 | — | — | — | — | `MUL-PPROD-APP` |
| PROD | not deployed, verified on 21-Dec-2026 | — | — | — | — | `0.0.0.0` |

Application properties were empty on UAT1, UAT2, and SIT1.

Reviewed in Runtime Manager Settings on 23 Dec 2026. Flow Monitoring is Disabled on UAT1, UAT2, and SIT1, with the text `Do not store any metadata.` Alerts History on every deployment shows `There are no related alerts triggered.` UAT1, UAT2, and SIT1 have no additional Logging categories. The Logging tab still shows the unused add-row, with level INFO and the placeholder `package.name`. DEV2, SIT2, PREPROD, and PROD are not deployed.

## Restoring this application

Deploy `app_24273366_artifact.zip` as-is. Do not unpack it and zip it again. There is no object store, no scheduler, no keystore, no secure property, and no `mule.key`. The flows stop at the JSON response. There is no outbound URL in the YAML or in the flows.

1. Install Mule EE 4.4.0-20230724 on Java 11 and apply a current license. The pom was built for 4.4.0-20230320. `minMuleVersion` is 4.4.0. UAT1, UAT2, and SIT1 report agent 2.5.3.
2. Deploy `app_24273366_artifact.zip` as `TSTT-serviceManagement-SecurityServices.jar`. UAT1 is application 24273366, UAT2 is 26982083, and SIT1 is 17647602. DEV2, SIT2, PREPROD, and PROD: not deployed, verified on 21-Dec-2026.
3. Set `mule.env` to the YAML prefix of the environment being restored: `prod`, `uat1`, `uat2`, `sit1`, `sit2`, `preprod`, or `dev2`. The Anypoint name PREPROD is the value `preprod`. The process also starts with `mule.env` unset. The packaged default is then `local` and the listeners bind `localhost`.
4. With `mule.env=prod`, `prod-config.yaml` binds the listeners to `0.0.0.0`. Ports 8420, 8421, 8422, 8423, 8424, and 8425 must be free. PROD is not deployed, so this step describes that file. The file does not name a load-balancer host. Suspension is on 8425, at `/serviceManagement/serviceOrder/suspension`. Port 8426 is the YAML value `tstt.esb.hostname.suspension.port` and the port on `suspension_HTTP_Listener_config`. No flow uses that config.
5. On UAT1, UAT2, SIT1, and SIT2 the listener binds a machine name (`maumuladm1`, `maumuladm2`, `maumultst1`, `maumults2app`). On dev2 it binds `MUL-NDEV-APP`. On preprod it binds `MUL-PPROD-APP`. The app starts only when that name resolves to an address on the runtime. On any other machine, set `tstt.esb.hostname.server` to `0.0.0.0` before starting.
6. Callers of cancellation use the path `/cancelation`. Callers of suspension use port 8425.

| Item | Already recorded | Still required to start |
|---|---|---|
| Deployable | UAT1 application id 24273366. UAT2 is 26982083. SIT1 is 17647602. Version `1.0.0-SNAPSHOT`. `requiredProduct` is `MULE_EE`, `minMuleVersion` is 4.4.0. | `app_24273366_artifact.zip` in this folder. Deploy that file. |
| `mule.env` | File prefix listed above. Runtime Manager server Properties on 23 Dec 2026 do not list it. Unset, the packaged default `local` loads, the listeners bind `localhost`, and the process still starts. | `-M-Dmule.env=prod` when the restore should use `prod-config.yaml`. Leave it unset only when `localhost` is the intended bind. |
| `mule.key` | Not used. No secure-properties config and no encrypted YAML values. | Nothing for this key. The listeners bind without it. |
| Runtime | Mule EE 4.4.0-20230724, Java 11, agent 2.5.3 on UAT1, UAT2, and SIT1. Pom target 4.4.0-20230320. | A current Mule EE license. Anypoint is optional. `mule.env` can be set in `wrapper.conf`. |
| Entry path | `prod-config.yaml` binds `0.0.0.0` on 8420 through 8425. Suspension is on 8425. PROD is not deployed. | The load balancer, DNS, and firewall in front of those six ports when that file is the one started. All six are HTTP. |

A current license is what the process needs in order to start. Set `mule.env` to the environment being restored. Left unset, the packaged default is `local` and the listeners bind `localhost`. If the Mule hosts are gone, the load balancer has to be pointed at the new nodes as well. A property of the same name as a YAML key would override that key, including the listener host, the ports, and the paths.

## Source files

Paths below are inside `app_24273366_artifact.zip`.

| File | Role |
|---|---|
| `global.xml` | Seven HTTP listener configs, `mule.env` default `local` |
| `service-management-security-services.xml` | Seven flows. Reconnect response is inline. Suspension listens on the reconnect config |
| `config/*-config.yaml` | One file per environment. Host is the only difference |
| `dwl/activation-response.dwl` | `serviceOperation` `activation` |
| `dwl/cancellation-response.dwl` | `serviceOperation` `cancellation` |
| `dwl/change-package-response.dwl` | `serviceOperation` `changeSOPackage` |
| `dwl/deactivation-response.dwl` | `serviceOperation` `de-activation` |
| `dwl/change-customer-info-response.dwl` | `serviceOperation` `changeCustomerInfo` |
| `dwl/suspension-response.dwl` | `serviceOperation` `suspension` |
| `application-types.xml` | Empty type catalog |
| `log4j2.xml` | Rolling file `$MULE_HOME/logs/TSTT-serviceManagement-SecurityServices.log`, 10 MB, 10 files |
