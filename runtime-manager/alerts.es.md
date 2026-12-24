# Runtime Manager Alerts

Revisado en Runtime Manager el 23 de diciembre de 2026. El selector de organización muestra Ericsson. Alerts está acotado a un ambiente. La URL de la página es `https://anypoint.mulesoft.com/cloudhub/#/console/home/alerts`. Se abrió cada ambiente con el nombre del ambiente y la barra de URL visibles.

Esta página es la lista de alertas de Runtime Manager. Es distinta de las alertas de instancia de API Manager, y de la pestaña Alerts History de un servidor o de una aplicación.

`anypoint-cli-v4 runtime-mgr standalone-alert list` devolvió 403 Forbidden en `/hybrid/api/v1/alerts` para los siete ambientes. Las definiciones se leyeron en la página de la consola.

## Ambientes

| Ambiente | Id del ambiente | Texto de la página | Definiciones | Destinatarios |
|---|---|---|---|---|
| UAT1 | `3f22155a-5a6c-4856-98d1-b8bbf99dacfd` | You currently do not have any alerts. | ninguna | ninguno |
| UAT2 | `311f3126-ad0d-4ca4-9e22-ac9914ffb4d5` | You currently do not have any alerts. | ninguna | ninguno |
| SIT1 | `37f81027-d423-4ae2-9d0c-76235ac68897` | You currently do not have any alerts. | ninguna | ninguno |
| SIT2 | `b2414e99-bd02-47a2-b2e7-42dcca388d57` | You currently do not have any alerts. | ninguna | ninguno |
| DEV2 | `bce07643-9999-4a69-8553-2064cb7b08c4` | You currently do not have any alerts. | ninguna | ninguno |
| PREPROD | `b37e510c-a4a9-410b-a27d-a99ca7c550dc` | You currently do not have any alerts. | ninguna | ninguno |
| PROD | `c8235b1d-bdc1-40a0-af0e-c0c5b688cb78` | You currently do not have any alerts. | ninguna | ninguno |

Cada página también mostró **Create your first alert**. No hay nombre de alerta, condición, severidad ni destinatario configurado en ninguno de los siete ambientes.
