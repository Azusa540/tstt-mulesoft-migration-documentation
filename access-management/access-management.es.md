# Access Management

Revisado en Access Management el 22 de diciembre de 2026. Audit Logs está acotado a un business group. Se exportaron los dos grupos.

El id de la organización raíz, que aparece en la URL de Audit Logs de Ericsson, es `f944ce9c-dc41-445b-a40c-dba29b61dc68`. El id del business group TSTT es `17cfa493-bcff-415a-9498-b34825cee8c1`.

El rango de tiempo por defecto de la página es 1 Hour, y ese rango mostró `No data to show` en los dos grupos. La exportación usó el rango Custom `1/1/2021` a `12/22/2026`. Products, Object Types, Actions, Object, User y Environment se dejaron vacíos.

Los CSV originales están en esta carpeta. Consérvelos tal como se descargaron. Contienen nombres de usuario y direcciones IP de cliente. Esos valores se quedan en los CSV y no se copian en esta nota.

No se abrió Audit Log Retention Period en Settings de Access Management.

## Exportaciones

| Business group | Archivo | Filas | Primera entrada | Última entrada | Filas Failed |
|---|---|---|---|---|---|
| TSTT | `TSTT Access Management-Audit Logs.csv` | 789 | `2021-06-15T19:37:48.793Z` | `2026-12-22T21:51:15.891Z` | 43 |
| Ericsson | `Ericsson Access Management-Audit Logs.csv` | 1082 | `2023-08-24T15:35:20.146Z` | `2026-11-16T06:41:31.550Z` | 0 |

La página de TSTT mostró `1 - 50 of 789`, igual al conteo de filas del CSV.

| Archivo | Tamaño | SHA-1 | SHA-256 |
|---|---|---|---|
| `TSTT Access Management-Audit Logs.csv` | 318811 | `DBCE6F0E1DDFC9D14DD76EA0B183DDB17E8EBA27` | `21913C606AE0C098D2D7B3D5847274A0E1AAFD2E6B7EA66E2F7ADF783DE48085` |
| `Ericsson Access Management-Audit Logs.csv` | 452199 | `7FF135EDAC87CB914BA4B1B46EF3ED1A23A67876` | `27E2EB209FE851B7E5AF044A79BFFDC4675071354671BAEFEC61CA0BC260B227` |

Las columnas del CSV son Time, Product, Types, Action, Objects, User, UserName, Parents, ClientId, ClientName, ClientIP, Failed, FailedCause, Environments, EnvironmentIds y Payload.

## TSTT

Todas las filas de TSTT tienen Environments vacío.

| Producto | Filas |
|---|---|
| Access Management | 727 |
| API Designer xAPI | 30 |
| Exchange2 | 20 |
| Runtime Manager | 12 |

| Tipo | Filas |
|---|---|
| User | 584 |
| External Authorization | 35 |
| Role\|User | 32 |
| Entitlement | 31 |
| Environment | 27 |
| Projects | 21 |
| Invite | 15 |
| asset-file | 13 |
| Verification code | 13 |
| asset | 6 |
| Branch | 5 |
| File | 4 |
| Team | 1 |
| public-portal | 1 |
| Organization\|Organization | 1 |

## Ericsson

| Producto | Filas |
|---|---|
| Runtime Manager | 576 |
| Access Management | 253 |
| Exchange2 | 173 |
| APIs | 66 |
| API Designer xAPI | 14 |

| Ambiente | Filas |
|---|---|
| vacío | 440 |
| UAT1 | 212 |
| UAT2 | 138 |
| SIT2 | 96 |
| PROD | 87 |
| SIT1 | 50 |
| PREPROD | 30 |
| DEV2 | 29 |

| Tipo | Filas |
|---|---|
| Application | 544 |
| Environment\|User | 160 |
| asset | 119 |
| api (in environment) | 59 |
| Role\|User | 46 |
| asset-portal-page | 34 |
| Server | 21 |
| Entitlement | 17 |
| asset-portal | 17 |
| Environment | 15 |
| Projects | 10 |
| Flow | 10 |
| User | 10 |
| API | 6 |
| Client | 3 |
| File | 3 |
| asset-tags | 3 |
| Invite | 1 |
| Organization\|Organization | 1 |
| Policy | 1 |
| Server Group | 1 |
| Branch | 1 |

La fila Policy de Ericsson es la creación en UAT2 de `rate-limiting-sla-based` versión `1.2.9` en la instancia de API `19018973`. Eso coincide con la política de UAT2 ya registrada para `e-fusion-hcm-proxy-api`. El payload nombra las expresiones de encabezado `client_id` y `client_secret`. No contiene un valor de client secret.
