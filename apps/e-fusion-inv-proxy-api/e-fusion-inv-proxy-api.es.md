# e-fusion-inv-proxy-api

| Campo | Valor |
|---|---|
| Aplicación | e-fusion-inv-proxy-api |
| Rol | Consulta de disponibilidad en JSON delante de Oracle Integration `AVAILONHAND_SINGLEBU` |
| Runtime de Mule | 4.4 |
| Versión de la aplicación | 1.0.0 |
| Descripción | Aplicación Mule con un flow, `tstt-resourcemanagmentadapterFlow`. El llamador envía JSON a `/TSTT/resource/resourceAvailability/get`. El flow convierte ese JSON en la operación SOAP `QueryOnHandSingleBUService` y devuelve JSON. Registra ese listener en API Manager mediante API Autodiscovery. Conkord la documenta como parte de la copia de MuleSoft que permite restaurar la capa de integración. |

## Qué hace

La aplicación tiene una llamada de entrada y una llamada de backend.

El llamador envía el JSON `availabilityCheck_request` a `/TSTT/resource/resourceAvailability/get`. El flow mapea ese cuerpo a `QueryOnHandSingleBURequest`, llama a Oracle Integration Cloud y mapea `QueryOnHandSingleBUResponse` de vuelta al JSON `availabilityCheck_response`.

El puerto del listener es 8515 en todos los archivos de ambiente. La ruta es `/TSTT/resource/resourceAvailability/get` en todos. El método HTTP no está en el YAML. `main.xml` define `allowedMethods="POST"` en el listener. No hay RAML, ni OpenAPI, ni carpeta `api/`. No hay router APIkit. El contrato es esa ruta, los tres archivos DataWeave y el WSDL de salida `oracleFusion.wsdl`.

`oracleFusion.wsdl` es el contrato que Mule consume. No es un servicio que esta aplicación publique. El servicio del WSDL es `QueryOnHandSingleBU`. El puerto es `QueryOnHandSingleBUServicePort_EricssonOnHand_REQUEST_pt`. La operación es `QueryOnHandSingleBUService`, y el SOAP action es la misma cadena. La ruta de integración en todos los archivos de ambiente es `AVAILONHAND_SINGLEBU` versión `1.0`. El nombre del flow `tstt-resourcemanagmentadapterFlow` es el nombre que está en el XML. La dirección dentro del WSDL es la URL de integración de producción. En runtime `fusion.path` la reemplaza.

El JSON del llamador usa `CPE` para el equipo de la orden: un tipo y una cantidad. Los nombres de elementos SOAP (`T_RESERVE_REQ`, `T_ACTION_FLAG`, `T_CPE_TYPE`) son el esquema de Oracle Integration `http://xmlns.oracle.com/tstt/schema/QueryOnHandSingleBU`.

Las propiedades del listener están bajo `mule` y `availability`. Las del cliente Oracle están bajo `fusion`.

## Operación

El timeout del listener y de la llamada SOAP es de 30 segundos. La llamada SOAP no está envuelta en `until-successful`. Cada request de entrada hace un consume.

| Flow | Puerto | Ruta | Payload del llamador | Backend |
|---|---|---|---|---|
| `tstt-resourcemanagmentadapterFlow` | 8515 | `/TSTT/resource/resourceAvailability/get` | JSON `availabilityCheck_request` | SOAP `QueryOnHandSingleBUService` |

El host del listener de cada ambiente está en la tabla de hosts. `global.xml` es configuración de conectores. No es un punto de entrada.

### Disponibilidad de recurso

Consulta de existencias para una business unit, respondida por Oracle Integration `AVAILONHAND_SINGLEBU`.

Ejemplo, con el host listener de UAT1: `http://maumuladm1.corp.tstt.local:8515/TSTT/resource/resourceAvailability/get`. El mismo puerto y la misma ruta valen en todos los ambientes. Sustituir el host del listener con la tabla de hosts. Prod y preprod escuchan en todas las interfaces.

`json-to-xml.dwl` lee este JSON:

| Campo JSON | Elemento SOAP | XSD |
|---|---|---|
| `availabilityCheck_request.customerOrder.businessUnit` | `BUSINESS_UNIT` | String obligatorio |
| `availabilityCheck_request.actionId` | `T_ACTION_FLAG` | String obligatorio |
| `availabilityCheck_request.customerOrder.orderId` | `ORDER_NO` | String opcional |
| `availabilityCheck_request.customerOrder.CPE.typeCPE` | `T_CPE_TYPE` | String opcional |
| `availabilityCheck_request.customerOrder.CPE.quantityCPE` | `T_CPE_TYPE_QTY` | String opcional |

El cuerpo SOAP es `QueryOnHandSingleBURequest` / `T_RESERVE_REQ`. Un campo JSON ausente se escribe como elemento nulo. La transformación no comprueba que `businessUnit` o `actionId` estén presentes.

El Web Service Consumer usa `Web_Service_Consumer_Config`. Esa config carga `oracleFusion.wsdl`, servicio `QueryOnHandSingleBU`, puerto `QueryOnHandSingleBUServicePort_EricssonOnHand_REQUEST_pt` y dirección `${secure::fusion.path}`. La llamada se firma con un username token de WS-Security. El usuario es `INTEGRATION_USER`. La contraseña es la propiedad Blowfish `fusion.password`. `addCreated` y `addNonce` están en true. La política del WSDL admite un JWT HTTP o un username token. Este flow envía el username token. El consumidor no define un trust store propio, así que el certificado de Oracle se comprueba con el trust store del runtime.

`xml-to-json.dwl` corre cuando la llamada SOAP vuelve sin fault. Siempre escribe `isSuccess` como `Y`. No lee `T_SUCCESS_FLAG`.

| Campo JSON | Elemento SOAP |
|---|---|
| `availabilityCheck_response.errorHanlder.isSuccess` | El literal `Y` |
| `availabilityCheck_response.customerOrder.orderId` | `ORDER_NO` |
| `availabilityCheck_response.customerOrder.orderDescription` | `DESCR2000` |

`errorHanlder` está escrito así en el mapeo. Esa ortografía es el contrato. `DESCR2000` es el campo de descripción del esquema de Oracle.

Una respuesta se ve así:

```json
{
  "availabilityCheck_response": {
    "errorHanlder": { "isSuccess": "Y" },
    "customerOrder": {
      "orderId": "<ORDER_NO>",
      "orderDescription": "<DESCR2000>"
    }
  }
}
```

La respuesta de éxito del listener no define un status code. El estado HTTP es 200.

El error handler del flow solo atrapa `WSC:SOAP_FAULT`. `error-response.dwl` lee `error.exception.cause.detail` como XML y copia `errorMessage`. No copia `errorcode`. El handler es `on-error-propagate`, así que el error sigue después de la transformación. La respuesta de error del listener escribe ese payload como JSON y no define un status code. El estado HTTP de ese camino es 500.

| Campo JSON | Valor |
|---|---|
| `availabilityCheck_response.errorHanlder.isSuccess` | `N` |
| `availabilityCheck_response.errorHanlder.messageDescription` | `errorMessage` del detail del SOAP fault |

Una respuesta de fault no trae `customerOrder`. Si `detail` no tiene la forma XML que lee `error-response.dwl`, esa transformación falla y el llamador no recibe este JSON.

Cualquier otro error, incluido un timeout o un fallo de conexión, queda fuera de ese handler. `error-response.dwl` no corre. La respuesta de error del listener igual escribe el payload actual como JSON.

El flow registra en DEBUG el JSON de entrada, el request SOAP, la respuesta SOAP y el JSON devuelto al llamador. El handler del SOAP fault registra su payload en DEBUG. `log4j2.xml` deja `org.mule.runtime.core.internal.processor.LoggerMessageProcessor` en INFO. UAT1 y PROD suben ese logger a DEBUG, así que esas líneas se escriben ahí. La aplicación no tiene scheduler.

## Configuración

`global.xml` guarda las configs de los conectores. El flow de `main.xml` no repite el host, la URL de Oracle ni la contraseña. Apunta a esas configs con `config-ref`. `Secure_Properties_Config` carga `config/${mule.env}-config.yaml` y lo descifra con `${mule.key}` (Blowfish). Una propiedad escrita como `${secure::...}` se lee de ese archivo después del descifrado. Los archivos de la aplicación son `local`, `dev2`, `sit1`, `sit2`, `uat1`, `uat2`, `preprod` y `prod`. `mule.env` y `mule.key` no están dentro de la aplicación. Se definen en el runtime.

| Config en `global.xml` | Qué es | Dónde la usa `main.xml` |
|---|---|---|
| `HTTP_Listener_config` | Conexión HTTP de entrada: host, puerto, read timeout | `config-ref` del listener |
| `Web_Service_Consumer_Config` | Conexión SOAP de salida: WSDL, servicio, puerto, dirección, timeout, username token | `config-ref` de `wsc:consume` |
| `Secure_Properties_Config` | Qué archivo YAML cargar, y la clave Blowfish | Cada valor `${secure::...}` |
| API Autodiscovery | Registra el flow en API Manager | `flowRef="tstt-resourcemanagmentadapterFlow"` |

### HTTP_Listener_config

Es el socket al que se conecta el llamador. La ruta y el método POST no forman parte de ella. La ruta es `${secure::availability.path}` en el elemento listener, y `allowedMethods="POST"` está escrito en ese mismo elemento.

| Ajuste | Propiedad | Valor en UAT1 |
|---|---|---|
| Host | `secure::mule.host` | `maumuladm1.corp.tstt.local` |
| Puerto | `secure::mule.port` | `8515` |
| Read timeout | `secure::tstt.esb.timeout` | `30000` ms |

`0.0.0.0` significa todas las interfaces de ese runtime. El listener no tiene contexto TLS ni autenticación propia. Las políticas de API Manager, si las hay, se enganchan por Autodiscovery.

### Web_Service_Consumer_Config

Es el cliente de Oracle Integration. `wsc:consume` solo nombra la operación `QueryOnHandSingleBUService`. La conexión de abajo la comparte esa llamada.

| Ajuste | Dónde se define | Valor |
|---|---|---|
| WSDL | `wsdlLocation` | `oracleFusion.wsdl` |
| Servicio | `service` | `QueryOnHandSingleBU` |
| Puerto | `port` | `QueryOnHandSingleBUServicePort_EricssonOnHand_REQUEST_pt` |
| Dirección | `secure::fusion.path` | La URL de `AVAILONHAND_SINGLEBU` de ese ambiente. Reemplaza la dirección de dentro del WSDL. |
| Timeout | `secure::fusion.timeout` | `30000` ms |
| Usuario | `secure::fusion.username` | `INTEGRATION_USER` |
| Contraseña | `secure::fusion.password` | Texto cifrado Blowfish del YAML |

La contraseña se lee con `Mule::p('secure::fusion.password')` para que el valor descifrado salga por la red. El username token define `addCreated="true"` y `addNonce="true"`. El actor es `http://schemas.xmlsoap.org/soap/actor/next`. El consumidor no define un trust store propio, así que el certificado de Oracle se comprueba con el trust store del runtime.

### Hosts por ambiente

El listener se enlaza a `mule.host` y `mule.port`. `0.0.0.0` significa todas las interfaces de ese runtime. Esta aplicación no publica un hostname aparte. La URL del llamador es el host que puede alcanzar esa dirección de enlace.

| Ambiente | Host listener | Puerto |
|---|---|---|
| uat1 | `maumuladm1.corp.tstt.local` | 8515 |
| uat2 | `maumuladm2.corp.tstt.local` | 8515 |
| sit1 | `maumultst1.corp.tstt.local` | 8515 |
| sit2 | `maumults2app.corp.tstt.local` | 8515 |
| dev2 | `MUL-NDEV-APP` | 8515 |
| preprod | `0.0.0.0` | 8515 |
| prod | `0.0.0.0` | 8515 |
| local | `localhost` | 8515 |

Una URL de llamador es `http://{host listener}:{puerto}/TSTT/resource/resourceAvailability/get`.

UAT1, desde `uat1-config.yaml`: `http://maumuladm1.corp.tstt.local:8515/TSTT/resource/resourceAvailability/get`.

Prod escucha en todas las interfaces en el puerto 8515. El YAML no nombra un host de balanceador.

`dev2` define el host listener como `MUL-NDEV-APP`, un nombre de equipo y no un nombre `corp.tstt.local`. La misma cadena es el host listener de dev2 en las otras aplicaciones de UAT1. El listener HTTP se enlaza a ese nombre, así que el runtime de dev2 tiene que resolverlo a una de sus propias direcciones.

Preprod escucha en todas las interfaces.

### Backend

El usuario es `INTEGRATION_USER` en todos los archivos de ambiente. La ruta es el endpoint SOAP de Oracle Integration para `AVAILONHAND_SINGLEBU` versión `1.0`. El timeout es `30000` ms en `fusion.timeout` y en `tstt.esb.timeout`.

| Ambientes | URL de Oracle Integration |
|---|---|
| uat1, uat2, sit1, sit2, dev2, preprod | `https://uat-tstt-tsttcloud.integration.ocp.oraclecloud.com/ic/ws/integration/v1/flows/soap/AVAILONHAND_SINGLEBU/1.0/` |
| prod, local | `https://prod-tstt-tsttcloud.integration.ocp.oraclecloud.com/ic/ws/integration/v1/flows/soap/AVAILONHAND_SINGLEBU/1.0/` |

`local-config.yaml` llama a la integración de producción. No llama a la de UAT.

La contraseña cifrada es `![fhVpzxwVz7E8uVGf9mte2A==]` en uat1, uat2, sit1, sit2, dev2, preprod y local. Prod es `![zfxCQUN48YTPztjqKGG0tg==]`. Local usa el texto cifrado de no producción y la URL de producción.

Las propiedades de Runtime Manager reemplazan esos archivos donde están definidas. UAT1 y SIT1 definen `secure::fusion.path` con la URL de producción, así que esas dos copias en ejecución llaman a `prod-tstt-tsttcloud` aunque sus YAML nombran `uat-tstt-tsttcloud`. Los reemplazos en ejecución están en la sección de despliegues.

### API Manager

`global.xml` registra `tstt-resourcemanagmentadapterFlow` con API Autodiscovery, `ignoreBasePath="true"`. El id es `secure::api.id` y cambia por ambiente. `local` usa el id de UAT1.

Revisado en API Manager el 22 de diciembre de 2026. Organización `f944ce9c-dc41-445b-a40c-dba29b61dc68`. La lista de cada ambiente muestra esta API con Runtime Mule 4, versión v1, tipo de endpoint Http y Client Applications 0. Error Rate y Total Requests muestran No data. En la lista de SIT1 esas dos celdas se ven en blanco.

Cada resumen abierto muestra Type HTTP, Asset Version 2.0.0 (Latest), Implementation URI N/A, API Label `-`, API Version v1, API Status Unregistered, Consumer Endpoint N/A y Mule Version 4.4.0. El aviso dice que la API todavía tiene que conectarse a la aplicación Mule con Autodiscovery. Key Metrics solo ofrece un enlace a la experiencia enhanced. No se abrieron las páginas Settings.

| Ambiente | Instancia | Creada | Políticas | SLA tiers | Contratos | Alertas |
|---|---|---|---|---|---|---|
| UAT1 | `19002170` | 09-28-2023 09:58 | ninguna | ninguno | la página seguía cargando | ninguna |
| UAT2 | `19018976` | 10-05-2023 12:20 | ninguna | ninguno | ninguno | ninguna |
| SIT1 | `19018987` | 10-05-2023 12:21 | ninguna | ninguno | ninguno | ninguna |
| SIT2 | `19019032` | 10-08-2023 12:32 | ninguna | ninguno | ninguno | ninguna |
| DEV2 | `19018965` | 10-05-2023 12:18 | ninguna | ninguno | ninguno | ninguna |
| PREPROD | `19019038` | 10-05-2023 12:33 | ninguna | ninguno | ninguno | ninguna |
| PROD | `19004929` | 09-29-2023 10:03 | ninguna | ninguno | ninguno | ninguna |

La página de contratos de la instancia de UAT1 `19002170` seguía cargando cuando se capturó. El encabezado muestra `Api instance contracts` sin conteo y `Group contracts (0)`. La tabla son filas esqueleto y el paginador muestra `Loading...`. Los contratos de esa instancia no se registran como ninguno. La lista de UAT1 sigue mostrando Client Applications 0.

Las demás páginas de contratos muestran `Api instance contracts (0)` y `Group contracts (0)`, con `There are no contracts for this instance`. No se registra nombre ni dueño de aplicación cliente porque no hay contrato listado. Las páginas de políticas no muestran políticas automatizadas ni políticas de instancia. Las páginas de SLA muestran `There are no SLA tiers for this instance`. Las páginas de alertas muestran `No alerts available for this instance`.

No se capturó Analytics de los últimos 90 días. El resumen clásico y las listas de instancias no muestran conteos de peticiones. Runtime Manager PROD está Disconnected, así que `No data` en la lista de PROD no prueba que no haya tráfico.

### Exchange

Revisado en Exchange el 22 de diciembre de 2026. Esta aplicación es el asset HTTP API `e-fusion-inv-proxy-api` en el business group Ericsson (`f944ce9c-dc41-445b-a40c-dba29b61dc68`). La versión del asset `2.0.0` está Stable y Not Validated. La versión de API es `v1 Private`. La publicó Christian Harris. La documentación de Home está vacía. El menú de tres puntos muestra Search for content y Delete versions. Download no aparece, y el asset no guarda un archivo RAML, OAS ni WSDL. Manage versions lista un solo patch, `2.0.0` Stable, con las siete instancias de API Manager de la tabla de arriba. El registro de Exchange de la organización es `exchange/exchange.es.md`.

### Access Management

Revisado en Access Management el 22 de diciembre de 2026. Se exportaron Audit Logs de los business groups TSTT y Ericsson. El registro de la organización es `access-management/access-management.es.md`.

### Runtime Manager Servers

Revisado en Runtime Manager Servers el 22 de diciembre de 2026. El registro de la organización es `runtime-manager/servers.es.md`. Esta aplicación está en `mule-enterprise-4.4` en UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD y el grupo de servidores de PROD. No está en UAT2 `mule-enterprise-4.9`.

### Runtime Manager Alerts

Revisado en Runtime Manager Alerts el 23 de diciembre de 2026. El registro de la organización es `runtime-manager/alerts.es.md`. UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD y PROD muestran cada uno `You currently do not have any alerts.` No hay definición de alerta ni destinatario. Esta lista es distinta de las alertas de instancia de API Manager de la tabla de arriba, y de la pestaña Alerts History de la aplicación.

### Properties de servidor de Runtime Manager

Revisado en las Properties de servidor de Runtime Manager el 23 de diciembre de 2026. El registro de la organización es `runtime-manager/server-properties.es.md`. Custom Properties está vacía en cada target abierto. Discovered Properties está apagada. `mule.key` y `mule.env` no están en esas páginas. El valor de `mule.key` se entrega aparte.

### Tráfico del dashboard de Runtime Manager

Revisado en los dashboards de Runtime Manager el 23 de diciembre de 2026. El registro de la organización es `runtime-manager/dashboard-traffic.es.md`. Las filas capturadas de UAT2 para esta aplicación mostraron Started y 0 / 0 / 0 en 3 Hours, 24 Hours y 7 Days. Las filas capturadas de SIT2 y PREPROD mostraron Unknown y 0 / 0 / 0 en los cuatro rangos. Las filas de nodo de PROD que se capturaron mostraron Unknown y 0 / 0 / 0. Esos ceros de un target Disconnected son respaldo para el punto 7. No prueban que el nodo no recibió requests.

## Despliegues

Revisado en Runtime Manager el 11 de diciembre de 2026. No existe un ambiente `local`. Todas las copias abiertas son el mismo archivo: SHA-1 `4c86d65cac9e306fca944ba620768f980eaa19de`. Runtime Manager lo nombra `e-fusion-inv-proxy-api.jar`. El archivo de esta carpeta es `app_17285022_artifact.zip`, y ese SHA-1 se comprobó contra él. Runtime 4.4.0-20230724, agente 2.5.3, Java 11. El pom se compiló para 4.4.0-20230320. `log4j2.xml` escribe `$MULE_HOME/logs/e-fusion-inv-proxy-api.log` a 10 MB, 10 archivos. `exchange-docs/home.md` está vacío.

`Unknown` en la página Servers del 22 de diciembre de 2026 significa que el target estaba Disconnected. La columna Estado de la app es el último estado que Runtime Manager informó para ese despliegue. DEV2 informó por última vez Started, y su estado deseado es `UPDATED`.

| Ambiente | Id de aplicación | Target | Estado del target | Estado de la app | Última actualización | Host listener del YAML |
|---|---|---|---|---|---|---|
| UAT1 | 17285022 | `mule-enterprise-4.4`, Gateway | Running | Started | 2024-03-13 | `maumuladm1.corp.tstt.local` |
| UAT2 | 26931325 | `mule-enterprise-4.4`, Mule | Running | Started | 2026-01-09 | `maumuladm2.corp.tstt.local` |
| DEV2 | 17647004 | `mule-enterprise-4.4`, Gateway | Disconnected | Started | 2024-10-02 | `MUL-NDEV-APP` |
| SIT1 | 17647536 | `mule-enterprise-4.4`, Mule | Disconnected | Started | 2024-04-24 | `maumultst1.corp.tstt.local` |
| SIT2 | 17647350 | `mule-enterprise-4.4`, Mule | Disconnected | Started | 2025-04-02 | `maumults2app.corp.tstt.local` |
| PREPROD | 17647246 | `mule-enterprise-4.4`, Gateway | Disconnected | Started | 2023-10-06 | `0.0.0.0` |
| PROD | 17555966 | `mule-enterprise-4.4`, grupo de servidores | Disconnected | Started | 2024-04-25 | `0.0.0.0` |

El uptime de UAT1 mostrado el 11 de diciembre de 2026 era de 2 años, 7 meses y 17 días. La página de flows de UAT1 lista `tstt-resourcemanagmentadapterFlow` como Started y no administrado.

UAT2 también tiene un servidor desconectado `mule-enterprise-4.9` (Java 17). Esta aplicación no está desplegada ahí.

PROD es un grupo de servidores de dos nodos, `mule-enterprise-4.4-node1` y `mule-enterprise-4.4-node2`. El 22 de diciembre de 2026 los dos nodos estaban Disconnected. Esta aplicación informó por última vez Started en los dos nodos.

Revisado en Runtime Manager PROD el 23 de diciembre de 2026. El registro de la organización es `runtime-manager/prod-console.es.md`. La página Applications y los dashboards de los dos nodos mostraron esta aplicación como `Unknown`. Date Modified era 2023-10-09 06:22:22. Las filas de nodo capturadas mostraron Mule Messages, Errors y Response Time en 0. Una captura posterior del dashboard del grupo mostró `No data to show`. Esa vista de consola es respaldo para la revisión de tráfico del punto 7 en los nodos.

El detalle de servidor de cada ambiente está en `runtime-manager/servers.es.md`.

Las propiedades de Runtime Manager reemplazan el YAML. Una propiedad definida aquí es la que usa la aplicación en ejecución para esa clave.

| Ambiente | `secure::fusion.path` | `secure::fusion.password` |
|---|---|---|
| UAT1 | URL de producción. Reemplaza la URL de UAT de `uat1-config.yaml`. | Valor en claro. No es el texto cifrado Blowfish del YAML. |
| SIT1 | La misma URL de producción. Reemplaza la URL de UAT de `sit1-config.yaml`. | El mismo valor en claro que UAT1. |
| SIT2 | Definida. El valor no se abrió. | El mismo valor en claro que UAT1. Valor entregado por separado. |
| PROD | No está definida. Se usa la URL del YAML de prod. | El mismo valor en claro que UAT1. No es el texto cifrado de prod `![zfxCQUN48YTPztjqKGG0tg==]`. |
| UAT2 | No está definida. | No está definida. |
| DEV2 | No está definida. | No está definida. |
| PREPROD | No está definida. | No está definida. |

SIT2 también define `secure::availability.path` en `/TSTT/resource/resourceAvailability/get`, `secure::mule.port` en `8515`, `secure::mule.host` en `10.85.13.18` y `secure::fusion.user` en `INTEGRATION_USER`. El listener lee `secure::mule.host`, así que SIT2 se enlaza a `10.85.13.18`. El flow lee `secure::fusion.username`, así que `secure::fusion.user` no reemplaza el usuario del YAML. Los dos valores son `INTEGRATION_USER`.

La URL de producción que envían esas propiedades es:

`https://prod-tstt-tsttcloud.integration.ocp.oraclecloud.com/ic/ws/integration/v1/flows/soap/AVAILONHAND_SINGLEBU/1.0/`

La contraseña en claro es la misma en UAT1, SIT1, SIT2 y PROD. No se copia en esta nota. Las propiedades de aplicación estaban vacías en DEV2.

Revisado en Runtime Manager Settings el 23 de diciembre de 2026. Flow Monitoring está Disabled en UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD y PROD, con el texto `Do not store any metadata.` Alerts History en cada despliegue muestra `There are no related alerts triggered.` El Logging de UAT1 y PROD agrega DEBUG para `org.mule.runtime.core.internal.processor.LoggerMessageProcessor`, `org.mule.service.http` y `org.mule.extension.http`. Cada fila de Logging guardada tiene un botón de cierre. UAT2, DEV2, SIT1, SIT2 y PREPROD no tienen categorías de Logging adicionales. La pestaña Logging sigue mostrando la fila vacía para agregar una categoría, con nivel INFO y el texto de ayuda `package.name`. Una restauración de UAT1 o de PROD tiene que definir esas tres categorías DEBUG.

## Restaurar esta aplicación

No hay scheduler, ni object store, ni keystore. El contrato JSON son los tres archivos DataWeave. UAT1 y SIT1 no ejecutan la URL de Oracle de su YAML. Los dos definen `secure::fusion.path` con la integración de producción. UAT1, SIT1, SIT2 y PROD también definen `secure::fusion.password` con un mismo valor en claro.

1. Instalar Mule EE 4.4.0-20230724 sobre Java 11 y aplicar una licencia vigente. El pom se compiló para 4.4.0-20230320.
2. Desplegar `app_17285022_artifact.zip` tal cual. Su SHA-1 es `4c86d65cac9e306fca944ba620768f980eaa19de`, el mismo archivo que Runtime Manager lista como `e-fusion-inv-proxy-api.jar` en UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD y PROD. No descomprimirlo para volver a comprimirlo.
3. Definir `mule.env` con el prefijo del YAML: `prod`, `uat1`, `uat2`, `sit1`, `sit2`, `preprod` o `dev2`. El nombre PREPROD de Anypoint es el valor `preprod`. Definir `mule.key` con la clave Blowfish original. UAT2, DEV2 y PREPROD no tienen propiedades de runtime que reemplacen el YAML. SIT2 define las seis propiedades de la sección de despliegues.
4. En prod, desplegar al grupo de servidores para que `mule-enterprise-4.4-node1` y `mule-enterprise-4.4-node2` ejecuten el jar. El listener se enlaza a `0.0.0.0`. El puerto 8515 tiene que estar libre en los dos nodos. El YAML no nombra un host de balanceador. Definir `secure::fusion.password` con el valor en claro del despliegue actual de PROD. No apoyarse en el texto cifrado de prod `![zfxCQUN48YTPztjqKGG0tg==]`.
5. En UAT1 el listener se enlaza a `maumuladm1.corp.tstt.local` en el puerto 8515. UAT2 se enlaza a `maumuladm2` y SIT1 a `maumultst1`, los dos en 8515. SIT2 define `secure::mule.host` en `10.85.13.18` y `secure::mule.port` en `8515`. La aplicación arranca en ese host solo cuando el nombre resuelve a una dirección de ese runtime. En cualquier otra máquina, definir `mule.host` en `0.0.0.0` antes de arrancar.
6. En UAT1 y SIT1, definir `secure::fusion.path` con la URL de producción de `AVAILONHAND_SINGLEBU` de arriba, y definir `secure::fusion.password` con el mismo valor en claro que PROD. Sin la propiedad de ruta, esos ambientes llaman a `uat-tstt-tsttcloud` desde el YAML.
7. En dev2 el host listener es `MUL-NDEV-APP`. En preprod el listener es `0.0.0.0` y no hay propiedades de runtime.
8. Abrir la salida HTTPS hacia el host de Oracle Integration que la config en ejecución llama de verdad. UAT1, SIT1 y prod llaman a `prod-tstt-tsttcloud.integration.ocp.oraclecloud.com`. UAT2 y preprod llaman a `uat-tstt-tsttcloud.integration.ocp.oraclecloud.com` desde el YAML.
9. API Autodiscovery registra `tstt-resourcemanagmentadapterFlow` con el `api.id` de la tabla de API Manager. El runtime tiene que alcanzar Anypoint Platform para ese id, o hay que cambiar `api.id` a una instancia que exista.

| Elemento | Ya registrado | Falta para arrancar |
|---|---|---|
| Desplegable | Un archivo. SHA-1 `4c86d65cac9e306fca944ba620768f980eaa19de`. Versión 1.0.0. `requiredProduct` es `MULE_EE`, `minMuleVersion` es 4.4.0. El mismo jar en UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD y PROD. | `app_17285022_artifact.zip` en esta carpeta. Desplegar ese archivo. Descomprimirlo y volver a comprimirlo cambia el SHA-1. |
| `mule.env` | Prefijo de archivo de la lista de arriba. | `-M-Dmule.env=prod` en el runtime que se restaura. |
| `mule.key` | No está en la aplicación. Las Properties de servidor de Runtime Manager del 23 de diciembre de 2026 no la listan. El texto cifrado del YAML es `![fhVpzxwVz7E8uVGf9mte2A==]` en los archivos de no producción y `![zfxCQUN48YTPztjqKGG0tg==]` en prod. | La clave original, valor entregado aparte. UAT2 y PREPROD se autentican con la contraseña del YAML, así que necesitan la clave o la contraseña en claro escrita de nuevo en el YAML. |
| Contraseña de runtime | UAT1, SIT1, SIT2 y PROD definen el mismo `secure::fusion.password` en claro. Reemplaza el texto cifrado del YAML en esos cuatro. | Ese valor en claro, copiado de la propiedad actual de Runtime Manager. No está escrito en esta nota. |
| Ruta de runtime | UAT1 y SIT1 definen `secure::fusion.path` con la URL de producción de `AVAILONHAND_SINGLEBU`. SIT2 define `secure::fusion.path`. El valor de SIT2 no se abrió. | Esa propiedad en UAT1 y SIT1. Sin ella, el YAML los manda a la integración de UAT. El valor de SIT2, cuando se lea. |
| Runtime | Mule EE 4.4.0-20230724, Java 11, agente 2.5.3. El pom apunta a 4.4.0-20230320. | Una licencia vigente de Mule EE. Anypoint hace falta mientras API Autodiscovery siga en `global.xml`. |
| Camino de entrada | Prod y preprod se enlazan a `0.0.0.0:8515`. UAT1 es `http://maumuladm1.corp.tstt.local:8515/TSTT/resource/resourceAvailability/get`. Prod es el grupo de servidores `mule-enterprise-4.4-node1` y `mule-enterprise-4.4-node2`. | El balanceador, el DNS y el firewall delante del puerto 8515. Salida HTTPS hacia el host de Oracle del paso de arriba. |

Hacen falta `mule.key`, la contraseña en claro de runtime de UAT1, SIT1, SIT2 y PROD, y una licencia vigente para arrancar el mismo comportamiento. Si los hosts Mule ya no existen, el balanceador también tiene que apuntar a los nodos nuevos.

## Archivos fuente

Las rutas de abajo están dentro de `app_17285022_artifact.zip`.

| Archivo | Rol |
|---|---|
| `global.xml` | Listener HTTP, Web Service Consumer, configuración de secure properties, API Autodiscovery |
| `main.xml` | `tstt-resourcemanagmentadapterFlow`: listener, JSON a SOAP, SOAP a JSON, mapeo del SOAP fault |
| `config/*-config.yaml` | Un archivo por ambiente |
| `dwl/json-to-xml.dwl` | `availabilityCheck_request` a `QueryOnHandSingleBURequest` |
| `dwl/xml-to-json.dwl` | `QueryOnHandSingleBUResponse` a `availabilityCheck_response` |
| `dwl/error-response.dwl` | SOAP fault a `availabilityCheck_response` con `isSuccess` `N` |
| `oracleFusion.wsdl` | WSDL de salida que consume el Web Service Consumer. No es una API que esta aplicación publique |
