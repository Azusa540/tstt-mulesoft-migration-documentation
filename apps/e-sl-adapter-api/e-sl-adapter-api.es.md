# e-sl-adapter-api

| Campo | Valor |
|---|---|
| Aplicación | e-sl-adapter-api |
| Rol | Adaptador Streamline / Ericsson Order Care |
| Runtime de Mule | 4.4 |
| Versión de la aplicación | 1.0.0 |
| Descripción | Aplicación híbrida en Anypoint Runtime Manager. Traduce el tráfico de órdenes de cliente entre Streamline y Ericsson Order Care (ConceptWave CWF). Conkord la documenta como parte de la copia de MuleSoft que permite restaurar la capa de integración. TSTT cortó el tráfico de producción de MuleSoft a Apache Camel el 29 y 30 de octubre de 2026 por el costo de la licencia de MuleSoft. Los nodos Mule de producción no reciben tráfico de consumidores desde ese corte. Esta aplicación es el registro del comportamiento de Streamline y Order Care que las APIs de Camel conservan. |

## Qué hace

La aplicación queda entre Streamline y Ericsson Order Care. Una orden de cliente tiene que viajar en los dos sentidos:

- Order Care es dueño de la orden: cliente, productos, id de orden, datos SIP, el equipo que hay que instalar y el resultado de provisioning.
- Streamline es dueño del trabajo de campo: agenda, técnico, visita y lo que se instaló o completó.

Order Care habla SOAP. Streamline habla JSON. Cada operación tiene su propio puerto. No hay RAML ni OpenAPI. No hay API Autodiscovery. El contrato es la ruta del listener, el mapeo DataWeave y el WSDL empaquetado en la aplicación.

Los cinco flows son independientes. La aplicación no ejecuta un workflow que fuerce el orden de las llamadas. Order Care y Streamline deciden cuándo llamar.

## Operaciones

El timeout de cada listener y de cada llamada saliente es de 30 segundos. Las tres llamadas SOAP a Order Care están dentro de `until-successful` con `maxRetries="3"` y `millisBetweenRetries="0"`. Los dos POST HTTP a Streamline no se reintentan.

| Flow | Puerto | Ruta | Protocolo | Payload del llamador | Backend |
|---|---|---|---|---|---|
| `CustomerOrderFlow` | 9083 | `/CustomerOrder` | HTTPS | JSON `data` | Order Care SOAP `replyCustomerOrder` |
| `CustomerOrderStatusFlow` | 9092 | `/CustomerOrderStatus` | HTTPS | JSON `data` | Order Care SOAP `replyCustomerOrderStatus` |
| `PublishCustomerOrderFlow` | 9081 | `/publishCustomerOrder` | HTTPS | JSON `data` | Order Care SOAP `receiveSLNotificationOperation` |
| `SLCustomerOrderFlow` | 8061 | `/SLCustomerOrder` | HTTP | JSON `customerOrderRequest` | Streamline POST `eoc_customer_order/push.json` |
| `SLCustomerOrderStatusFlow` | 8062 | `/SLCustomerOrderStatus` | HTTP | JSON `data` | Streamline POST `eoc_customer_order_status/push.json` |

Todos los archivos de ambiente usan los mismos puertos, las mismas rutas de listener y las mismas rutas POST de Streamline. Solo cambian el host del listener, el host de Order Care, el host de Streamline y el token de Streamline. El host del listener de cada ambiente está en la tabla de hosts. Los listeners no definen `allowedMethods`.

Los listeners HTTPS (9083, 9092, 9081) usan `ampliasvr.jks`. Los listeners HTTP (8061, 8062) no.

### Customer order (9083)

Streamline informa a Order Care el resultado de equipo de un trabajo de campo.

Ejemplo con el host listener de UAT1: `https://maumuladm1.corp.tstt.local:9083/CustomerOrder`. El puerto y la ruta son los mismos en todos los ambientes. Se sustituye el host listener de la tabla de hosts. Prod y preprod escuchan en todas las interfaces.

El JSON de entrada es `data`: `customerId`, `processId`, `transactionId`, `orderId`, `simPackageNumber`, una lista de `antenna` y `equipmentAndResourceUpdateInfo` (`isSIMPackageRescanRequired`, `isCPEReScanRequired`, `isSIMChanged`, `isAntennaReplaced`, `reasonForRescan`). El mapeo escribe `TasInputData`. Cada antena se copia con `antennaCode` recortado. `equipmentAndResourceUpdateInfo` se escribe dentro de ese bucle de antenas, así que se repite una vez por antena. Si la lista de antenas está vacía, ese bloque no sale.

La operación SOAP es `replyCustomerOrder` en `replyCustomerOrderService` / `replyCustomerOrderPort`. El WSDL es `replyCustomerOrderInterface.wsdl`. El SOAP action es `replyCustomerOrder`. La dirección es `eoc.wsdl.location.customer.order`.

Order Care responde con `TasOutputData`. La respuesta JSON es:

```json
{ "data": { "transactionId": "", "message": "", "imsi": "", "cpeSerialNumber": "", "simPackageNumber": "", "kiValue": "" } }
```

`data.transactionId` es el `processId` de Order Care, no el transaction id que envió Streamline.

Antes de la llamada SOAP, un idempotent message validator guarda la ruta del request más el cuerpo XML en `Object_store`. Una repetición dentro de 180 segundos no llama a Order Care. El object store no define `persistent="false"`. Amplia sí. El valor por defecto del conector es persistente, así que el store está en disco y un reinicio no lo borra. Un segundo nodo Mule tampoco lo ve. La clave incluye la ruta del request, así que `/CustomerOrder` y `/CustomerOrderStatus` no chocan.

Timeout y SOAP fault devuelven `message: "FAILURE"`, `errorCode: "ERR9999"` y la frase de timeout. El mapeo de SOAP fault no copia el fault que devolvió Order Care. Un duplicado devuelve `errorCode: "ERR0000"` y “Duplicated Request , Looks like the order has been already processed, pls review it on SL”.

Los mapeos de timeout y de SOAP fault leen `payload.Envelope.Body.TasInputData.transactionId`. Después del transform JSON a XML el payload es `TasInputData`, no un sobre SOAP, así que ese `transactionId` queda vacío en esos dos errores. El mapeo de duplicado lee `payload.TasInputData.transactionId` y sí devuelve el id.

### Customer order status (9092)

Streamline informa a Order Care el cierre de la orden de trabajo.

Ejemplo con el host listener de UAT1: `https://maumuladm1.corp.tstt.local:9092/CustomerOrderStatus`.

El JSON de entrada es `data`: `customerId`, `status`, `serviceNumber`, `transactionId`, `orderId`, `isAntennaDamagedOrMissing` y una lista de `setTopBox` (`setTopBoxCode`, `setTopBoxType`, `setTopBoxModel`, `setTopBoxState`, `setTopBoxMacAddress`, `setTopBoxSerialNumber`). El mapeo escribe `WorkOrderInformation`. `workOrderCompletionDate` es `now()` en el servidor Mule. No es una fecha de Streamline. Los campos nulos de set-top box se omiten (`skipNullOn="everywhere"`).

La operación SOAP es `replyCustomerOrderStatus` en `replyCustomerOrderStatusService` / `replyCustomerOrderStatusPort`. El WSDL es `replyCustomerOrderStatusInterface.wsdl`. El SOAP action es `replyCustomerOrderStatus`. La dirección es `eoc.wsdl.location.customer.status`. El WSDL también declara `replyCustomerOrderStatusVigilance`. Este flow no la llama.

Order Care responde con `WorkOrderInformationOutput`. La respuesta JSON es `data.transactionId` y `data.message`. `data.transactionId` es el `correlationId` de Order Care.

El idempotent message validator corre sobre el JSON de entrada, antes del mapeo a XML. La clave sigue siendo `attributes.requestPath` más `write(payload, "application/xml")`. Un duplicado devuelve `payload.data.transactionId` con `ERR0000`. Timeout devuelve `ERR9999`. Este flow no tiene handler de SOAP fault.

### Publish customer order (9081)

Streamline informa a Order Care el avance de instalación: id y estado de la orden Streamline, agenda y técnico.

Ejemplo con el host listener de UAT1: `https://maumuladm1.corp.tstt.local:9081/publishCustomerOrder`.

El JSON de entrada es `data`: `customerId`, `transactionId`, `serviceNumber`, `orderId`, `streamlineOrderId`, `streamlineOrderStatus`, `installationInfo` (fecha de instalación, notas, flag y fecha de reprogramación, franja horaria, fecha de asignación del técnico) y `technicianInfo` (nombre, teléfono, compañía). El mapeo escribe `OrderNotificationInput`.

La operación SOAP es `receiveSLNotificationOperation` en `receiveSLNotificationService` / `receiveSLNotificationSOAPPort`. El WSDL es `dos.wsdl`. El SOAP action es `receiveSLNotificationOperation`. La dirección es `eoc.wsdl.location.publishCustomerOrder`. El WSDL también trae un tipo de hito ConceptWave `tsttEOCSLMilestones`. El mapeo no escribe ese tipo.

Order Care responde con `receiveSLNotificationOutput`. La respuesta JSON es:

```json
{ "result": "", "message": "" }
```

`result` es el `status` de Order Care. `message` es el `description` de Order Care.

Este flow no tiene idempotent message validator. Sí tiene un handler `MULE:DUPLICATE_MESSAGE`. Ese handler no se ejecuta. Timeout devuelve `{ "result": "ERROR", "message": "Looks like the server is taking to long to respond, this can be caused by either poor connectivity or an error with our servers. Please try again in a while" }`.

### SL customer order (8061)

Order Care empuja a Streamline un trabajo de campo nuevo o actualizado.

Ejemplo con el host listener de UAT1: `http://maumuladm1.corp.tstt.local:8061/SLCustomerOrder`. Este listener es HTTP, no HTTPS.

El JSON de entrada es `customerOrderRequest`: id y nombres del cliente, número de servicio y número de servicio anterior, dirección de servicio, `oldServiceAddressInformatation` (esa grafía), emails, contactos, número de cuenta, tipo de orden, `isSIMSCANRequired`, id de orden, usuario y contraseña SIP, fecha de inicio, ofertas de producto, cantidad de set-top box, información de servicio, eNodeB y celda LTE (actuales y anteriores), antenas, set-top boxes y fecha de instalación.

El mapeo copia esos campos y agrega `token` desde `streamline.serverToken`. El token es un campo JSON. No es un header HTTP.

Un caso especial: si `orderType` es `CHC` y las dos primeras antenas tienen el mismo número de serie, Mule envía una sola antena tomada de la primera fila, con `antennaState: "KEEP"`. Si no, envía cada antena como llegó, incluido `antennaState`.

El POST es HTTPS a `{streamline.hostname.location}:{streamline.hostname.port}/{streamline.hostname.path.SLCustomerOrder}`. En UAT1 eso es `https://staging3-streamline.tstt.co.tt:443/api/v1/custom_objects/eoc_customer_order/push.json`. El trust store TLS de ese cliente es `insecure="true"`. No hay reintento ni error handler. El listener devuelve el cuerpo de Streamline sin cambiarlo.

### SL customer order status (8062)

Order Care empuja a Streamline un estado posterior.

Ejemplo con el host listener de UAT1: `http://maumuladm1.corp.tstt.local:8062/SLCustomerOrderStatus`. Este listener es HTTP, no HTTPS.

El mapeo envuelve el `data` de entrada y agrega `token`. No mapea nada más.

La ruta POST es `api/v1/custom_objects/eoc_customer_order_status/push.json` en el mismo cliente HTTPS de Streamline del puerto 8061. No hay reintento ni error handler. El listener devuelve el cuerpo de Streamline sin cambiarlo.

## Configuración

`global.xml` carga `config/${mule.env}-config.yaml` y lo descifra con `${mule.key}` (Blowfish). Los archivos de la aplicación son `local`, `dev2`, `sit1`, `sit2`, `uat1`, `uat2`, `preprod` y `prod`. Los puertos, las rutas y las direcciones de backend de abajo salen de esos YAML. `mule.env` y `mule.key` no están dentro de la aplicación. No hay schedulers. No hay API Autodiscovery.

`CustomerOrderFlow` y `CustomerOrderStatusFlow` comparten un object store llamado `Object_store`. El TTL de entrada y el intervalo de expiración son `180000` ms en todos los archivos de ambiente. `persistent` no está definido, así que el store sigue el valor por defecto del conector y queda en disco. Publish del puerto 9081 no usa el store.

Los tres listeners HTTPS escriben `#[output application/json --- payload]` en la respuesta HTTP de error, así que esos cuerpos JSON de error salen igual en fallo.

El keystore HTTPS de entrada no es una propiedad YAML. `global.xml` define tipo `jks`, ruta `${mule.home}/apps/${app.name}/ampliasvr.jks`, y `keyPassword` / `password` `amplia2020`. El trust store de ese contexto TLS es `insecure="true"`.

### Hosts por ambiente

Todos los listeners de un ambiente se enlazan al host listener. `0.0.0.0` significa todas las interfaces de ese runtime.

| Ambiente | Host listener |
|---|---|
| uat1 | `maumuladm1.corp.tstt.local` |
| uat2 | `maumuladm2.corp.tstt.local` |
| sit1 | `maumultst1.corp.tstt.local` |
| sit2 | `maumults2app.corp.tstt.local` |
| dev2 | `MUL-NDEV-APP` |
| preprod | `0.0.0.0` |
| prod | `0.0.0.0` |
| local | `localhost` |

Una URL de Streamline hacia Order Care es `https://{host listener}:{puerto}{ruta}`. Una URL de Order Care hacia Streamline es `http://{host listener}:{puerto}{ruta}`.

Customer order de UAT1, desde `uat1-config.yaml`: `https://maumuladm1.corp.tstt.local:9083/CustomerOrder`.

Prod escucha en todas las interfaces. `prod-config.yaml` comenta `maumults1.corp.tstt.local` y `maumults2.corp.tstt.local` en esa línea. Esos nombres no son la dirección de bind.

`dev2` es la excepción. `dev2-config.yaml` pone el host listener en `MUL-NDEV-APP`, un nombre de equipo y no un nombre `corp.tstt.local`. La misma cadena es el host listener de dev2 en las otras aplicaciones de UAT1. El HTTP listener se enlaza a ese nombre, así que el runtime de dev2 tiene que resolverlo a una de sus propias direcciones.

### Backends

Las URLs del YAML son las mismas en todos los archivos que no son prod, incluido `local`. Prod es el otro conjunto. Los puertos, las rutas de listener y las rutas POST de Streamline no cambian.

| | YAML no prod (`local`, `dev2`, `sit1`, `sit2`, `uat1`, `uat2`, `preprod`) | YAML de prod |
|---|---|---|
| Order Care customer order | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/replyCustomerOrderInterface` | `http://uws.corp.tstt.local:7003/cwf/services/replyCustomerOrderInterface` |
| Order Care customer order status | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/replyCustomerOrderStatusInterface` | `http://uws.corp.tstt.local:7003/cwf/services/replyCustomerOrderStatusInterface` |
| Order Care publish | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/receiveSLNotification` | `http://uws.corp.tstt.local:7003/cwf/services/receiveSLNotification` |
| Host Streamline | `https://staging3-streamline.tstt.co.tt:443` | `https://streamline.corp.tstt.local:443` |
| Streamline customer order | `api/v1/custom_objects/eoc_customer_order/push.json` | la misma ruta |
| Streamline customer order status | `api/v1/custom_objects/eoc_customer_order_status/push.json` | la misma ruta |

El cliente Streamline define `maxConnections` `-1` y `responseBufferSize` `1024`. Order Care de prod usa `uws.corp.tstt.local`, el host Ericsson UWS de la lámina de arquitectura.

UAT2 y SIT2 no tienen URLs distintas en el YAML. Las propiedades de Runtime Manager de esas dos copias reemplazan los hosts compartidos de no producción. Esos reemplazos están en la sección de despliegues. Copiar el YAML sin esas propiedades restaura `maueocadmpe1.corp.tstt.local:7001` y `staging3-streamline.tstt.co.tt`.

El token cifrado de Streamline es `![2r9RIGT7Lh47YbXp3LNbjHNntOhkE1wk]` en uat1 y local, `![uUgHZGob/7TZ670RB/2p4rTLnWObwr6U]` en uat2, sit1, sit2, dev2 y preprod, y `![Znvz9BpL1etvIJWXrIaxNw7cMHb72/bE]` en prod. UAT2 reemplaza ese cifrado con un token en claro. El valor en claro no se copia en esta nota.

Las direcciones dentro de los WSDL están vacías. Los valores YAML `eoc.wsdl.location` las reemplazan en runtime, y las propiedades de Runtime Manager reemplazan el YAML donde están definidas.

`SLuno.wsdl` está empaquetado y no se usa. `receiveSLNotification.wsdl` está empaquetado y no se usa; es un sobre SOAP de ejemplo, no un WSDL. El contrato de publish en ejecución es `dos.wsdl`.

### Exchange

Revisado en Exchange el 22 de diciembre de 2026. All TSTT lista nueve assets. Ericsson lista las cinco HTTP API que All TSTT también lista. Esta aplicación no está en ninguna de las dos listas. El registro de Exchange de la organización es `exchange/exchange.es.md`.

### Access Management

Revisado en Access Management el 22 de diciembre de 2026. Se exportaron Audit Logs de los business groups TSTT y Ericsson. El registro de la organización es `access-management/access-management.es.md`.

### Runtime Manager Servers

Revisado en Runtime Manager Servers el 22 de diciembre de 2026. El registro de la organización es `runtime-manager/servers.es.md`. Esta aplicación está en `mule-enterprise-4.4` en UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD y el grupo de servidores de PROD. También está en UAT2 `mule-enterprise-4.9`.

### Runtime Manager Alerts

Revisado en Runtime Manager Alerts el 23 de diciembre de 2026. El registro de la organización es `runtime-manager/alerts.es.md`. UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD y PROD muestran cada uno `You currently do not have any alerts.` No hay definición de alerta ni destinatario. Esta lista es distinta de la pestaña Alerts History de la aplicación.

### Properties de servidor de Runtime Manager

Revisado en las Properties de servidor de Runtime Manager el 23 de diciembre de 2026. El registro de la organización es `runtime-manager/server-properties.es.md`. Custom Properties está vacía en cada target abierto. Discovered Properties está apagada. `mule.key` y `mule.env` no están en esas páginas. El valor de `mule.key` se entrega aparte.

### Tráfico del dashboard de Runtime Manager

Revisado en los dashboards de Runtime Manager el 23 de diciembre de 2026. El registro de la organización es `runtime-manager/dashboard-traffic.es.md`. UAT2 `mule-enterprise-4.4` mostró esta aplicación Started con 0 / 0 / 0 en 3 Hours, 2 / 4 / 182 en 24 Hours y 1 / 4 / 182 en 7 Days. Las filas capturadas de SIT2 y PREPROD mostraron Unknown y 0 / 0 / 0 en los cuatro rangos. Las filas del nodo 2 de PROD mostraron Unknown y 0 / 0 / 0 en los cuatro rangos. El nodo 1 de PROD en 3 Hours mostró Unknown y 0 / 0 / 0. Esos ceros de un target Disconnected son respaldo para el punto 7. No prueban que el nodo no recibió requests.

## Despliegues

No existe un ambiente `local`. Runtime Manager nombra el archivo desplegado `e-sl-adapter-api.jar`. El archivo de esta carpeta es `app_17304097_artifact.zip`. Su SHA-1 es `bbed8e250ce5855e5342544b6b5cfcd970a6a697`. Runtime 4.4.0-20230724, agente 2.5.3, Java 11. El pom se compiló para 4.4.0-20230320. Las coordenadas Maven son `f944ce9c-dc41-445b-a40c-dba29b61dc68:e-sl-adapter-api:1.0.0`. `log4j2.xml` escribe `$MULE_HOME/logs/e-sl-adapter-api.log` a 10 MB, 10 archivos. `exchange-docs/home.md` está vacío.

Ese SHA-1 es el jar de UAT1, UAT2 (4.4), DEV2, SIT2 y PREPROD. SIT1 y PROD son jars distintos. No son `app_17304097_artifact.zip`.

`Unknown` en la página Servers del 22 de diciembre de 2026 significa que el target estaba Disconnected. La columna Estado de la app es el último estado que Runtime Manager informó para ese despliegue.

| Ambiente | Id de aplicación | Target | Estado del target | Estado de la app | Última actualización | SHA-1 | Host listener del YAML |
|---|---|---|---|---|---|---|---|
| UAT1 | 17304097 | `mule-enterprise-4.4`, Gateway | Running | Started | 2023-10-06 | `bbed8e250ce5855e5342544b6b5cfcd970a6a697` | `maumuladm1.corp.tstt.local` |
| UAT2 | 26929299 | `mule-enterprise-4.4`, Mule | Running | Started | 2026-01-20 | `bbed8e250ce5855e5342544b6b5cfcd970a6a697` | `maumuladm2.corp.tstt.local` |
| DEV2 | 17647109 | `mule-enterprise-4.4`, Gateway | Disconnected | Started | 2023-10-06 | `bbed8e250ce5855e5342544b6b5cfcd970a6a697` | `MUL-NDEV-APP` |
| SIT1 | 17647569 | `mule-enterprise-4.4`, Mule | Disconnected | Started | 2023-12-07 | `c2855a8ab8d2a47264ddd12eb68ea854c7c407ec` | `maumultst1.corp.tstt.local` |
| SIT2 | 17647363 | `mule-enterprise-4.4`, Mule | Disconnected | Started | 2025-02-28 | `bbed8e250ce5855e5342544b6b5cfcd970a6a697` | `maumults2app.corp.tstt.local` |
| PREPROD | 17647291 | `mule-enterprise-4.4`, Gateway | Disconnected | Started | 2023-10-06 | `bbed8e250ce5855e5342544b6b5cfcd970a6a697` | `0.0.0.0` |
| PROD | 17553488 | `mule-enterprise-4.4`, grupo de servidores | Disconnected | Started | 2025-09-29 | `d2f46d61ffd376d90cb712290abde5a5b6b7f809` | `0.0.0.0` |

El SHA-1 de PROD `d2f46d61ffd376d90cb712290abde5a5b6b7f809` se comprobó contra `app_17553488_artifact.zip`, descargado el 21-dic-2026. El SHA-1 de SIT1 `c2855a8ab8d2a47264ddd12eb68ea854c7c407ec` se comprobó contra `app_17647569_artifact.zip`, descargado el mismo día.

El uptime de UAT1 el 14 de diciembre de 2026 era de 2 años, 9 meses y 6 días. El uptime de UAT2 en el target 4.4 era de 10 meses y 23 días.

UAT2 también tiene una segunda copia en `mule-enterprise-4.9`, aplicación 26783531. Runtime Manager lista SHA-1 `bbed8e250ce5855e5342544b6b5cfcd970a6a697`, última actualización 2026-01-06, estado DEPLOYMENT_FAILED. Ese SHA-1 es `app_17304097_artifact.zip`, así que esa copia no se volvió a descargar. Flow Monitoring, Alerts History y Logging se abrieron en las dos copias de UAT2.

PROD es un grupo de servidores de dos nodos, `mule-enterprise-4.4-node1` y `mule-enterprise-4.4-node2`. El 22 de diciembre de 2026 los dos nodos estaban Disconnected. Esta aplicación informó por última vez Started en los dos nodos. Coincide con la arquitectura: el Mule de prod son dos nodos detrás de `maumulmgr1.corp.tstt.local`. El detalle de servidor de cada ambiente está en `runtime-manager/servers.es.md`.

Revisado en Runtime Manager PROD el 23 de diciembre de 2026. El registro de la organización es `runtime-manager/prod-console.es.md`. La página Applications y los dashboards de los dos nodos mostraron esta aplicación como `Unknown`. Date Modified era 2025-10-03 01:01:41. Las filas de nodo capturadas mostraron Mule Messages, Errors y Response Time en 0. Una captura posterior del dashboard del grupo mostró `No data to show`. Esa vista de consola es respaldo para la revisión de tráfico del punto 7 en los nodos.

Las propiedades de Runtime Manager reemplazan el YAML. Una propiedad definida aquí es la que usa la aplicación en ejecución para esa clave.

UAT2 define cinco propiedades. Se abrieron los cinco valores en claro.

| Propiedad | Valor en el runtime de UAT2 | `uat2-config.yaml` |
|---|---|---|
| `secure::eoc.wsdl.location.customer.order` | `http://10.85.13.35:9002/cwf/services/replyCustomerOrderInterface` | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/replyCustomerOrderInterface` |
| `secure::eoc.wsdl.location.customer.status` | `http://10.85.13.35:9002/cwf/services/replyCustomerOrderStatusInterface` | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/replyCustomerOrderStatusInterface` |
| `secure::eoc.wsdl.location.publishCustomerOrder` | `http://10.85.13.35:9002/cwf/services/receiveSLNotification` | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/receiveSLNotification` |
| `secure::streamline.hostname.location` | `staging6-streamline.tstt.co.tt` | `staging3-streamline.tstt.co.tt` |
| `secure::streamline.serverToken` | Valor en claro. No es el cifrado Blowfish del YAML. | `![uUgHZGob/7TZ670RB/2p4rTLnWObwr6U]` |

Una restauración de UAT2 tiene que volver a definir esas cinco propiedades. El YAML solo apunta Order Care a `maueocadmpe1.corp.tstt.local:7001` y Streamline a `staging3-streamline.tstt.co.tt`.

SIT1 define cuatro propiedades. Se abrieron los cuatro valores en claro. SIT1 no define `secure::streamline.serverToken`.

| Propiedad | Valor en el runtime de SIT1 | `sit1-config.yaml` |
|---|---|---|
| `secure::eoc.wsdl.location.customer.order` | `http://maueoctstpe1.corp.tstt.local:7001/cwf/services/replyCustomerOrderInterface` | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/replyCustomerOrderInterface` |
| `secure::eoc.wsdl.location.customer.status` | `http://maueoctstpe1.corp.tstt.local:7001/cwf/services/replyCustomerOrderStatusInterface` | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/replyCustomerOrderStatusInterface` |
| `secure::eoc.wsdl.location.publishCustomerOrder` | `http://maueoctstpe1.corp.tstt.local:7001/cwf/services/receiveSLNotification` | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/receiveSLNotification` |
| `secure::streamline.hostname.location` | `staging-streamline.tstt.co.tt` | `staging3-streamline.tstt.co.tt` |

Una restauración de SIT1 tiene que volver a definir esas cuatro propiedades. El YAML solo apunta Order Care a `maueocadmpe1.corp.tstt.local:7001` y Streamline a `staging3-streamline.tstt.co.tt`. SIT1 es un jar distinto del archivo de esta carpeta, así que esa comparación usa el `sit1-config.yaml` registrado, no una lectura del jar de SIT1.

SIT2 define cinco propiedades. Se abrieron los cinco valores en claro.

| Propiedad | Valor en el runtime de SIT2 | `sit2-config.yaml` |
|---|---|---|
| `secure::eoc.wsdl.location.customer.order` | `http://eoc-emm-cld-pe.corp.tstt.local:9002/cwf/services/replyCustomerOrderInterface` | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/replyCustomerOrderInterface` |
| `secure::eoc.wsdl.location.customer.status` | `http://eoc-emm-cld-pe.corp.tstt.local:9002/cwf/services/replyCustomerOrderStatusInterface` | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/replyCustomerOrderStatusInterface` |
| `secure::eoc.wsdl.location.publishCustomerOrder` | `http://eoc-emm-cld-pe.corp.tstt.local:9002/cwf/services/receiveSLNotification` | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/receiveSLNotification` |
| `secure::streamline.hostname.location` | `staging2-streamline.tstt.co.tt` | `staging3-streamline.tstt.co.tt` |
| `secure::streamline.serverToken` | Valor en claro. No es el cifrado Blowfish del YAML. Valor entregado aparte. | `![uUgHZGob/7TZ670RB/2p4rTLnWObwr6U]` |

Una restauración de SIT2 tiene que volver a definir esas cinco propiedades. El YAML solo apunta Order Care a `maueocadmpe1.corp.tstt.local:7001` y Streamline a `staging3-streamline.tstt.co.tt`.

Las propiedades de aplicación estaban vacías en UAT1, DEV2, PREPROD y PROD.

Revisado en Runtime Manager Settings el 23 de diciembre de 2026. Flow Monitoring está Enabled en la aplicación UAT2 26929299 de `mule-enterprise-4.4`, con el texto `Send Flow Monitoring data to the management plane to view.` Está Disabled en UAT1, en la aplicación UAT2 26783531 de `mule-enterprise-4.9`, DEV2, SIT1, SIT2, PREPROD y PROD, con el texto `Do not store any metadata.` Alerts History en cada despliegue muestra `There are no related alerts triggered.` El Logging de UAT1 agrega DEBUG para `org.mule.runtime.core.internal.processor.LoggerMessageProcessor`, `org.mule.extension.http` y `org.mule.service.http`. La aplicación UAT2 26929299 agrega DEBUG para `org.mule.service.http.impl.service.HttpMessageLogger`. SIT1 agrega DEBUG para `org.mule.runtime.core.internal.processor.LoggerMessageProcessor` y `org.mule.service.http.impl.service.HttpMessageLogger`. PROD agrega DEBUG para `org.mule.runtime.core.internal.processor.LoggerMessageProcessor`, `org.mule.service.http` y `org.mule.extension.http`. Cada fila de Logging guardada tiene un botón de cierre. La aplicación UAT2 26783531, DEV2, SIT2 y PREPROD no tienen categorías de Logging adicionales. La pestaña Logging sigue mostrando la fila vacía para agregar una categoría, con nivel INFO y el texto de ayuda `package.name`. Una restauración de la aplicación UAT2 26929299 tiene que habilitar Flow Monitoring y definir la categoría DEBUG de HttpMessageLogger. Una restauración de UAT1 o de PROD tiene que definir las tres categorías DEBUG registradas para ese ambiente. Una restauración de SIT1 tiene que definir las dos categorías DEBUG registradas para SIT1.

## Restaurar esta aplicación

Restaurar prod. Es el rollback del corte a Camel. No hay schedulers. El object store está en disco. Las claves duplicadas de la ejecución anterior pueden seguir ahí después de un reinicio hasta que expire el TTL de 180 segundos.

`app_17304097_artifact.zip` es el jar de UAT1. Prod es `app_17553488_artifact.zip`, SHA-1 `d2f46d61ffd376d90cb712290abde5a5b6b7f809`, última actualización el 29 de septiembre de 2025. SIT1 es `app_17647569_artifact.zip`, SHA-1 `c2855a8ab8d2a47264ddd12eb68ea854c7c407ec`. Desplegar el zip de UAT1 en prod o en SIT1 reemplaza esos jars.

1. Instalar Mule EE 4.4.0-20230724 sobre Java 11 y aplicar una licencia vigente. La fecha de licencia registrada en el runtime de UAT1 para las aplicaciones hermanas es 18 de enero de 2024.
2. Para UAT1, UAT2, DEV2, SIT2 o PREPROD, desplegar `app_17304097_artifact.zip` tal cual. Su SHA-1 es `bbed8e250ce5855e5342544b6b5cfcd970a6a697`. No descomprimirlo para volver a comprimirlo. Para prod, desplegar `app_17553488_artifact.zip`. Para SIT1, desplegar `app_17647569_artifact.zip`.
3. Definir `mule.env` con el prefijo del YAML: `prod`, `uat1`, `uat2`, `sit1`, `sit2`, `preprod` o `dev2`. El nombre PREPROD de Anypoint es el valor `preprod`. Definir `mule.key` con la clave Blowfish original.
4. En prod, desplegar al grupo de servidores para que `mule-enterprise-4.4-node1` y `mule-enterprise-4.4-node2` ejecuten el jar. Los listeners se enlazan a `0.0.0.0`. Los puertos 9083, 9092, 9081, 8061 y 8062 tienen que estar libres en los dos nodos.
5. En UAT1, UAT2, SIT1 y SIT2 el listener se enlaza a un nombre de máquina (`maumuladm1`, `maumuladm2`, `maumultst1`, `maumults2app`). La aplicación arranca solo cuando ese nombre resuelve a una dirección de ese runtime. En cualquier otra máquina, definir `tstt.esb.hostname.server` en `0.0.0.0` antes de arrancar.
6. En UAT2, definir las cinco propiedades de Runtime Manager de la sección de despliegues. Sin ellas la aplicación llama a `maueocadmpe1.corp.tstt.local:7001` y a Streamline `staging3-streamline.tstt.co.tt`.
7. En SIT2, definir las cinco propiedades de Runtime Manager de la sección de despliegues. Sin ellas la aplicación llama al mismo host Order Care compartido de no producción y a staging3. El host Order Care abierto de SIT2 es `eoc-emm-cld-pe.corp.tstt.local:9002`. El host Streamline abierto es `staging2-streamline.tstt.co.tt`.
8. El keystore `ampliasvr.jks` tiene que estar en `${mule.home}/apps/${app.name}/ampliasvr.jks`. Ya está dentro del archivo. Los puertos 9083, 9092 y 9081 no aceptan TLS sin él.
9. Abrir la salida hacia la fila de backends de ese ambiente. Order Care usa los puertos 7001, 7003 o 9002. Streamline es HTTPS 443.

| Elemento | Ya registrado | Falta para arrancar |
|---|---|---|
| Desplegable | UAT1 / UAT2 / DEV2 / SIT2 / PREPROD: SHA-1 `bbed8e250ce5855e5342544b6b5cfcd970a6a697`. SIT1: `c2855a8ab8d2a47264ddd12eb68ea854c7c407ec`. PROD: `d2f46d61ffd376d90cb712290abde5a5b6b7f809`. `requiredProduct` es `MULE_EE`, `minMuleVersion` es 4.4.0. | `app_17304097_artifact.zip` para el jar de UAT1. Prod es `app_17553488_artifact.zip`. SIT1 es `app_17647569_artifact.zip`. Descomprimir un zip y volver a comprimirlo cambia el SHA-1. |
| `mule.env` | Prefijo de archivo de la lista de arriba. | `-M-Dmule.env=prod` en el runtime que se restaura. |
| `mule.key` | No está en la aplicación. Las Properties de servidor de Runtime Manager del 23 de diciembre de 2026 no la listan. El único valor YAML cifrado es `streamline.serverToken` (`![...]`). Hosts, puertos y rutas están en claro en el mismo archivo. | La clave original, valor entregado aparte. La config de secure-properties igual la necesita para arrancar, así que los listeners no se enlazan sin ella. UAT2 y SIT2 siguen necesitando la propiedad de token de Runtime Manager si se conserva ese override. |
| Runtime | Mule EE 4.4.0-20230724, Java 11, agente 2.5.3. El pom apunta a 4.4.0-20230320. | Una licencia vigente de Mule EE. Anypoint es opcional cuando `mule.env` y `mule.key` están en `wrapper.conf`. |
| Camino de entrada | Prod se enlaza a `0.0.0.0` en 9083, 9092, 9081, 8061 y 8062. | El balanceador, el DNS y el firewall delante de esos cinco puertos. HTTPS en 9083, 9092 y 9081. HTTP en 8061 y 8062. |

El archivo y este documento no arrancan la aplicación por sí solos. Hacen falta `mule.key` y una licencia vigente. Si los hosts Mule ya no existen, el balanceador también tiene que apuntar a los nodos nuevos. Una restauración de UAT2 o SIT2 también necesita las propiedades de Runtime Manager de la sección de despliegues.

## Archivos fuente

Las rutas de abajo están dentro de `app_17304097_artifact.zip`.

| Archivo | Rol |
|---|---|
| `global.xml` | Listeners HTTPS y HTTP, consumidores SOAP de Order Care, cliente HTTP de Streamline, object store, contexto TLS, configuración de secure properties |
| `customer-order.xml` | Puerto 9083 |
| `customer-order-status.xml` | Puerto 9092 |
| `publish-customer-order.xml` | Puerto 9081 |
| `sl-customer-order.xml` | Puerto 8061 |
| `sl-customer-status.xml` | Puerto 8062 |
| `config/*-config.yaml` | Un archivo por ambiente |
| `dwl/*.dwl` | Mapeos de request y response |
| `replyCustomerOrderInterface.wsdl` | Order Care `replyCustomerOrder` |
| `replyCustomerOrderStatusInterface.wsdl` | Order Care `replyCustomerOrderStatus` |
| `dos.wsdl` | Order Care `receiveSLNotificationOperation` |
| `ampliasvr.jks` | Keystore HTTPS de entrada para 9083, 9092 y 9081 |
| `log4j2.xml` | Rolling file `$MULE_HOME/logs/e-sl-adapter-api.log`, 10 MB, 10 archivos |
