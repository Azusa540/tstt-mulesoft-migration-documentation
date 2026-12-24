# MuleSoft backup package

Index of the nine hybrid applications recorded so each service can be restored. The MuleSoft licence expires on 17 Jan 2027. Production traffic moved to Apache Camel on 29–30 Oct 2026.

Passwords, tokens, and `mule.key` are not in this index. `mule.key` was not captured. Runtime Manager server Properties on 23 Dec 2026 do not list it.

The file inventory is `MANIFEST.md`. Application notes are under `apps/<app>/`. Organisation captures are under `exchange/`, `access-management/`, and `runtime-manager/`.

The Camel API column is left empty for the restore owner to complete.

## Applications

| Application | Ports and paths | Backend | Consumer | PROD status | Camel API |
|---|---|---|---|---|---|
| `e-amplia-adapter-api` | 4764 `/serviceManagement/customerOrderInformation`; 4789 `/serviceManagement/publishCustomerOrder`; 7223 `/serviceManagement/publishCustomerOrder`; 4771 `/serviceManagement/assigndesignNetworkResource`; 4153 `/serviceManagement/getActivationDetails`; 3565 `/serviceManagement/validateNetworkResourceFeasibility` | Ericsson Order Care, Amplia, EAI, Ericsson Granite | Streamline, Ericsson Order Care, Amplia CRM, Ericsson UWS | Last reported Started on both nodes. Live Status Unknown. Group Disconnected | |
| `e-fusion-hcm-proxy-api` | 8086 `/PeopleSoftHRWS` (UAT1 uses 18086) | Oracle Fusion HCM `publicWorkers` | PeopleSoft `EmployeeHR.getEmployeeStatus` callers | Last reported Started on both nodes. Live Status Unknown. Group Disconnected | |
| `e-fusion-inv-proxy-api` | 8515 `/TSTT/resource/resourceAvailability/get` | Oracle Integration `AVAILONHAND_SINGLEBU` | JSON `availabilityCheck_request` callers | Last reported Started on both nodes. Live Status Unknown. Group Disconnected | |
| `e-minerva-proxy-api` | 8083 `/minervadevice` | Minerva `md_dev.get_device_list` | Callers that send query parameter `customerID` | Last reported Started on both nodes. Live Status Unknown. Group Disconnected | |
| `e-pplsoft-inv-proxy-api` | 18085 `/PeopleSoftInvReserveWS` | PeopleSoft Inventory `T_RESERVE` | PeopleSoft `reserveCPE` callers | Last reported Stopped on both nodes. Live Status Unknown. Group Disconnected. Not deployed on UAT2 | |
| `e-sl-adapter-api` | 9083 `/CustomerOrder`; 9092 `/CustomerOrderStatus`; 9081 `/publishCustomerOrder`; 8061 `/SLCustomerOrder`; 8062 `/SLCustomerOrderStatus` | Ericsson Order Care SOAP and Streamline HTTPS | Streamline and Ericsson Order Care | Last reported Started on both nodes. Live Status Unknown. Group Disconnected | |
| `tstt-customer-management` | 7680 `/customerManagement/addressRead`; 7681 `/customerManagement/contractHistoryReadFlow`; 7682 `/customerManagement/genericDirectoryNumberRead`; 7683 `/customerManagement/customerAccountBalance/get`; 7684 `/customerManagement/requestPayment/create` | Ericsson BSCS CIL 5 | JSON callers. The archive does not name the calling system | Not deployed, verified on 21-Dec-2026 | |
| `tstt-portability-management` | 7690 `/portabilityManagement/createPortabilityOrder` and `/validatePortabilityOrder`; 7691 `/portabilityManagement/publishPortabilityOrder`; 7692 `/portabilityManagement/terminatePortabilityOrder`; 8081 `/portabilityService/portabilityPort`; file drop `/apps/mule-enterprise-standalone-4.4.0/logs/portability/input` | Quadon gateway and Ericsson BSCS | JSON callers and Quadon SOAP. The archive does not name the JSON calling system | Not deployed, verified on 21-Dec-2026 | |
| `tstt-service-management-security-services` | 8420 `/serviceManagement/serviceOrder/activation`; 8421 `/serviceManagement/serviceOrder/cancelation`; 8422 `/serviceManagement/serviceOrder/changePackage`; 8423 `/serviceManagement/serviceOrder/deactivation`; 8424 `/serviceManagement/serviceOrder/changeCustomerInfo`; 8425 `/serviceManagement/serviceOrder/reconnect` and `/suspension` | none | Service-order callers. The archive does not name the calling system | Not deployed, verified on 21-Dec-2026 | |

PROD published host for the six `e-*` applications is `maumulmgr1.corp.tstt.local`. Listeners bind `0.0.0.0` on the two nodes `mule-enterprise-4.4-node1` and `mule-enterprise-4.4-node2`.

## Notes

| Application | English | Spanish | Deployable |
|---|---|---|---|
| `e-amplia-adapter-api` | `apps/e-amplia-adapter-api/e-amplia-adapter-api.md` | `apps/e-amplia-adapter-api/e-amplia-adapter-api.es.md` | `apps/e-amplia-adapter-api/app_17269628_artifact.zip` |
| `e-fusion-hcm-proxy-api` | `apps/e-fusion-hcm-proxy-api/e-fusion-hcm-proxy-api.md` | `apps/e-fusion-hcm-proxy-api/e-fusion-hcm-proxy-api.es.md` | `apps/e-fusion-hcm-proxy-api/app_17285147_artifact.zip` |
| `e-fusion-inv-proxy-api` | `apps/e-fusion-inv-proxy-api/e-fusion-inv-proxy-api.md` | `apps/e-fusion-inv-proxy-api/e-fusion-inv-proxy-api.es.md` | `apps/e-fusion-inv-proxy-api/app_17285022_artifact.zip` |
| `e-minerva-proxy-api` | `apps/e-minerva-proxy-api/e-minerva-proxy-api.md` | `apps/e-minerva-proxy-api/e-minerva-proxy-api.es.md` | `apps/e-minerva-proxy-api/app_17284828_artifact.zip` |
| `e-pplsoft-inv-proxy-api` | `apps/e-pplsoft-inv-proxy-api/e-pplsoft-inv-proxy-api.md` | `apps/e-pplsoft-inv-proxy-api/e-pplsoft-inv-proxy-api.es.md` | `apps/e-pplsoft-inv-proxy-api/app_17284851_artifact.zip` |
| `e-sl-adapter-api` | `apps/e-sl-adapter-api/e-sl-adapter-api.md` | `apps/e-sl-adapter-api/e-sl-adapter-api.es.md` | UAT1 `apps/e-sl-adapter-api/app_17304097_artifact.zip`. SIT1 `apps/e-sl-adapter-api/app_17647569_artifact.zip`. PROD `apps/e-sl-adapter-api/app_17553488_artifact.zip` |
| `tstt-customer-management` | `apps/tstt-customer-management/tstt-customer-management.md` | `apps/tstt-customer-management/tstt-customer-management.es.md` | `apps/tstt-customer-management/app_24273363_artifact.zip` |
| `tstt-portability-management` | `apps/tstt-portability-management/tstt-portability-management.md` | `apps/tstt-portability-management/tstt-portability-management.es.md` | UAT1/SIT1 `apps/tstt-portability-management/app_24273357_artifact.zip`. UAT2 4.4 `apps/tstt-portability-management/app_26932216_artifact.zip`. UAT2 4.9 `apps/tstt-portability-management/app_25857944_artifact.zip` |
| `tstt-service-management-security-services` | `apps/tstt-service-management-security-services/tstt-service-management-security-services.md` | `apps/tstt-service-management-security-services/tstt-service-management-security-services.es.md` | `apps/tstt-service-management-security-services/app_24273366_artifact.zip` |

## Organisation captures

| Record | Path |
|---|---|
| Exchange | `exchange/exchange.md` |
| Access Management Audit Log | `access-management/access-management.md` |
| Runtime Manager Servers | `runtime-manager/servers.md` |
| Runtime Manager Alerts | `runtime-manager/alerts.md` |
| Runtime Manager PROD console | `runtime-manager/prod-console.md` |
| Runtime Manager server Properties | `runtime-manager/server-properties.md` |
| Runtime Manager dashboard traffic | `runtime-manager/dashboard-traffic.md` |
| Dry-run restore | `dry-run/dry-run.md` |

## Close-out status

The dry-run on 23 Dec 2026 deployed `e-sl-adapter-api` on local Mule EE 4.4 with `mule.env=uat1` and the listener bind set to `0.0.0.0`. The application failed to start because `${mule.key}` was missing. The five listeners did not bind. Evidence is in `dry-run/`.

Point 7 node commands were not run. Mule server access was not provided. Console zeros on Disconnected PROD are backup, not proof of no traffic.

`mule.key` is still required for `e-amplia-adapter-api`, `e-fusion-hcm-proxy-api`, `e-fusion-inv-proxy-api`, `e-minerva-proxy-api`, and `e-sl-adapter-api`.
