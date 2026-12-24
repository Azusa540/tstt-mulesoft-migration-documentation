# e-fusion-hcm-proxy-api

| Campo | Valor |
|---|---|
| Aplicación | e-fusion-hcm-proxy-api |
| Rol | Fachada PeopleSoft Employee HR sobre Oracle Fusion HCM |
| Runtime de Mule | 4.4 |
| Versión de la aplicación | 1.0.1 |
| Descripción | Aplicación Mule que conserva la operación SOAP `getEmployeeStatus` de PeopleSoft `EmployeeHR` y la responde desde `publicWorkers` de Oracle Fusion Cloud HCM. Registra ese listener en API Manager mediante API Autodiscovery. Conkord la documenta como parte de la copia de MuleSoft que permite restaurar la capa de integración. |

## Qué hace

La aplicación tiene un contrato de entrada y una llamada de backend.

El llamador envía la operación `getEmployeeStatus` de PeopleSoft Integration Broker a `/PeopleSoftHRWS`. El flow lee `EMPLID`, busca a esa persona en Fusion `publicWorkers` y devuelve un `Employee_Res` de PeopleSoft. El nombre del servicio, la forma del mensaje y la ruta siguen siendo PeopleSoft. Los datos del trabajador vienen de Fusion.

El puerto del listener es 18086 en `uat1-config.yaml` y 8086 en los demás archivos de ambiente. La ruta es `/PeopleSoftHRWS` en todos. No hay RAML ni OpenAPI. El contrato es esa ruta, el mapeo DataWeave y `api/T_EMPLOYEE.1.wsdl`.

Oracle Fusion Cloud HCM guarda los trabajadores, las asignaciones y los grados. Todos los archivos de ambiente usan el pod `ekla.fa.ca2.oraclecloud.com` (`fa` es Fusion Applications, `ca2` es la región de Canadá). El recurso REST es `publicWorkers` del catálogo `11.13.18.05`. `PersonNumber` es el número de empleado del trabajador. Una asignación es una fila de puesto, y el grado está en esa asignación.

Las propiedades del listener están bajo `mule.peoplesoft_hr`. Las del cliente Fusion están bajo `peoplesoft`. Los dos nombres son claves de configuración. El host de `peoplesoft.host` es el pod de Fusion.

## Operación

| Flow | Puerto | Ruta | Payload del llamador | Backend |
|---|---|---|---|---|
| `api-main` y `getEmployeeStatus:\soapkit-config` | 18086 en UAT1, 8086 en los demás | `/PeopleSoftHRWS` | SOAP `EmployeeHR.getEmployeeStatus` | REST `publicWorkers` de Fusion HCM |

`api-main` es el listener HTTP y el router SOAP. `getEmployeeStatus:\soapkit-config` es la implementación que APIkit llama para esa operación. El host del listener de cada ambiente está en la tabla de hosts.

### Get employee status

Consulta de empleado de PeopleSoft respondida desde Fusion `publicWorkers`.

Ejemplo, con el host listener de UAT1: `http://maumuladm1.corp.tstt.local:18086/PeopleSoftHRWS`. Prod escucha en todas las interfaces y publica `http://maumulmgr1.corp.tstt.local:8086/PeopleSoftHRWS`. Sustituir el host y el puerto del listener con la tabla de hosts.

APIkit SOAP expone `getEmployeeStatus` en el servicio `EmployeeHR`, puerto `T_EMPLOYEE_Port`. El SOAP action del WSDL es `EmployeeHR.v1`.

El elemento del request es `Employee_Req` / `T_EMPLOYEE_REQ`:

| Campo | XSD | Qué hace el flow |
|---|---|---|
| `EMPLID` | Id de empleado, hasta 11 caracteres | Se guarda como `employeeID` y se envía como `PersonNumber` |
| `EMPL_RCD` | Registro de empleo, entero de 3 dígitos | No se lee. El grado se toma de `assignments[0]` |

El flow hace un GET a Fusion por HTTPS con autenticación básica. La URL que arma es:

`https://{peoplesoft.host}:{peoplesoft.port}/{peoplesoft.path}?q=PersonNumber={EMPLID}&expand=assignments`

Con los valores de todos los archivos de ambiente, queda:

`https://ekla.fa.ca2.oraclecloud.com:443/hcmRestApi/resources/11.13.18.05/publicWorkers?q=PersonNumber={EMPLID}&expand=assignments`

El request HTTP también define un query parameter `q` con `PersonNumber={EMPLID}`, así que la llamada lleva `q` dos veces. `expand=assignments` está solo en el string de la URL. Esa expansión es la que devuelve `assignments`, y el grado se lee de ahí.

Los headers del request son `Content-Type: application/vnd.oracle.adf.resourceitem+json` y `REST-Framework-Version: 4`. El usuario es `mulesoftapp`. La contraseña es la propiedad Blowfish `peoplesoft.password`. El trust store TLS está en `insecure="true"`, así que el certificado de Fusion no se verifica.

El pool de conexiones HTTP usa `maxConnections` `-1`, `connectionIdleTimeout` `30000` ms y `responseBufferSize` `1024`. El elemento request no define `responseTimeout`. No usa `until-successful`. Cada request entrante ejecuta este GET.

La expresión del choice es `payload.items != []`:

- Cuando esa expresión es verdadera, corre `dwl/response-ok.dwl`. Una lista vacía no toma esta rama. Un campo `items` ausente sí, porque la comparación con `[]` es verdadera, y la transformación falla en `items[0]`.
- Si no, corre `dwl/response-no-employee.dwl`. El listener igual responde HTTP 200.

Cuando corre `response-ok.dwl` lee solo `items[0]`. Un payload de Fusion con más de un trabajador igual devuelve el primero.

| Campo SOAP | Valor |
|---|---|
| `T_SUCCESS_FLAG` | `Y` |
| `NAME` | `items[0].ListName`. El XSD de PeopleSoft para `NAME` permite 50 caracteres y su patrón exige una coma. El mapeo copia `ListName` sin revisar largo ni patrón. |
| `HR_STATUS` | El literal `A`. No se lee ningún campo de estado de Fusion. |
| `PAYGROUP` | `gradeCodes.{items[0].assignments[0].GradeCode[0]}` |

`T_EMPLOYEE_RES` se escribe con `class="R"`, la marca de rowset de PeopleSoft.

`GradeCode[0]` es la clave de búsqueda. En una lista, es el primer elemento. En un string, DataWeave devuelve el primer carácter. Las claves del YAML son códigos completos (`CLM`, `JS1_35`, `SS2`). Una clave sin entrada en `gradeCodes` se escribe como el literal `GradeCode Not Mapped`. Si `assignments` falta o está vacío, `assignments[0]` hace fallar la transformación.

El XSD de PeopleSoft define `PAYGROUP` como 3 caracteres. El mapeo escribe la etiqueta de la tabla de abajo, por ejemplo `Junior Staff` o `C-Level Management`. El XML de respuesta lo arma DataWeave, y esa etiqueta es el valor que recibe el llamador.

La tabla de grados es la misma en todos los archivos de ambiente.

| `GradeCode` de Fusion | Valor escrito en `PAYGROUP` |
|---|---|
| `CLM` | C-Level Management |
| `EXE` | Executive Management |
| `XMP` | Exempt Management |
| `SMG` | Senior Management |
| `SEC` | Section Management |
| `SS1`, `SS2`, `SS3`, `SS4` | Senior Staff |
| `JS1`, `J1A`, `JS2`, `JS3`, `JS4`, `JS5`, `JS6`, `JS7`, `JS8`, `JS9` | Junior Staff |
| `JS1_35`, `JS1_40`, `J1A_35`, `J1A_40`, y el par `_35` / `_40` de `JS2` a `JS9` | Junior Staff |
| `NEM` | Non Employee |

Cuando corre `response-no-employee.dwl`, los mismos cuatro campos vuelven así:

| Campo SOAP | Valor |
|---|---|
| `T_SUCCESS_FLAG` | `N` |
| `NAME` | vacío |
| `HR_STATUS` | vacío |
| `PAYGROUP` | vacío |

`getEmployeeStatus:\soapkit-config` no tiene error handler. Una llamada fallida a Fusion, o una transformación fallida, la atiende el error response del listener de `api-main`. Esa respuesta devuelve el payload del error. El status es `attributes.additionalTransportData.statusCode`, o 500 cuando ese valor no está. El cuerpo no es un `Employee_Res`.

`T_EMPLOYEE.1.wsdl` es el WSDL que carga el router. Su dirección SOAP es `http://192.168.29.57:10050/PSIGW/PeopleSoftServiceListeningConnector`. APIkit la reemplaza en runtime por `http://{loadBalancer.hostname}:{port}`. `T_EMPLOYEE.1.remote.wsdl` apunta a `http://psmauhcm.tstt.co.tt:10400/PSIGW/PeopleSoftServiceListeningConnector` y no se carga. Las direcciones dentro de los archivos WSDL no son las direcciones de runtime.

El WSDL declara un username token opcional de WS-Security en `getEmployeeStatus`. El flow no revisa ese token.

El flow registra el payload entrante y la respuesta SOAP en DEBUG. `log4j2.xml` deja `org.mule.runtime.core.internal.processor.LoggerMessageProcessor` en INFO. UAT1 y PROD suben ese logger a DEBUG, así que esas dos líneas se escriben ahí. La aplicación no tiene scheduler.

## Configuración

`global.xml` carga `config/${mule.env}-config.yaml` y lo descifra con `${mule.key}` (Blowfish). Los archivos de la aplicación son `local`, `dev2`, `sit1`, `sit2`, `uat1`, `uat2`, `preprod` y `prod`. El listener, el host SOAP publicado y el cliente Fusion de abajo salen de esos YAML. `mule.env` y `mule.key` no están dentro de la aplicación.

### Hosts por ambiente

El listener se enlaza a `mule.peoplesoft_hr.http.host` y `mule.peoplesoft_hr.http.port`. `0.0.0.0` significa todas las interfaces de ese runtime. La dirección SOAP que publica APIkit usa `loadBalancer.hostname` y el mismo puerto.

| Ambiente | Host listener | Puerto | Host SOAP publicado |
|---|---|---|---|
| uat1 | `maumuladm1.corp.tstt.local` | 18086 | `maumuladm1.corp.tstt.local` |
| uat2 | `maumuladm2.corp.tstt.local` | 8086 | `maumuladm2.corp.tstt.local` |
| sit1 | `maumultst1.corp.tstt.local` | 8086 | `maumultst1.corp.tstt.local` |
| sit2 | `maumults2app.corp.tstt.local` | 8086 | `maumults2app.corp.tstt.local` |
| dev2 | `MUL-NDEV-APP` | 8086 | `MUL-NDEV-APP` |
| preprod | `0.0.0.0` | 8086 | `MUL-PPROD-APP` |
| prod | `0.0.0.0` | 8086 | `maumulmgr1.corp.tstt.local` |
| local | `localhost` | 8086 | `maumulmgr1.corp.tstt.local` |

La URL de un llamador es `http://{host listener}:{puerto}/PeopleSoftHRWS`.

UAT1, desde `uat1-config.yaml`: `http://maumuladm1.corp.tstt.local:18086/PeopleSoftHRWS`.

Prod escucha en todas las interfaces. La dirección SOAP que publica es `http://maumulmgr1.corp.tstt.local:8086/PeopleSoftHRWS`. `maumulmgr1.corp.tstt.local` es el tier Mule de prod.

`dev2` define el host listener como `MUL-NDEV-APP`, un nombre de equipo y no un nombre `corp.tstt.local`. El mismo string es el host listener de dev2 en las otras aplicaciones de UAT1. El listener HTTP se enlaza a ese nombre, así que el runtime de dev2 tiene que resolverlo a una de sus propias direcciones.

Preprod escucha en todas las interfaces y publica `http://MUL-PPROD-APP:8086/PeopleSoftHRWS`.

### Backend

Todos los archivos de ambiente llaman al mismo recurso de Fusion con el mismo usuario. UAT, SIT, preprod, prod y local no apuntan a pods distintos en esta copia.

| Parámetro | Valor en todos los archivos de ambiente |
|---|---|
| Host | `ekla.fa.ca2.oraclecloud.com` |
| Puerto | `443` |
| Ruta | `hcmRestApi/resources/11.13.18.05/publicWorkers` |
| Usuario | `mulesoftapp` |

La contraseña cifrada es `![NQVmyY5zWKkYHAQs/7jL0g==]` en uat1, uat2, sit1, sit2, dev2, preprod y local. Prod es `![6T2JcDhFQzM7Psqm4ioFDA==]`.

### API Manager

`global.xml` registra `api-main` con API Autodiscovery, `ignoreBasePath="true"`. El id es `secure::api.id` y cambia por ambiente. `local` usa el id de UAT1.

Revisado en API Manager el 22 de diciembre de 2026. Organización `f944ce9c-dc41-445b-a40c-dba29b61dc68`. La lista de cada ambiente muestra esta API con Runtime Mule 4, versión v1, tipo de endpoint Http y Client Applications 0. Error Rate y Total Requests muestran No data. En la lista de SIT1 esas dos celdas se ven en blanco.

Cada resumen abierto muestra Type HTTP, Asset Version 2.0.0 (Latest), Implementation URI N/A, API Label `-`, API Version v1, API Status Unregistered, Consumer Endpoint N/A y Mule Version 4.4.0. El aviso dice que la API todavía tiene que conectarse a la aplicación Mule con Autodiscovery. Key Metrics solo ofrece un enlace a la experiencia enhanced. No se abrieron las páginas Settings.

| Ambiente | Instancia | Creada | Políticas | SLA tiers | Contratos | Alertas |
|---|---|---|---|---|---|---|
| UAT1 | `18996845` | 09-28-2023 11:30 | ninguna | ninguno | ninguno | ninguna |
| UAT2 | `19018973` | 10-05-2023 12:19 | `Rate limiting - SLA based` | ninguno | ninguno | ninguna |
| SIT1 | `19018983` | 10-05-2023 12:21 | ninguna | ninguno | ninguno | ninguna |
| SIT2 | `19019025` | 10-08-2023 12:31 | ninguna | ninguno | ninguno | ninguna |
| DEV2 | `19018594` | 10-05-2023 11:58 | ninguna | ninguno | ninguno | ninguna |
| PREPROD | `19019034` | 10-06-2023 12:33 | ninguna | ninguno | ninguno | ninguna |
| PROD | `19004924` | 09-29-2023 10:00 | ninguna | ninguno | ninguno | ninguna |

La instancia de UAT2 `19018973` tiene una política de instancia, `Rate limiting - SLA based`, aplicada a todas las peticiones. El tooltip del icono de la política dice `QUALITY OF SERVICE`. No hay políticas automatizadas. No se abrió la fila de la política, así que la versión, los límites numéricos y cualquier configuración extra no quedan registrados. Es la única política de instancia de la página, así que el orden de ejecución es esa sola política. Los SLA tiers de la misma instancia están vacíos: `There are no SLA tiers for this instance`.

Las páginas de contratos muestran `Api instance contracts (0)` y `Group contracts (0)`, con `There are no contracts for this instance`. No se registra nombre ni dueño de aplicación cliente porque no hay contrato listado. Las páginas de alertas muestran `No alerts available for this instance`.

No se capturó Analytics de los últimos 90 días. El resumen clásico y las listas de instancias no muestran conteos de peticiones. Runtime Manager PROD está Disconnected, así que `No data` en la lista de PROD no prueba que no haya tráfico.

### Exchange

Revisado en Exchange el 22 de diciembre de 2026. Esta aplicación es el asset HTTP API `e-fusion-hcm-proxy-api` en el business group Ericsson (`f944ce9c-dc41-445b-a40c-dba29b61dc68`). La versión del asset `2.0.0` está Stable y Not Validated. La versión de API es `v1 Private`. La publicó Christian Harris. La documentación de Home está vacía. El menú de tres puntos muestra Search for content y Delete versions. Download no aparece, y el asset no guarda un archivo RAML, OAS ni WSDL. Manage versions lista un solo patch, `2.0.0` Stable, con las siete instancias de API Manager de la tabla de arriba. El registro de Exchange de la organización es `exchange/exchange.es.md`.

### Access Management

Revisado en Access Management el 22 de diciembre de 2026. Se exportaron Audit Logs de los business groups TSTT y Ericsson. El registro de la organización es `access-management/access-management.es.md`. La exportación de Ericsson registra la creación en UAT2 de `rate-limiting-sla-based` versión `1.2.9` en la instancia `19018973`.

### Runtime Manager Servers

Revisado en Runtime Manager Servers el 22 de diciembre de 2026. El registro de la organización es `runtime-manager/servers.es.md`. Esta aplicación está en `mule-enterprise-4.4` en UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD y el grupo de servidores de PROD. No está en UAT2 `mule-enterprise-4.9`.

### Runtime Manager Alerts

Revisado en Runtime Manager Alerts el 23 de diciembre de 2026. El registro de la organización es `runtime-manager/alerts.es.md`. UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD y PROD muestran cada uno `You currently do not have any alerts.` No hay definición de alerta ni destinatario. Esta lista es distinta de las alertas de instancia de API Manager de la tabla de arriba, y de la pestaña Alerts History de la aplicación.

### Properties de servidor de Runtime Manager

Revisado en las Properties de servidor de Runtime Manager el 23 de diciembre de 2026. El registro de la organización es `runtime-manager/server-properties.es.md`. Custom Properties está vacía en cada target abierto. Discovered Properties está apagada. `mule.key` y `mule.env` no están en esas páginas. El valor de `mule.key` se entrega aparte.

### Tráfico del dashboard de Runtime Manager

Revisado en los dashboards de Runtime Manager el 23 de diciembre de 2026. El registro de la organización es `runtime-manager/dashboard-traffic.es.md`. Las filas capturadas de UAT2 para esta aplicación mostraron Started y 0 / 0 / 0 en 3 Hours, 24 Hours y 7 Days. Las filas capturadas de SIT2 y PREPROD mostraron Unknown y 0 / 0 / 0 en los cuatro rangos. Las filas de nodo de PROD que se capturaron mostraron Unknown y 0 / 0 / 0. Esos ceros de un target Disconnected son respaldo para el punto 7. No prueban que el nodo no recibió requests.

## Despliegues

Revisado en Runtime Manager el 10 de diciembre de 2026. No existe un ambiente `local`. Todas las copias desplegadas son el mismo archivo: SHA-1 `8d6d3b66ba4327807aa8cf08cf1d50d3f0d8ebcb`. Runtime Manager lo nombra `e-fusion-hcm-proxy-api.jar`. El archivo de esta carpeta es `app_17285147_artifact.zip`, y ese SHA-1 se comprobó contra él. Runtime 4.4.0-20230724, agente 2.5.3, Java 11. El pom se compiló para 4.4.0-20230320. `log4j2.xml` escribe `$MULE_HOME/logs/e-fusion-hcm-proxy-api.log` a 10 MB, 10 archivos. `exchange-docs/home.md` está vacío.

`Unknown` en la página Servers del 22 de diciembre de 2026 significa que el target estaba Disconnected. La columna Estado de la app es el último estado que Runtime Manager informó para ese despliegue.

| Ambiente | Id de aplicación | Target | Estado del target | Estado de la app | Última actualización | Host listener del YAML |
|---|---|---|---|---|---|---|
| UAT1 | 17285147 | `mule-enterprise-4.4`, Gateway | Running | Started | 2023-10-06 | `maumuladm1.corp.tstt.local` |
| UAT2 | 26931318 | `mule-enterprise-4.4`, Mule | Running | Started | 2026-01-09 | `maumuladm2.corp.tstt.local` |
| DEV2 | 17646875 | `mule-enterprise-4.4`, Gateway | Disconnected | Started | 2023-10-06 | `MUL-NDEV-APP` |
| SIT1 | 17647535 | `mule-enterprise-4.4`, Mule | Disconnected | Started | 2023-10-06 | `maumultst1.corp.tstt.local` |
| SIT2 | 17664686 | `mule-enterprise-4.4`, Mule | Disconnected | Started | 2023-10-06 | `maumults2app.corp.tstt.local` |
| PREPROD | 17647234 | `mule-enterprise-4.4`, Gateway | Disconnected | Started | 2023-10-06 | `0.0.0.0` |
| PROD | 17555106 | `mule-enterprise-4.4`, grupo de servidores | Disconnected | Started | 2023-10-09 | `0.0.0.0` |

El uptime de UAT1 el 10 de diciembre de 2026 era de 2 años, 11 meses y 5 días. El de UAT2 era de 11 meses, 0 días y 1 hora.

UAT2 también tiene un servidor desconectado `mule-enterprise-4.9` (Java 17). Esta aplicación no está desplegada ahí.

PROD es un grupo de servidores de dos nodos, `mule-enterprise-4.4-node1` y `mule-enterprise-4.4-node2`. El 22 de diciembre de 2026 los dos nodos estaban Disconnected. Esta aplicación informó por última vez Started en los dos nodos. Coincide con la arquitectura: el Mule de prod son dos nodos detrás de `maumulmgr1.corp.tstt.local`.

Revisado en Runtime Manager PROD el 23 de diciembre de 2026. El registro de la organización es `runtime-manager/prod-console.es.md`. La página Applications y los dashboards de los dos nodos mostraron esta aplicación como `Unknown`. Date Modified era 2023-10-09 06:21:31. Las filas de nodo capturadas mostraron Mule Messages, Errors y Response Time en 0. Una captura posterior del dashboard del grupo mostró `No data to show`. Esa vista de consola es respaldo para la revisión de tráfico del punto 7 en los nodos.

El detalle de servidor de cada ambiente está en `runtime-manager/servers.es.md`.

UAT1 define una propiedad de aplicación. El valor es el mismo texto cifrado que `uat1-config.yaml`, así que la contraseña en ejecución es la del YAML.

| Propiedad | Valor en el runtime de UAT1 | `uat1-config.yaml` |
|---|---|---|
| `secure::peoplesoft.password` | `![NQVmyY5zWKkYHAQs/7jL0g==]` | `![NQVmyY5zWKkYHAQs/7jL0g==]` |

Las propiedades de aplicación estaban vacías en UAT2, DEV2, SIT1, SIT2, PREPROD y PROD.

Revisado en Runtime Manager Settings el 23 de diciembre de 2026. Flow Monitoring está Disabled en UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD y PROD, con el texto `Do not store any metadata.` Alerts History en cada despliegue muestra `There are no related alerts triggered.` El Logging de UAT1 agrega DEBUG para `org.mule.runtime.core.internal.processor.LoggerMessageProcessor`. El Logging de PROD agrega DEBUG para ese mismo logger, `org.mule.service.http` y `org.mule.extension.http`. Cada fila de Logging guardada tiene un botón de cierre. UAT2, DEV2, SIT1, SIT2 y PREPROD no tienen categorías de Logging adicionales. La pestaña Logging sigue mostrando la fila vacía para agregar una categoría, con nivel INFO y el texto de ayuda `package.name`. Una restauración de UAT1 tiene que definir la categoría DEBUG de LoggerMessageProcessor. Una restauración de PROD tiene que definir esas tres categorías DEBUG.

## Restaurar esta aplicación

No hay scheduler, ni object store, ni keystore. La tabla de grados está en el YAML. La propiedad de runtime de UAT1 repite la contraseña del YAML y no la cambia.

1. Instalar Mule EE 4.4.0-20230724 sobre Java 11 y aplicar una licencia vigente.
2. Desplegar `app_17285147_artifact.zip` tal cual. Su SHA-1 es `8d6d3b66ba4327807aa8cf08cf1d50d3f0d8ebcb`, el mismo archivo que Runtime Manager lista como `e-fusion-hcm-proxy-api.jar` en UAT1, UAT2, DEV2, SIT1, SIT2, PREPROD y PROD. No descomprimirlo para volver a comprimirlo.
3. Definir `mule.env` con el prefijo del YAML: `prod`, `uat1`, `uat2`, `sit1`, `sit2`, `preprod` o `dev2`. El nombre PREPROD de Anypoint es el valor `preprod`. Definir `mule.key` con la clave Blowfish original.
4. En prod, desplegar al grupo de servidores para que `mule-enterprise-4.4-node1` y `mule-enterprise-4.4-node2` ejecuten el jar. El listener se enlaza a `0.0.0.0`. El puerto 8086 tiene que estar libre en los dos nodos. Apuntar `maumulmgr1.corp.tstt.local` a esos nodos. La dirección SOAP publicada es `http://maumulmgr1.corp.tstt.local:8086/PeopleSoftHRWS`.
5. En UAT1 el listener se enlaza a `maumuladm1.corp.tstt.local` en el puerto 18086. UAT2 se enlaza a `maumuladm2`, SIT1 a `maumultst1` y SIT2 a `maumults2app`, todos en 8086. La aplicación arranca en ese host solo cuando el nombre resuelve a una dirección de ese runtime. En cualquier otra máquina, definir `mule.peoplesoft_hr.http.host` en `0.0.0.0` antes de arrancar.
6. En dev2 el host listener es `MUL-NDEV-APP`. En preprod el listener es `0.0.0.0` y el host publicado es `MUL-PPROD-APP`.
7. Abrir la salida HTTPS hacia `ekla.fa.ca2.oraclecloud.com` puerto 443.
8. API Autodiscovery registra `api-main` con el `api.id` de la tabla de API Manager. El runtime tiene que alcanzar Anypoint Platform para ese id, o hay que cambiar `api.id` a una instancia que exista.

| Elemento | Ya registrado | Falta para arrancar |
|---|---|---|
| Desplegable | Un archivo. SHA-1 `8d6d3b66ba4327807aa8cf08cf1d50d3f0d8ebcb`. Versión 1.0.1. `requiredProduct` es `MULE_EE`, `minMuleVersion` es 4.4.0. | `app_17285147_artifact.zip` en esta carpeta. Desplegar ese archivo. Descomprimirlo y volver a comprimirlo cambia el SHA-1. |
| `mule.env` | Prefijo de archivo de la lista de arriba. | `-M-Dmule.env=prod` en el runtime que se restaura. |
| `mule.key` | No está en la aplicación. Las Properties de servidor de Runtime Manager del 23 de diciembre de 2026 no la listan. La `peoplesoft.password` cifrada es `![NQVmyY5zWKkYHAQs/7jL0g==]` en uat1, uat2, sit1, sit2, dev2, preprod y local, y `![6T2JcDhFQzM7Psqm4ioFDA==]` en prod. UAT1 también define ese mismo texto cifrado de no producción como propiedad de runtime. | La clave original, valor entregado aparte, o la contraseña de Fusion en claro escrita de nuevo en el YAML. Sin una de las dos, la llamada a `publicWorkers` no puede autenticarse. |
| Runtime | Mule EE 4.4.0-20230724, Java 11, agente 2.5.3. El pom apunta a 4.4.0-20230320. | Una licencia vigente de Mule EE. Anypoint hace falta mientras API Autodiscovery siga en `global.xml`. |
| Camino de entrada | Prod se enlaza a `0.0.0.0:8086` y publica `http://maumulmgr1.corp.tstt.local:8086/PeopleSoftHRWS`. UAT1 es el puerto 18086. | El balanceador, el DNS y el firewall delante de ese puerto. Salida hacia `ekla.fa.ca2.oraclecloud.com:443`. |

Hacen falta `mule.key` y una licencia vigente para arrancar. Si los hosts Mule ya no existen, el balanceador también tiene que apuntar a los nodos nuevos.

## Archivos fuente

Las rutas de abajo están dentro de `app_17285147_artifact.zip`.

| Archivo | Rol |
|---|---|
| `global.xml` | Cliente HTTP de Fusion, configuración de secure properties, API Autodiscovery |
| `main.xml` | Listener, router SOAP, `getEmployeeStatus` |
| `config/*-config.yaml` | Un archivo por ambiente, incluida la tabla de grados |
| `dwl/response-ok.dwl` | La comparación de `items` es verdadera |
| `dwl/response-no-employee.dwl` | `items` es `[]` |
| `api/T_EMPLOYEE.1.wsdl` | WSDL que carga el router SOAP |
| `api/T_EMPLOYEE.1.remote.wsdl` | Empaquetado, no se carga |
| `api/Employee_Req.VERSION_1.xsd` | Envoltorio del request |
| `api/Employee_Req_Part.VERSION_1.xsd` | `EMPLID`, `EMPL_RCD` |
| `api/Employee_Res.VERSION_1.xsd` | Envoltorio del response |
| `api/Employee_Res_Part.VERSION_1.xsd` | `T_SUCCESS_FLAG`, `NAME`, `HR_STATUS`, `PAYGROUP` |
