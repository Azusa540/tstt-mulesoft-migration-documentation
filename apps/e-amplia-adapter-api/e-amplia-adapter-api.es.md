# e-amplia-adapter-api

| Campo | Valor |
|---|---|
| Aplicación | e-amplia-adapter-api |
| Rol | Adaptador de service management de TSTT |
| Runtime de Mule | 4.4 |
| Versión de la aplicación | 1.0.0 |
| Descripción | Aplicación híbrida en Anypoint Runtime Manager. Expone las operaciones de service management de TSTT y llama a Ericsson Granite, Ericsson Order Care (CWF), el servicio de asignación EAI y Amplia. Conkord la documenta como parte de la copia de MuleSoft que permite restaurar la capa de integración. TSTT cortó el tráfico de producción de MuleSoft a Apache Camel el 29 y 30 de octubre de 2026 por el costo de la licencia de MuleSoft. Los nodos Mule de producción no reciben tráfico de consumidores desde ese corte. Esta aplicación es el registro del comportamiento de Amplia y Ericsson que las APIs de Camel conservan. |

## Qué hace

La aplicación queda entre los consumidores de órdenes de TSTT y dos grupos de backend:

- Ericsson, para diseño de red, detalle de activación, factibilidad y el flujo de Order Care.
- Amplia, para el estado de activación VoIP y la confirmación de cierre de orden.

Los consumidores del lado TSTT son Streamline, Ericsson Order Care, Amplia CRM y Ericsson UWS. Siguen llamando las mismas rutas de service management. Cada operación tiene su propio puerto. No hay RAML ni OpenAPI. El contrato es la ruta del listener, el mapeo DataWeave y el WSDL empaquetado en la aplicación.

## Operaciones

El timeout de cada listener y de cada llamada saliente es de 30 segundos. Las llamadas a Order Care, Granite y Amplia están dentro de `until-successful` con `maxRetries="5"`. El POST de asignación del puerto 4771 no. La espera entre reintentos no está definida, así que queda en el valor por defecto de Mule 4: 60 segundos.

| Flow | Puerto | Ruta | Payload del llamador | Backend |
|---|---|---|---|---|
| `customerOrderInformationFlow` | 4764 | `/serviceManagement/customerOrderInformation` | JSON `customerOrderInformation_request` | Ericsson Order Care SOAP `configStatus` |
| `publishCustomerOrder` | 4789 | `/serviceManagement/publishCustomerOrder` | JSON `publishCustomerOrder_request` | Ericsson Order Care SOAP `installationStatus` |
| `publishCustomerOrderFlow` | 7223 | `/serviceManagement/publishCustomerOrder` | JSON `publishCustomerOrder_request` | Amplia REST |
| `api-main` e `implementationAssignDesignResourceFlow` | 4771 | `/serviceManagement/assigndesignNetworkResource` | SOAP `AsgnMgmt_SVC` | EAI SOAP `AsgnMgmt_Service` |
| `getActivationsDetailsFlow` | 4153 | `/serviceManagement/getActivationDetails` | JSON `getActivationDetails_request` | Ericsson Granite SOAP `getActivation` |
| `validateNetworkResourceFeasabilityFlow` | 3565 | `/serviceManagement/validateNetworkResourceFeasibility` | JSON `validateNetworkResourceFeasibility_request` | Ericsson Granite SOAP `submitFC` |

Los puertos y las rutas son los mismos en todos los ambientes. El host del listener de cada ambiente está en la tabla de hosts.

### Customer order information (4764)

Estado de configuración de servicio de Amplia hacia Ericsson Order Care.

Ejemplo con el host listener de UAT1: `http://maumuladm1.corp.tstt.local:4764/serviceManagement/customerOrderInformation`. El puerto y la ruta son los mismos en todos los ambientes. Se sustituye el host listener de la tabla de hosts.

El JSON se mapea a un XML `ampliaServiceConfig`: id y nombre del cliente, id de la orden, número de directorio (`dn`), tipo OSP, id de bundle de Amplia y los flags `isBBIPTVActivated`, `isProceedVoIPActivation`, `isVoIPActivated`, `isVoIPDeactivated`, `isProceedVoIPDeactivation`. Los flags de entrada se leen de `isVoIpActivated` e `isVoIpDeactivated` y se envían como `isVoIPActivated` e `isVoIPDeactivated`.

La operación SOAP es `configStatus` en `receiveServiceConfigInfo`. Order Care responde con `ampliaAsyncAck`. La respuesta JSON es `customerOrderInformation_response`, con `message`, `description`, `customerId`, `customerName`, `orderId` y `dn`.

Antes de la llamada SOAP, un idempotent message validator guarda la ruta del request más el cuerpo XML. Una repetición dentro de la ventana de retención no llama a Order Care. Las reglas compartidas están más abajo.

### Publish customer order (4789)

Resultado de instalación y de la orden de trabajo hacia Ericsson Order Care.

El JSON se mapea a `WorkOrderInformation`: id y nombre del cliente, id de la orden, número de directorio, id de contrato BSCS, servicio instalado o desinstalado con fechas, cierre de la orden de trabajo con fecha, y el bloque SIP (número SO, LCC/ACC, LATA, LEN/LTID, SIP URI, tipo de cliente, ubicación, contraseña SIP, `option`, `sipOption`). Las fechas de instalación y desinstalación se convierten a `Date`.

La operación SOAP es `installationStatus` en `receiveServiceInstallationConfirmation`. La respuesta tiene la misma forma `ampliaAsyncAck`, bajo `publishCustomerOrder_response`.

Este flow usa el mismo object store idempotente que customer order information. La clave incluye la ruta del request, así que las dos operaciones no chocan.

### Publish customer order, PEOC (7223)

El camino de vuelta, hacia Amplia. La ruta es el mismo texto que el puerto 4789. El puerto decide la dirección.

`workOrderCompletionStatus` elige la API de Amplia:

- Vacío o ausente: POST JSON `serviceProvisioningStatus` a `/api/voipActivationStatus`. El cuerpo lleva cliente, orden, número de directorio, id de contrato BSCS, `isVoIPActivated`, `isVoIPDeactivated` y el bloque SIP completo.
- Presente: POST JSON `WorkOrderInformation` a `/api/orderClosureConfirmation`. El cuerpo lleva cliente, orden, número de directorio, id de contrato BSCS, flag y fecha de cierre, y solo los SIP `option` y `sipOption`.

Amplia responde con `voipActivationStatus_response` o `orderClosureConfirmation_response`. Ambos se mapean de vuelta a `publishCustomerOrder_response` (`message`, `description`, cliente, orden, `dn`).

Amplia se llama con autenticación básica HTTP. El usuario en el YAML es `api`. La contraseña es una secure property Blowfish. El hostname es una IP porque el nombre DNS contiene un guion bajo, y este conector HTTP lo rechaza. El comentario de UAT1 llama a ese host `Amplia_DLO_Test`. El de prod lo llama `Amplia_DLO_Prod`.

La tercera rama escribe `message: "message this in an error"`. La decisión es un booleano de vacío, así que esa rama no corre en un request normal.

### Assign / design network resource (4771)

Paso directo SOAP de Ericsson Assignment Management.

APIkit SOAP expone las 19 operaciones de `AsgnMgmt_SVC.wsdl`: `submit`, `complete`, `cancel`, `reExecute`, `getReqData`, `getReqList`, `getReqStatus`, `getSvcLoc`, `getPrimaryObject`, `getPrimaryObjectDependencies`, `getReqCount`, `getSitePaths`, `findReqs`, `findPrimaryObjects`, `testSubmit`, `getModifiedInput`, `submitOperationList`, `testSubmitOperationList`, `getModifiedOperationList`.

Cada operación envía el sobre SOAP original con `POST /ADsoa/services/AsgnMgmt_Service` y devuelve el cuerpo SOAP. El header `SOAPAction` del llamador se reenvía. Cada flow generado también asigna una variable llamada `SOAPAction` con el literal `submit`. La implementación nunca lee esa variable.

Ante cualquier error el flow devuelve XML `{ message: "Pls review your request, it is not possible to process your transaction at this moment." }`.

`AsgnMgmt_Service.remote.sit1.wsdl` y `cal3g.wsdl` van empaquetados y no se usan. El WSDL en ejecución es `AsgnMgmt_SVC.wsdl`. Las direcciones dentro de los WSDL no son las del runtime. Las reemplazan los valores YAML `address` y `tstt.eai`.

### Get activation details (4153)

Datos de la orden y del cliente hacia Ericsson Granite, para que Granite devuelva los elementos de red asignados al servicio.

El originador del request está fijo en `EOC`, con timestamp y `webAuthenticationToken` `0000`. `customerServiceInfo` elige la forma del request:

- Presente: se envían orden, cliente y servicio. El tipo de servicio se lee del campo `serviceTye`.
- Ausente: solo orden y cliente. Es el camino de activación nueva.

Las dos ramas llaman al SOAP `getActivation` de `ActivationDetailsService`. La respuesta JSON es `getActivationDetails_response`:

- `networkElementInfo`: equipo, nodo, shelf, slot, puerto, canal, red, región, tipo de OLT Calix, sitio y puerto FDH, sitio NAP, equipo, puerto, cantidad, latitud y longitud, splitter y puerto del splitter.
- `circuitInfo`: id y tipo de circuito, elementos y sitios A y Z, nombre del path, `isLastCustomerOverMDUONT`.
- `cpeInfo`: copiado del cuerpo SOAP.
- `serviceInfo`: `data`, `voice` y una lista `video` (puerto ethernet, VLAN, vb, path IPTV, id de path de circuito, slot ONT, código de servicio, perfil multicast, acción de tag).
- `locationInfo`: bloque geográfico, edificio, host/rem, central, nombre de la ubicación del cliente.
- `ErrorHandler`: timestamp actual, `retunrCode`, `returnMessae`.

El elemento SOAP que lee el mapeo está escrito `getActivactionResponse`. Esas grafías son el contrato.

### Validate network resource feasibility (3565)

Factibilidad de una dirección hacia Ericsson Granite. Granite responde con la red de acceso Amplia que puede servir esa dirección.

El JSON trae nombre y número de dirección, ciudad, país, línea de negocio del cliente, latitud y longitud, id del terminal de servicio, y cuatro booleanos: `fetchONTList`, `fetchServingTermPorts`, `fetchTechnologyDetails`, `fetchVendorDetails`. El originador es `EOC`. La operación SOAP es `submitFC` en `FCService`.

La respuesta JSON es `validateNetworkResourceFeasibility_response`, una lista de sitios FAT. Cada sitio incluye puertos del terminal de servicio, puertos del splitter, tecnología de acceso, vendor, modelo de OLT, modelos CPE/ONT y `ampliaNetwork`. `isMDUUnit`, `isSecondaryCustomer` y `ampliaNetwork` se devuelven como string. `ErrorHandler` lleva el timestamp del header de Granite, `returnCode` y `returnMessage`. El mapeo lee el elemento de backend `serviceFeasbility`.

## Comportamiento compartido

Customer order information y publish del puerto 4789 comparten un object store en memoria llamado `Object_store`. No es persistente. El TTL de cada entrada es `objectStore.entryTTL` (120000 ms) y el barrido de expiración es `objectStore.expirationInterval` (180000 ms) en todos los archivos de ambiente. Un reinicio lo borra. Un segundo nodo Mule no lo ve.

Un duplicado devuelve este JSON de error HTTP:

```json
{ "customerOrderInformation_response": { "message": "ERROR", "description": "Looks like the order has been already proceesed, pls review it on SL" } }
```

Publish del puerto 4789 usa la misma frase bajo `publishCustomerOrder_response`. "SL" es Streamline.

Un timeout SOAP en esos dos flows devuelve `message: "ERROR"` y `description: "Looks like the server is taking to long to respond, this can be caused by either poor connectivity or an error with our servers. Please try again in a while"`. Ese cuerpo de error se escribe igual en la respuesta HTTP de error.

La aplicación no tiene schedulers.

## Configuración

`global.xml` carga `config/${mule.env}-config.yaml` y lo descifra con `${mule.key}` (Blowfish). Los archivos de la aplicación son `local`, `dev2`, `sit1`, `sit2`, `uat1`, `uat2`, `preprod` y `prod`. Los puertos, las rutas y las direcciones de backend de abajo salen de esos YAML. `mule.env` y `mule.key` no están dentro de la aplicación.

### Hosts por ambiente

Todos los listeners de un ambiente se enlazan al host listener. `0.0.0.0` significa todas las interfaces de ese runtime. El host SOAP de asignación es el hostname que la aplicación publica para el puerto 4771 (`loadBalancer.hostname`).

| Ambiente | Host listener | Host SOAP de asignación |
|---|---|---|
| uat1 | `maumuladm1.corp.tstt.local` | `maumuladm1.corp.tstt.local` |
| uat2 | `maumuladm2.corp.tstt.local` | `maumuladm2.corp.tstt.local` |
| sit1 | `maumultst1.corp.tstt.local` | `maumultst1.corp.tstt.local` |
| sit2 | `0.0.0.0` | `maumults2app.corp.tstt.local` |
| dev2 | `MUL-NDEV-APP` | `0.0.0.0` |
| preprod | `0.0.0.0` | `0.0.0.0` |
| prod | `0.0.0.0` | `maumulmgr1.corp.tstt.local` |
| local | `0.0.0.0` | `maumulmgr1.corp.tstt.local` |

La URL de un llamador es `http://{host listener}:{puerto}{ruta}`.

Customer order de UAT1, desde `uat1-config.yaml`: `http://maumuladm1.corp.tstt.local:4764/serviceManagement/customerOrderInformation`.

Prod escucha en todas las interfaces, así que `prod-config.yaml` no nombra un hostname de llamador para el puerto 4764. La dirección SOAP de assignment management que sí publica es `http://maumulmgr1.corp.tstt.local:4771`. `maumulmgr1.corp.tstt.local` es la capa Mule de prod. El balanceador de Camel en la lámina de arquitectura del 2 de diciembre de 2026 es `meaum1mgr1.corp.tstt.local`.

`dev2` es la excepción. `dev2-config.yaml` pone el host listener en `MUL-NDEV-APP`, un nombre de equipo y no un nombre `corp.tstt.local`. El mismo texto es el host listener de dev2 en las otras aplicaciones de UAT1. No resuelve desde esta red. El listener HTTP se enlaza a ese nombre, así que el runtime de dev2 tiene que resolverlo a una de sus propias direcciones. El host SOAP de asignación en este archivo es `0.0.0.0`, así que la dirección publicada para el puerto 4771 es `http://0.0.0.0:4771`.

### Backends

| Ambiente | Activación Granite | Factibilidad Granite | Asignación EAI | Customer order information | Publish customer order | Amplia |
|---|---|---|---|---|---|---|
| uat1, uat2, sit1, dev2, preprod | `http://10.85.119.183:8570/ActivationDetailsBean/ActivationDetailsService` | `http://10.85.119.183:8580/FeasibilityCheck/FCService` | `http://10.85.119.183:7280/ADsoa/services/AsgnMgmt_Service` | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/receiveServiceConfigInfo` | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/receiveServiceInstallationConfirmation` | `http://192.168.55.47:8012` |
| sit2, última ejecución | `http://10.85.119.183:8570/ActivationDetailsBean/ActivationDetailsService` | `http://10.85.119.183:8580/FeasibilityCheck/FCService` | `http://10.85.119.183:7280/ADsoa/services/AsgnMgmt_Service` | `http://10.85.13.16:9002/cwf/services/receiveServiceConfigInfo` | `http://10.85.13.16:9002/cwf/services/receiveServiceInstallationConfirmation` | `http://192.168.87.37:8012` |
| prod | `http://maueaiappf.corp.tstt.local:8570/ActivationDetailsBean/ActivationDetailsService` | `http://maueaiappf.corp.tstt.local:8570/FeasibilityCheck/FCService` | `http://maueaiappf.corp.tstt.local:7280/ADsoa/services/AsgnMgmt_Service` | `http://uws.corp.tstt.local:7003/cwf/services/receiveServiceConfigInfo` | `http://uws.corp.tstt.local:7003/cwf/services/receiveServiceInstallationConfirmation` | `http://192.168.87.35:8012` |
| local | `http://10.85.119.183:8570/ActivationDetailsBean/ActivationDetailsService` | `http://10.85.119.183:8580/FeasibilityCheck/FCService` | `http://localhost:7280/ADsoa/services/AsgnMgmt_Service` | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/receiveServiceConfigInfo` | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/receiveServiceInstallationConfirmation` | `http://192.168.87.35:8012` |

Amplia son dos POST a ese host: `/api/voipActivationStatus` y `/api/orderClosureConfirmation`. El usuario de autenticación básica es `api`. El comentario YAML de `10.85.119.183` es `maueaiadm3_mgmt.corp.tstt.local`. Order Care de prod usa `uws.corp.tstt.local`, el host Ericsson UWS de la lámina de arquitectura. La factibilidad de prod usa el puerto 8570 en el mismo host que la activación. Todos los archivos que no son prod usan el puerto 8580 para factibilidad. La fila de SIT2 es la última configuración en ejecución. `sit2-config.yaml` sigue teniendo el host Order Care compartido de no producción y Amplia `192.168.55.47`. Los valores en ejecución salen de las tres propiedades de Runtime Manager de la sección de despliegues. Copiar el YAML sin esas propiedades restaura los backends incorrectos.

`local-config.yaml` apunta Amplia a la IP de prod y usa el valor de contraseña de prod. Su comentario sigue diciendo `Amplia_DLO_Test`.

### Exchange

Revisado en Exchange el 22 de diciembre de 2026. Esta aplicación es el asset HTTP API `e-amplia-adapter-api` en el business group Ericsson (`f944ce9c-dc41-445b-a40c-dba29b61dc68`). La versión del asset `2.0.0` está Stable y Not Validated. La versión de API es `v1 Private`. La publicó Christian Harris. La documentación de Home está vacía. El menú de tres puntos muestra Search for content y Delete versions. Download no aparece, y el asset no guarda un archivo RAML, OAS ni WSDL. Manage versions lista un solo patch, `2.0.0` Stable. La columna Instances está vacía. El registro de Exchange de la organización es `exchange/exchange.es.md`.

### Access Management

Revisado en Access Management el 22 de diciembre de 2026. Se exportaron Audit Logs de los business groups TSTT y Ericsson. El registro de la organización es `access-management/access-management.es.md`.

### Runtime Manager Servers

Revisado en Runtime Manager Servers el 22 de diciembre de 2026. El registro de la organización es `runtime-manager/servers.es.md`. Esta aplicación está en `mule-enterprise-4.4` en UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD y el grupo de servidores de PROD. No está en UAT2 `mule-enterprise-4.9`.

### Runtime Manager Alerts

Revisado en Runtime Manager Alerts el 23 de diciembre de 2026. El registro de la organización es `runtime-manager/alerts.es.md`. UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD y PROD muestran cada uno `You currently do not have any alerts.` No hay definición de alerta ni destinatario. Esta lista es distinta de la pestaña Alerts History de la aplicación.

### Properties de servidor de Runtime Manager

Revisado en las Properties de servidor de Runtime Manager el 23 de diciembre de 2026. El registro de la organización es `runtime-manager/server-properties.es.md`. Custom Properties está vacía en cada target abierto. Discovered Properties está apagada. `mule.key` y `mule.env` no están en esas páginas. El valor de `mule.key` se entrega aparte.

### Tráfico del dashboard de Runtime Manager

Revisado en los dashboards de Runtime Manager el 23 de diciembre de 2026. El registro de la organización es `runtime-manager/dashboard-traffic.es.md`. Las filas capturadas de UAT2 para esta aplicación mostraron Started y 0 / 0 / 0 en 3 Hours, 24 Hours y 7 Days. Las filas capturadas de SIT2 y PREPROD mostraron Unknown y 0 / 0 / 0 en los cuatro rangos. Las filas de nodo de PROD que se capturaron mostraron Unknown y 0 / 0 / 0. Esos ceros de un target Disconnected son respaldo para el punto 7. No prueban que el nodo no recibió requests.

## Despliegues

Revisado en Runtime Manager el 10 de diciembre de 2026. No existe un ambiente `local`. Todas las copias desplegadas son el mismo archivo: SHA-1 `8b9414da6bef9774d12ab3d2be91b446572a2a0f`. Runtime Manager lo nombra `e-amplia-adapter-api.jar`. El archivo de esta carpeta es `app_17269628_artifact.zip`, y ese SHA-1 se comprobó contra él. Runtime 4.4.0-20230724, agente 2.5.3, Java 11. El pom se compiló para 4.4.0-20230320. `log4j2.xml` escribe `$MULE_HOME/logs/e-amplia-adapter-api.log` a 10 MB, 10 archivos.

`Unknown` en la página Servers del 22 de diciembre de 2026 significa que el target estaba Disconnected. La columna Estado de la app es el último estado que Runtime Manager informó para ese despliegue.

| Ambiente | Id de aplicación | Target | Estado del target | Estado de la app | Última actualización | Host listener del YAML |
|---|---|---|---|---|---|---|
| UAT1 | 17269628 | `mule-enterprise-4.4`, Gateway | Running | Started | 2023-10-06 | `maumuladm1.corp.tstt.local` |
| UAT2 | 26931104 | `mule-enterprise-4.4`, Mule | Running | Started | 2026-01-09 | `maumuladm2.corp.tstt.local` |
| DEV2 | 17646722 | `mule-enterprise-4.4`, Gateway | Disconnected | Started | 2023-10-06 | `MUL-NDEV-APP` |
| SIT1 | 17647529 | `mule-enterprise-4.4`, Mule | Disconnected | Started | 2023-10-06 | `maumultst1.corp.tstt.local` |
| SIT2 | 17648740 | `mule-enterprise-4.4`, Mule | Disconnected | Started | 2025-02-13 | `0.0.0.0` |
| PREPROD | 17647213 | `mule-enterprise-4.4`, Gateway | Disconnected | Started | 2023-10-06 | `0.0.0.0` |
| PROD | 17554170 | `mule-enterprise-4.4`, grupo de servidores | Disconnected | Started | 2023-10-09 | `0.0.0.0` |

UAT2 también tiene un servidor desconectado `mule-enterprise-4.9` (Java 17). Esta aplicación no está desplegada ahí. El uptime de UAT2 el 10 de diciembre de 2026 era de 10 meses y 29 días.

PROD es un grupo de servidores de dos nodos, `mule-enterprise-4.4-node1` y `mule-enterprise-4.4-node2`. El 22 de diciembre de 2026 los dos nodos estaban Disconnected. Esta aplicación informó por última vez Started en los dos nodos. Coincide con la arquitectura: el Mule de prod son dos nodos detrás de `maumulmgr1.corp.tstt.local`.

Revisado en Runtime Manager PROD el 23 de diciembre de 2026. El registro de la organización es `runtime-manager/prod-console.es.md`. La página Applications y los dashboards de los dos nodos mostraron esta aplicación como `Unknown`. Date Modified era 2023-10-09 04:25:18. Las filas de nodo capturadas mostraron Mule Messages, Errors y Response Time en 0. Una captura posterior del dashboard del grupo mostró `No data to show`. Esa vista de consola es respaldo para la revisión de tráfico del punto 7 en los nodos.

El detalle de servidor de cada ambiente está en `runtime-manager/servers.es.md`.

Las propiedades de aplicación estaban vacías en UAT1, UAT2, DEV2, SIT1, PREPROD y PROD. SIT2 reemplaza tres valores del YAML:

| Propiedad | Valor en el runtime de SIT2 | `sit2-config.yaml` |
|---|---|---|
| `secure::tstt.esb.request.customerOrderInformation.address` | `http://10.85.13.16:9002/cwf/services/receiveServiceConfigInfo` | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/receiveServiceConfigInfo` |
| `secure::tstt.esb.request.publishCustomerOrder.address` | `http://10.85.13.16:9002/cwf/services/receiveServiceInstallationConfirmation` | `http://maueocadmpe1.corp.tstt.local:7001/cwf/services/receiveServiceInstallationConfirmation` |
| `secure::amplia.hostname.server` | `192.168.87.37` | `192.168.55.47` |

Una restauración de SIT2 tiene que volver a definir esas tres propiedades. El YAML solo apunta Order Care y Amplia a los hosts compartidos de no producción.

Revisado en Runtime Manager Settings el 23 de diciembre de 2026. Flow Monitoring está Enabled en UAT1, con el texto `Send Flow Monitoring data to the management plane to view.` Está Disabled en UAT2, DEV2, SIT1, SIT2, PREPROD y PROD, con el texto `Do not store any metadata.` Alerts History en cada despliegue muestra `There are no related alerts triggered.` El Logging de UAT1 y PROD agrega DEBUG para `org.mule.runtime.core.internal.processor.LoggerMessageProcessor`, `org.mule.service.http` y `org.mule.extension.http`. Cada fila de Logging guardada tiene un botón de cierre. UAT2, DEV2, SIT1, SIT2 y PREPROD no tienen categorías de Logging adicionales. La pestaña Logging sigue mostrando la fila vacía para agregar una categoría, con nivel INFO y el texto de ayuda `package.name`. Una restauración de UAT1 tiene que habilitar Flow Monitoring y definir esas tres categorías DEBUG. Una restauración de PROD tiene que definir esas mismas tres categorías DEBUG.

## Restaurar esta aplicación

Restaurar prod. Es el rollback del corte a Camel. Desplegar `app_17269628_artifact.zip` de esta carpeta. No recompilarlo, y no descomprimirlo para volver a comprimirlo. El object store está en memoria, así que no hay datos que restaurar. No hay schedulers ni keystore.

1. Instalar Mule EE 4.4.0-20230724 sobre Java 11 y aplicar una licencia vigente. La fecha de licencia registrada en el runtime de UAT1 es 18 de enero de 2024.
2. Desplegar `app_17269628_artifact.zip` tal cual. Su SHA-1 es `8b9414da6bef9774d12ab3d2be91b446572a2a0f`, el mismo archivo que Runtime Manager lista como `e-amplia-adapter-api.jar` en UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD y PROD.
3. Definir `mule.env` con el prefijo del YAML: `prod`, `uat1`, `uat2`, `sit1`, `sit2`, `preprod` o `dev2`. El nombre PREPROD de Anypoint es el valor `preprod`. Definir `mule.key` con la clave Blowfish original.
4. En prod, desplegar al grupo de servidores para que `mule-enterprise-4.4-node1` y `mule-enterprise-4.4-node2` ejecuten el jar. Los listeners se enlazan a `0.0.0.0`. Los puertos 4153, 3565, 4764, 4771, 4789 y 7223 tienen que estar libres en los dos nodos. Apuntar `maumulmgr1.corp.tstt.local` a esos nodos.
5. En UAT1, UAT2 y SIT1 el listener se enlaza a un nombre de máquina (`maumuladm1`, `maumuladm2`, `maumultst1`). La aplicación arranca solo cuando ese nombre resuelve a una dirección de ese runtime. En cualquier otra máquina, definir `tstt.esb.hostname.server` en `0.0.0.0` antes de arrancar.
6. En SIT2, definir las tres propiedades de Runtime Manager de la sección de despliegues. Sin ellas la aplicación llama a `maueocadmpe1.corp.tstt.local:7001` y a Amplia `192.168.55.47`.
7. Abrir la salida hacia la fila de backends de ese ambiente. Granite usa los puertos 8570 y 8580, EAI el 7280, Order Care el 7001, 7003 o 9002, y Amplia el 8012.

| Elemento | Ya registrado | Falta para arrancar |
|---|---|---|
| Desplegable | Un archivo. SHA-1 `8b9414da6bef9774d12ab3d2be91b446572a2a0f`. `requiredProduct` es `MULE_EE`, `minMuleVersion` es 4.4.0. | `app_17269628_artifact.zip` en esta carpeta. Desplegar ese archivo. Descomprimirlo y volver a comprimirlo cambia el SHA-1. |
| `mule.env` | Prefijo de archivo de la lista de arriba. | `-M-Dmule.env=prod` en el runtime que se restaura. |
| `mule.key` | No está en la aplicación. Las Properties de servidor de Runtime Manager del 23 de diciembre de 2026 no la listan. La `amplia.security.password` cifrada es `![AdgiOj55nVA=]` en uat1, uat2, sit1, sit2, dev2 y preprod, y `![10oLCXeXjyU=]` en prod y local. | La clave original, valor entregado aparte, o la contraseña de Amplia en claro escrita de nuevo en el YAML. Sin una de las dos, el puerto 7223 no puede autenticarse. Las otras cinco operaciones no usan esta contraseña. |
| Runtime | Mule EE 4.4.0-20230724, Java 11. | Una licencia vigente de Mule EE. Anypoint es opcional cuando `mule.env` y `mule.key` están en `wrapper.conf`. |
| Camino de entrada | Prod se enlaza a `0.0.0.0` y publica `http://maumulmgr1.corp.tstt.local:4771`. | El balanceador, el DNS y el firewall delante de los seis puertos. |

El archivo y este documento no arrancan la aplicación por sí solos. Hacen falta `mule.key` y una licencia vigente. Si los hosts Mule ya no existen, el balanceador también tiene que apuntar a los nodos nuevos.

## Archivos fuente

| Archivo | Rol |
|---|---|
| `global.xml` | Listeners, consumidores SOAP, cliente HTTP de Amplia, configuración de secure properties |
| `customer-order-information.xml` | Puerto 4764 |
| `publish-customer-order.xml` | Puertos 4789 y 7223 |
| `assign-design-resource-flow.xml` | Puerto 4771 |
| `get-activations-details.xml` | Puerto 4153 |
| `validate-network-resource-feasability.xml` | Puerto 3565 |
| `config/*-config.yaml` | Un archivo por ambiente |
| `dwl/*.dwl` | Mapeos de request y response |
| `api/*.wsdl` | Contratos de Granite, Order Care y Assignment Management |
