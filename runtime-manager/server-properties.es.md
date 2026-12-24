# Properties de servidor de Runtime Manager

Revisado en Runtime Manager el 23 de diciembre de 2026. El selector de organización muestra Ericsson. Se abrió Settings y después Properties en cada target híbrido. Hide values está marcado en las páginas capturadas.

Esta página es la búsqueda en consola del punto 6. `mule.key` y `mule.env` son propiedades del wrapper del runtime. El punto 6 de la solicitud pide buscar en `$MULE_HOME/conf/wrapper.conf`, después en `$MULE_HOME/conf/` y después en las propiedades de nivel servidor de Runtime Manager. No se entregó acceso a los servidores Mule, así que `wrapper.conf` no se abrió. La búsqueda en consola queda registrada aquí.

El inventario de servidores es `runtime-manager/servers.es.md`.

## Resultado

Custom Properties está vacía en cada target abierto. La tabla muestra solo la fila vacía para agregar, con los textos de ayuda `Key` y `Value`. Discovered Properties está apagada: la página muestra Property discovery y Enable Auto-Discovery. No hay ninguna clave descubierta. `mule.key` y `mule.env` no están en las Properties de servidor de Runtime Manager.

`anypoint-cli-v4 runtime-mgr server describe` en los mismos targets devolvió solo campos de identidad. Esas respuestas no contienen propiedades, ni `mule.key`, ni `mule.env`.

Enable Auto-Discovery se dejó sin pulsar. En un servidor Running el botón se puede pulsar. En un target Disconnected el botón está en gris.

La aplicación UAT2 `tstt-portability-management-api` `25857944` en `mule-enterprise-4.9` define la propiedad de aplicación `mule.env` en `uat2`. Esa clave está en la pestaña Properties de la aplicación. No es una Property de servidor. El registro de la aplicación es `apps/tstt-portability-management/tstt-portability-management.es.md`.

## Targets

| Ambiente | Target | Id | Estado | Custom Properties | Discovered Properties |
|---|---|---|---|---|---|
| UAT1 | `mule-enterprise-4.4` | `31101442` | Running | vacía, verificado el 23-dic-2026 | discovery off; Enable Auto-Discovery se puede pulsar porque el servidor está Running |
| UAT2 | `mule-enterprise-4.4` | `54626185` | Running | vacía, verificado el 23-dic-2026 | discovery off; Enable Auto-Discovery se puede pulsar |
| UAT2 | `mule-enterprise-4.9` | `52816192` | Disconnected | vacía, verificado el 23-dic-2026 | discovery off; botón en gris |
| SIT1 | `mule-enterprise-4.4` | `31114394` | Disconnected | vacía, verificado el 23-dic-2026 | discovery off; botón en gris |
| SIT2 | `mule-enterprise-4.4` | `31114420` | Disconnected | vacía, verificado el 23-dic-2026 | discovery off; botón en gris |
| DEV2 | `mule-enterprise-4.4` | `31114431` | Disconnected | vacía, verificado el 23-dic-2026 | discovery off; botón en gris |
| PREPROD | `mule-enterprise-4.4` | `31118117` | Disconnected | vacía, verificado el 23-dic-2026 | discovery off; botón en gris |
| PROD | grupo de servidores `mule-enterprise-4.4` | `31593521` | Disconnected | vacía, verificado el 23-dic-2026 | discovery off; botón en gris |

Los nodos de PROD `mule-enterprise-4.4-node1` (`31589891`) y `mule-enterprise-4.4-node2` (`31593367`) tienen solo Dashboard. No tienen pestaña Settings ni página Properties. La página Properties del grupo es el registro de consola de PROD.

Custom Properties de UAT1 se recapturó a las 12:29 PM del 12/23/2026. La recaptura de Discovered Properties de UAT1 a las 12:36 PM todavía mostraba el indicador de carga. Discovered Properties de UAT1 queda registrada como discovery off, con Enable Auto-Discovery pulsable porque el servidor está Running.

## `mule.key` y `mule.env`

| Clave | Dónde está definida | Resultado de consola el 23 de diciembre de 2026 | Valor |
|---|---|---|---|
| `mule.key` | Wrapper del runtime, normalmente `$MULE_HOME/conf/wrapper.conf` | Ausente de las Properties de servidor de Runtime Manager en cada target abierto | valor entregado aparte |
| `mule.env` | Wrapper del runtime, normalmente `$MULE_HOME/conf/wrapper.conf`. La aplicación UAT2 `25857944` también la define como propiedad de aplicación | Ausente de las Properties de servidor de Runtime Manager en cada target abierto | Prefijo YAML del ambiente que se restaura |

`mule.key` la necesitan `e-amplia-adapter-api`, `e-fusion-hcm-proxy-api`, `e-fusion-inv-proxy-api`, `e-minerva-proxy-api` y `e-sl-adapter-api`. `e-pplsoft-inv-proxy-api` y las tres aplicaciones `tstt-*` no la usan.

El número de línea de `wrapper.conf`, la prueba de descifrado y el valor de la clave siguen abiertos hasta que se pueda leer el archivo del runtime. El valor se entrega aparte. No está escrito en esta nota.
