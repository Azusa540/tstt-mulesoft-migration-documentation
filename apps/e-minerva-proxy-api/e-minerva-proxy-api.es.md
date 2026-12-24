# e-minerva-proxy-api

| Campo                    | Valor                                                                                                                                                                                                                                                                                                                           |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Aplicación               | e-minerva-proxy-api                                                                                                                                                                                                                                                                                                             |
| Rol                      | Lista de dispositivos de un cliente delante de Minerva `md_dev.get_device_list`                                                                                                                                                                                                                                                 |
| Runtime de Mule          | 4.4                                                                                                                                                                                                                                                                                                                             |
| Versión de la aplicación | 1.0.0                                                                                                                                                                                                                                                                                                                           |
| Descripción              | Aplicación Mule con un flow, `minervaserviceFlow`. El llamador pide `/minervadevice` con el query parameter `customerID`. El flow entra a Minerva, llama a `md_dev.get_device_list` y devuelve ese XML en el namespace `http://msv.tstt.co.tt/minervaService`. Registra ese listener en API Manager mediante API Autodiscovery. |

## Qué hace

La aplicación tiene una llamada de entrada y dos llamadas de backend.

El llamador llega a `/minervadevice?customerID={id}`. El flow entra a Minerva con `md_adm.login_with_session` y después pide a los data services de Minerva los dispositivos de ese cliente con `md_dev.get_device_list`. La respuesta del login se descarta. El XML de la lista de dispositivos se reescribe en el namespace `http://msv.tstt.co.tt/minervaService` y se devuelve como `application/xml`.

El puerto del listener es 8083 en todos los archivos de ambiente. La ruta es `/minervadevice` en todos. `main.xml` no define `allowedMethods` en el listener, así que el listener acepta todos los métodos. El body se registra en el log y no se lee. No hay RAML, ni OpenAPI, ni carpeta `api/`. No hay router APIkit. El contrato es esa ruta, el query parameter `customerID` y el XSLT de `main.xml`.

Minerva se llama por HTTP plano en el puerto 7780. La ruta es `dataservices/cdk`. Las dos llamadas de backend son GET. El texto del stored procedure se envía como argumento `SP`. La llamada de login lo concatena a la ruta. La llamada de la lista de dispositivos lo envía como query parameter.

Las propiedades del listener están bajo `tstt.esb`. Las del cliente Minerva están bajo `tstt.minerva`.

## Operación

El read timeout del listener es 30 segundos. El cliente HTTP de Minerva define `connectionIdleTimeout` en 30 segundos. Ninguno de los dos requests a Minerva define `responseTimeout`, y ninguna llamada está envuelta en `until-successful`. Cada request entrante ejecuta el GET de login y después el GET de la lista de dispositivos.

| Flow | Puerto | Ruta | Entrada del llamador | Backend |
|---|---|---|---|---|
| `minervaserviceFlow` | 8083 | `/minervadevice` | Query parameter `customerID` | Minerva `dataservices/cdk`: `md_adm.login_with_session`, después `md_dev.get_device_list` |

El host del listener de cada ambiente está en la tabla de hosts. `global.xml` es configuración de conectores. No es un punto de entrada.

### Lista de dispositivos

Lista de dispositivos de un cliente, respondida por Minerva `md_dev.get_device_list`.

Ejemplo, con el host listener de UAT1: `http://maumuladm1.corp.tstt.local:8083/minervadevice?customerID=12345`. El mismo puerto y la misma ruta valen en todos los ambientes. Sustituir el host del listener con la tabla de hosts.

El flow arma la llamada de la lista de dispositivos antes de llamar a Minerva:

```
md_dev.get_device_list('7','2','{customerID}','Y','1','100',?,?,?int status)
```

`{customerID}` es `attributes.queryParams.customerID`, casteado con `as String`. Un valor ausente falla en ese cast, y las llamadas a Minerva no se ejecutan.

El request de login usa `HTTP_Request_configuration1`. La ruta se arma en el request:

`/dataservices/cdk?SP=md_adm.login_with_session('{username}','{password}','7',?int status)`

`tstt.minerva.login.path` aporta `/dataservices/cdk?SP=md_adm.login_with_session`. El usuario, la contraseña y el literal `7` se concatenan después. El usuario en todos los archivos de ambiente es `emamule`. La contraseña se lee con `Mule::p('secure::tstt.minerva.login.password')`, así que el valor descifrado queda en el query string. La respuesta del login no se lee. El request siguiente reemplaza el payload. Los headers y las cookies de la respuesta de login no se copian al request de la lista de dispositivos.

El request de la lista de dispositivos usa la misma configuración HTTP. Su ruta es `dataservices/cdk`, sin barra inicial. El query parameter `SP` es el string de la llamada guardado en `vars.customMap`.

Cuando vuelve la llamada de la lista de dispositivos, una hoja XSLT 1.0 escribe cada elemento en el namespace `http://msv.tstt.co.tt/minervaService` y omite la declaración XML. El tipo de salida de la transformación es `application/xml`.

La respuesta de éxito del listener define `Content-Type` en `application/xml`. No define un status code. El estado HTTP es 200.

El flow no tiene error handler. El listener no tiene error response. Una llamada fallida a Minerva, un timeout o una transformación fallida es el error por defecto del runtime.

El flow registra el id de cliente en INFO. Registra el payload de entrada, el XML de la lista de dispositivos de Minerva y el XML devuelto al llamador en DEBUG. `log4j2.xml` deja `org.mule.runtime.core.internal.processor.LoggerMessageProcessor` en INFO. UAT1 y PROD suben ese logger, `org.mule.extension.http` y `org.mule.service.http` a DEBUG, así que esas líneas DEBUG se escriben en UAT1 y PROD. Los otros ambientes no tienen categorías de Logging adicionales. La aplicación no tiene scheduler.

## Configuración

`global.xml` tiene las configuraciones de conectores. El flow de `main.xml` no repite el host ni la dirección de Minerva. Apunta a estas configuraciones con `config-ref`. `Secure_Properties_Config` carga `config/${mule.env}-config.yaml` y lo descifra con `${mule.key}` (Blowfish). Una propiedad escrita como `${secure::...}` se lee de ese archivo después del descifrado. Los archivos de la aplicación son `local`, `dev2`, `sit1`, `sit2`, `uat1`, `uat2`, `preprod` y `prod`. `mule.env` y `mule.key` no están dentro de la aplicación. Se definen en el runtime.

| Configuración en `global.xml` | Qué es | Dónde la usa `main.xml` |
|---|---|---|
| `HTTP_Listener_config` | Conexión HTTP de entrada: host, puerto, timeout de inactividad, read timeout | `config-ref` en el listener |
| `HTTP_Request_configuration1` | Conexión HTTP de salida a Minerva: host, puerto, timeout de inactividad, pool | `config-ref` en los dos GET |
| `XML_Config` | Configuración del módulo XSLT, sin parámetros extra | `config-ref` en la transformación |
| `Secure_Properties_Config` | Qué archivo YAML cargar, y la clave Blowfish | Cada valor `${secure::...}` |
| API Autodiscovery | Registra el flow en API Manager | `flowRef="minervaserviceFlow"` |

### HTTP_Listener_config

Este es el socket al que se conecta el llamador. La ruta no forma parte de él. La ruta es `${secure::tstt.esb.hostname.minerva.path}` en el elemento listener.

| Parámetro | Propiedad | Valor en UAT1 |
|---|---|---|
| Host | `secure::tstt.esb.hostname.server` | `maumuladm1.corp.tstt.local` |
| Puerto | `secure::tstt.esb.port` | `8083` |
| Timeout de inactividad de la conexión | Escrito en la conexión | `30000` ms |
| Read timeout | `secure::tstt.esb.timeout` | `30000` ms |

`0.0.0.0` significa todas las interfaces de ese runtime. El listener no tiene contexto TLS ni autenticación propia. Las políticas de API Manager, si las hay, se adjuntan por Autodiscovery.

### HTTP_Request_configuration1

Este es el cliente de Minerva. Los dos GET lo comparten. La ruta de login y la ruta de la lista de dispositivos se definen en los elementos request, no en esta conexión.

| Parámetro | Propiedad | Valor en todos los archivos de ambiente |
|---|---|---|
| Puerto | `secure::tstt.minerva.port` | `7780` |
| Timeout de inactividad de la conexión | `secure::tstt.minerva.timeout` | `30000` ms. La clave del YAML se llama `timeout`. Está cableada a `connectionIdleTimeout`. |
| Conexiones máximas | `secure::tstt.minerva.maxConnections` | `-1` |
| Tamaño del buffer de respuesta | `secure::tstt.minerva.bufferSize` | `1024` |
| Ruta de la lista de dispositivos | `secure::tstt.minerva.path` | `dataservices/cdk` |
| Prefijo de la ruta de login | `secure::tstt.minerva.login.path` | `/dataservices/cdk?SP=md_adm.login_with_session` |
| Usuario | `secure::tstt.minerva.login.username` | `emamule` |
| Contraseña | `secure::tstt.minerva.login.password` | Texto cifrado Blowfish en el YAML |

El host es `secure::tstt.minerva.hostname.server`. Cambia por ambiente y está en la tabla de backend.

### Hosts de ambiente

El listener se enlaza a `tstt.esb.hostname.server` y `tstt.esb.port`. `0.0.0.0` significa todas las interfaces de ese runtime. Esta aplicación no publica un hostname aparte. La URL del llamador es el host que puede alcanzar esa dirección de enlace.

| Ambiente | Host listener | Puerto |
|---|---|---|
| uat1 | `maumuladm1.corp.tstt.local` | 8083 |
| uat2 | `maumuladm2.corp.tstt.local` | 8083 |
| sit1 | `maumultst1.corp.tstt.local` | 8083 |
| sit2 | `maumults2app.corp.tstt.local` | 8083 |
| dev2 | `MUL-NDEV-APP` | 8083 |
| preprod | `0.0.0.0` | 8083 |
| prod | `0.0.0.0` | 8083 |
| local | `localhost` | 8083 |

Una URL de llamador es `http://{host listener}:{puerto}/minervadevice?customerID={id}`.

Prod escucha en todas las interfaces en el puerto 8083. El YAML no nombra un host de balanceador.

`dev2` define el host listener como `MUL-NDEV-APP`, un nombre de computadora y no un nombre `corp.tstt.local`. El mismo string es el host listener de dev2 en las otras aplicaciones de UAT1. El listener HTTP se enlaza a ese nombre, así que el runtime de dev2 tiene que resolverlo a una de sus propias direcciones.

### Backend

El usuario es `emamule` en todos los archivos de ambiente. Minerva es HTTP plano en el puerto 7780. El comentario de laboratorio en el YAML es `Minerva_Lab.corp.tstt.local`. El comentario de prod es `Minerva_Prod.corp.tstt.local`. El flow llama a la IP, no al nombre.

| Ambientes | Host de Minerva | Comentario del YAML |
|---|---|---|
| uat1, uat2, sit1, sit2, dev2, preprod | `10.90.14.114` | `Minerva_Lab.corp.tstt.local` |
| prod, local | `10.90.14.101` | `Minerva_Prod.corp.tstt.local` |

`local-config.yaml` llama al host de Minerva de producción. No llama al host de laboratorio.

La contraseña cifrada es `![JfiRsV+Rz1c=]` en uat1, uat2, sit1, sit2, dev2, preprod y local. Prod es `![NzcM1IFwu1E=]`. Local usa el texto cifrado de no producción y el host de producción.

### API Manager

`global.xml` registra `minervaserviceFlow` con API Autodiscovery, `ignoreBasePath="true"`. El id es `secure::api.id` y cambia por ambiente. `local` usa el id de UAT1.

Revisado en API Manager el 22 de diciembre de 2026. Organización `f944ce9c-dc41-445b-a40c-dba29b61dc68`. La lista de cada ambiente muestra esta API con Runtime Mule 4, versión v1, tipo de endpoint Http y Client Applications 0. Error Rate y Total Requests muestran No data. En la lista de SIT1 esas dos celdas se ven en blanco.

Cada resumen abierto muestra Type HTTP, Asset Version 2.0.0 (Latest), Implementation URI N/A, API Label `-`, API Version v1, API Status Unregistered, Consumer Endpoint N/A y Mule Version 4.4.0. El aviso dice que la API todavía tiene que conectarse a la aplicación Mule con Autodiscovery. Key Metrics solo ofrece un enlace a la experiencia enhanced. No se abrieron las páginas Settings.

| Ambiente | Instancia | Creada | Políticas | SLA tiers | Contratos | Alertas |
|---|---|---|---|---|---|---|
| UAT1 | `19002912` | 09-28-2023 14:57 | ninguna | ninguno | ninguno | ninguna |
| UAT2 | `19018978` | 10-06-2023 12:20 | ninguna | ninguno | ninguno | ninguna |
| SIT1 | `19019008` | 10-05-2023 12:27 | ninguna | ninguno | ninguno | ninguna |
| SIT2 | `19019033` | 10-08-2023 12:32 | ninguna | ninguno | ninguno | ninguna |
| DEV2 | `19018968` | 10-05-2023 12:18 | ninguna | ninguno | ninguno | ninguna |
| PREPROD | `19019042` | 10-06-2023 12:54 | ninguna | ninguno | ninguno | ninguna |
| PROD | `19004945` | 09-29-2023 10:05 | ninguna | ninguno | ninguno | ninguna |

Las páginas de políticas no muestran políticas automatizadas ni políticas de instancia. Las páginas de SLA muestran `There are no SLA tiers for this instance`. Las páginas de contratos muestran `Api instance contracts (0)` y `Group contracts (0)`, con `There are no contracts for this instance`. No se registra nombre ni dueño de aplicación cliente porque no hay contrato listado. Las páginas de alertas muestran `No alerts available for this instance`.

No se capturó Analytics de los últimos 90 días. El resumen clásico y las listas de instancias no muestran conteos de peticiones. Runtime Manager PROD está Disconnected, así que `No data` en la lista de PROD no prueba que no haya tráfico.

### Exchange

Revisado en Exchange el 22 de diciembre de 2026. Esta aplicación es el asset HTTP API `e-minerva-proxy-api` en el business group Ericsson (`f944ce9c-dc41-445b-a40c-dba29b61dc68`). La versión del asset `2.0.0` está Stable y Not Validated. La versión de API es `v1 Private`. La publicó Christian Harris. La documentación de Home está vacía. El menú de tres puntos muestra Search for content y Delete versions. Download no aparece, y el asset no guarda un archivo RAML, OAS ni WSDL. Manage versions lista un solo patch, `2.0.0` Stable, con las siete instancias de API Manager de la tabla de arriba. El registro de Exchange de la organización es `exchange/exchange.es.md`.

### Access Management

Revisado en Access Management el 22 de diciembre de 2026. Se exportaron Audit Logs de los business groups TSTT y Ericsson. El registro de la organización es `access-management/access-management.es.md`.

### Runtime Manager Servers

Revisado en Runtime Manager Servers el 22 de diciembre de 2026. El registro de la organización es `runtime-manager/servers.es.md`. Esta aplicación está en `mule-enterprise-4.4` en UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD y el grupo de servidores de PROD. No está en UAT2 `mule-enterprise-4.9`.

### Runtime Manager Alerts

Revisado en Runtime Manager Alerts el 23 de diciembre de 2026. El registro de la organización es `runtime-manager/alerts.es.md`. UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD y PROD muestran cada uno `You currently do not have any alerts.` No hay definición de alerta ni destinatario. Esta lista es distinta de las alertas de instancia de API Manager de la tabla de arriba, y de la pestaña Alerts History de la aplicación.

### Properties de servidor de Runtime Manager

Revisado en las Properties de servidor de Runtime Manager el 23 de diciembre de 2026. El registro de la organización es `runtime-manager/server-properties.es.md`. Custom Properties está vacía en cada target abierto. Discovered Properties está apagada. `mule.key` y `mule.env` no están en esas páginas. El valor de `mule.key` se entrega aparte.

### Tráfico del dashboard de Runtime Manager

Revisado en los dashboards de Runtime Manager el 23 de diciembre de 2026. El registro de la organización es `runtime-manager/dashboard-traffic.es.md`. Las filas capturadas de UAT2 para esta aplicación mostraron Started y 0 / 0 / 0 en 3 Hours, 24 Hours y 7 Days. Las filas capturadas de SIT2 y PREPROD mostraron Unknown y 0 / 0 / 0 en los cuatro rangos. Las filas del nodo 2 de PROD mostraron Unknown y 0 / 0 / 0 en los cuatro rangos. El nodo 1 de PROD en 3 Hours y 24 Hours mostró Unknown y 0 / 0 / 0. Esos ceros de un target Disconnected son respaldo para el punto 7. No prueban que el nodo no recibió requests.

## Despliegues

No existe un ambiente `local`. Todas las copias desplegadas son el mismo archivo: SHA-1 `26c4fc6778207cd2455e9dbf5d0a6e2e7ffdbefa`. Runtime Manager lo nombra `e-minerva-proxy-api.jar`. El archivo de esta carpeta es `app_17284828_artifact.zip`, y ese SHA-1 se comprobó contra él. Runtime 4.4.0-20230724, agente 2.5.3, Java 11. El pom se compiló para 4.4.0-20230320. Las coordenadas Maven son `f944ce9c-dc41-445b-a40c-dba29b61dc68:e-minerva-proxy-api:1.0.0`. `log4j2.xml` escribe `$MULE_HOME/logs/e-minerva-proxy-api.log` a 10 MB, 10 archivos.

`Unknown` en la página Servers del 22 de diciembre de 2026 significa que el target estaba Disconnected. La columna Estado de la app es el último estado que Runtime Manager informó para ese despliegue.

| Ambiente | Id de aplicación | Target | Estado del target | Estado de la app | Última actualización | Host listener del YAML |
|---|---|---|---|---|---|---|
| UAT1 | 17284828 | `mule-enterprise-4.4`, Gateway | Running | Started | 2023-10-06 | `maumuladm1.corp.tstt.local` |
| UAT2 | 26931337 | `mule-enterprise-4.4`, Mule | Running | Started | 2026-01-09 | `maumuladm2.corp.tstt.local` |
| DEV2 | 17647078 | `mule-enterprise-4.4`, Gateway | Disconnected | Started | 2023-10-06 | `MUL-NDEV-APP` |
| SIT1 | 17647558 | `mule-enterprise-4.4`, Mule | Disconnected | Started | 2023-10-06 | `maumultst1.corp.tstt.local` |
| SIT2 | 17647353 | `mule-enterprise-4.4`, Mule | Disconnected | Started | 2023-10-06 | `maumults2app.corp.tstt.local` |
| PREPROD | 17647277 | `mule-enterprise-4.4`, Gateway | Disconnected | Started | 2023-10-06 | `0.0.0.0` |
| PROD | 17556178 | `mule-enterprise-4.4`, grupo de servidores | Disconnected | Started | 2023-10-09 | `0.0.0.0` |

El detalle de servidor de cada ambiente está en `runtime-manager/servers.es.md`.

La lista de aplicaciones de UAT2 también muestra otras aplicaciones en `mule-enterprise-4.9` (runtime 4.9.9). Esta aplicación está desplegada solo en `mule-enterprise-4.4`.

PROD es un grupo de servidores de dos nodos, `mule-enterprise-4.4-node1` y `mule-enterprise-4.4-node2`. El 22 de diciembre de 2026 los dos nodos estaban Disconnected. Esta aplicación informó por última vez Started en los dos nodos.

Revisado en Runtime Manager PROD el 23 de diciembre de 2026. El registro de la organización es `runtime-manager/prod-console.es.md`. La página Applications y los dashboards de los dos nodos mostraron esta aplicación como `Unknown`. Date Modified era 2023-10-09 06:23:23. Las filas de nodo capturadas mostraron Mule Messages, Errors y Response Time en 0. Una captura posterior del dashboard del grupo mostró `No data to show`. Esa vista de consola es respaldo para la revisión de tráfico del punto 7 en los nodos.

Las propiedades de aplicación estaban vacías en UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD y PROD.

Revisado en Runtime Manager Settings el 23 de diciembre de 2026. Flow Monitoring está Disabled en UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD y PROD, con el texto `Do not store any metadata.` Alerts History en cada despliegue muestra `There are no related alerts triggered.` El Logging de UAT1 y PROD agrega DEBUG para `org.mule.runtime.core.internal.processor.LoggerMessageProcessor`, `org.mule.service.http` y `org.mule.extension.http`. Cada fila de Logging guardada tiene un botón de cierre. UAT2, DEV2, SIT1, SIT2 y PREPROD no tienen categorías de Logging adicionales. La pestaña Logging sigue mostrando la fila vacía para agregar una categoría, con nivel INFO y el texto de ayuda `package.name`. Una restauración de UAT1 o de PROD tiene que definir esas tres categorías DEBUG.

## Restaurar esta aplicación

No hay scheduler, ni object store, ni keystore. Las propiedades de aplicación estaban vacías en todos los ambientes.

1. Instalar Mule EE 4.4.0-20230724 sobre Java 11 y aplicar una licencia vigente. El pom se compiló para 4.4.0-20230320.
2. Desplegar `app_17284828_artifact.zip` tal cual. Su SHA-1 es `26c4fc6778207cd2455e9dbf5d0a6e2e7ffdbefa`, el mismo archivo que Runtime Manager lista como `e-minerva-proxy-api.jar` en UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD y PROD. No descomprimirlo para volver a comprimirlo.
3. Definir `mule.env` con el prefijo del YAML: `prod`, `uat1`, `uat2`, `sit1`, `sit2`, `preprod` o `dev2`. El nombre PREPROD de Anypoint es el valor `preprod`. Definir `mule.key` con la clave Blowfish original.
4. En prod, desplegar al grupo de servidores para que `mule-enterprise-4.4-node1` y `mule-enterprise-4.4-node2` ejecuten el jar. El listener se enlaza a `0.0.0.0`. El puerto 8083 tiene que estar libre en los dos nodos. El YAML no nombra un host de balanceador. Prod llama a Minerva en `10.90.14.101:7780` y usa el texto cifrado `![NzcM1IFwu1E=]`.
5. En UAT1 el listener se enlaza a `maumuladm1.corp.tstt.local` en el puerto 8083. UAT2 se enlaza a `maumuladm2`, SIT1 a `maumultst1` y SIT2 a `maumults2app`, todos en 8083. La aplicación arranca en ese host solo cuando el nombre resuelve a una dirección de ese runtime. En cualquier otra máquina, definir `tstt.esb.hostname.server` en `0.0.0.0` antes de arrancar. Esos ambientes llaman a Minerva en `10.90.14.114:7780`.
6. En dev2 el host listener es `MUL-NDEV-APP`. En preprod el listener es `0.0.0.0`. Los dos llaman al host de laboratorio `10.90.14.114`.
7. Abrir la salida HTTP hacia el host de Minerva de ese ambiente, puerto 7780. El laboratorio es `10.90.14.114`. Prod y el YAML de `local` son `10.90.14.101`.
8. API Autodiscovery registra `minervaserviceFlow` con el `api.id` de la tabla de API Manager. El runtime tiene que alcanzar Anypoint Platform para ese id, o hay que cambiar `api.id` a una instancia que exista.

| Elemento | Ya registrado | Falta para arrancar |
|---|---|---|
| Desplegable | Un archivo. SHA-1 `26c4fc6778207cd2455e9dbf5d0a6e2e7ffdbefa`. Versión 1.0.0. `requiredProduct` es `MULE_EE`, `minMuleVersion` es 4.4.0. El mismo jar en UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD y PROD. | `app_17284828_artifact.zip` en esta carpeta. Desplegar ese archivo. Descomprimirlo y volver a comprimirlo cambia el SHA-1. |
| `mule.env` | Prefijo de archivo de la lista de arriba. | `-M-Dmule.env=prod` en el runtime que se restaura. |
| `mule.key` | No está en la aplicación. Las Properties de servidor de Runtime Manager del 23 de diciembre de 2026 no la listan. El texto cifrado del YAML es `![JfiRsV+Rz1c=]` en los archivos de no producción y `![NzcM1IFwu1E=]` en prod. UAT1 no define una propiedad de contraseña de runtime. | La clave original, valor entregado aparte. El GET de login coloca la contraseña descifrada en el query string. |
| Runtime | Mule EE 4.4.0-20230724, Java 11, agente 2.5.3. El pom apunta a 4.4.0-20230320. | Una licencia vigente de Mule EE. Anypoint hace falta mientras API Autodiscovery siga en `global.xml`. |
| Camino de entrada | Prod es el grupo de servidores `mule-enterprise-4.4-node1` y `mule-enterprise-4.4-node2`, los dos enlazados a `0.0.0.0:8083`. Preprod se enlaza a `0.0.0.0:8083`. UAT1 es `http://maumuladm1.corp.tstt.local:8083/minervadevice`. | El balanceador, el DNS y el firewall delante del puerto 8083. Salida HTTP hacia Minerva en el puerto 7780. |

Hacen falta `mule.key` y una licencia vigente para arrancar. Si los hosts Mule ya no existen, el balanceador también tiene que apuntar a los nodos nuevos.

## Archivos fuente

Las rutas de abajo están dentro de `app_17284828_artifact.zip`.

| Archivo | Rol |
|---|---|
| `global.xml` | Listener HTTP, cliente HTTP de Minerva, configuración XSLT, configuración de secure properties, API Autodiscovery |
| `main.xml` | `minervaserviceFlow`: listener, GET de login, GET de la lista de dispositivos, XSLT de namespace |
| `config/*-config.yaml` | Un archivo por ambiente |
| `log4j2.xml` | Archivo rotativo `$MULE_HOME/logs/e-minerva-proxy-api.log`, 10 MB, 10 archivos |
