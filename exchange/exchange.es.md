# Exchange

Revisado en Exchange el 22 de diciembre de 2026. El selector de organización muestra Ericsson. El id de la organización raíz es `f944ce9c-dc41-445b-a40c-dba29b61dc68`. El id del business group TSTT es `17cfa493-bcff-415a-9498-b34825cee8c1`.

**All TSTT** lista nueve assets. **Ericsson** lista las cinco HTTP API de ese mismo conjunto. Los cuatro assets REST API y API Spec Fragment pertenecen a TSTT y no aparecen en la lista de Ericsson. No hay política custom ni conector custom en ninguna de las dos listas.

`e-sl-adapter-api`, `tstt-customer-management`, `tstt-portability-management` y `tstt-service-management-security-services` no están en ninguna de las dos listas.

Las descargas originales están en esta carpeta. Consérvelas tal como se descargaron. No las descomprima y las vuelva a comprimir.

## Lista de assets de la organización

| Asset | Tipo | Business group | Versión del asset | Publicado por | Descarga |
|---|---|---|---|---|---|
| `e-minerva-proxy-api` | HTTP API | Ericsson | 2.0.0 Stable | Christian Harris | ninguna |
| `e-fusion-inv-proxy-api` | HTTP API | Ericsson | 2.0.0 Stable | Christian Harris | ninguna |
| `e-fusion-hcm-proxy-api` | HTTP API | Ericsson | 2.0.0 Stable | Christian Harris | ninguna |
| `e-amplia-adapter-api` | HTTP API | Ericsson | 2.0.0 Stable | Christian Harris | ninguna |
| `e-pplsoft-inv-proxy-api` | HTTP API | Ericsson | 2.0.0 Stable | Christian Harris | ninguna |
| `tstt-template-api` | REST API | TSTT | 1.0.0 Stable | Deleted User | RAML, OAS, plugin Mule |
| `tstt-standard-healthcheck-library` | API Spec Fragment | TSTT | 1.0.0 Stable | Deleted User | fragmento RAML |
| `tstt-standard-errors-library` | API Spec Fragment | TSTT | 1.0.0 Stable | Deleted User | fragmento RAML |
| `tstt-standard-security-library` | API Spec Fragment | TSTT | 1.0.0 Stable | Deleted User | fragmento RAML |

## Assets HTTP API

Cada una de las cinco HTTP API es versión de API `v1 Private`, versión de asset `2.0.x`, Latest `2.0.0`, Stable y Not Validated. La documentación de Home está vacía. El menú de tres puntos muestra Search for content y Delete versions. Download no aparece. Un asset HTTP API es un marcador de API Manager y no guarda un archivo RAML, OAS ni WSDL.

Manage versions lista un solo patch, `2.0.0` Stable.

| Asset | Instancias en Manage versions |
|---|---|
| `e-minerva-proxy-api` | UAT1 `19002912`, PROD `19004945`, DEV2 `19018968`, UAT2 `19018978`, SIT1 `19019008`, SIT2 `19019033`, PREPROD `19019042` |
| `e-fusion-inv-proxy-api` | UAT1 `19002170`, PROD `19004929`, DEV2 `19018965`, UAT2 `19018976`, SIT1 `19018987`, SIT2 `19019032`, PREPROD `19019038` |
| `e-fusion-hcm-proxy-api` | UAT1 `18996845`, PROD `19004924`, DEV2 `19018594`, UAT2 `19018973`, SIT1 `19018983`, SIT2 `19019025`, PREPROD `19019034` |
| `e-amplia-adapter-api` | Columna Instances vacía |
| `e-pplsoft-inv-proxy-api` | UAT1 `18996594`, PROD `19004960`, DEV2 `19022308`, PREPROD `19022309`, SIT1 `19022310`, SIT2 `19022312`, UAT2 `19022313` |

Esos ids de instancia coinciden con las tablas de API Manager de los cuatro documentos de proxy. `e-amplia-adapter-api` tiene el asset HTTP API en Exchange y ninguna instancia de API Manager en Manage versions.

## `tstt-template-api`

REST API en TSTT. Versión de API `v1 Private`, versión de asset `1.0.x`, Latest `1.0.0`, Stable, Not Validated. La publicó Deleted User. Actualizada hace 3 años. Engagement score 0%. Download y View code están presentes. La documentación de Home está vacía.

La exportación de engagement registra la versión `1.0.0`, published, creada `2023-09-19T17:14:22.359Z` por Deleted User, con todos los conteos de engagement en 0, incluido Dependents 0.

View code abre Design Center en modo de solo lectura. El archivo raíz es `tstt-template-api.raml`. El resumen de la especificación lista un endpoint, `GET /health`. La URL del mocking service de ese método es `https://anypoint.mulesoft.com/mocking/api/v1/links/17cfa493-bcff-415a-9498-b34825cee8c1/tstt-template-api/1.0.0/m/health`.

El RAML es versión 1.0, `mediaType` `application/json`, `securedBy` `security.clientIdEnforcement`. Usa los tres fragmentos TSTT en `1.0.0`. `/health` usa el resource type `health.check` y el trait `errors.errorHandler`. El archivo termina con el comentario `Api resources to be specified below`. `exchange.json` registra el proyecto de Design Center `263ec576-31b5-431f-88f3-ab568870c1a1`, rama `master`, commit `5f90896e582e3c071f5805e5ead43a52a9118497`.

Ninguna aplicación Mule desplegada de este respaldo implementa esta plantilla. Es solo una especificación de Exchange.

## Bibliotecas fragmento

Cada fragmento es versión de API `1.0.0 Private`, versión de asset `1.0.x`, Latest `1.0.0`, Stable. Deleted User publicó cada uno. Actualizados hace 3 años. Engagement score 0%. Download y View code están presentes. La documentación de Home está vacía. Cada exportación de engagement registra Dependents 1 all-time y todos los demás conteos en 0. El dependiente es `tstt-template-api`.

| Asset | Creado | Proyecto de Design Center | Commit |
|---|---|---|---|
| `tstt-standard-healthcheck-library` | `2023-09-19T16:55:37.940Z` | `fe8ffc5a-0335-466f-ada0-11961a4decc7` | `aa269ddc1974649a6964f9cdebfbd5042a413414` |
| `tstt-standard-errors-library` | `2023-09-19T16:54:52.155Z` | `9a7aeffa-b69a-4300-a8c4-ad8f992918c5` | `888a4a0394b3430c7e2bd4b36c6eb08964d9ca46` |
| `tstt-standard-security-library` | `2023-09-19T16:51:52.107Z` | `f38eab32-ff0c-4464-b548-1cb3c5505d4b` | `3e95f0aff86388d414acf809f118e851f5ca68a3` |

`tstt-standard-healthcheck-library` define el tipo `health-check-response` y el resource type `check`. Los campos obligatorios son `timestamp`, `assetId`, `assetVersion`, `appName`, `runtime` y `environment`. Los campos opcionales son `status` (`Running`, `Down`, `Partial`) y `details`.

`tstt-standard-errors-library` define el tipo `Error`, el datatype `errorResponse` y el trait `errorHandler` para 400, 401, 404, 405, 406, 408, 415, 429, 500, 501 y 503. El zip incluye `datatypes/errorResponse.raml` y un archivo de ejemplo por cada estado.

`tstt-standard-security-library` define `clientIdEnforcementBasicAuth` (Basic Authentication, encabezado `Authorization`) y `clientIdEnforcement` (`x-client-id-enforcement`, encabezados `client_id` y `client_secret`). La API plantilla usa `clientIdEnforcement`.

## Archivos descargados

| Archivo | Tamaño | SHA-1 | SHA-256 |
|---|---|---|---|
| `tstt-template-api-1.0.0-raml.zip` | 14587 | `05652187A6EB7A2173E88899D7AB97F12903A06C` | `E77277F7FF01D12C95C67FF2505A37E3ED3F0891A8282BF37CAC2956F23B85A6` |
| `tstt-template-api-1.0.0-fat-oas.zip` | 2835 | `37BFE96619CF902C4FA27F3434A4779979146C90` | `91542D5E44B20BAB5A06AC8E778ABF8560533AAAA5EED16B66C2FFA7351E79F2` |
| `mule-plugin-tstt-template-api-1.0.0-mule-plugin.jar` | 6477 | `F99750C2AEBFEE76F47BDA8BEA5463309759DE26` | `E18ABB18F80122BDF264B120B9745F81A21965B0F03840098C4DD9BB2A024C67` |
| `tstt-standard-healthcheck-library-1.0.0-fat-raml-fragment.zip` | 1190 | `9372B3ED6609B740999B2C2114376CD29773401A` | `ABBCC749211B5C44DCF3F2092D6512AFFD73DB2D0F17199A43624C837EC62CA7` |
| `tstt-standard-errors-library-1.0.0-fat-raml-fragment.zip` | 6197 | `E40DEB9EEF79F8F1691E79CD4D7A7FC4F285ADDF` | `CEAF62A20725676C824169335A946C50E92BC068EE59291DB6FC8A56C7D0D866` |
| `tstt-standard-security-library-1.0.0-fat-raml-fragment.zip` | 999 | `9B39FABAA69F9CEC05C241BA7DE75CB691A9AC71` | `574447BE43467DF22E066D27E99B1E07FAF623016DEC0A39669E4AE699AAF781` |

El zip RAML es la especificación publicada original. Contiene `exchange.json`, `tstt-template-api.raml` y `exchange_modules/17cfa493-bcff-415a-9498-b34825cee8c1/` con las tres bibliotecas fragmento en `1.0.0`. El zip OAS es el fat OAS generado y contiene `exchange.json` y `api.json`. El jar es el conector Mule 4 generado.

El zip del fragmento healthcheck contiene `exchange.json` y `tstt-standard-healthcheck-library.raml`. El zip del fragmento errors contiene `exchange.json`, `tstt-standard-errors-library.raml`, el datatype de error y los ejemplos de error. El zip del fragmento security contiene `exchange.json` y `tstt-standard-security-library.raml`.

Las cuatro exportaciones CSV de engagement se conservan junto a esos archivos.
