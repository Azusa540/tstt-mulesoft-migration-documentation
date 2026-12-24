# Access Management

Reviewed in Access Management on 22 Dec 2026. Audit Logs are scoped to a business group. Both groups were exported.

The root organisation id, shown on the Ericsson Audit Logs URL, is `f944ce9c-dc41-445b-a40c-dba29b61dc68`. The TSTT business group id is `17cfa493-bcff-415a-9498-b34825cee8c1`.

The default time range on the page is 1 Hour, and that range showed `No data to show` for both groups. The export used Custom range `1/1/2021` to `12/22/2026`. Products, Object Types, Actions, Object, User, and Environment were left empty.

The original CSV files are in this folder. Keep them as downloaded. They contain user names and client IP addresses. Those values stay in the CSV files and are not copied into this note.

The Audit Log Retention Period on Access Management Settings was not opened.

## Exports

| Business group | File | Rows | First entry | Last entry | Failed rows |
|---|---|---|---|---|---|
| TSTT | `TSTT Access Management-Audit Logs.csv` | 789 | `2021-06-15T19:37:48.793Z` | `2026-12-22T21:51:15.891Z` | 43 |
| Ericsson | `Ericsson Access Management-Audit Logs.csv` | 1082 | `2023-08-24T15:35:20.146Z` | `2026-11-16T06:41:31.550Z` | 0 |

The TSTT page showed `1 - 50 of 789`, matching the CSV row count.

| File | Size | SHA-1 | SHA-256 |
|---|---|---|---|
| `TSTT Access Management-Audit Logs.csv` | 318811 | `DBCE6F0E1DDFC9D14DD76EA0B183DDB17E8EBA27` | `21913C606AE0C098D2D7B3D5847274A0E1AAFD2E6B7EA66E2F7ADF783DE48085` |
| `Ericsson Access Management-Audit Logs.csv` | 452199 | `7FF135EDAC87CB914BA4B1B46EF3ED1A23A67876` | `27E2EB209FE851B7E5AF044A79BFFDC4675071354671BAEFEC61CA0BC260B227` |

CSV columns are Time, Product, Types, Action, Objects, User, UserName, Parents, ClientId, ClientName, ClientIP, Failed, FailedCause, Environments, EnvironmentIds, and Payload.

## TSTT

Every TSTT row has an empty Environments value.

| Product | Rows |
|---|---|
| Access Management | 727 |
| API Designer xAPI | 30 |
| Exchange2 | 20 |
| Runtime Manager | 12 |

| Type | Rows |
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

| Product | Rows |
|---|---|
| Runtime Manager | 576 |
| Access Management | 253 |
| Exchange2 | 173 |
| APIs | 66 |
| API Designer xAPI | 14 |

| Environment | Rows |
|---|---|
| empty | 440 |
| UAT1 | 212 |
| UAT2 | 138 |
| SIT2 | 96 |
| PROD | 87 |
| SIT1 | 50 |
| PREPROD | 30 |
| DEV2 | 29 |

| Type | Rows |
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

The Ericsson Policy row is the UAT2 create of `rate-limiting-sla-based` version `1.2.9` on API instance `19018973`. That matches the UAT2 policy already recorded for `e-fusion-hcm-proxy-api`. The payload names header expressions `client_id` and `client_secret`. It does not contain a client secret value.
