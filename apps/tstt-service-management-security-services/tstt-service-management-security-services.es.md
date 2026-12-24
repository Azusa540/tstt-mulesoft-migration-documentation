# tstt-service-management-security-services

| Campo | Valor |
|---|---|
| Aplicación | tstt-service-management-security-services |
| Rol | Acuse JSON fijo para siete operaciones de orden de servicio. Sin llamada a un backend |
| Runtime de Mule | 4.4 |
| Versión de la aplicación | 1.0.0-SNAPSHOT |
| Descripción | Aplicación Mule en Anypoint Runtime Manager. Siete listeners HTTP reciben una petición y devuelven un cuerpo JSON de éxito fijo. `serviceOperation` nombra la operación. El archivo no contiene ninguna llamada a un backend. Conkord la documenta como parte de la copia de MuleSoft que permite restaurar la capa de integración. |

## Qué hace

Una orden de servicio aquí es la petición del llamador para activar, cancelar, cambiar, desactivar, reconectar o suspender un servicio. Cada flujo reemplaza el payload de entrada por un cuerpo JSON de éxito fijo. Los scripts no contienen ningún campo de ese payload ni ninguna llamada a otro sistema. El nombre del artefacto es `TSTT-serviceManagement-SecurityServices`. El archivo no contiene autenticación, ni contexto TLS, ni un sistema de seguridad.

Los siete flujos no se llaman entre sí. El llamador envía una petición HTTP por operación. El archivo no nombra el sistema que llama.

Cada listener es HTTP simple. La ruta base es `/serviceManagement/serviceOrder`. Los listeners no definen `readTimeout`. El conector HTTP 1.7.3 deja ese valor en 30000 milisegundos. Los listeners no definen `allowedMethods`, así que cada puerto acepta todos los métodos HTTP. Una respuesta correcta es `application/json` porque el script de respuesta fija esa salida. El estado HTTP es 200 porque el flujo termina. El flujo no fija un código de estado. La cadena `200` del cuerpo es el campo `statusCode`.

No hay RAML ni OpenAPI. No hay API Autodiscovery. El contrato es la ruta del listener y el cuerpo JSON fijo.

Ningún flujo tiene un manejador de error. Con el `log4j2.xml` empaquetado, los loggers de petición y de respuesta son DEBUG y no se ejecutan. La transformación es un objeto constante. Un fallo que igual sale del flujo encuentra la respuesta de error por defecto del conector HTTP: estado 500 y un cuerpo de `error.description`. Los listeners no definen `http:error-response`.

## Operaciones

| Flujo | Puerto | Ruta | `serviceOperation` |
|---|---|---|---|
| `activation` | 8420 | `/serviceManagement/serviceOrder/activation` | `activation` |
| `cancellation` | 8421 | `/serviceManagement/serviceOrder/cancelation` | `cancellation` |
| `changePackage` | 8422 | `/serviceManagement/serviceOrder/changePackage` | `changeSOPackage` |
| `deactivation` | 8423 | `/serviceManagement/serviceOrder/deactivation` | `de-activation` |
| `change-customer-info` | 8424 | `/serviceManagement/serviceOrder/changeCustomerInfo` | `changeCustomerInfo` |
| `reconnect` | 8425 | `/serviceManagement/serviceOrder/reconnect` | `re-connection` |
| `suspension` | 8425 | `/serviceManagement/serviceOrder/suspension` | `suspension` |

Los puertos, la ruta base y las rutas de listener son los mismos en cada archivo de ambiente. Solo cambia el host del listener. El host de un ambiente está en la tabla de hosts.

Suspension está en el puerto 8425. La clave YAML `tstt.esb.hostname.suspension.port` es `8426`. El flujo de suspension no lee esa clave. Ver Suspension más abajo.

Ejemplo con el host listener de UAT1: `http://maumuladm1.corp.tstt.local:8420/serviceManagement/serviceOrder/activation`. Sustituya el host de la tabla de hosts. El archivo de prod se enlaza a todas las interfaces (`0.0.0.0`).

Cada flujo devuelve este JSON. `serviceOperation` es el único valor que cambia. Es el valor de la tabla.

```json
{
  "serviceOrder_response": {
    "status": "success",
    "statusCode": "200",
    "statusMessage": "Message was successfully submitted"
  },
  "serviceOperation": ""
}
```

`status`, `statusCode` y `statusMessage` son literales en cada script. `statusCode` es la cadena `200`.

Seis flujos cargan ese objeto desde un archivo DataWeave. Reconnect escribe el mismo objeto en línea en `service-management-security-services.xml`. Los scripts de respuesta no leen ningún campo de la petición. El logger de entrada escribe el payload completo cuando ese logger DEBUG se ejecuta. Un cuerpo vacío y un cuerpo JSON producen la misma respuesta.

La ruta de cancellation es `/cancelation`, una sola `l`. El campo de la respuesta es `cancellation`. `changePackage` devuelve `changeSOPackage`. `deactivation` devuelve `de-activation`. `reconnect` devuelve `re-connection`.

Cada flujo registra el payload de entrada y la respuesta en DEBUG. El mensaje de entrada es `Incoming Request: ` unido con `++` a `write(payload)`. El mensaje de respuesta es `Response given to the API Consumer: ` unido con `+` a `write(payload)`. Con el `log4j2.xml` empaquetado, esas líneas no se escriben.

### Suspension

El listener de suspension usa `reconnect_HTTP_Listener_config`. Esa configuración se enlaza al puerto 8425 y a la ruta base `/serviceManagement/serviceOrder`. La ruta del listener es `${tstt.esb.hostname.suspension.path}`, que es `/suspension`.

La URL de UAT1 es `http://maumuladm1.corp.tstt.local:8425/serviceManagement/serviceOrder/suspension`. Reconnect es la otra ruta en ese mismo puerto: `/serviceManagement/serviceOrder/reconnect`.

`suspension_HTTP_Listener_config` está declarada en `global.xml` en el puerto 8426. Ningún flujo referencia esa configuración, así que este archivo no registra ninguna ruta en 8426. El YAML sigue conteniendo `tstt.esb.hostname.suspension.port` con el valor `8426`, y `tstt.esb.hostname.suspension.basePath` con `/serviceManagement/serviceOrder`. El flujo de suspension lee solo la clave de la ruta.

## Configuración

`global.xml` carga `config/${mule.env}-config.yaml` con `configuration-properties`. No usa el módulo de secure properties. `mule-artifact.json` no lista secure properties. Una `global-property` pone `mule.env` en `local` cuando el runtime no lo define. Un `mule.env` sin definir carga `local-config.yaml` y enlaza los listeners a `localhost`.

Los archivos de la aplicación son `local`, `dev2`, `sit1`, `sit2`, `uat1`, `uat2`, `preprod` y `prod`. Los puertos, las rutas y la ruta base son iguales en cada archivo. El host del listener es la única diferencia. No hay schedulers. No hay API Autodiscovery. No hay keystore. No hay object store. No hay URL de salida.

`log4j2.xml` escribe `$MULE_HOME/logs/TSTT-serviceManagement-SecurityServices.log` a 10 MB, 10 archivos. Los procesadores logger están en INFO. Los loggers HTTP están en WARN. El logger de cable comentado sigue comentado. Los loggers DEBUG de los flujos no escriben con este archivo. `exchange-docs/home.md` está vacío. `src/test` contiene `log4j2-test.xml` y ninguna suite MUnit. El fuente empaquetado no contiene clases Java ni archivos de API.

### Hosts por ambiente

Cada listener de un ambiente se enlaza al host del listener. `0.0.0.0` significa todas las interfaces de ese runtime.

| Ambiente | Host del listener |
|---|---|
| uat1 | `maumuladm1.corp.tstt.local` |
| uat2 | `maumuladm2.corp.tstt.local` |
| sit1 | `maumultst1.corp.tstt.local` |
| sit2 | `maumults2app.corp.tstt.local` |
| dev2 | `MUL-NDEV-APP` |
| preprod | `MUL-PPROD-APP` |
| prod | `0.0.0.0` |
| local | `localhost` |

La fila `local` es `local-config.yaml`. Runtime Manager no tiene un target local. Ese archivo se carga cuando `mule.env` no está definido, y los listeners se enlazan a `localhost`.

Una URL de llamador es `http://{host del listener}:{puerto}{ruta}`. `{ruta}` es la columna Ruta de la tabla de operaciones. Esa columna ya incluye `/serviceManagement/serviceOrder`, por ejemplo `/serviceManagement/serviceOrder/activation`. El `path` del YAML es solo el último segmento: `/activation`, `/cancelation`, `/changePackage`, `/deactivation`, `/changeCustomerInfo`, `/reconnect` o `/suspension`.

`dev2` pone el host del listener en `MUL-NDEV-APP`, un nombre de equipo. `preprod` pone `MUL-PPROD-APP`. El listener HTTP se enlaza a ese nombre, así que ese runtime tiene que resolverlo a una de sus propias direcciones. Prod se enlaza a todas las interfaces. El archivo de prod no comenta un nombre de host en esa línea.

### Exchange

Revisado en Exchange el 22 de diciembre de 2026. All TSTT lista nueve assets. Ericsson lista las cinco HTTP API que All TSTT también lista. Esta aplicación no está en ninguna de las dos listas. El registro de Exchange de la organización es `exchange/exchange.es.md`.

### Access Management

Revisado en Access Management el 22 de diciembre de 2026. Se exportaron Audit Logs de los business groups TSTT y Ericsson. El registro de la organización es `access-management/access-management.es.md`.

### Runtime Manager Servers

Revisado en Runtime Manager Servers el 22 de diciembre de 2026. El registro de la organización es `runtime-manager/servers.es.md`. Esta aplicación está en `mule-enterprise-4.4` en UAT1, UAT2 y SIT1. No está listada en UAT2 `mule-enterprise-4.9`, SIT2, DEV2, PREPROD ni en el grupo de servidores de PROD. La página Applications de PROD del 23 de diciembre de 2026 sigue sin listarla. Esa captura es `runtime-manager/prod-console.es.md`.

### Runtime Manager Alerts

Revisado en Runtime Manager Alerts el 23 de diciembre de 2026. El registro de la organización es `runtime-manager/alerts.es.md`. UAT1, UAT2 y SIT1 muestran cada uno `You currently do not have any alerts.` DEV2, SIT2, PREPROD y PROD muestran la misma lista vacía. No hay definición de alerta ni destinatario. Esta lista es distinta de la pestaña Alerts History de la aplicación.

### Properties de servidor de Runtime Manager

Revisado en las Properties de servidor de Runtime Manager el 23 de diciembre de 2026. El registro de la organización es `runtime-manager/server-properties.es.md`. Custom Properties está vacía en cada target abierto. Discovered Properties está apagada. `mule.env` no está en esas páginas. Esta aplicación no usa `mule.key`.

### Tráfico del dashboard de Runtime Manager

Revisado en los dashboards de Runtime Manager el 23 de diciembre de 2026. El registro de la organización es `runtime-manager/dashboard-traffic.es.md`. Las filas capturadas de UAT2 para esta aplicación mostraron Started y 0 / 0 / 0 en 3 Hours y 24 Hours. El recorte de UAT2 en 7 Days para esta aplicación no se capturó. Las filas capturadas de UAT1 mostraron Started y 0 / 0 / 0 en 7 Days y 2 Weeks. Las filas capturadas de SIT1 mostraron Unknown y 0 / 0 / 0 en 3 Hours, 24 Hours y 7 Days. Esos ceros de un target Disconnected son respaldo para el punto 7. No prueban que el nodo no recibió requests.

## Despliegues

Runtime Manager nombra el archivo desplegado `TSTT-serviceManagement-SecurityServices.jar`. La copia de respaldo en esta carpeta es `app_24273366_artifact.zip`. UAT1, UAT2 y SIT1 informan runtime 4.4.0-20230724, agente 2.5.3 y Java 11.

`Unknown` en la página Servers del 22 de diciembre de 2026 significa que el target estaba Disconnected. La columna Estado de la app es el último estado que Runtime Manager informó para ese despliegue.

| Ambiente | Id de aplicación | Target | Estado del target | Estado de la app | Última actualización | Host del listener en el YAML |
|---|---|---|---|---|---|---|
| UAT1 | 24273366 | `mule-enterprise-4.4`, Gateway | Running | Started | 2025-06-23 | `maumuladm1.corp.tstt.local` |
| UAT2 | 26982083 | `mule-enterprise-4.4`, Mule | Running | Started | 2026-01-12 | `maumuladm2.corp.tstt.local` |
| SIT1 | 17647602 | `mule-enterprise-4.4`, Mule | Disconnected | Started | 2023-10-06 | `maumultst1.corp.tstt.local` |
| DEV2 | no desplegada, verificado el 21-dic-2026 | — | — | — | — | `MUL-NDEV-APP` |
| SIT2 | no desplegada, verificado el 21-dic-2026 | — | — | — | — | `maumults2app.corp.tstt.local` |
| PREPROD | no desplegada, verificado el 21-dic-2026 | — | — | — | — | `MUL-PPROD-APP` |
| PROD | no desplegada, verificado el 21-dic-2026 | — | — | — | — | `0.0.0.0` |

Las propiedades de aplicación estaban vacías en UAT1, UAT2 y SIT1.

Revisado en Runtime Manager Settings el 23 de diciembre de 2026. Flow Monitoring está Disabled en UAT1, UAT2 y SIT1, con el texto `Do not store any metadata.` Alerts History en cada despliegue muestra `There are no related alerts triggered.` UAT1, UAT2 y SIT1 no tienen categorías de Logging adicionales. La pestaña Logging sigue mostrando la fila vacía para agregar una categoría, con nivel INFO y el texto de ayuda `package.name`. DEV2, SIT2, PREPROD y PROD no están desplegadas.

## Restaurar esta aplicación

Despliegue `app_24273366_artifact.zip` tal cual. No lo descomprima para volver a comprimirlo. No hay object store, ni scheduler, ni keystore, ni secure property, ni `mule.key`. Los flujos terminan en la respuesta JSON. No hay URL de salida en el YAML ni en los flujos.

1. Instale Mule EE 4.4.0-20230724 en Java 11 y aplique una licencia vigente. El pom se construyó para 4.4.0-20230320. `minMuleVersion` es 4.4.0. UAT1, UAT2 y SIT1 informan agente 2.5.3.
2. Despliegue `app_24273366_artifact.zip` como `TSTT-serviceManagement-SecurityServices.jar`. UAT1 es la aplicación 24273366, UAT2 es 26982083 y SIT1 es 17647602. DEV2, SIT2, PREPROD y PROD: no desplegada, verificado el 21-dic-2026.
3. Fije `mule.env` al prefijo del YAML del ambiente que se restaura: `prod`, `uat1`, `uat2`, `sit1`, `sit2`, `preprod` o `dev2`. El nombre Anypoint PREPROD es el valor `preprod`. El proceso también arranca con `mule.env` sin definir. El default empaquetado es entonces `local` y los listeners se enlazan a `localhost`.
4. Con `mule.env=prod`, `prod-config.yaml` enlaza los listeners a `0.0.0.0`. Los puertos 8420, 8421, 8422, 8423, 8424 y 8425 tienen que estar libres. PROD no está desplegada, así que este paso describe ese archivo. El archivo no nombra un host de balanceador. Suspension está en 8425, en `/serviceManagement/serviceOrder/suspension`. El puerto 8426 es el valor YAML `tstt.esb.hostname.suspension.port` y el puerto de `suspension_HTTP_Listener_config`. Ningún flujo usa esa configuración.
5. En UAT1, UAT2, SIT1 y SIT2 el listener se enlaza a un nombre de máquina (`maumuladm1`, `maumuladm2`, `maumultst1`, `maumults2app`). En dev2 se enlaza a `MUL-NDEV-APP`. En preprod se enlaza a `MUL-PPROD-APP`. La aplicación arranca solo cuando ese nombre resuelve a una dirección del runtime. En cualquier otra máquina, fije `tstt.esb.hostname.server` en `0.0.0.0` antes de arrancar.
6. Quien llama a cancellation usa la ruta `/cancelation`. Quien llama a suspension usa el puerto 8425.

| Ítem | Ya registrado | Todavía hace falta para arrancar |
|---|---|---|
| Desplegable | El id de aplicación de UAT1 es 24273366. UAT2 es 26982083. SIT1 es 17647602. Versión `1.0.0-SNAPSHOT`. `requiredProduct` es `MULE_EE`, `minMuleVersion` es 4.4.0. | `app_24273366_artifact.zip` en esta carpeta. Despliegue ese archivo. |
| `mule.env` | Prefijo de archivo listado arriba. Las Properties de servidor de Runtime Manager del 23 de diciembre de 2026 no la listan. Sin definir, carga el default empaquetado `local`, los listeners se enlazan a `localhost` y el proceso igual arranca. | `-M-Dmule.env=prod` cuando la restauración debe usar `prod-config.yaml`. Déjelo sin definir solo cuando el enlace previsto sea `localhost`. |
| `mule.key` | No se usa. No hay config de secure-properties ni valores YAML cifrados. | Nada para esta clave. Los listeners se enlazan sin ella. |
| Runtime | Mule EE 4.4.0-20230724, Java 11, agente 2.5.3 en UAT1, UAT2 y SIT1. Target del pom 4.4.0-20230320. | Una licencia vigente de Mule EE. Anypoint es opcional. `mule.env` puede fijarse en `wrapper.conf`. |
| Ruta de entrada | `prod-config.yaml` se enlaza a `0.0.0.0` en 8420 a 8425. Suspension está en 8425. PROD no está desplegada. | El balanceador, el DNS y el firewall delante de esos seis puertos cuando ese es el archivo que se arranca. Los seis son HTTP. |

Una licencia vigente es lo que el proceso necesita para arrancar. Fije `mule.env` al ambiente que se restaura. Sin definir, el default empaquetado es `local` y los listeners se enlazan a `localhost`. Si los hosts Mule ya no están, el balanceador tiene que apuntar a los nodos nuevos. Una propiedad con el mismo nombre que una clave del YAML reemplazaría esa clave, incluido el host del listener, los puertos y las rutas.

## Archivos fuente

Las rutas de abajo están dentro de `app_24273366_artifact.zip`.

| Archivo | Rol |
|---|---|
| `global.xml` | Siete configuraciones de listener HTTP, default `mule.env` = `local` |
| `service-management-security-services.xml` | Siete flujos. La respuesta de reconnect está en línea. Suspension escucha en la configuración de reconnect |
| `config/*-config.yaml` | Un archivo por ambiente. El host es la única diferencia |
| `dwl/activation-response.dwl` | `serviceOperation` `activation` |
| `dwl/cancellation-response.dwl` | `serviceOperation` `cancellation` |
| `dwl/change-package-response.dwl` | `serviceOperation` `changeSOPackage` |
| `dwl/deactivation-response.dwl` | `serviceOperation` `de-activation` |
| `dwl/change-customer-info-response.dwl` | `serviceOperation` `changeCustomerInfo` |
| `dwl/suspension-response.dwl` | `serviceOperation` `suspension` |
| `application-types.xml` | Catálogo de tipos vacío |
| `log4j2.xml` | Archivo rotativo `$MULE_HOME/logs/TSTT-serviceManagement-SecurityServices.log`, 10 MB, 10 archivos |
