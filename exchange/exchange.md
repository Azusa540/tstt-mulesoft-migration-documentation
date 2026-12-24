# Exchange

Reviewed in Exchange on 22 Dec 2026. The organisation switcher shows Ericsson. The root organisation id is `f944ce9c-dc41-445b-a40c-dba29b61dc68`. The TSTT business group id is `17cfa493-bcff-415a-9498-b34825cee8c1`.

**All TSTT** lists nine assets. **Ericsson** lists the five HTTP APIs from that same set. The four REST API and API Spec Fragment assets belong to TSTT and do not appear on the Ericsson list. No custom policy and no custom connector is in either list.

`e-sl-adapter-api`, `tstt-customer-management`, `tstt-portability-management`, and `tstt-service-management-security-services` are not in either list.

The original downloads are in this folder. Keep them as downloaded. Do not unzip them and zip them again.

## Organisation asset list

| Asset | Type | Business group | Asset version | Published by | Download |
|---|---|---|---|---|---|
| `e-minerva-proxy-api` | HTTP API | Ericsson | 2.0.0 Stable | Christian Harris | none |
| `e-fusion-inv-proxy-api` | HTTP API | Ericsson | 2.0.0 Stable | Christian Harris | none |
| `e-fusion-hcm-proxy-api` | HTTP API | Ericsson | 2.0.0 Stable | Christian Harris | none |
| `e-amplia-adapter-api` | HTTP API | Ericsson | 2.0.0 Stable | Christian Harris | none |
| `e-pplsoft-inv-proxy-api` | HTTP API | Ericsson | 2.0.0 Stable | Christian Harris | none |
| `tstt-template-api` | REST API | TSTT | 1.0.0 Stable | Deleted User | RAML, OAS, Mule plugin |
| `tstt-standard-healthcheck-library` | API Spec Fragment | TSTT | 1.0.0 Stable | Deleted User | RAML fragment |
| `tstt-standard-errors-library` | API Spec Fragment | TSTT | 1.0.0 Stable | Deleted User | RAML fragment |
| `tstt-standard-security-library` | API Spec Fragment | TSTT | 1.0.0 Stable | Deleted User | RAML fragment |

## HTTP API assets

Each of the five HTTP APIs is API version `v1 Private`, asset version `2.0.x`, Latest `2.0.0`, Stable, and Not Validated. Home documentation is empty. The three-dot menu shows Search for content and Delete versions. Download is absent. An HTTP API asset is an API Manager placeholder and does not hold a RAML, OAS, or WSDL file.

Manage versions lists one patch, `2.0.0` Stable.

| Asset | Instances on Manage versions |
|---|---|
| `e-minerva-proxy-api` | UAT1 `19002912`, PROD `19004945`, DEV2 `19018968`, UAT2 `19018978`, SIT1 `19019008`, SIT2 `19019033`, PREPROD `19019042` |
| `e-fusion-inv-proxy-api` | UAT1 `19002170`, PROD `19004929`, DEV2 `19018965`, UAT2 `19018976`, SIT1 `19018987`, SIT2 `19019032`, PREPROD `19019038` |
| `e-fusion-hcm-proxy-api` | UAT1 `18996845`, PROD `19004924`, DEV2 `19018594`, UAT2 `19018973`, SIT1 `19018983`, SIT2 `19019025`, PREPROD `19019034` |
| `e-amplia-adapter-api` | Instances column empty |
| `e-pplsoft-inv-proxy-api` | UAT1 `18996594`, PROD `19004960`, DEV2 `19022308`, PREPROD `19022309`, SIT1 `19022310`, SIT2 `19022312`, UAT2 `19022313` |

Those instance ids match the API Manager tables in the four proxy documents. `e-amplia-adapter-api` has the Exchange HTTP API asset and no API Manager instance on Manage versions.

## `tstt-template-api`

REST API in TSTT. API version `v1 Private`, asset version `1.0.x`, Latest `1.0.0`, Stable, Not Validated. Deleted User published it. Updated 3 years ago. Engagement score 0%. Download and View code are present. Home documentation is empty.

The engagement export records version `1.0.0`, published, created `2023-09-19T17:14:22.359Z` by Deleted User, with all engagement counts 0, including Dependents 0.

View code opens Design Center in read-only mode. The root file is `tstt-template-api.raml`. The specification summary lists one endpoint, `GET /health`. The mocking service URL on that method is `https://anypoint.mulesoft.com/mocking/api/v1/links/17cfa493-bcff-415a-9498-b34825cee8c1/tstt-template-api/1.0.0/m/health`.

The RAML is version 1.0, `mediaType` `application/json`, `securedBy` `security.clientIdEnforcement`. It uses the three TSTT fragments at `1.0.0`. `/health` uses resource type `health.check` and trait `errors.errorHandler`. The file ends with the comment `Api resources to be specified below`. `exchange.json` records Design Center project `263ec576-31b5-431f-88f3-ab568870c1a1`, branch `master`, commit `5f90896e582e3c071f5805e5ead43a52a9118497`.

No deployed Mule application in this backup implements this template. It is an Exchange specification only.

## Fragment libraries

Each fragment is API version `1.0.0 Private`, asset version `1.0.x`, Latest `1.0.0`, Stable. Deleted User published each one. Updated 3 years ago. Engagement score 0%. Download and View code are present. Home documentation is empty. Each engagement export records Dependents 1 all-time and every other count 0. The dependent is `tstt-template-api`.

| Asset | Created | Design Center project | Commit |
|---|---|---|---|
| `tstt-standard-healthcheck-library` | `2023-09-19T16:55:37.940Z` | `fe8ffc5a-0335-466f-ada0-11961a4decc7` | `aa269ddc1974649a6964f9cdebfbd5042a413414` |
| `tstt-standard-errors-library` | `2023-09-19T16:54:52.155Z` | `9a7aeffa-b69a-4300-a8c4-ad8f992918c5` | `888a4a0394b3430c7e2bd4b36c6eb08964d9ca46` |
| `tstt-standard-security-library` | `2023-09-19T16:51:52.107Z` | `f38eab32-ff0c-4464-b548-1cb3c5505d4b` | `3e95f0aff86388d414acf809f118e851f5ca68a3` |

`tstt-standard-healthcheck-library` defines type `health-check-response` and resource type `check`. Required fields are `timestamp`, `assetId`, `assetVersion`, `appName`, `runtime`, and `environment`. Optional fields are `status` (`Running`, `Down`, `Partial`) and `details`.

`tstt-standard-errors-library` defines type `Error`, datatype `errorResponse`, and trait `errorHandler` for 400, 401, 404, 405, 406, 408, 415, 429, 500, 501, and 503. The zip includes `datatypes/errorResponse.raml` and one example file per status.

`tstt-standard-security-library` defines `clientIdEnforcementBasicAuth` (Basic Authentication, header `Authorization`) and `clientIdEnforcement` (`x-client-id-enforcement`, headers `client_id` and `client_secret`). The template API uses `clientIdEnforcement`.

## Downloaded files

| File | Size | SHA-1 | SHA-256 |
|---|---|---|---|
| `tstt-template-api-1.0.0-raml.zip` | 14587 | `05652187A6EB7A2173E88899D7AB97F12903A06C` | `E77277F7FF01D12C95C67FF2505A37E3ED3F0891A8282BF37CAC2956F23B85A6` |
| `tstt-template-api-1.0.0-fat-oas.zip` | 2835 | `37BFE96619CF902C4FA27F3434A4779979146C90` | `91542D5E44B20BAB5A06AC8E778ABF8560533AAAA5EED16B66C2FFA7351E79F2` |
| `mule-plugin-tstt-template-api-1.0.0-mule-plugin.jar` | 6477 | `F99750C2AEBFEE76F47BDA8BEA5463309759DE26` | `E18ABB18F80122BDF264B120B9745F81A21965B0F03840098C4DD9BB2A024C67` |
| `tstt-standard-healthcheck-library-1.0.0-fat-raml-fragment.zip` | 1190 | `9372B3ED6609B740999B2C2114376CD29773401A` | `ABBCC749211B5C44DCF3F2092D6512AFFD73DB2D0F17199A43624C837EC62CA7` |
| `tstt-standard-errors-library-1.0.0-fat-raml-fragment.zip` | 6197 | `E40DEB9EEF79F8F1691E79CD4D7A7FC4F285ADDF` | `CEAF62A20725676C824169335A946C50E92BC068EE59291DB6FC8A56C7D0D866` |
| `tstt-standard-security-library-1.0.0-fat-raml-fragment.zip` | 999 | `9B39FABAA69F9CEC05C241BA7DE75CB691A9AC71` | `574447BE43467DF22E066D27E99B1E07FAF623016DEC0A39669E4AE699AAF781` |

The RAML zip is the original published specification. It contains `exchange.json`, `tstt-template-api.raml`, and `exchange_modules/17cfa493-bcff-415a-9498-b34825cee8c1/` with the three fragment libraries at `1.0.0`. The OAS zip is the generated fat OAS and contains `exchange.json` and `api.json`. The jar is the generated Mule 4 connector.

The healthcheck fragment zip contains `exchange.json` and `tstt-standard-healthcheck-library.raml`. The errors fragment zip contains `exchange.json`, `tstt-standard-errors-library.raml`, the error datatype, and the error examples. The security fragment zip contains `exchange.json` and `tstt-standard-security-library.raml`.

The four engagement CSV exports are kept beside those files.
