# tstt-portability-management

| Campo | Valor |
|---|---|
| Aplicación | tstt-portability-management |
| Rol | Fachada de portabilidad numérica. Cuatro llamadas JSON al gateway Quadon, y un trabajo de archivo que reimporta en BSCS los números portados hacia afuera |
| Runtime de Mule | 4.4 |
| Versión de la aplicación | 1.0.0-SNAPSHOT |
| Descripción | Aplicación Mule en Anypoint Runtime Manager. Cuatro listeners HTTP reciben JSON y llaman al gateway de portabilidad por SOAP. Un listener de archivo lee una carpeta de entrada y, por cada número portado hacia afuera, llama a Ericsson BSCS. Un listener SOAP en el puerto 8081 responde cada operación Quadon con un fault de operación no implementada. Conkord la documenta como parte de la copia de MuleSoft que permite restaurar la capa de integración. |

## Qué hace

La portabilidad numérica es el traslado de un número de teléfono de un operador a otro. El contrato SOAP de ese intercambio es `api/teletech.wsdl`. El namespace es `http://portability.tt`. El servicio es `portabilityService`, el puerto es `portabilityPort` y el port type es `quadonPortability`. Los comentarios del WSDL llaman a estos servicios Quadon. Cada llamada saliente a ese gateway pone sender `ERIC`, receiver `QNPG`, process `voice`, `pcsversion` `1.0` y `msgversion` `1.0`. El archivo no nombra el sistema que llama a los listeners JSON.

BSCS (Billing and Customer Service System) es el sistema de facturación de Ericsson. CIL 5 (Customer Information Layer 5) es la API SOAP de BSCS. Un número de directorio es ese número de teléfono: `dirnum` es el valor marcable y `dnId` es el id interno de BSCS. `E.164` es el plan de numeración que envía la llamada de número de directorio. Es un valor fijo en el script. `dnStatus` `o` significa que el número está portado hacia afuera. `dnStatus` `r` significa que el número está parcialmente reservado. Esas dos letras son las que esta aplicación prueba y escribe.

Los flujos JSON y el flujo de archivo no se llaman entre sí. Una orden de portabilidad que hay que validar, instruir, responder o terminar es una llamada JSON. La reimportación en BSCS empieza cuando aparece un archivo en la carpeta de entrada.

Cada listener JSON es HTTP simple. La ruta base es `/portabilityManagement`. El timeout de lectura del listener es 30 segundos. Los consumidores SOAP no definen timeout de respuesta. Los listeners no definen `allowedMethods`, así que cada puerto acepta todos los métodos HTTP. Una respuesta JSON correcta es `application/json` porque el script de respuesta fija esa salida. Terminate es la excepción: su script de éxito escribe un objeto vacío como `application/java`. Los scripts de petición SOAP fijan `application/xml`.

No hay RAML ni OpenAPI. No hay API Autodiscovery. El contrato es la ruta del listener, el mapeo DataWeave y el WSDL empaquetado en la aplicación.

El binding del gateway es SOAP document/literal. Cada operación Quadon tiene su propio SOAP action, `http://portability.tt/` más el nombre de la operación. Los tres bindings de BSCS son SOAP document/literal con SOAP action vacío.

## Operaciones

| Flujo | Puerto | Ruta | Payload del llamador | Operación de backend |
|---|---|---|---|---|
| `create-portability-order` | 7690 | `/portabilityManagement/createPortabilityOrder` | JSON `createPortabilityOrder_request` | Quadon `instructionRequest` |
| `validate-portability-order` | 7690 | `/portabilityManagement/validatePortabilityOrder` | JSON `validatePortabilityOrder_request` | Quadon `authorisationRequest` |
| `publish-portability-order` | 7691 | `/portabilityManagement/publishPortabilityOrder` | JSON `publishPortabilityOrder_request` | Quadon `authorisationResponse` o `instructionResponse` |
| `terminate-portability-order` | 7692 | `/portabilityManagement/terminatePortabilityOrder` | JSON `terminatePortabilityOrder_request` | Quadon `terminated` |
| `split-portability-orderFlow` | archivo | `/apps/mule-enterprise-standalone-4.4.0/logs/portability/input` | contenido del archivo | BSCS `genericDirectoryNumberRead` y, cuando el estado es `o`, `phoneNumberReimport` y `posfDirectorynumbermodifyWrite` |
| `api-main` | 8081 | `/portabilityService/portabilityPort` | SOAP | ninguna. Cada operación devuelve un fault |

Validate usa la configuración del listener de create, así que se enlaza al puerto 7690 y a la ruta base `/portabilityManagement`. Las claves YAML `validatePortabilityOrder.port` (`7692`) y `validatePortabilityOrder.basePath` no se leen. La ruta `/validatePortabilityOrder` sí se lee.

El listener SOAP se enlaza a `0.0.0.0` en el puerto 8081 en todos los ambientes. No usa el host del listener del YAML.

Los puertos, la ruta base y las rutas de listener son los mismos en cada archivo de ambiente. Solo cambia el host de los listeners JSON. El host de un ambiente está en la tabla de hosts.

Ejemplo, con el host de UAT1: `http://maumuladm1.corp.tstt.local:7690/portabilityManagement/createPortabilityOrder`. Sustituya el host de la tabla. El archivo de prod enlaza los listeners JSON a todas las interfaces (`0.0.0.0`). El listener SOAP ya se enlaza a todas las interfaces.

Una respuesta correcta de Quadon es `AcknowledgeMessage`. Create, validate y publish copian el encabezado a JSON: `errorcode`, `errorcodedescription`, `sender`, `receiver`, `msgtype`, `msgversion`, `msgidentifier`, `process`, `pcsversion` y `msgdatetime`. Validate también copia `messagebody.originalmessage`.

Create, validate y publish no tienen manejador de errores. Un fault SOAP, un timeout, un fallo de conexión o un fallo de mapeo sale del flujo. Los listeners no definen `http:error-response`. La respuesta de error por defecto del conector HTTP es el estado 500 y un cuerpo con `error.description`. El cliente recibe esa descripción.

Los rangos de números en validate, publish y terminate pasan por `substring(value, 4, 11)`. DataWeave conserva los caracteres de los índices 4 a 10 y quita los primeros cuatro caracteres. Un valor de 11 caracteres queda en 7. El teléfono de contacto de validate se envía como lo escribió el llamador.

### Create (7690)

Envía una petición de instrucción al gateway Quadon. El cuerpo WSDL de `InstructionRequest` son dos notas opcionales, `note1` y `note2`. El script envía esas dos notas y ningún número de teléfono.

La petición JSON usa `createPortabilityOrder_request.header.msgidentifier`, `header.msgdatetime`, `portabilityOrder.note1` y `portabilityOrder.note2`. `msgdatetime` se convierte a DateTime.

El WSDL es `api/teletech.wsdl`. El endpoint es `${teletech.address.location}`.

La respuesta JSON es:

```json
{
  "createPortabilityOrder_response": {
    "header": {
      "errorCode": "",
      "errorDescription": "",
      "sender": "",
      "receiver": "",
      "msgType": "",
      "msgversion": "",
      "msgidentifier": "",
      "process": "",
      "pcsversion": "",
      "msgdatetime": ""
    }
  }
}
```

`errorCode` es el `errorcode` del gateway, convertido con `as String`. `msgdatetime` se convierte con `as String`.

Este flujo no tiene logger.

### Validate (7690)

Envía una petición de autorización al gateway Quadon. Esta es la comprobación de portabilidad: operador receptor, operador donante, código de enrutamiento, tipo de número, teléfono de contacto y rangos de números.

La petición JSON es `validatePortabilityOrder_request`:

| JSON | SOAP |
|---|---|
| `header.msgidentifier` | `msgidentifier` y `requestid` |
| `header.msgdatetime` | `msgdatetime`, convertido a DateTime |
| `portabilityOrder.recipientNetworkOperator` | `recipientnetworkoperator` |
| `portabilityOrder.donorNetworkOperator` | `donornetworkoperator` |
| `portabilityOrder.routingCode` | `routingcode` |
| `portabilityOrder.typeofnumbers` | `typeofnumbers` |
| `portabilityOrder.customerInformation.contactMethod.contacttelephonenumber` | `contacttelephonenumber` |
| `portabilityOrder.checkspassed` | `checkspassed`, convertido a Boolean |
| `portabilityOrder.overridecooloff` | `overridecooloff`, convertido a Boolean |
| `portabilityOrder.item` | un `item` por rango |

Cada item envía `telephonenumberseriestart`, `telephonenumberserieend` y `accounttype` convertido a Number. El encabezado de la petición también escribe `errorcode` `0` y `errorcodedescription` `Ok`. El nombre del cliente, la dirección, el SIM y los demás campos opcionales de autorización del WSDL no se mapean. El WSDL admite hasta 250 items.

La respuesta JSON es `validatePortabilityOrder_response`. El encabezado tiene la misma forma que create. El campo extra es `originalmessage`, tomado de `AcknowledgeMessage.messagebody.originalmessage`.

Este flujo no tiene logger.

### Publish (7691)

Devuelve al gateway Quadon la respuesta del operador. `publishPortabilityOrder_request.header.msgtype` elige la operación SOAP.

Cuando `msgtype` es `authorisation_response`, el flujo arma `AuthorisationResponse` y llama a `authorisationResponse`.

Cuando `msgtype` es `instruction_response`, el flujo arma `InstructionResponse` y llama a `instructionResponse`.

Los dos cuerpos envían `body.note1`, `body.note2` y cada `body.item`: inicio, fin, `responsecode` y `responsenote`. El inicio y el fin pasan por el substring. El script de autorización convierte esos dos campos a String antes del substring. El script de instrucción no lo hace. El encabezado copia `errorCode` y `errorDescription` del llamador. `msgdatetime` viene del llamador y se convierte a DateTime.

Cuando `msgtype` es cualquier otro valor, el choice no hace nada. El script de respuesta corre entonces sobre el JSON original y lee `AcknowledgeMessage`. Ese mapeo falla y el listener devuelve el estado 500.

La respuesta JSON es `publishPortabilityOrder_response.header`, con la misma forma de encabezado que create.

La petición entrante se registra en DEBUG. Con el `log4j2.xml` empaquetado, esa línea no se escribe.

Este es el único consumidor Quadon que declara `<wsc:web-service-security>` con actor `http://schemas.xmlsoap.org/soap/actor/next` y sin usuario, contraseña ni token. Create, validate y terminate no declaran seguridad de servicio web. El WSDL no contiene WS-Policy.

### Terminate (7692)

Envía un mensaje de terminación al gateway Quadon.

La petición JSON es `terminatePortabilityOrder_request`. `msgidentifier` sale de `header.msgidentifier` y también se escribe como `requestid`. `msgdatetime` es `now` en el servidor Mule. `errorcode` es `0`. `errorcodedescription` es `ok`.

El cuerpo lee tres claves JSON cuyo nombre empieza con un espacio: `" originalnetworkoperator"`, `" currentnetworkoperator"` y `" typeofnumbers"`. Cada `body.item` envía el substring de `telephonenumberseriestart` y `telephonenumberserieend`. El WSDL exige `typeofnumbers`.

El script de éxito es `output application/java` y un objeto vacío:

```json
{}
```

El listener no fija un tipo de respuesta JSON en este flujo.

El manejador de errores es `on-error-continue`. Deja este payload, registra el error y después evalúa `vars.counter as Number - 1`:

```json
{ "Error Message": { "Erromessage": "" } }
```

`Erromessage` es `error.description`. La clave está escrita así. Este flujo nunca define `counter`. Un valor nulo hace fallar la conversión `as Number`, así que el manejador falla después de haber armado ese JSON. El error sale entonces del flujo y el listener devuelve el estado 500 por defecto.

### Reimportación por archivo

`split-portability-orderFlow` consulta el directorio de entrada. El scheduler es `<fixed-frequency />` sin atributo de frecuencia. El listener no define matcher, así que cualquier archivo de ese directorio es elegible. Los valores por defecto del conector File 1.5.0 empaquetado son recursive `true`, watermark `DISABLED` y `applyPostActionWhenFailed` `true`. Un archivo en un subdirectorio de la carpeta de entrada también se toma. Un flujo que falla igual mueve el archivo.

Después del flujo, el archivo se mueve a `/apps/mule-enterprise-standalone-4.4.0/logs/portability/archive` y se renombra `TSTT_arcFile_` más `now()` más `.json`.

El flujo lee `payload.numberofTelephoneNumbers` y `payload.telephonenumberseriestart`. `counter` es la cantidad, convertida a Number. `initialnumber` es el inicio. Después llama a `looping-portability-order`.

El bucle corre mientras `counter >= 0`. El número de directorio de esa pasada es `initialnumber as Number + counter as Number`. Una cantidad de 3 procesa inicio+3, inicio+2, inicio+1 e inicio+0. Una cantidad de 0 igual procesa el inicio una vez. Después de cada pasada, `counter` se decrementa y el mismo flujo se llama a sí mismo. Cuando `counter` queda por debajo de 0, el bucle registra `All numbers were proccessed` en INFO. Esa ortografía es la del flujo.

Por cada número el bucle:

1. Llama a `genericDirectoryNumberRead` con `dirnum` igual a ese número y `npcodePub` igual a `E.164`. El item de sesión es `BU_ID` = `"3"`.
2. Reescribe la respuesta SOAP como JSON y guarda `dnId` y `dnStatus`.
3. Cuando `dnStatus` es la cadena `o`, llama a `phoneNumberReimport` y después a `posfDirectorynumbermodifyWrite`.
4. Con cualquier otro estado, incluido un estado ausente, deja `{ "message": "TelephoneNumber is not ported" }` y sigue. La pasada siguiente no usa ese payload.

`phoneNumberReimport` envía `phoneNumber` desde el `dirnum` del número de directorio, `npcode` `1`, `srcPlcodePub` `MNPE`, `portingDate` `now()`, `externalRequestId` `1` y `errorCodeInd` `"false"`. El tipo WSDL de `portingDate` es `xs:date`. El item de sesión es `BU_ID_PUB` = `TSTT`. El archivo no expande `MNPE`.

`posfDirectorynumbermodifyWrite` envía un item: `dnId` de la lectura, `dnAction` `BU`, `dnStatus` `r` y `buId` `1`. El item de sesión es `BU_ID` = `3`. El WSDL documenta esos tres campos como `DN ACTION`, `DN_STATUS` y `BU ID`.

El consumidor de número de directorio declara el mismo actor vacío de seguridad de servicio web que publish. La reimportación y la modificación no lo declaran.

Un error `WSC` es `on-error-continue`. El manejador guarda `error.description` en `errorBSCS` y agrega este JSON:

```json
{
  "Error Message": {
    "date": "",
    "TelephoneNumber": 0,
    "Erromessage": ""
  }
}
```

`date` es `now()`. `TelephoneNumber` es el mismo valor de inicio más contador. `Erromessage` es `errorBSCS`. La ruta de escritura es `file.loopingPortabilityOrder.path`, el directorio `/apps/mule-enterprise-standalone-4.4.0/logs/portability/errors`. Ese valor no tiene nombre de archivo. La etiqueta del procesador es `TSTT_ErrorFile.json`. El modo de escritura es append. Después de la escritura, el manejador decrementa `counter` y vuelve a llamar al bucle, así que los números restantes siguen.

Cualquier otro error es `on-error-propagate`. El manejador lo registra y los números restantes se detienen. Como `applyPostActionWhenFailed` vale true por defecto, ese archivo fallido igual se mueve a la carpeta de archivo.

El logger del payload, el logger del contador y los loggers de petición y respuesta de BSCS son DEBUG. El logger de finalización es INFO.

### Listener SOAP (8081)

`tstt-portability-management.xml` es un andamio de APIKit for SOAP. La ruta del listener es `/portabilityService/portabilityPort`. La configuración SOAPKit carga `teletech.wsdl`, servicio `portabilityService`, puerto `portabilityPort`. El archivo guarda ese WSDL como `api/teletech.wsdl`. No hay un `teletech.wsdl` en la raíz de la aplicación.

Cada flujo de operación devuelve un fault SOAP, `faultcode` `soap:Server` y `faultstring` `Operation [<operación>:\soapkit-config] not implemented`. Las once operaciones son `authorisationRequest`, `initialResponse`, `authorisationResponse`, `instructionRequest`, `instructionResponse`, `ported`, `abort`, `timedout`, `terminated`, `reactivate` y `nrInfoRequest`. El estado de éxito por defecto es 200. El estado de error por defecto es 500. Las dos respuestas envían el payload y `attributes.protocolHeaders`.

## Configuración

`global.xml` carga `config/${mule.env}-config.yaml` con `configuration-properties`. No usa el módulo de secure properties. `mule-artifact.json` no lista secure properties. Una `global-property` pone `mule.env` en `local` cuando el runtime no lo define. Un `mule.env` sin definir carga `local-config.yaml` y enlaza los listeners JSON a `localhost`. El listener SOAP sigue enlazado a `0.0.0.0:8081`.

Los archivos de la aplicación son `local`, `dev2`, `sit1`, `sit2`, `uat1`, `uat2`, `preprod` y `prod`. Los ocho archivos solo difieren en `tstt.esb.hostname.server`. Los puertos, las rutas, la URL de Quadon, la URL de BSCS y las rutas de archivo son iguales en todos los archivos, incluido `prod`. No hay keystore. No hay object store.

`log4j2.xml` escribe `$MULE_HOME/logs/TSTT-portabilityManagement.log` a 10 MB, 10 archivos. Los procesadores logger están en INFO. Los loggers HTTP están en WARN. El logger de cable comentado sigue comentado. Los loggers DEBUG de los flujos no escriben con este archivo. `exchange-docs/home.md` está vacío. `src/test` contiene `log4j2-test.xml` y ninguna suite MUnit.

`archive_file` es `TSTT_arcFile` en cada archivo YAML. Ningún flujo lee esa clave. El renombre del archivo usa `file.splitPortabilityOrder.pattern`.

### Hosts por ambiente

Cada listener JSON de un ambiente se enlaza al host del listener. `0.0.0.0` significa todas las interfaces de ese runtime. El puerto 8081 se enlaza a todas las interfaces en todos los ambientes.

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

La fila `local` es `local-config.yaml`. Runtime Manager no tiene un target local. Ese archivo se carga cuando `mule.env` no está definido, y los listeners JSON se enlazan a `localhost`.

Una URL de llamador es `http://{host del listener}:{puerto}{ruta}`. `{ruta}` es la columna Ruta de la tabla de operaciones. Esa columna ya incluye `/portabilityManagement`, por ejemplo `/portabilityManagement/createPortabilityOrder`. El `path` del YAML es solo el último segmento: `/createPortabilityOrder`, `/validatePortabilityOrder`, `/publishPortabilityOrder` o `/terminatePortabilityOrder`.

`dev2` pone el host del listener en `MUL-NDEV-APP`, un nombre de equipo. `preprod` pone `MUL-PPROD-APP`. El listener HTTP se enlaza a ese nombre, así que ese runtime tiene que resolverlo a una de sus propias direcciones. Prod enlaza los listeners JSON a todas las interfaces. El archivo de prod no comenta un nombre de host en esa línea.

### Gateway Quadon

Cada archivo de ambiente, incluidos `prod` y `local`, pone `teletech.address.location` en `http://mau-np-test.corp.tstt.local:80/webservice-service/gateway`.

El `soap:address` del WSDL es `https://np-test.tstt.co.tt/webservice-service/gateway`. El `address` del consumidor reemplaza esa ubicación en tiempo de ejecución. Cambiar la dirección del WSDL no mueve las llamadas. Cambiar el YAML sí.

UAT1 también guarda `secure::teletech.address.location` como `https://10.85.43.93/webservice-service/gateway`. Los cuatro consumidores Quadon leen `${teletech.address.location}`. La clave de Runtime Manager incluye el prefijo `secure::`, y esta aplicación no tiene configuración de secure properties. Los flujos conservan la dirección del YAML. La sección de despliegues registra esa propiedad.

### BSCS

Cada archivo de ambiente pone `bscs.wsdl.location` en `http://10.85.8.46:5508/wsi/services`. Los tres consumidores de BSCS usan esa propiedad.

El `soap:address` de cada WSDL de BSCS es `http://10.85.13.19:40008/wsi/services`. El `address` del consumidor reemplaza esa ubicación en tiempo de ejecución. La copia de customer-management del WSDL de número de directorio apunta a `10.85.8.46:5508`. Los tres WSDL de BSCS de este archivo apuntan a `10.85.13.19:40008`.

La ruta `/wsi/services` es la interfaz de servicios web de BSCS. Los namespaces de CIL 5 están bajo `http://ericsson.com/services/ws_CIL_5/`.

### Rutas de archivo

Estas rutas son las mismas en cada archivo YAML.

| Propiedad | Valor |
|---|---|
| `file.splitPortabilityOrder.path` | `/apps/mule-enterprise-standalone-4.4.0/logs/portability/input` |
| `file.splitPortabilityOrder.moveTo` | `/apps/mule-enterprise-standalone-4.4.0/logs/portability/archive` |
| `file.splitPortabilityOrder.pattern` | `TSTT_arcFile_` |
| `file.splitPortabilityOrder.format` | `.json` |
| `file.loopingPortabilityOrder.path` | `/apps/mule-enterprise-standalone-4.4.0/logs/portability/errors` |

La configuración File no define directorio de trabajo. Estas rutas absolutas son las que usan el listener y la escritura de errores. La aplicación no crea los directorios de entrada ni de archivo.

### Exchange

Revisado en Exchange el 22 de diciembre de 2026. All TSTT lista nueve assets. Ericsson lista las cinco HTTP API que All TSTT también lista. Esta aplicación no está en ninguna de las dos listas. El registro de Exchange de la organización es `exchange/exchange.es.md`.

### Access Management

Revisado en Access Management el 22 de diciembre de 2026. Se exportaron Audit Logs de los business groups TSTT y Ericsson. El registro de la organización es `access-management/access-management.es.md`.

### Runtime Manager Servers

Revisado en Runtime Manager Servers el 22 de diciembre de 2026. El registro de la organización es `runtime-manager/servers.es.md`. Esta aplicación está en `mule-enterprise-4.4` en UAT1, UAT2 y SIT1, y en UAT2 `mule-enterprise-4.9`. No está listada en SIT2, DEV2, PREPROD ni en el grupo de servidores de PROD. La página Applications de PROD del 23 de diciembre de 2026 sigue sin listarla. Esa captura es `runtime-manager/prod-console.es.md`.

### Runtime Manager Alerts

Revisado en Runtime Manager Alerts el 23 de diciembre de 2026. El registro de la organización es `runtime-manager/alerts.es.md`. UAT1, UAT2 y SIT1 muestran cada uno `You currently do not have any alerts.` DEV2, SIT2, PREPROD y PROD muestran la misma lista vacía. No hay definición de alerta ni destinatario. Esta lista es distinta de la pestaña Alerts History de la aplicación.

### Properties de servidor de Runtime Manager

Revisado en las Properties de servidor de Runtime Manager el 23 de diciembre de 2026. El registro de la organización es `runtime-manager/server-properties.es.md`. Custom Properties está vacía en cada target abierto. Discovered Properties está apagada. `mule.env` no está en esas páginas de servidor. La aplicación UAT2 `25857944` sigue definiendo la propiedad de aplicación `mule.env` en `uat2`. Esta aplicación no usa `mule.key`.

### Tráfico del dashboard de Runtime Manager

Revisado en los dashboards de Runtime Manager el 23 de diciembre de 2026. El registro de la organización es `runtime-manager/dashboard-traffic.es.md`. Las filas capturadas de UAT2 `mule-enterprise-4.4` para esta aplicación mostraron Started y 0 / 0 / 0 en 3 Hours, 24 Hours y 7 Days. Las filas capturadas de UAT1 mostraron Started y 0 / 0 / 0 en 7 Days y 2 Weeks. Las filas capturadas de SIT1 mostraron Unknown y 0 / 0 / 0 en 3 Hours, 24 Hours y 7 Days. El dashboard de UAT2 4.9 no se capturó. Esos ceros de un target Disconnected son respaldo para el punto 7. No prueban que el nodo no recibió requests.

## Despliegues

La fila `local` de la tabla de hosts es el archivo YAML, no un ambiente desplegado. Runtime Manager nombra el archivo desplegado `TSTT-portabilityManagement.jar`. El archivo de esta carpeta es `app_24273357_artifact.zip`. Su SHA-1 es `cfb6e35fbb082e5a46c3344ccd338af9da9577c2`, y ese hash es el de las páginas de Settings de UAT1 y SIT1. UAT1 y SIT1 informan runtime 4.4.0-20230724, agente 2.5.3, Java 11. El pom se construyó para 4.4.0-20230320. Las coordenadas Maven son `com.mycompany:TSTT-portabilityManagement:1.0.0-SNAPSHOT`. `requiredProduct` es `MULE_EE`. `minMuleVersion` es 4.4.0. Los conectores empaquetados son HTTP 1.7.3, Sockets 1.2.3, Web Service Consumer 1.8.1, File 1.5.0 y SOAPKit 1.3.3. `log4j2.xml` escribe `$MULE_HOME/logs/TSTT-portabilityManagement.log` a 10 MB, 10 archivos. `exchange-docs/home.md` está vacío.

`Unknown` en la página Servers del 22 de diciembre de 2026 significa que el target estaba Disconnected. La columna Estado de la app es el último estado que Runtime Manager informó para ese despliegue.

| Ambiente | Id de aplicación | Target | Estado del target | Estado de la app | Última actualización | Host del listener en el YAML |
|---|---|---|---|---|---|---|
| UAT1 | 24273357 | `mule-enterprise-4.4`, Gateway | Running | Started | 2025-06-23 | `maumuladm1.corp.tstt.local` |
| UAT2 | 26932216 | `mule-enterprise-4.4`, Mule | Running | Started | 2026-06-29 | `maumuladm2.corp.tstt.local` |
| UAT2 | 25857944 | `mule-enterprise-4.9`, Gateway | Disconnected | Stopped | 2025-12-23 | `maumuladm2.corp.tstt.local` |
| SIT1 | 17647595 | `mule-enterprise-4.4`, Mule | Disconnected | Started | 2023-10-06 | `maumultst1.corp.tstt.local` |
| DEV2 | no desplegada, verificado el 21-dic-2026 | — | — | — | — | `MUL-NDEV-APP` |
| SIT2 | no desplegada, verificado el 21-dic-2026 | — | — | — | — | `maumults2app.corp.tstt.local` |
| PREPROD | no desplegada, verificado el 21-dic-2026 | — | — | — | — | `MUL-PPROD-APP` |
| PROD | no desplegada, verificado el 21-dic-2026 | — | — | — | — | `0.0.0.0` |

UAT1 y SIT1 son el mismo archivo. El SHA-1 de Settings en los dos es `cfb6e35fbb082e5a46c3344ccd338af9da9577c2`. El id de aplicación de UAT1 es 24273357. El de SIT1 es 17647595. La fila de la lista de UAT1 está Started, tipo de target Hybrid, fecha de modificación 2025-06-23 08:02:37. La página de Settings llama Gateway a ese target y registra la actualización a las 2025-06-23 8:02:36AM.

La página de Settings de UAT1 muestra un uptime de 1 año 5 meses 21 días, contado desde la actualización del 23 jun 2025. Ese intervalo termina el 14 dic 2026.

UAT2 tiene dos copias de `tstt-portability-management-api`. La aplicación 26932216 está en `mule-enterprise-4.4`, Started, última actualización 2026-06-29. Su SHA-1 es `d65af8125bf00cc00739067620bb26c177acdb23`, comprobado contra `app_26932216_artifact.zip`. No se abrieron sus propiedades. La aplicación 25857944 está en `mule-enterprise-4.9`, Stopped, gateway 4.9.9, agente 2.7.7, Java 17, última actualización 2025-12-23 6:26:13AM. Su SHA-1 es `1fd0ec64e7b4fa68c1e259b3fcfd0cbbbceafa99`, comprobado contra `app_25857944_artifact.zip`. Ninguno de los dos hashes es `app_24273357_artifact.zip`. El host del listener de esas filas es el valor del YAML `uat2`.

DEV2, SIT2, PREPROD y PROD: no desplegada, verificado el 21-dic-2026.

Las propiedades de Runtime Manager reemplazan una clave del YAML cuando el nombre de la propiedad es la clave que lee el flujo.

UAT1 define una propiedad. El valor se abrió.

| Propiedad | Valor en el runtime de UAT1 | `uat1-config.yaml` |
|---|---|---|
| `secure::teletech.address.location` | `https://10.85.43.93/webservice-service/gateway` | `teletech.address.location` es `http://mau-np-test.corp.tstt.local:80/webservice-service/gateway` |

UAT1 tiene los dos valores al mismo tiempo. Una propiedad de Runtime Manager reemplaza el valor del YAML cuando su nombre es la clave que lee el flujo. Los flujos leen `${teletech.address.location}`. La clave de UAT1 es `secure::teletech.address.location`. Esta aplicación no tiene configuración de secure properties, así que esos nombres no coinciden y UAT1 llama a `http://mau-np-test.corp.tstt.local:80/webservice-service/gateway` desde `uat1-config.yaml`. El valor de runtime `https://10.85.43.93/webservice-service/gateway` se usa después de definir esa clave como `teletech.address.location`, el nombre que está en `global.xml`.

La aplicación de UAT2 `tstt-portability-management-api` define una propiedad.

| Propiedad | Valor en el runtime de UAT2 |
|---|---|
| `mule.env` | `uat2` |

Esa propiedad selecciona `uat2-config.yaml` cuando ese jar lee `${mule.env}`. La página de propiedades no define una dirección de gateway. El jar no es el archivo de esta carpeta, así que esta nota no describe los mapeos de ese jar.

Las propiedades de aplicación estaban vacías en SIT1.

Revisado en Runtime Manager Settings el 23 de diciembre de 2026. Flow Monitoring está Enabled en la aplicación UAT2 25857944 de `mule-enterprise-4.9`, con el texto `Send Flow Monitoring data to the management plane to view.` Está Disabled en UAT1, en la aplicación UAT2 26932216 de `mule-enterprise-4.4` y en SIT1, con el texto `Do not store any metadata.` Alerts History en cada despliegue muestra `There are no related alerts triggered.` Las aplicaciones UAT2 26932216 y 25857944 agregan DEBUG para `org.mule.service.http.impl.service.HttpMessageLogger`. Cada fila de Logging guardada tiene un botón de cierre. UAT1 y SIT1 no tienen categorías de Logging adicionales. La pestaña Logging sigue mostrando la fila vacía para agregar una categoría, con nivel INFO y el texto de ayuda `package.name`. DEV2, SIT2, PREPROD y PROD no están desplegadas. Una restauración de cualquiera de las dos copias de UAT2 tiene que definir la categoría DEBUG de HttpMessageLogger. Una restauración de la aplicación 25857944 también tiene que habilitar Flow Monitoring.

## Restaurar esta aplicación

Despliegue `app_24273357_artifact.zip` tal cual para UAT1 y SIT1. No lo descomprima para volver a comprimirlo. No hay object store, keystore ni `mule.key`. El listener de archivo es un scheduler. Las rutas de entrada, archivo y errores tienen que existir en el runtime, o el usuario del runtime tiene que poder usar esas rutas.

1. Instale Mule EE 4.4.0-20230724 en Java 11 y aplique una licencia vigente. El pom se construyó para 4.4.0-20230320. `minMuleVersion` es 4.4.0. UAT1 y SIT1 informan agente 2.5.3. La copia de UAT2 en 4.4 es la aplicación 26932216, también un jar distinto. La copia de UAT2 en 4.9 informa gateway 4.9.9, agente 2.7.7 y Java 17. Esa copia es un tercer jar.
2. Para UAT1 o SIT1, despliegue `app_24273357_artifact.zip`. Su SHA-1 es `cfb6e35fbb082e5a46c3344ccd338af9da9577c2`, el mismo archivo que Runtime Manager lista como `TSTT-portabilityManagement.jar` en UAT1 (aplicación 24273357) y SIT1 (aplicación 17647595). DEV2, SIT2, PREPROD y PROD: no desplegada, verificado el 21-dic-2026. Para la aplicación de UAT2 en 4.4, 26932216, despliegue `app_26932216_artifact.zip`, SHA-1 `d65af8125bf00cc00739067620bb26c177acdb23`. Para la aplicación de UAT2 en 4.9, 25857944, despliegue `app_25857944_artifact.zip`, SHA-1 `1fd0ec64e7b4fa68c1e259b3fcfd0cbbbceafa99`.
3. Ponga `mule.env` en el prefijo YAML del ambiente que se restaura: `prod`, `uat1`, `uat2`, `sit1`, `sit2`, `preprod` o `dev2`. El nombre PREPROD de Anypoint es el valor `preprod`. La aplicación de UAT2 en 4.9 pone `mule.env` en `uat2`. El proceso también arranca con `mule.env` sin definir. El valor empaquetado es entonces `local`, los listeners JSON se enlazan a `localhost`, y las direcciones del gateway y de BSCS siguen siendo las del YAML.
4. Con `mule.env=prod`, `prod-config.yaml` enlaza los listeners JSON a `0.0.0.0`. Los puertos 7690, 7691 y 7692 tienen que estar libres. El puerto 8081 tiene que estar libre en todos los ambientes. PROD no está desplegada, así que este paso describe ese archivo. El archivo no nombra un host de balanceador. El YAML de prod sigue llamando al gateway de prueba y a `10.85.8.46:5508`, y el listener de archivo sigue vigilando la ruta de logs del standalone 4.4.
5. En UAT1, UAT2, SIT1 y SIT2 el listener JSON se enlaza a un nombre de máquina (`maumuladm1`, `maumuladm2`, `maumultst1`, `maumults2app`). En dev2 se enlaza a `MUL-NDEV-APP`. En preprod se enlaza a `MUL-PPROD-APP`. La aplicación arranca solo cuando ese nombre resuelve a una dirección del runtime. En cualquier otra máquina, ponga `tstt.esb.hostname.server` en `0.0.0.0` antes de arrancar.
6. Cree los tres directorios bajo `/apps/mule-enterprise-standalone-4.4.0/logs/portability/`: `input`, `archive` y `errors`. El listener consulta `input`. Los archivos procesados pasan a `archive`. La escritura de errores usa la ruta `errors`.
7. Abra HTTP saliente hacia `mau-np-test.corp.tstt.local` puerto 80 y hacia `10.85.8.46` puerto 5508. Los cuatro flujos JSON llaman al gateway en la dirección del YAML. El trabajo de archivo llama a BSCS. UAT1 guarda `https://10.85.43.93/webservice-service/gateway` bajo `secure::teletech.address.location`. Los flujos leen `teletech.address.location`, así que conservan el host del YAML. No se abrieron las propiedades de SIT1.
8. Validate se alcanza en el puerto 7690, en `/portabilityManagement/validatePortabilityOrder`. El puerto 7692 es terminate.
9. La configuración SOAPKit nombra `teletech.wsdl`. El archivo contiene `api/teletech.wsdl`. Una restauración que tenga que servir el puerto 8081 tiene que confirmar que SOAPKit puede cargar el WSDL desde la ruta de `tstt-portability-management.xml`.

| Elemento | Ya registrado | Todavía hace falta para arrancar |
|---|---|---|
| Desplegable | UAT1 y SIT1: SHA-1 `cfb6e35fbb082e5a46c3344ccd338af9da9577c2`. Id de UAT1 24273357. Id de SIT1 17647595. UAT2 4.4, aplicación 26932216, SHA-1 `d65af8125bf00cc00739067620bb26c177acdb23`. UAT2 4.9, aplicación 25857944, SHA-1 `1fd0ec64e7b4fa68c1e259b3fcfd0cbbbceafa99`. La versión del jar de UAT1 es `1.0.0-SNAPSHOT`. `requiredProduct` es `MULE_EE`, `minMuleVersion` es 4.4.0. | `app_24273357_artifact.zip` para UAT1 y SIT1. UAT2 4.4 es `app_26932216_artifact.zip`. UAT2 4.9 es `app_25857944_artifact.zip`. Descomprimir un zip y volver a comprimirlo cambia el SHA-1. |
| `mule.env` | Prefijo de archivo listado arriba. La aplicación de UAT2 en 4.9 pone `mule.env` en `uat2`. Las Properties de servidor de Runtime Manager del 23 de diciembre de 2026 no la listan. Sin definir, se carga el valor empaquetado `local`, los listeners JSON se enlazan a `localhost` y el proceso igual arranca. | `-M-Dmule.env=prod` cuando la restauración debe usar `prod-config.yaml`. Déjelo sin definir solo cuando `localhost` sea el enlace previsto. En la aplicación de UAT2 en 4.9, vuelva a poner `mule.env` en `uat2`. |
| `mule.key` | No se usa. No hay configuración de secure properties ni valores YAML cifrados. | Nada para esta clave. Los listeners se enlazan sin ella. |
| Dirección del gateway | UAT1 guarda `secure::teletech.address.location` como `https://10.85.43.93/webservice-service/gateway`. Los flujos leen `teletech.address.location`, que el YAML pone en `http://mau-np-test.corp.tstt.local:80/webservice-service/gateway`. | El nombre de propiedad `teletech.address.location` cuando la restauración deba llamar a `10.85.43.93`. La clave `secure::` de la página de UAT1 no cambia la dirección que llaman los flujos. |
| Runtime | UAT1 y SIT1: Mule EE 4.4.0-20230724, Java 11, agente 2.5.3. UAT2 4.9: gateway 4.9.9, Java 17, agente 2.7.7. El pom apunta a 4.4.0-20230320. | Una licencia vigente de Mule EE. Anypoint es opcional. `mule.env` se puede poner en `wrapper.conf`. |
| Ruta de entrada | Prod enlaza los listeners JSON a `0.0.0.0` en 7690, 7691 y 7692. PROD no está desplegada. El puerto 8081 se enlaza a `0.0.0.0` en todos los ambientes. | El balanceador, el DNS y el firewall delante de esos puertos cuando ese es el archivo que se arranca. Todos son HTTP. HTTP saliente hacia el gateway en el puerto 80 y hacia `10.85.8.46:5508`. Los tres directorios de portabilidad en el runtime. |

Una licencia vigente es lo que el proceso necesita para arrancar. Ponga `mule.env` en el ambiente que se restaura. Si se deja sin definir, el valor empaquetado es `local` y los listeners JSON se enlazan a `localhost`. Si los hosts de Mule ya no existen, el balanceador también tiene que apuntar a los nodos nuevos. Las propiedades de aplicación estaban vacías en SIT1. Una propiedad cuyo nombre coincide con una clave del YAML reemplaza esa clave, incluida la URL de BSCS, el host del listener y las rutas de archivo. La propiedad de gateway de UAT1 no coincide con la clave que leen los flujos.

## Archivos fuente

Las rutas de abajo están dentro de `app_24273357_artifact.zip`.

| Archivo | Rol |
|---|---|
| `global.xml` | Tres listeners HTTP JSON, cuatro consumidores SOAP de Quadon, tres consumidores SOAP de BSCS, configuración de archivo, `mule.env` por defecto `local` |
| `create-portability-order.xml` | Puerto 7690, SOAP `instructionRequest` |
| `validate-portability-order.xml` | Puerto 7690, SOAP `authorisationRequest` |
| `publish-portability-order.xml` | Puerto 7691, SOAP `authorisationResponse` o `instructionResponse` |
| `terminate-portability-order.xml` | Puerto 7692, SOAP `terminated` |
| `split-portability-order.xml` | Listener de archivo y la llamada al bucle de números |
| `looping-portability-order.xml` | Un número de directorio por pasada, lectura en BSCS, reimportación y escritura de estado |
| `tstt-portability-management.xml` | Andamio SOAPKit del puerto 8081. Cada operación devuelve un fault de no implementada |
| `config/*-config.yaml` | Un archivo por ambiente. El host es la única diferencia. |
| `dwl/create-portabilty-order-prepare-request.dwl` | JSON a `InstructionRequest`. El nombre del archivo escribe portability como `portabilty`. |
| `dwl/create-portability-order-response.dwl` | `AcknowledgeMessage` a JSON |
| `dwl/validate-portability-order-prepare-request.dwl` | JSON a `AuthorisationRequest` |
| `dwl/validate-portability-order-response.dwl` | `AcknowledgeMessage` a JSON, incluido `originalmessage` |
| `dwl/publish-portability-order-prepare-request-authorisation.dwl` | JSON a `AuthorisationResponse` |
| `dwl/publish-portability-order-prepare-request-instruction.dwl` | JSON a `InstructionResponse` |
| `dwl/publish-portability-order-prepare-response.dwl` | `AcknowledgeMessage` a JSON |
| `dwl/terminate-portability-order-prepare-request.dwl` | JSON a `Terminated` |
| `dwl/terminate-portability-order-response.dwl` | Objeto vacío |
| `dwl/terminate-portability-order-error-response.dwl` | `Error Message.Erromessage` |
| `dwl/looping-portability-order-prepare-request-generic-directory.dwl` | Petición de lectura de número de directorio |
| `dwl/looping-portability-order-xml-to-json.dwl` | Respuesta SOAP a JSON |
| `dwl/looping-portability-order-prepare-next-invoke.dwl` | Petición `phoneNumberReimport` |
| `dwl/looping-portability-order-prepare-request-directory-number.dwl` | Petición `posfDirectorynumbermodifyWrite` |
| `dwl/looping-portability-order-default.dwl` | `TelephoneNumber is not ported` |
| `dwl/looping-portability-order-error-response.dwl` | JSON de error escrito cuando falla BSCS |
| `api/teletech.wsdl` | Quadon `portabilityService` |
| `api/genericDirectoryRead.wsdl` | `genericDirectoryNumberRead` |
| `api/phoneNumberReimport.wsdl` | `phoneNumberReimport` |
| `api/posfDirectorynumbermodifyWrite.wsdl` | `posfDirectorynumbermodifyWrite` |
| `api/receivePortabilityResponse.wsdl` | Empaquetado y sin uso. Contrato TSTT de 2015 `receiveValidationService` |
| `log4j2.xml` | Archivo rotativo `$MULE_HOME/logs/TSTT-portabilityManagement.log`, 10 MB, 10 archivos |
