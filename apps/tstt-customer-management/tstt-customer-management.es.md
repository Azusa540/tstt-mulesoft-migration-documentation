# tstt-customer-management

| Campo | Valor |
|---|---|
| Aplicación | tstt-customer-management |
| Rol | Fachada JSON sobre Ericsson BSCS. Cuatro lecturas CIL 5 y una escritura de transacción financiera |
| Runtime de Mule | 4.4 |
| Versión de la aplicación | 1.0.0-SNAPSHOT |
| Descripción | Aplicación Mule en Anypoint Runtime Manager. Cinco listeners HTTP independientes reciben JSON y llaman a Ericsson BSCS Customer Information Layer 5 (CIL 5) por SOAP. Conkord la documenta como parte de la copia de MuleSoft que permite restaurar la capa de integración. |

## Qué hace

BSCS (Billing and Customer Service System) es el sistema de facturación de Ericsson. Guarda el cliente, el contrato, el número de teléfono, el saldo y los asientos de caja. CIL 5 (Customer Information Layer 5) es la API SOAP sobre BSCS. Los WSDL empaquetados son `ws_CIL_5_*`. Un número de directorio es ese teléfono: `dirnum` es el valor marcable, `dnId` es el id interno de BSCS. `E.164` es el plan de numeración que envía la llamada de número de directorio. Es un valor fijo del script, no un campo del llamador.

La operación de pago es `financialTransactionWrite` en el puerto 7684. Publica un monto en efectivo en la cuenta de un cliente dentro del libro de facturación. No autoriza una tarjeta. La cuenta GL es la cuenta de mayor que usa ese asiento. `1121404000` es la cuenta de caja, enviada en cada pago como `glAccount`. `docGlAccount` es la cuenta que BSCS usa para los open items, las líneas de factura a las que se aplica el pago. `BU_ID` es la unidad de negocio. Cada llamada SOAP la envía como valor de sesión.

La aplicación queda delante de BSCS. Los llamadores envían JSON. El archivo no nombra el sistema que llama. BSCS responde SOAP, document/literal, con SOAP action vacío. Cada operación tiene su propio puerto. No hay RAML ni OpenAPI. No hay API Autodiscovery. El contrato es la ruta del listener, el mapeo DataWeave y el WSDL empaquetado en la aplicación.

Los cinco flows no se llaman entre sí. Un número de teléfono tiene que resolverse a un id de número de directorio en el puerto 7682 antes de que el historial de contrato en el puerto 7681 pueda usar ese id. Esta aplicación no encadena esas llamadas. Lo hace el llamador.

Todos los listeners son HTTP plano. El base path es `/customerManagement`. El read timeout del listener es 30 segundos. Los consumidores SOAP no definen un timeout de respuesta. Los listeners no definen `allowedMethods`, así que cada puerto acepta cualquier método HTTP. Una respuesta exitosa es `application/json` porque el script de respuesta fija esa salida. Los scripts del request SOAP fijan `application/xml`.

Cada llamada SOAP envía un ítem de session change `BU_ID`. Las cuatro lecturas toman ese valor de `customerInformation_request.header.businessUnit`. El pago lo toma de `request_payment_request.header.businessId`.

Address read y contract history declaran `<wsc:web-service-security>` con actor `http://schemas.xmlsoap.org/soap/actor/next` y sin usuario, contraseña ni token. Directory-number read, account balance y payment no declaran seguridad de web service. Ningún WSDL trae WS-Policy.

## Operaciones

| Flow | Puerto | Ruta | Payload del llamador | Operación BSCS |
|---|---|---|---|---|
| `customer-information-address-read-service-flow` | 7680 | `/customerManagement/addressRead` | JSON `customerInformation_request` | `addressRead` |
| `contract-history-read-flow` | 7681 | `/customerManagement/contractHistoryReadFlow` | JSON `customerInformation_request` | `dnContractHistoryRead` |
| `generic-directory-number-read-flow` | 7682 | `/customerManagement/genericDirectoryNumberRead` | JSON `customerInformation_request` | `genericDirectoryNumberRead` |
| `get-account-balanceFlow` | 7683 | `/customerManagement/customerAccountBalance/get` | JSON `customerInformation_request` | `customerRead` |
| `make-transactions` | 7684 | `/customerManagement/requestPayment/create` | JSON `request_payment_request` | `financialTransactionWrite` |

Los puertos, el base path y las rutas son los mismos en todos los archivos de ambiente. Solo cambia el host del listener. El host de cada ambiente está en la tabla de hosts.

Ejemplo, con el host de UAT1: `http://maumuladm1.corp.tstt.local:7680/customerManagement/addressRead`. Sustituya el host por el de la tabla. El archivo de prod se enlaza a todas las interfaces (`0.0.0.0`).

Cada flow tiene un error handler, `on-error-propagate`, sin filtro de tipo. Faults SOAP, timeouts, fallos de conexión, fallos de mapeo y un pago duplicado entran ahí. El handler registra el error y fija este JSON:

```json
{ "customerInformation_response": { "Erromessage": "" } }
```

`Erromessage` es `error.description`. La clave está escrita así en los cinco scripts de error, incluido el pago. El cuerpo de éxito del pago es `request_payment_response`. El script de error del pago igual construye `customerInformation_response`.

Los listeners no definen `http:error-response`. El handler fija el JSON de arriba y después propaga el error. La respuesta de error por defecto del conector HTTP es estado 500 y un cuerpo con `error.description`. El cliente recibe esa descripción. El JSON `Erromessage` es el payload del evento cuando el error sale del flow, y el listener no está configurado para enviarlo.

El handler no lee el detail del fault SOAP, así que un fault y un fallo de conexión llegan los dos como ese mismo `error.description`.

### Lectura de dirección (7680)

Lee la dirección postal y el nombre de la persona para un id público de cliente.

El JSON usa `customerInformation_request.header.csIdPub` y `header.businessUnit`. `csIdPub` se escribe en `addressReadRequest.inputAttributes.csIdPub`. `businessUnit` es el `BU_ID` de sesión.

El WSDL es `ws_CIL_5_AddressReadService.wsdl`, servicio `AddressReadService`, puerto `AddressReadServiceSoap11`, operación `addressRead`. El endpoint es `${bscs.wsdl.location}`.

BSCS responde `addressReadResponse`. El JSON de respuesta es:

```json
{
  "customerInformation_response": {
    "customerInfo": { "customerFullName": "", "customerAccount": "" },
    "customerAddress": {
      "street": "", "streetNo": "", "city": "", "country": "", "postalCode": "", "homePhone": ""
    }
  }
}
```

| JSON | Campo BSCS |
|---|---|
| `customerInfo.customerAccount` | `csIdPub`, la clave pública del cliente |
| `customerAddress.street` | `adrStreet` |
| `customerAddress.streetNo` | `adrStreetno`, cadena vacía si falta |
| `customerAddress.city` | `adrCity` |
| `customerAddress.country` | `countryIdPub` |
| `customerAddress.postalCode` | `adrZip`, cadena vacía si falta |
| `customerAddress.homePhone` | `adrPhn1`, teléfono 1, cadena vacía si falta |

`customerFullName` es la expresión `adrFname default "" ++ " " ++ adrLname default ""`. En DataWeave, `default` liga más flojo que `++`, así que esto es `adrFname default (" " ++ adrLname) default ""`. Un nombre presente se devuelve solo. Un nombre ausente devuelve un espacio inicial más el apellido. El último `default ""` aplica cuando esa concatenación falla, que es el caso cuando el apellido también falta.

Calle, ciudad y país se copian como los devolvió BSCS, incluido null. El resto del registro de cliente y dirección del WSDL no se mapea. El request de entrada y el cuerpo SOAP se registran en INFO. El logger de la respuesta es DEBUG.

### Historial de contrato (7681)

Lee el titular del contrato para un id de número de directorio.

El JSON usa `customerInformation_request.header.dnId` y `header.businessUnit`. `dnId` se escribe en `directoryNumberId`. La anotación del WSDL en ese elemento está vacía. El tipo del esquema es `xs:long`. `businessUnit` es el `BU_ID` de sesión.

El WSDL es `ws_CIL_5_DnContractHistoryReadService.wsdl`, servicio `DnContractHistoryReadService`, puerto `DnContractHistoryReadServiceSoap11`, operación `dnContractHistoryRead`. El endpoint es `${bscs.wsdl.location}`.

La respuesta JSON es un solo campo:

```json
{ "customerInformation_response": { "csIdPub": 0 } }
```

La clave JSON es `csIdPub`. El valor es `contracts.item.csId`, el id interno del titular del contrato (`xs:long`), no el `csIdPub` del contrato. Un `item` produce un número. Varios elementos `item` producen una lista. El id de contrato, las fechas y la clave pública del cliente no se mapean.

Request, cuerpo transformado y respuesta se registran en DEBUG. Con el `log4j2.xml` empaquetado, esas líneas no se escriben. El logger de error es ERROR.

### Número de directorio (7682)

Resuelve un resource number al id de número de directorio de BSCS.

El JSON usa `customerInformation_request.header.dirnumber` y `header.businessUnit`. `dirnumber` se escribe en `dirnum` (resource number). `npcodePub` es el literal `E.164`. `npcode` no se envía. `businessUnit` es el `BU_ID` de sesión.

El WSDL es `ws_CIL_5_GenericDirectoryNumberReadService.wsdl`, servicio `GenericDirectoryNumberReadService`, puerto `GenericDirectoryNumberReadServiceSoap11`, operación `genericDirectoryNumberRead`. El endpoint es `${bscs.wsdl.location}`.

La respuesta JSON es:

```json
{ "customerInformation_response": { "dnId": "" } }
```

`dnId` es la clave primaria del número de directorio, forzada con `as String`. Un `dnId` ausente falla esa coerción y corre el error handler. El resto del registro de número de directorio no se mapea.

El request de entrada y la respuesta se registran en DEBUG. No hay logger del cuerpo SOAP transformado. El logger de error es ERROR.

### Saldo de cuenta (7683)

Lee el saldo actual de un cliente. La operación SOAP es `customerRead`. El flow no devuelve el resto del registro de cliente.

El JSON usa `customerInformation_request.header.customerAccount` y `header.businessUnit`. `customerAccount` se escribe en `csIdPub` (id público de cliente BSCS). Es un campo JSON distinto del de address read, que usa `header.csIdPub` para el mismo elemento SOAP. `businessUnit` se fuerza con `as String` y se escribe como `BU_ID` de sesión. Un `businessUnit` null falla ese cast antes de la llamada SOAP.

Antes del mapeo, el flow guarda `header.businessUnit` en la variable `businessUnit`, y un valor ausente queda en `""`. El script de respuesta no lee esa variable.

El WSDL es `ws_CIL_5_CustomerReadService.wsdl`, servicio `CustomerReadService`, puerto `CustomerReadServiceSoap11`, operación `customerRead`. El endpoint es el literal `http://10.85.8.46:5508/wsi/services` en `global.xml`. No usa `bscs.wsdl.location`.

`csCscurbalance` es el saldo actual, tipo `money` en el namespace `http://lhsgroup.com/lhsws/money` (`amount` como `xs:double`, `currency` como `xs:string`). La respuesta JSON es:

```json
{ "customerInformation_response": { "customerAccount": { "currentAmount": "0.00 TTD" } } }
```

`currentAmount` es `amount as String`, un espacio y `currency as String`. Cualquiera de los dos ausente falla el cast y corre el error handler. Roles, asignaciones y los ids de cliente de `customerReadResponse` no se mapean.

El request de entrada y el cuerpo SOAP se registran en INFO. El logger de la respuesta es DEBUG. El logger de error es INFO.

### Pago (7684)

Publica una transacción financiera en BSCS. Es el único flow con idempotent-message validator, y el único que lee las constantes de pago del YAML.

El validador corre sobre el JSON de entrada, antes del mapeo SOAP. La expresión de id es `#[payload]`. El object store es `Object_store`. Una repetición de ese payload dentro del TTL no llama a BSCS. `MULE:DUPLICATE_MESSAGE` cae en el mismo error handler que cualquier otro error.

El JSON de request es `request_payment_request`:

| JSON | SOAP |
|---|---|
| `header.transactionId` | `transactionRefnum`, el código de referencia de la transacción |
| `body.customerAccount` | `csIdPub`, la clave pública del cliente |
| `body.paymentReferenceDate` | `refDate` |
| `body.paymentMethodId` | `payMethodId` |
| `body.paymentAmount` y `body.paymentCurrency` | `amountCashPay` (`money`) |
| `header.businessId` | `buId`, y el `BU_ID` de sesión |

`transDocumentId` es null. `entryDate` es `now` en el servidor Mule. El tipo WSDL de `entryDate` es `xs:date`. `postingPeriod` es el año y mes actuales del servidor, con formato `yyyyMM`. `handlingReasonId` es la propiedad `handlingReasonId` (`1`). `glAccount` es la propiedad `glAccount` (`1121404000`), la cuenta GL de caja. `creditDebit` es `C` en cada llamada. El WSDL describe ese flag como `D` o `C`.

`transItems` se escribe como un `item` vacío. `details.item.assAmountCashPay` es el monto cadena `1` y la moneda `TTD` en cada llamada. No es `paymentAmount` ni `paymentCurrency`.

`docGlAccount` es la cadena literal `${glAccount}`. DataWeave no expande ese token. La cuenta GL de caja se escribe solo en `glAccount`. El WSDL describe `docGlAccount` como la cuenta GL usada para los open items creados.

`useCaseCode` y `documentId` dependen de `body.paymentType`, comparado con la cadena `PARTIAL`.

Cuando `paymentType` es `PARTIAL`, `useCaseCode` es la propiedad `useCase2` (`CE2CO`) y `documentId` es null.

Cuando `paymentType` es cualquier otro valor, incluido ausente, la rama `otherwise` es un objeto. `useCaseCode` queda `{ useCaseCode: "CE2DD" }` y `documentId` queda `{ documentId: <invoiceId> }`. El writer XML anida esos elementos. Los tipos del WSDL son `xs:string` para `useCaseCode` y el document id tomado de `body.invoiceId`. `CE2DD` es la propiedad `useCase`.

El WSDL es `ws_CIL_5_FinancialTransactionWriteService.wsdl`, servicio `FinancialTransactionWriteService`, puerto `FinancialTransactionWriteServiceSoap11`, operación `financialTransactionWrite`. El endpoint es el literal `http://10.85.8.46:5508/wsi/services` en `global.xml`. No usa `bscs.wsdl.location`.

BSCS responde `resultList.item`. La respuesta JSON es:

```json
{
  "request_payment_response": {
    "header": { "transactionId": "" },
    "body": { "transactionDocumentNo": "" }
  }
}
```

`header.transactionId` es el `transactionId` de BSCS, el id interno de la transacción (`xs:long`), forzado con `as String`. Un id interno ausente falla ese cast y corre el error handler. `body.transactionDocumentNo` es el `transactionRefnum` de BSCS, la referencia que este flow envió desde el `transactionId` del llamador. Varios elementos `item` producen una lista en cada campo.

El request de entrada y el cuerpo SOAP se registran en INFO. El logger de la respuesta es DEBUG. El logger de error es INFO.

## Configuración

`global.xml` carga `config/${mule.env}-config.yaml` con `configuration-properties`. No usa el módulo secure-properties. `mule-artifact.json` no lista secure properties. Un `global-property` fija `mule.env` en `local` cuando el runtime no lo define. Un `mule.env` sin definir carga `local-config.yaml` y enlaza `localhost`.

Los archivos de la aplicación son `local`, `dev2`, `sit1`, `sit2`, `uat1`, `uat2`, `preprod` y `prod`. Puertos, rutas, la URL de BSCS y las constantes de pago son iguales en todos. El host del listener es la única diferencia. No hay schedulers. No hay API Autodiscovery. No hay keystore.

`log4j2.xml` escribe `$MULE_HOME/logs/TSTT-customerManagement.log` a 10 MB, 10 archivos. Los logger processors están en INFO. Los loggers HTTP están en WARN. El wire logger comentado sigue comentado. Los loggers DEBUG de los flows no escriben con este archivo. `exchange-docs/home.md` está vacío. `src/test` contiene `log4j2-test.xml` y no hay suite MUnit.

### Hosts por ambiente

Todos los listeners de un ambiente se enlazan al host del listener. `0.0.0.0` significa todas las interfaces de ese runtime.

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

La URL de un llamador es `http://{host del listener}:{puerto}{ruta}`. `{ruta}` es la columna Ruta de la tabla de operaciones. Esa columna ya incluye `/customerManagement`, por ejemplo `/customerManagement/addressRead`. El `path` del YAML es solo el último segmento: `/addressRead`, `/contractHistoryReadFlow`, `/genericDirectoryNumberRead`, `/customerAccountBalance/get` o `/requestPayment/create`.

`dev2` fija el host en `MUL-NDEV-APP`, un nombre de equipo. `preprod` fija `MUL-PPROD-APP`. El listener HTTP se enlaza a ese nombre, así que ese runtime tiene que resolverlo a una de sus propias direcciones. Prod se enlaza a todas las interfaces. El archivo de prod no comenta un nombre de host en esa línea.

### BSCS

Todos los archivos de ambiente, incluidos `prod` y `local`, fijan `bscs.wsdl.location` en `http://10.85.8.46:5508/wsi/services/` con la barra final. Address read, contract history y directory-number read usan esa propiedad.

Account balance y payment no. Los dos consumidores en `global.xml` fijan la dirección en `http://10.85.8.46:5508/wsi/services`, sin barra final. Cambiar el YAML no mueve esas dos llamadas.

El `soap:address` de cada WSDL es `http://10.85.8.46:5508/wsi/services`, el mismo host y puerto, sin la barra final. El `address` del consumidor reemplaza esa location en runtime.

La ruta `/wsi/services` es la interfaz de web services de BSCS. Los namespaces de CIL 5 están bajo `http://ericsson.com/services/ws_CIL_5/`. Los valores de dinero usan `http://lhsgroup.com/lhsws/money`.

### Constantes de pago

Estas cuatro claves están en la raíz de cada archivo YAML. Los valores no cambian por ambiente. Solo el flow de pago las lee.

| Propiedad | Valor | Se escribe en |
|---|---|---|
| `useCase` | `CE2DD` | `useCaseCode` cuando `paymentType` no es `PARTIAL`. El script lo anida dentro de otro elemento `useCaseCode`. |
| `useCase2` | `CE2CO` | `useCaseCode` cuando `paymentType` es `PARTIAL` |
| `handlingReasonId` | `1` | `handlingReasonId` |
| `glAccount` | `1121404000` | `glAccount` (cuenta GL de caja). `docGlAccount` recibe el literal `${glAccount}` en lugar de este valor. |

### Object store

`Object_store` está en memoria (`persistent="false"`). El TTL de la entrada y el intervalo de expiración son ambos `1000000` milisegundos, es decir 1000 segundos. Solo `make-transactions` lo usa. Un reinicio lo vacía. Un segundo nodo Mule no lo ve.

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

Revisado en los dashboards de Runtime Manager el 23 de diciembre de 2026. El registro de la organización es `runtime-manager/dashboard-traffic.es.md`. Las filas capturadas de UAT2 para esta aplicación mostraron Started y 0 / 0 / 0 en 3 Hours, 24 Hours y 7 Days. Las filas capturadas de UAT1 mostraron Started y 0 / 0 / 0 en 7 Days y 2 Weeks. Las filas capturadas de SIT1 mostraron Unknown y 0 / 0 / 0 en 3 Hours, 24 Hours y 7 Days. Esos ceros de un target Disconnected son respaldo para el punto 7. No prueban que el nodo no recibió requests.

## Despliegues

Revisado en Runtime Manager el 14 dic 2026. Runtime Manager no tiene un target local. La fila `local` de la tabla de hosts es el archivo YAML, no un ambiente desplegado. Runtime Manager nombra el archivo desplegado `TSTT-customerManagement.jar`. El archivo de esta carpeta es `app_24273363_artifact.zip`. Su SHA-1 es `e11f893106d8318b1df700d5338f6df7f92bc739`, y ese hash es el de las páginas de Settings de UAT1, UAT2 y SIT1. Runtime 4.4.0-20230724, agente 2.5.3, Java 11. El pom se construyó para 4.4.0-20230320. Las coordenadas Maven son `com.mycompany:TSTT-customerManagement:1.0.0-SNAPSHOT`. `requiredProduct` es `MULE_EE`. `minMuleVersion` es 4.4.0. Los conectores empaquetados son HTTP 1.7.3, Sockets 1.2.3, Web Service Consumer 1.8.3 y Object Store 1.2.1. `log4j2.xml` escribe `$MULE_HOME/logs/TSTT-customerManagement.log` a 10 MB, 10 archivos. `exchange-docs/home.md` está vacío.

`Unknown` en la página Servers del 22 de diciembre de 2026 significa que el target estaba Disconnected. La columna Estado de la app es el último estado que Runtime Manager informó para ese despliegue.

| Ambiente | Id de aplicación | Target | Estado del target | Estado de la app | Última actualización | Host del listener en el YAML |
|---|---|---|---|---|---|---|
| UAT1 | 24273363 | `mule-enterprise-4.4`, Gateway | Running | Started | 2025-06-23 | `maumuladm1.corp.tstt.local` |
| UAT2 | 26982068 | `mule-enterprise-4.4`, Mule | Running | Started | 2026-01-12 | `maumuladm2.corp.tstt.local` |
| SIT1 | 17647576 | `mule-enterprise-4.4`, Mule | Disconnected | Started | 2023-10-06 | `maumultst1.corp.tstt.local` |
| DEV2 | no desplegada, verificado el 21-dic-2026 | — | — | — | — | `MUL-NDEV-APP` |
| SIT2 | no desplegada, verificado el 21-dic-2026 | — | — | — | — | `maumults2app.corp.tstt.local` |
| PREPROD | no desplegada, verificado el 21-dic-2026 | — | — | — | — | `MUL-PPROD-APP` |
| PROD | no desplegada, verificado el 21-dic-2026 | — | — | — | — | `0.0.0.0` |

UAT1, UAT2 y SIT1 son el mismo archivo. El SHA-1 de Settings en los tres es `e11f893106d8318b1df700d5338f6df7f92bc739`.

El uptime de UAT1, leído el 14 dic 2026, era 1 año 5 meses 21 días, contado desde la actualización del 23 jun 2025. La página de Settings de UAT2 mostraba 11 meses 1 día 3 horas, contado desde la actualización del 12 ene 2026. Ese intervalo termina el 13 dic 2026, un día antes de la lectura de UAT1.

La lista de aplicaciones de UAT2 muestra esta aplicación una vez, en `mule-enterprise-4.4`. La misma pantalla muestra `e-sl-adapter-api` y `tstt-portability-management` una segunda vez en `mule-enterprise-4.9` (runtime 4.9.9). Esta aplicación no tiene fila 4.9 en esa lista.

DEV2, SIT2, PREPROD y PROD: no desplegada, verificado el 21-dic-2026.

Las propiedades de aplicación estaban vacías en UAT1, UAT2 y SIT1.

Revisado en Runtime Manager Settings el 23 de diciembre de 2026. Flow Monitoring está Disabled en UAT1, UAT2 y SIT1, con el texto `Do not store any metadata.` Alerts History en cada despliegue muestra `There are no related alerts triggered.` UAT1, UAT2 y SIT1 no tienen categorías de Logging adicionales. La pestaña Logging sigue mostrando la fila vacía para agregar una categoría, con nivel INFO y el texto de ayuda `package.name`. DEV2, SIT2, PREPROD y PROD no están desplegadas.

## Restaurar esta aplicación

Despliegue `app_24273363_artifact.zip` tal cual. No lo descomprima para volver a comprimirlo. El object store está en memoria, así que no hay store que restaurar. No hay scheduler ni keystore. No hay secure property ni `mule.key`.

1. Instale Mule EE 4.4.0-20230724 en Java 11 y aplique una licencia vigente. El pom se construyó para 4.4.0-20230320. `minMuleVersion` es 4.4.0. UAT1, UAT2 y SIT1 informan agente 2.5.3.
2. Despliegue `app_24273363_artifact.zip`. Su SHA-1 es `e11f893106d8318b1df700d5338f6df7f92bc739`, el mismo archivo que Runtime Manager lista como `TSTT-customerManagement.jar` en UAT1, UAT2 y SIT1. DEV2, SIT2, PREPROD y PROD: no desplegada, verificado el 21-dic-2026.
3. Fije `mule.env` al prefijo del YAML del ambiente que se restaura: `prod`, `uat1`, `uat2`, `sit1`, `sit2`, `preprod` o `dev2`. El nombre Anypoint PREPROD es el valor `preprod`. El proceso también arranca con `mule.env` sin definir. El default empaquetado es entonces `local`, los listeners se enlazan a `localhost` y BSCS sigue siendo `10.85.8.46:5508`.
4. Con `mule.env=prod`, `prod-config.yaml` enlaza los listeners a `0.0.0.0`. Los puertos 7680, 7681, 7682, 7683 y 7684 tienen que estar libres. PROD no está desplegada, así que este paso describe ese archivo. El archivo no nombra un host de balanceador.
5. En UAT1, UAT2, SIT1 y SIT2 el listener se enlaza a un nombre de máquina (`maumuladm1`, `maumuladm2`, `maumultst1`, `maumults2app`). En dev2 se enlaza a `MUL-NDEV-APP`. En preprod se enlaza a `MUL-PPROD-APP`. La aplicación arranca solo cuando ese nombre resuelve a una dirección del runtime. En cualquier otra máquina, fije `tstt.esb.hostname.server` en `0.0.0.0` antes de arrancar.
6. Abra HTTP de salida hacia `10.85.8.46` puerto 5508. Address read, contract history y directory-number read llaman a `http://10.85.8.46:5508/wsi/services/`. Account balance y payment llaman a `http://10.85.8.46:5508/wsi/services`. Las dos cadenas están en este archivo. La propiedad del YAML no mueve las llamadas de saldo ni de pago.
7. El comportamiento del pago sigue las constantes y la rama `PARTIAL` descritas arriba. Restaurar el archivo restaura esos valores con él. `docGlAccount` sigue siendo el literal `${glAccount}` salvo que se cambie el script DataWeave.

| Ítem | Ya registrado | Todavía hace falta para arrancar |
|---|---|---|
| Desplegable | Un archivo en UAT1, UAT2 y SIT1. SHA-1 `e11f893106d8318b1df700d5338f6df7f92bc739`. Versión `1.0.0-SNAPSHOT`. `requiredProduct` es `MULE_EE`, `minMuleVersion` es 4.4.0. El id de aplicación de UAT1 es 24273363. | `app_24273363_artifact.zip` en esta carpeta. Despliegue ese archivo. Descomprimirlo y volver a comprimirlo cambia el SHA-1. |
| `mule.env` | Prefijo de archivo listado arriba. Las Properties de servidor de Runtime Manager del 23 de diciembre de 2026 no la listan. Sin definir, carga el default empaquetado `local`, los listeners se enlazan a `localhost` y el proceso igual arranca. | `-M-Dmule.env=prod` cuando la restauración debe usar `prod-config.yaml`. Déjelo sin definir solo cuando el enlace previsto sea `localhost`. |
| `mule.key` | No se usa. No hay config de secure-properties ni valores YAML cifrados. | Nada para esta clave. Los listeners se enlazan sin ella. |
| Runtime | Mule EE 4.4.0-20230724, Java 11, agente 2.5.3 en UAT1, UAT2 y SIT1. Target del pom 4.4.0-20230320. | Una licencia vigente de Mule EE. Anypoint es opcional. `mule.env` puede fijarse en `wrapper.conf`. |
| Ruta de entrada | `prod-config.yaml` se enlaza a `0.0.0.0` en 7680 a 7684. PROD no está desplegada. | El balanceador, el DNS y el firewall delante de esos cinco puertos cuando ese es el archivo que se arranca. Los cinco son HTTP. HTTP de salida hacia `10.85.8.46:5508`. |

Una licencia vigente es lo que el proceso necesita para arrancar. Fije `mule.env` al ambiente que se restaura. Sin definir, el default empaquetado es `local` y los listeners se enlazan a `localhost`. Si los hosts Mule ya no están, el balanceador tiene que apuntar a los nodos nuevos. Las propiedades de aplicación estaban vacías en UAT1, UAT2 y SIT1. Una propiedad con el mismo nombre que una clave del YAML reemplazaría esa clave en los tres consumidores que leen `bscs.wsdl.location`. No cambiaría las dos direcciones fijas de `global.xml`.

## Archivos fuente

Las rutas de abajo están dentro de `app_24273363_artifact.zip`.

| Archivo | Rol |
|---|---|
| `global.xml` | Cinco listeners HTTP, cinco consumidores SOAP de BSCS, object store en memoria, default `mule.env` = `local` |
| `customer-information.xml` | Puertos 7680, 7681 y 7682 |
| `get-account-balance.xml` | Puerto 7683, SOAP `customerRead` |
| `make-transactions.xml` | Puerto 7684, validador idempotente, SOAP `financialTransactionWrite` |
| `config/*-config.yaml` | Un archivo por ambiente. El host es la única diferencia. |
| `dwl/*-prepare-request.dwl` | JSON hacia SOAP de CIL 5 |
| `dwl/*-response.dwl` | SOAP de CIL 5 hacia JSON |
| `dwl/*-response-error.dwl` y `dwl/generic-directory-number-read-error-response.dwl` | `customerInformation_response.Erromessage` |
| `api/ws_CIL_5_AddressReadService.wsdl` | `addressRead` |
| `api/ws_CIL_5_DnContractHistoryReadService.wsdl` | `dnContractHistoryRead` |
| `api/ws_CIL_5_GenericDirectoryNumberReadService.wsdl` | `genericDirectoryNumberRead` |
| `api/ws_CIL_5_CustomerReadService.wsdl` | `customerRead` |
| `api/ws_CIL_5_FinancialTransactionWriteService.wsdl` | `financialTransactionWrite` |
| `log4j2.xml` | Archivo rotativo `$MULE_HOME/logs/TSTT-customerManagement.log`, 10 MB, 10 archivos |
