# Runtime Manager Alerts

Reviewed in Runtime Manager on 23 Dec 2026. The organisation switcher shows Ericsson. Alerts is scoped to an environment. The page URL is `https://anypoint.mulesoft.com/cloudhub/#/console/home/alerts`. Each environment was opened with the environment name and the URL bar visible.

This page is the Runtime Manager alert list. It is separate from API Manager instance alerts, and from the Alerts History tab on a server or an application.

`anypoint-cli-v4 runtime-mgr standalone-alert list` returned 403 Forbidden on `/hybrid/api/v1/alerts` for all seven environments. The definitions were read on the console page.

## Environments

| Environment | Environment id | Page text | Definitions | Recipients |
|---|---|---|---|---|
| UAT1 | `3f22155a-5a6c-4856-98d1-b8bbf99dacfd` | You currently do not have any alerts. | none | none |
| UAT2 | `311f3126-ad0d-4ca4-9e22-ac9914ffb4d5` | You currently do not have any alerts. | none | none |
| SIT1 | `37f81027-d423-4ae2-9d0c-76235ac68897` | You currently do not have any alerts. | none | none |
| SIT2 | `b2414e99-bd02-47a2-b2e7-42dcca388d57` | You currently do not have any alerts. | none | none |
| DEV2 | `bce07643-9999-4a69-8553-2064cb7b08c4` | You currently do not have any alerts. | none | none |
| PREPROD | `b37e510c-a4a9-410b-a27d-a99ca7c550dc` | You currently do not have any alerts. | none | none |
| PROD | `c8235b1d-bdc1-40a0-af0e-c0c5b688cb78` | You currently do not have any alerts. | none | none |

Each page also showed **Create your first alert**. No alert name, condition, severity, or recipient is configured in any of the seven environments.
