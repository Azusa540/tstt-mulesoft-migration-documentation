# e-pplsoft-inv-proxy-api

| Campo                    | Valor                                                                                                                                                                                                                                                                                                                                              |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Aplicación               | e-pplsoft-inv-proxy-api                                                                                                                                                                                                                                                                                                                            |
| Rol                      | Paso directo de reserva de CPE de PeopleSoft para `reserveCPE`                                                                                                                                                                                                                                                                                     |
| Runtime de Mule          | 4.4                                                                                                                                                                                                                                                                                                                                                |
| Versión de la aplicación | 1.0.0                                                                                                                                                                                                                                                                                                                                              |
| Descripción              | Aplicación Mule con dos flows, `api-main` y `reserveCPE:\soapkit-config`. El llamador envía la operación PeopleSoft `reserveCPE` a `/PeopleSoftInvReserveWS`. El flow reenvía ese sobre SOAP a PeopleSoft Inventory `T_RESERVE` y devuelve la respuesta de PeopleSoft. Registra el flow de la operación en API Manager mediante API Autodiscovery. |

## Qué hace

La aplicación tiene una llamada de entrada y una llamada de backend.

El llamador envía la operación `reserveCPE` de PeopleSoft Integration Broker a `/PeopleSoftInvReserveWS`. El flow guarda el sobre SOAP original, hace POST de ese sobre a PeopleSoft Inventory y devuelve el cuerpo de PeopleSoft. CPE aquí es el equipo de la orden: un tipo y una cantidad. La documentación del servicio en el WSDL es `CPE Reservation`.

El puerto del listener es 18085 en todos los archivos de ambiente. La ruta es `/PeopleSoftInvReserveWS` en todos. `main.xml` no define `allowedMethods` en el listener. No hay RAML ni OpenAPI. El contrato que publica esta aplicación es `api/T_RESERVE.1.wsdl`, cargado por APIkit SOAP.

`T_RESERVE.1.wsdl` es el contrato publicado y también la forma de la llamada que recibe PeopleSoft. El flow no mapea campos. El servicio es `reserveCPE`. El puerto es `T_RESERVE_Port`. La operación es `reserveCPE`, y el SOAP action es `reserveCPE.v1`. El target namespace es `http://xmlns.oracle.com/Enterprise/Tools/services/reserveCPE.1`. La dirección dentro del WSDL es `http://192.168.29.60:10000/PSIGW/PeopleSoftServiceListeningConnector`. APIkit reemplaza la dirección publicada en runtime por `http://{loadBalancer.hostname}:{port}`. El POST a PeopleSoft usa `tstt.peoplesoft.hostname`, `tstt.peoplesoft.port` y `tstt.peoplesoft.path`. Esa ruta es `PSIGW/PeopleSoftServiceListeningConnector/T_RESERVE`.

Las propiedades del listener están bajo `tstt.esb`. Las del cliente PeopleSoft están bajo `tstt.peoplesoft`. El host que APIkit escribe en la dirección del WSDL es `loadBalancer.hostname`.

`api/T_ASSIGN.1.wsdl` está empaquetado en la aplicación. El router SOAP no lo carga. La operación `assignCPE` no tiene flow.

## Operación

El listener no define read timeout. El request HTTP a PeopleSoft no define `responseTimeout`. La llamada no está envuelta en `until-successful`. Cada request entrante ejecuta un POST.

| Flow | Puerto | Ruta | Payload del llamador | Backend |
|---|---|---|---|---|
| `api-main` y `reserveCPE:\soapkit-config` | 18085 | `/PeopleSoftInvReserveWS` | SOAP `reserveCPE` | HTTP POST `PSIGW/PeopleSoftServiceListeningConnector/T_RESERVE` |

`api-main` es el listener HTTP y el router SOAP. `reserveCPE:\soapkit-config` es la implementación que APIkit llama para esa operación. El host del listener de cada ambiente está en la tabla de hosts. `global.xml` es configuración de conectores. No es un punto de entrada.

### Reserve CPE

Reserva de equipo en el domicilio del cliente, respondida por PeopleSoft Inventory `T_RESERVE`.

Ejemplo, con el host listener de UAT1: `http://maumuladm1.corp.tstt.local:18085/PeopleSoftInvReserveWS`. El mismo puerto y la misma ruta valen en todos los ambientes. Sustituir el host del listener con la tabla de hosts. Prod y preprod escuchan en todas las interfaces y publican `http://maumulmgr1.corp.tstt.local:18085/PeopleSoftInvReserveWS`.

APIkit SOAP expone `reserveCPE` en el servicio `reserveCPE`, puerto `T_RESERVE_Port`. El SOAP action del WSDL es `reserveCPE.v1`.

Antes de que corra el router, `api-main` guarda el payload del listener en `originalPayload`. El POST a PeopleSoft envía esa variable como cuerpo. Los bytes que recibe PeopleSoft son el sobre que envió el llamador. Un header WS-Security dentro de ese sobre se reenvía con él. El request HTTP no define header `SOAPAction` ni autenticación propia.

El elemento del request es `reserveCPE_Req` / `reserveCPE_Req_Part` / `T_RESERVE_REQ`. El namespace del envoltorio es `http://xmlns.oracle.com/Enterprise/Tools/schemas/reserveCPE_Req.VERSION_1`. El namespace de la parte es `http://dvpsfsnt.tstt.co.tt:10000/PeopleSoftServiceListeningConnector/reserveCPE_Req_Part.VERSION_1`. Ese namespace es el nombre del esquema. No es el host al que llama el flow. El flow reenvía estos campos dentro del sobre original.

| Campo | XSD |
|---|---|
| `BUSINESS_UNIT` | 5 caracteres. Letras mayúsculas, dígitos, espacios y puntuación |
| `T_ACTION_FLAG` | 1 carácter, el mismo juego de caracteres |
| `T_RESERVE_ARRAY` | Cero o más filas |
| `T_RESERVE_ARRAY` / `T_CPE_TYPE` | 32 caracteres, el mismo juego de caracteres |
| `T_RESERVE_ARRAY` / `T_CPE_TYPE_QTY` | Entero, 15 dígitos |

`T_RESERVE_REQ` y cada `T_RESERVE_ARRAY` exigen el atributo `class="R"`, la marca de rowset de PeopleSoft. El flow no agrega ese atributo.

La URL de PeopleSoft que arma el request es:

`http://{tstt.peoplesoft.hostname}:{tstt.peoplesoft.port}/{tstt.peoplesoft.path}`

En UAT1 queda:

`http://mau-dvpsfsnt.corp.tstt.local:10500/PSIGW/PeopleSoftServiceListeningConnector/T_RESERVE`

En prod el host es `psmauhcm.corp.tstt.local`. El puerto y la ruta son los mismos. La llamada es HTTP plano. El cliente no define contexto TLS.

Cuando PeopleSoft responde, el success response del listener escribe ese payload como cuerpo. El status es `attributes.additionalTransportData.statusCode`, o 200 cuando ese valor no está. Los headers de respuesta son `attributes.protocolHeaders`, o un mapa vacío cuando ese valor no está.

El elemento del response es `reserveCPE_Res` / `reserveCPE_Res_Part` / `T_RESERVE_RES`. El namespace de la parte es `http://xmlns.oracle.com/Enterprise/Tools/schemas/reserveCPE_Res_Part.VERSION_1`. El flow no lee estos campos.

| Campo | XSD |
|---|---|
| `T_SUCCESS_FLAG` | 1 carácter. Letras mayúsculas, dígitos, espacios y puntuación |
| `T_RESERVE_ARRAY` | Cero o más filas, cada una con `class="R"` |
| `T_RESERVE_ARRAY` / `T_CPE_TYPE` | 32 caracteres |
| `T_RESERVE_ARRAY` / `T_CPE_TYPE_QTY` | Entero, 15 dígitos |

`reserveCPE:\soapkit-config` no tiene error handler. Una llamada fallida a PeopleSoft la atiende el error response del listener de `api-main`. Esa respuesta devuelve el payload del error. El status es `attributes.additionalTransportData.statusCode`, o 500 cuando ese valor no está. El cuerpo no es un `reserveCPE_Res` armado por esta aplicación.

El WSDL declara un username token de WS-Security en `reserveCPE`. La contraseña de ese token es opcional. El flow no revisa el token. Un token en el sobre del llamador llega a PeopleSoft porque se reenvía el cuerpo original.

El flow registra el payload dentro de `reserveCPE:\soapkit-config` en DEBUG, con el texto `Incoming request:`, y registra la respuesta de PeopleSoft en DEBUG, con el texto `Response given to API consumer:`. El log de entrada corre después del router, así que escribe el payload que APIkit pasó al flow. El cuerpo del POST es `originalPayload`, guardado antes del router. `log4j2.xml` deja `org.mule.runtime.core.internal.processor.LoggerMessageProcessor` en INFO. UAT1 y PROD suben ese logger, `org.mule.service.http` y `org.mule.extension.http` a DEBUG, así que esas líneas DEBUG se escriben en UAT1 y PROD. DEV2, SIT1, SIT2 y PREPROD no tienen categorías de Logging adicionales. La aplicación no tiene scheduler.

### Contrato assign empaquetado

`T_ASSIGN.1.wsdl` describe `assignCPE`, SOAP action `assignCPE.v1`, servicio `assignCPE`, puerto `T_ASSIGN_Port`. La documentación del WSDL es `CPE Assign`. Su dirección SOAP es la misma `http://192.168.29.60:10000/PSIGW/PeopleSoftServiceListeningConnector` del WSDL de reserva. La configuración del router SOAP nombra solo `T_RESERVE.1.wsdl`.

El request de assign es `T_ASSIGN_REQ`: `BUSINESS_UNIT` (5), `T_ACTION_FLAG` (1), `ORDER_NO` (10), `T_BRM_ACCT_NBR` (16), `T_FIRST_NAME` (40), `T_LAST_NAME` (40), y cero o más filas `T_ASSIGN_ARRAY`. Cada fila tiene `T_CPE_TYPE` (32), `T_SERIAL_NO` (32), `T_MAC_ADDRESS` (32) y `T_CPE_MODEL` (30). `T_ASSIGN_REQ` y cada fila exigen `class="R"`. La secuencia del response de assign es `T_SUCCESS_FLAG`. `DESCR2000_TypeDef` está declarado en `assignCPE_Res_Part.VERSION_1.xsd` y no es un elemento de `T_ASSIGN_RES`.

## Configuración

`global.xml` carga `config/${mule.env}-config.yaml` con `configuration-properties`. Los valores están en texto plano. El archivo no usa una configuración de secure properties, y el YAML no contiene placeholders `secure::` ni texto cifrado Blowfish. Los archivos de la aplicación son `local`, `dev2`, `sit1`, `sit2`, `uat1`, `uat2`, `preprod` y `prod`. `mule.env` no está dentro de la aplicación. Se define en el runtime. `mule.key` no se usa.

| Configuración en `global.xml` | Qué es | Dónde la usa `main.xml` |
|---|---|---|
| `api-httpListenerConfig` | Conexión HTTP de entrada: host y puerto | `config-ref` en el listener |
| `soapkit-config` | APIkit SOAP: WSDL, servicio, puerto, dirección publicada | `config-ref` en el router SOAP |
| `HTTP_Request_configuration` | Conexión HTTP de salida a PeopleSoft: host y puerto | `config-ref` en el POST |
| Configuration properties | Qué archivo YAML cargar | Cada valor `${...}` |
| API Autodiscovery | Registra el flow de la operación en API Manager | `flowRef="reserveCPE:\soapkit-config"` |

### api-httpListenerConfig

Este es el socket al que se conecta el llamador. La ruta no forma parte de él. La ruta es `${tstt.esb.hostname.path}` en el elemento listener.

| Parámetro | Propiedad | Valor en UAT1 |
|---|---|---|
| Host | `tstt.esb.hostname.server` | `maumuladm1.corp.tstt.local` |
| Puerto | `tstt.esb.hostname.port` | `18085` |

`0.0.0.0` significa todas las interfaces de ese runtime. El listener no tiene contexto TLS ni autenticación propia. Las políticas de API Manager, si las hay, se adjuntan por Autodiscovery.

### soapkit-config

Este es el contrato que ve el llamador. `wsdlLocation` es `T_RESERVE.1.wsdl`. El servicio es `reserveCPE`. El puerto es `T_RESERVE_Port`. La dirección es `http://` más `loadBalancer.hostname` más `tstt.esb.hostname.port`. Esa dirección reemplaza la dirección SOAP de dentro del WSDL. No es la dirección de enlace del listener, y no es la URL de PeopleSoft.

### HTTP_Request_configuration

Este es el cliente de PeopleSoft. La ruta del POST es `${tstt.peoplesoft.path}` en el elemento request. La conexión define solo el host y el puerto.

| Parámetro | Propiedad | Valor en todos los archivos de ambiente |
|---|---|---|
| Puerto | `tstt.peoplesoft.port` | `10500` |
| Ruta | `tstt.peoplesoft.path` | `PSIGW/PeopleSoftServiceListeningConnector/T_RESERVE` |

El host es `tstt.peoplesoft.hostname`. Cambia por ambiente y está en la tabla de backend.

### Hosts por ambiente

El listener se enlaza a `tstt.esb.hostname.server` y `tstt.esb.hostname.port`. `0.0.0.0` significa todas las interfaces de ese runtime. La dirección SOAP que publica APIkit usa `loadBalancer.hostname` y el mismo puerto.

| Ambiente | Host listener | Puerto | Host SOAP publicado |
|---|---|---|---|
| uat1 | `maumuladm1.corp.tstt.local` | 18085 | `maumuladm1.corp.tstt.local` |
| uat2 | `maumuladm2.corp.tstt.local` | 18085 | `maumuladm2.corp.tstt.local` |
| sit1 | `maumultst1.corp.tstt.local` | 18085 | `maumultst1.corp.tstt.local` |
| sit2 | `maumults2app.corp.tstt.local` | 18085 | `maumults2app.corp.tstt.local` |
| dev2 | `MUL-NDEV-APP` | 18085 | `maumulmgr1.corp.tstt.local` |
| preprod | `0.0.0.0` | 18085 | `maumulmgr1.corp.tstt.local` |
| prod | `0.0.0.0` | 18085 | `maumulmgr1.corp.tstt.local` |
| local | `localhost` | 18085 | `maumulmgr1.corp.tstt.local` |

La URL de un llamador es `http://{host listener}:{puerto}/PeopleSoftInvReserveWS`.

`maumulmgr1.corp.tstt.local` es el tier Mule de prod. Prod, preprod, dev2 y local publican `http://maumulmgr1.corp.tstt.local:18085/PeopleSoftInvReserveWS`. Prod y preprod escuchan en todas las interfaces. Dev2 escucha en `MUL-NDEV-APP`. Local escucha en `localhost`.

`dev2` define el host listener como `MUL-NDEV-APP`, un nombre de equipo y no un nombre `corp.tstt.local`. El mismo string es el host listener de dev2 en las otras aplicaciones de UAT1. El listener HTTP se enlaza a ese nombre, así que el runtime de dev2 tiene que resolverlo a una de sus propias direcciones.

### Backend

PeopleSoft es HTTP plano en el puerto 10500. La ruta es `PSIGW/PeopleSoftServiceListeningConnector/T_RESERVE` en todos los archivos de ambiente.

| Ambientes | Host de PeopleSoft |
|---|---|
| uat1, uat2, sit1, sit2, dev2, preprod, local | `mau-dvpsfsnt.corp.tstt.local` |
| prod | `psmauhcm.corp.tstt.local` |

`local-config.yaml` llama a `mau-dvpsfsnt.corp.tstt.local`, el mismo host que los demás archivos de no producción.

`dev2-config.yaml`, `sit1-config.yaml`, `sit2-config.yaml`, `uat2-config.yaml` y `preprod-config.yaml` llevan el comentario `hostname cannot have "-" in name` en `tstt.peoplesoft.hostname`. El valor de esa línea es `mau-dvpsfsnt.corp.tstt.local`.

Los archivos YAML no contienen usuario ni contraseña.

### API Manager

`global.xml` registra `reserveCPE:\soapkit-config` con API Autodiscovery, `ignoreBasePath="true"`. El id es `api.id` y cambia por ambiente. `local` usa el id de UAT1.

Revisado en API Manager el 22 de diciembre de 2026. Organización `f944ce9c-dc41-445b-a40c-dba29b61dc68`. La lista de cada ambiente muestra esta API con Runtime Mule 4, versión v1 y Client Applications 0. Error Rate y Total Requests muestran No data. En la lista de SIT1 esas dos celdas se ven en blanco. La lista de DEV2 muestra el tipo de endpoint `http` en minúsculas; las demás listas muestran `Http`.

Cada resumen abierto muestra Type HTTP, Asset Version 2.0.0 (Latest), Implementation URI N/A, API Label `-`, API Version v1, API Status Unregistered, Consumer Endpoint N/A y Mule Version 4.4.0. El aviso dice que la API todavía tiene que conectarse a la aplicación Mule con Autodiscovery. Key Metrics solo ofrece un enlace a la experiencia enhanced. No se abrieron las páginas Settings.

| Ambiente | Instancia | Creada | Políticas | SLA tiers | Contratos | Alertas |
|---|---|---|---|---|---|---|
| UAT1 | `18996594` | 09-28-2023 09:45 | ninguna | ninguno | ninguno | ninguna |
| UAT2 | `19022313` | 10-06-2023 13:47 | ninguna | ninguno | ninguno | ninguna |
| SIT1 | `19022310` | 10-06-2023 13:46 | ninguna | ninguno | ninguno | ninguna |
| SIT2 | `19022312` | 10-08-2023 13:46 | ninguna | ninguno | ninguno | ninguna |
| DEV2 | `19022308` | 10-06-2023 15:44 | ninguna | ninguno | ninguno | ninguna |
| PREPROD | `19022309` | 10-06-2023 13:45 | ninguna | ninguno | ninguno | ninguna |
| PROD | `19004960` | 09-29-2023 10:12 | ninguna | ninguno | ninguno | ninguna |

La instancia de UAT2 `19022313` existe en API Manager. Runtime Manager UAT2 no tiene un despliegue de esta aplicación. La instancia está Unregistered, Implementation URI N/A, Consumer Endpoint N/A y Client Applications 0.

Las páginas de políticas no muestran políticas automatizadas ni políticas de instancia. Las páginas de SLA muestran `There are no SLA tiers for this instance`. Las páginas de contratos muestran `Api instance contracts (0)` y `Group contracts (0)`, con `There are no contracts for this instance`. No se registra nombre ni dueño de aplicación cliente porque no hay contrato listado. Las páginas de alertas muestran `No alerts available for this instance`.

No se capturó Analytics de los últimos 90 días. El resumen clásico y las listas de instancias no muestran conteos de peticiones. Runtime Manager PROD está Disconnected, así que `No data` en la lista de PROD no prueba que no haya tráfico.

### Exchange

Revisado en Exchange el 22 de diciembre de 2026. Esta aplicación es el asset HTTP API `e-pplsoft-inv-proxy-api` en el business group Ericsson (`f944ce9c-dc41-445b-a40c-dba29b61dc68`). La versión del asset `2.0.0` está Stable y Not Validated. La versión de API es `v1 Private`. La publicó Christian Harris. La documentación de Home está vacía. El menú de tres puntos muestra Search for content y Delete versions. Download no aparece, y el asset no guarda un archivo RAML, OAS ni WSDL. Manage versions lista un solo patch, `2.0.0` Stable, con las siete instancias de API Manager de la tabla de arriba, incluida UAT2 `19022313`. El registro de Exchange de la organización es `exchange/exchange.es.md`.

### Access Management

Revisado en Access Management el 22 de diciembre de 2026. Se exportaron Audit Logs de los business groups TSTT y Ericsson. El registro de la organización es `access-management/access-management.es.md`.

### Runtime Manager Servers

Revisado en Runtime Manager Servers el 22 de diciembre de 2026. El registro de la organización es `runtime-manager/servers.es.md`. Esta aplicación está en `mule-enterprise-4.4` en UAT1, DEV2, SIT1, SIT2, PREPROD y el grupo de servidores de PROD. Informó por última vez Stopped en cada uno de esos targets. UAT2 no la lista en `mule-enterprise-4.4` ni en `mule-enterprise-4.9`.

### Runtime Manager Alerts

Revisado en Runtime Manager Alerts el 23 de diciembre de 2026. El registro de la organización es `runtime-manager/alerts.es.md`. UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD y PROD muestran cada uno `You currently do not have any alerts.` No hay definición de alerta ni destinatario. Esta lista es distinta de las alertas de instancia de API Manager de la tabla de arriba, y de la pestaña Alerts History de la aplicación.

### Properties de servidor de Runtime Manager

Revisado en las Properties de servidor de Runtime Manager el 23 de diciembre de 2026. El registro de la organización es `runtime-manager/server-properties.es.md`. Custom Properties está vacía en cada target abierto. Discovered Properties está apagada. `mule.env` no está en esas páginas. Esta aplicación no usa `mule.key`.

### Tráfico del dashboard de Runtime Manager

Revisado en los dashboards de Runtime Manager el 23 de diciembre de 2026. El registro de la organización es `runtime-manager/dashboard-traffic.es.md`. Esta aplicación no está listada en UAT2. Las filas capturadas de SIT2 y PREPROD mostraron Unknown y 0 / 0 / 0 en los cuatro rangos. Las filas del nodo 2 de PROD mostraron Unknown y 0 / 0 / 0 en los cuatro rangos. El nodo 1 de PROD en 3 Hours y 24 Hours mostró Unknown y 0 / 0 / 0. Esos ceros de un target Disconnected son respaldo para el punto 7. No prueban que el nodo no recibió requests.

## Despliegues

Revisado en Runtime Manager el 11 de diciembre de 2026. No existe un ambiente `local`. Todas las copias abiertas son el mismo archivo: SHA-1 `f54472515326770611eb7ae72879c134459b8fc6`. Runtime Manager lo nombra `e-pplsoft-inv-proxy-api.jar`. El archivo de esta carpeta es `app_17284851_artifact.zip`, y ese SHA-1 se comprobó contra él. Runtime 4.4.0-20230724, agente 2.5.3, Java 11. El pom se compiló para 4.4.0-20230320. Las coordenadas Maven son `f944ce9c-dc41-445b-a40c-dba29b61dc68:e-pplsoft-inv-proxy-api:1.0.0`. `log4j2.xml` escribe `$MULE_HOME/logs/e-pplsoft-inv-proxy-api.log` a 10 MB, 10 archivos. `exchange-docs/home.md` está vacío.

`Unknown` en la página Servers del 22 de diciembre de 2026 significa que el target estaba Disconnected. La columna Estado de la app es el último estado que Runtime Manager informó para ese despliegue. Esta aplicación informó por última vez Stopped en cada ambiente donde está desplegada.

| Ambiente | Id de aplicación | Target | Estado del target | Estado de la app | Última actualización | Host listener del YAML |
|---|---|---|---|---|---|---|
| UAT1 | 17284851 | `mule-enterprise-4.4`, Gateway | Running | Stopped | 2023-10-06 | `maumuladm1.corp.tstt.local` |
| DEV2 | 17666397 | `mule-enterprise-4.4`, Gateway | Disconnected | Stopped | 2023-10-06 | `MUL-NDEV-APP` |
| SIT1 | 17666419 | `mule-enterprise-4.4`, Mule | Disconnected | Stopped | 2023-10-06 | `maumultst1.corp.tstt.local` |
| SIT2 | 17666444 | `mule-enterprise-4.4`, Mule | Disconnected | Stopped | 2023-10-06 | `maumults2app.corp.tstt.local` |
| PREPROD | 17666381 | `mule-enterprise-4.4`, Gateway | Disconnected | Stopped | 2023-10-06 | `0.0.0.0` |
| PROD | 17556198 | `mule-enterprise-4.4`, grupo de servidores | Disconnected | Stopped | 2023-10-06 | `0.0.0.0` |

UAT2 no tiene un despliegue de esta aplicación. La lista de aplicaciones de UAT2, ordenada por nombre, muestra `e-minerva-proxy-api` y después `e-sl-adapter-api`. Esta aplicación no está entre las dos. `uat2-config.yaml` sigue en el archivo. UAT2 también tiene un servidor desconectado `mule-enterprise-4.9` (Java 17, runtime 4.9.9). En la revisión del 11 de diciembre de 2026 las aplicaciones de `mule-enterprise-4.4` mostraban Started. Esta aplicación no está en ninguno de los dos targets.

PROD es un grupo de servidores de dos nodos, `mule-enterprise-4.4-node1` y `mule-enterprise-4.4-node2`. El 22 de diciembre de 2026 los dos nodos estaban Disconnected. Esta aplicación informó por última vez Stopped en los dos nodos. Coincide con la arquitectura: el Mule de prod son dos nodos detrás de `maumulmgr1.corp.tstt.local`.

Revisado en Runtime Manager PROD el 23 de diciembre de 2026. El registro de la organización es `runtime-manager/prod-console.es.md`. La página Applications y los dashboards de los dos nodos mostraron esta aplicación como `Unknown`. Date Modified era 2023-10-06 14:00:41. Las filas de nodo capturadas mostraron Mule Messages, Errors y Response Time en 0. Una captura posterior del dashboard del grupo mostró `No data to show`. Esa vista de consola es respaldo para la revisión de tráfico del punto 7 en los nodos.

El detalle de servidor de cada ambiente está en `runtime-manager/servers.es.md`. No se abrió la página Flows.

Las propiedades de aplicación estaban vacías en UAT1, DEV2, SIT1, SIT2, PREPROD y PROD.

Revisado en Runtime Manager Settings el 23 de diciembre de 2026. Flow Monitoring está Disabled en UAT1, DEV2, SIT1, SIT2, PREPROD y PROD, con el texto `Do not store any metadata.` Alerts History en cada despliegue muestra `There are no related alerts triggered.` El Logging de UAT1 y PROD agrega DEBUG para `org.mule.runtime.core.internal.processor.LoggerMessageProcessor`, `org.mule.service.http` y `org.mule.extension.http`. Cada fila de Logging guardada tiene un botón de cierre. DEV2, SIT1, SIT2 y PREPROD no tienen categorías de Logging adicionales. La pestaña Logging sigue mostrando la fila vacía para agregar una categoría, con nivel INFO y el texto de ayuda `package.name`. UAT2 no tiene un despliegue de esta aplicación. Una restauración de UAT1 o de PROD tiene que definir esas tres categorías DEBUG.

## Restaurar esta aplicación

No hay scheduler, ni object store, ni keystore, ni propiedad cifrada. Las propiedades de aplicación estaban vacías en todos los ambientes desplegados.

1. Instalar Mule EE 4.4.0-20230724 sobre Java 11 y aplicar una licencia vigente. El pom se compiló para 4.4.0-20230320.
2. Desplegar `app_17284851_artifact.zip` tal cual. Su SHA-1 es `f54472515326770611eb7ae72879c134459b8fc6`, el mismo archivo que Runtime Manager lista como `e-pplsoft-inv-proxy-api.jar` en UAT1, DEV2, SIT1, SIT2, PREPROD y PROD. No descomprimirlo para volver a comprimirlo. UAT2 no tiene un despliegue de esta aplicación. Cada copia desplegada informó por última vez Stopped. El gateway de UAT1 `mule-enterprise-4.4` está Running.
3. Definir `mule.env` con el prefijo del YAML: `prod`, `uat1`, `uat2`, `sit1`, `sit2`, `preprod` o `dev2`. El nombre PREPROD de Anypoint es el valor `preprod`. No hace falta `mule.key`. Las propiedades están en texto plano.
4. En prod, desplegar al grupo de servidores para que `mule-enterprise-4.4-node1` y `mule-enterprise-4.4-node2` ejecuten el jar. El listener se enlaza a `0.0.0.0`. El puerto 18085 tiene que estar libre en los dos nodos. Apuntar `maumulmgr1.corp.tstt.local` a esos nodos. La dirección SOAP publicada es `http://maumulmgr1.corp.tstt.local:18085/PeopleSoftInvReserveWS`. Prod llama a PeopleSoft en `psmauhcm.corp.tstt.local:10500`.
5. En UAT1 el listener se enlaza a `maumuladm1.corp.tstt.local` en el puerto 18085. SIT1 se enlaza a `maumultst1` y SIT2 a `maumults2app`, los dos en 18085. La aplicación arranca en ese host solo cuando el nombre resuelve a una dirección de ese runtime. En cualquier otra máquina, definir `tstt.esb.hostname.server` en `0.0.0.0` antes de arrancar. Esos ambientes llaman a PeopleSoft en `mau-dvpsfsnt.corp.tstt.local:10500`. `uat2-config.yaml` se enlaza a `maumuladm2` en 18085. Runtime Manager UAT2 no lista esta aplicación.
6. En dev2 el host listener es `MUL-NDEV-APP`. En preprod el listener es `0.0.0.0`. Los dos publican `http://maumulmgr1.corp.tstt.local:18085/PeopleSoftInvReserveWS` y llaman a `mau-dvpsfsnt.corp.tstt.local:10500`.
7. Abrir la salida HTTP hacia el host de PeopleSoft de ese ambiente, puerto 10500. Prod es `psmauhcm.corp.tstt.local`. Los demás archivos YAML de esta aplicación son `mau-dvpsfsnt.corp.tstt.local`.
8. API Autodiscovery registra `reserveCPE:\soapkit-config` con el `api.id` de la tabla de API Manager. El runtime tiene que alcanzar Anypoint Platform para ese id, o hay que cambiar `api.id` a una instancia que exista.

| Elemento | Ya registrado | Falta para arrancar |
|---|---|---|
| Desplegable | Un archivo. SHA-1 `f54472515326770611eb7ae72879c134459b8fc6`. Versión 1.0.0. `requiredProduct` es `MULE_EE`, `minMuleVersion` es 4.4.0. El mismo jar en UAT1, DEV2, SIT1, SIT2, PREPROD y PROD. Cada copia desplegada informó por última vez Stopped. UAT2 no tiene despliegue. | `app_17284851_artifact.zip` en esta carpeta. Desplegar ese archivo. Descomprimirlo y volver a comprimirlo cambia el SHA-1. |
| `mule.env` | Prefijo de archivo de la lista de arriba. | `-M-Dmule.env=prod` en el runtime que se restaura. |
| `mule.key` | No se usa. `global.xml` carga el YAML con `configuration-properties`. `secureProperties` está vacío. UAT1 y PROD no definen propiedades de runtime. | Nada para esta aplicación. La llamada a PeopleSoft no lleva contraseña de esta app. |
| Runtime | Mule EE 4.4.0-20230724, Java 11, agente 2.5.3. El pom apunta a 4.4.0-20230320. | Una licencia vigente de Mule EE. Anypoint hace falta mientras API Autodiscovery siga en `global.xml`. |
| Camino de entrada | Prod es el grupo de servidores `mule-enterprise-4.4-node1` y `mule-enterprise-4.4-node2`, los dos enlazados a `0.0.0.0:18085`, y publica `http://maumulmgr1.corp.tstt.local:18085/PeopleSoftInvReserveWS`. Preprod se enlaza a `0.0.0.0:18085`. UAT1 es `http://maumuladm1.corp.tstt.local:18085/PeopleSoftInvReserveWS`. | El balanceador, el DNS y el firewall delante del puerto 18085. Salida HTTP hacia PeopleSoft en el puerto 10500. |

Hace falta una licencia vigente para arrancar. Si los hosts Mule ya no existen, el balanceador también tiene que apuntar a los nodos nuevos.

## Archivos fuente

Las rutas de abajo están dentro de `app_17284851_artifact.zip`.

| Archivo | Rol |
|---|---|
| `global.xml` | Listener HTTP, configuración APIkit SOAP, cliente HTTP de PeopleSoft, propiedades YAML en texto plano, API Autodiscovery |
| `main.xml` | `api-main` y `reserveCPE:\soapkit-config`: listener, sobre guardado, router SOAP, POST a `T_RESERVE` |
| `config/*-config.yaml` | Un archivo por ambiente |
| `api/T_RESERVE.1.wsdl` | WSDL que carga el router SOAP. Servicio `reserveCPE`, operación `reserveCPE` |
| `api/reserveCPE_Req.VERSION_1.xsd` | Envoltorio del request `reserveCPE_Req` |
| `api/reserveCPE_Req_Part.VERSION_1.xsd` | `BUSINESS_UNIT`, `T_ACTION_FLAG`, `T_CPE_TYPE`, `T_CPE_TYPE_QTY` |
| `api/reserveCPE_Res.VERSION_1.xsd` | Envoltorio del response `reserveCPE_Res` |
| `api/reserveCPE_Res_Part.VERSION_1.xsd` | `T_SUCCESS_FLAG`, `T_CPE_TYPE`, `T_CPE_TYPE_QTY` |
| `api/T_ASSIGN.1.wsdl` | Empaquetado, no se carga. Servicio `assignCPE`, operación `assignCPE` |
| `api/assignCPE_Req.VERSION_1.xsd` | Envoltorio del request de assign, no se carga |
| `api/assignCPE_Req_Part.VERSION_1.xsd` | Orden, cuenta, nombre, serial, MAC, modelo. No se carga |
| `api/assignCPE_Res.VERSION_1.xsd` | Envoltorio del response de assign, no se carga |
| `api/assignCPE_Res_Part.VERSION_1.xsd` | `T_SUCCESS_FLAG`. No se carga |
| `log4j2.xml` | Archivo rotativo `$MULE_HOME/logs/e-pplsoft-inv-proxy-api.log`, 10 MB, 10 archivos |
