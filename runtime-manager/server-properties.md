# Runtime Manager server Properties

Reviewed in Runtime Manager on 23 Dec 2026. The organisation switcher shows Ericsson. Each hybrid target was opened on Settings, then Properties. Hide values is checked on the captured pages.

This page is the console search for point 6. `mule.key` and `mule.env` are runtime wrapper properties. Solicitud point 6 asks to look in `$MULE_HOME/conf/wrapper.conf`, then in `$MULE_HOME/conf/`, then in Runtime Manager server-level properties. Mule server access was not provided, so `wrapper.conf` was not opened. The console search is recorded here.

The server inventory is `runtime-manager/servers.md`.

## Result

Custom Properties is empty on every opened target. The table shows only the unused add-row, with placeholders `Key` and `Value`. Discovered Properties is off: the page shows Property discovery and Enable Auto-Discovery. No discovered key is listed. `mule.key` and `mule.env` are absent from Runtime Manager server Properties.

`anypoint-cli-v4 runtime-mgr server describe` on the same targets returned identity fields only. Those payloads contain no properties, no `mule.key`, and no `mule.env`.

Enable Auto-Discovery was left unclicked. On a Running server the button is clickable. On a Disconnected target the button is greyed out.

UAT2 `tstt-portability-management-api` application `25857944` on `mule-enterprise-4.9` sets the application property `mule.env` to `uat2`. That key is on the application Properties tab. It is not a server Property. The application record is `apps/tstt-portability-management/tstt-portability-management.md`.

## Targets

| Environment | Target | Id | Status | Custom Properties | Discovered Properties |
|---|---|---|---|---|---|
| UAT1 | `mule-enterprise-4.4` | `31101442` | Running | empty, verified on 23-Dec-2026 | discovery off; Enable Auto-Discovery is clickable because the server is Running |
| UAT2 | `mule-enterprise-4.4` | `54626185` | Running | empty, verified on 23-Dec-2026 | discovery off; Enable Auto-Discovery is clickable |
| UAT2 | `mule-enterprise-4.9` | `52816192` | Disconnected | empty, verified on 23-Dec-2026 | discovery off; button greyed out |
| SIT1 | `mule-enterprise-4.4` | `31114394` | Disconnected | empty, verified on 23-Dec-2026 | discovery off; button greyed out |
| SIT2 | `mule-enterprise-4.4` | `31114420` | Disconnected | empty, verified on 23-Dec-2026 | discovery off; button greyed out |
| DEV2 | `mule-enterprise-4.4` | `31114431` | Disconnected | empty, verified on 23-Dec-2026 | discovery off; button greyed out |
| PREPROD | `mule-enterprise-4.4` | `31118117` | Disconnected | empty, verified on 23-Dec-2026 | discovery off; button greyed out |
| PROD | `mule-enterprise-4.4` server group | `31593521` | Disconnected | empty, verified on 23-Dec-2026 | discovery off; button greyed out |

PROD nodes `mule-enterprise-4.4-node1` (`31589891`) and `mule-enterprise-4.4-node2` (`31593367`) have Dashboard only. They have no Settings tab and no Properties page. The group Properties page is the PROD console record.

UAT1 Custom Properties was recaptured at 12:29 PM on 12/23/2026. The UAT1 Discovered Properties recapture at 12:36 PM still showed the loading spinner. UAT1 Discovered Properties is recorded as discovery off, with Enable Auto-Discovery clickable because the server is Running.

## `mule.key` and `mule.env`

| Key | Where it is defined | Console result on 23 Dec 2026 | Value |
|---|---|---|---|
| `mule.key` | Runtime wrapper, typically `$MULE_HOME/conf/wrapper.conf` | Absent from Runtime Manager server Properties on every opened target | value delivered separately |
| `mule.env` | Runtime wrapper, typically `$MULE_HOME/conf/wrapper.conf`. UAT2 application `25857944` also sets it as an application property | Absent from Runtime Manager server Properties on every opened target | YAML prefix of the environment being restored |

`mule.key` is needed by `e-amplia-adapter-api`, `e-fusion-hcm-proxy-api`, `e-fusion-inv-proxy-api`, `e-minerva-proxy-api`, and `e-sl-adapter-api`. `e-pplsoft-inv-proxy-api` and the three `tstt-*` applications do not use it.

The `wrapper.conf` line number, the decrypt check, and the key value stay open until the runtime file can be read. The value is delivered separately. It is not written in this note.
