# API GATEWAY 

- Ayuda a contruir desplegar y gestionar API.

- Permite construir puertas de entrada a las aplicaciónes.

- El API para conectarse con el backend , que puede ser una lambda usa un servidor proxy(solicitudes proxy).

- AWS Lamda + API Gateway(Sin infraestructura)

- versionamiento de de api

- Comptabilidad con protocolo webSocet(abre la conexión y a comunicación a diferencia de rest que se debe esperar la respuesta)

- Gestión de diferentes entornos (Desarrallo, prubas, producción)

- Gestión de la seguridad (autenticación y autorización)

- Creación de claves de API, gestión de limitación de solicitudes.

- Imporatar de swagger / open api para definir api rápidamente

## Integraciones de alto nivel 

- Funciones Lambda
- HTTP
- Servicios de AWS.

## Tipos de enpoints

- Edge-Optimized
    - Las solicitudes se encuentran a trávez de las ubicaciones de CloudFrontEdge(mejora la latencia)
    -  API Gateway sigue viviendo en una sola región 
    - Viven en la red de puntos de presencia (PoP) de CloudFront.
- Regional
    - Para clientes dentro de la misma región
    - Podría combinarse manualmente con CloudFront ()
    - Viven dentro de una región específica de AWS.
- Privada
    - solo se puede acceder desde la vpc utiliza un punto final de vpc de interfaz (ENI)
    -  Viven dentro de una Amazon VPC y solo son accesibles desde allí
    - utilizar politica de recursos para definir acceso
## Seguridad

- Autenticación de usuarios
    - Roles IAM, para aplicaciones internas.
    - Cognito(Identidad para usuarios externos)
    - Autorizador personalizado(Lógica propia)
   
- Seguridad HTTPS de nombre de Dominio
    - Integrado con AWS Certificate Manager.
    - Si se usa un Edge-Optimized, el certificado si o si debe estar en la región us-east-l
    - Si utilizas un endpoint regional, el certificdo debe estar en la región de API gateway
    - Debe configurar un registro cname o alías en route 53

    - CNAME (Canonical Name)
        - Definición: Un registro DNS que redirige las solicitudes de un nombre de dominio a otro nombre de dominio. Concepto: Funciona como un alias que apunta a otro dominio. Casos de Uso: Útil para redirigir subdominios a dominios principales, como www.example.com a example.com. No se puede usar en el vértice de zona (por ejemplo, example.com).

    - Alias
        - Definición: Un registro específico de Route 53 que permite enrutar el tráfico a recursos seleccionados de AWS. Concepto: Similar a un CNAME, pero puede apuntar a la raíz del dominio y no incurre en costos adicionales por consultas a recursos de AWS. Casos de Uso: Ideal para apuntar dominios a recursos de AWS como Elastic Load Balancers, CloudFront, S3, etc. Puede usarse en el vértice de zona.
    - CNAME: Redirige dominios a otros dominios.
    - Alias: Redirige dominios a recursos de AWS.

## Etapas de despliegue. 
    -  Hacer cambios en la API gateway no significa que sean efectivos
    - Se necesita hacer un despliegue para que tengan efecto
    - Es una fuente habitual de confusión.
    - Los cambios se despliegan en "Etapas"
    - Utiliza la nomenclatura que quiera para las etapas(dev, test, prod)
    - Cada etapa tiene sus propios parámetros de configuración.
###  Variables de etapa
Son como variables de entorno para API Gateway

Se utilizan para :

- modificar valore de configuración que cambian a menudo
- Se pueden utilzar en:
    - ARN de función Lambda
    - EndPoint HTTP
    - Plantilla de mapeo de parámetros
Casos de uso:
    - Configurar endpoints HTTP con los que hablan las etapas(dev, test, prod)
    - Pasa parámetros de configuración a AWS Lambda mediante plantilla de mapeo.
    - Las variables de etapa se pasan al objeto "contexto" en AWS Lambda.
    - Formato:${stageVariables.variableName}
### Variables de etapa y alias Lambda de API Gateway
- Se crea una variable de etapa para indicar el alias Lambda correspondiente.
- Nuestra API Gateway invocara automáticamente la función lambda correcta.

API Gateway --------etapa prod ---- lambda(PROD:Alias)------------- % --------- lambada v1
API Gateway --------etapa test ---- lambda(TEST:Alias)------------- % --------- lambada v2
API Gateway --------etapa desv ---- lambda(DEV :Alias)------------- % --------- lambada  $LATEST

### API Gateway Canary

Un despliegue canario es una estrategia de despliegue que permite introducir una nueva versión de tu API a un pequeño porcentaje de usuarios antes de desplegarla completamente a todos los usuarios.

- Casos de Uso
    - Pruebas A/B: Puedes usar despliegues canarios para realizar pruebas A/B, comparando el rendimiento de dos versiones diferentes de tu API.
    - Despliegue Seguro: Minimiza el riesgo de introducir errores en producción al probar primero con un pequeño grupo de usuarios.
    - Monitoreo y Feedback: Permite monitorear el rendimiento y obtener feedback antes de un despliegue completo.

- Cómo Funciona
    Para configurar un despliegue canario en API Gateway, sigues estos pasos:
 
        - Crear una Etapa: Primero, creas una etapa en API Gateway que represente la versión de producción de tu API.
        - Configurar el Despliegue Canario: Agregas configuraciones canarias a la etapa, especificando el porcentaje de tráfico que deseas dirigir a la nueva versión.
        - Monitorear y Ajustar: Monitoreas el rendimiento y ajustas el porcentaje de tráfico según sea necesario hasta que estés listo para un despliegue.

- Un despliegue azul-verde (blue-green) es una estrategia de despliegue que implica tener dos entornos idénticos (azul y verde). Uno de los entornos (por ejemplo, azul) está en producción, mientras que el otro (verde) se utiliza para pruebas. Cuando la nueva versión está lista, se despliega en el entorno verde y, una vez verificada, el tráfico se redirige al entorno verde, convirtiéndolo en el nuevo entorno de producción.

- Un despliegue A/B es una estrategia de despliegue que permite probar dos versiones diferentes de una aplicación o API (versión A y versión B) con diferentes grupos de usuarios al mismo tiempo. Esto te permite comparar el rendimiento y la aceptación de ambas versiones para tomar decisiones informadas sobre cuál versión implementar de manera definitiva.

## API Gateway Tipos de integración

1. Integración de Proxy de Lambda
- Definición: Permite que API Gateway actúe como un proxy para una función Lambda. 
- Concepto: Simplifica la configuración al permitir que API Gateway pase la solicitud directamente a la función Lambda y reciba la respuesta sin necesidad de configuraciones adicionales. 
- Casos de Uso: Ideal para aplicaciones serverless donde la lógica de negocio se implementa en funciones Lambda.
- la petición entrante del cliente es la entrada a Lambda
- la función es responsable de la lógica de la petición/respuesta

2. Integración de Lambda Personalizada
- Definición: Permite una configuración más detallada y personalizada de la integración con Lambda. 
- Concepto: Requiere la configuración de plantillas de mapeo para transformar las solicitudes y respuestas entre API Gateway y Lambda. 
- Casos de Uso: Útil cuando necesitas un control más granular sobre cómo se manejan las solicitudes y respuestas.

3. Integración de Proxy HTTP
- Definición: Permite que API Gateway actúe como un proxy para un endpoint HTTP. 
- Concepto: Simplifica la configuración al permitir que API Gateway pase la solicitud directamente al endpoint HTTP y reciba la respuesta sin configuraciones adicionales. 
- Casos de Uso: Ideal para exponer servicios HTTP existentes a través de API Gateway.
- Sin plantilla de mapeo
- la petición http se pasa al backend
- La respuesta http del backen es renviada por el api gateway
- Posibilidad de añadir cabeceras http
- se pueden agregar keys de api

4. Integración HTTP Personalizada
- Definición: Permite una configuración más detallada y personalizada de la integración con un endpoint HTTP. 
- Concepto: Requiere la configuración de plantillas de mapeo para transformar las solicitudes y respuestas entre API Gateway y el endpoint HTTP. 
- Casos de Uso: Útil cuando necesitas un control más granular sobre cómo se manejan las solicitudes y respuestas.

5. Integración de Servicio de AWS
- Definición: Permite que API Gateway interactúe directamente con otros servicios de AWS. 
- Concepto: Configura API Gateway para invocar acciones específicas de servicios de AWS como DynamoDB, S3, SNS, etc. 
- Casos de Uso: Ideal para construir APIs que interactúan directamente con otros servicios de AWS sin necesidad de un backend adicional.

6. Integración Simulada (Mock)
- Definición: Permite que API Gateway responda a las solicitudes sin necesidad de un backend. 
- Concepto: Configura respuestas simuladas directamente en API Gateway. 
- Casos de Uso: Útil para pruebas y desarrollo, o para proporcionar respuestas estáticas sin necesidad de un backend.
- Caso no enfocado en producción.

## Plantillas de mapeo(integración aws y http)
- Las plantillas de mapeo se puede utilizara para modificar peticiones/respuestas
- Renombrar/modificar los parámetros de la cadena de consulta
- Modificar el contenido del cuerpo
- Añadir cabeceras 
- Uso del lenguaje VTL(Velocity template language);
- Es un lenguaje de plantillas utilizado principalmente en el desarrollo web para generar contenido dinámico.

## API Gateway - Open API spec

- Forma común de definir la api rest , utilizan la definición de api como código.
- Importa la especificación OpenAPI 3.0 existente a API Gateway.
    - Método. Define el método HTTP (GET, POST, PUT, DELETE, etc.) que la API soporta.
    - Petición de método. Describe los parámetros y encabezados que la API espera recibir.
    - Petición de integración. Define cómo API Gateway debe transformar y enviar la solicitud al backend (por ejemplo, una función Lambda o un endpoint HTTP).
    - Metódo de respuesta
    - Extensiones de AWS para API Gateway y configurar cada una de las opciones.
- Puedes exportar la API actual como OpenAPI spec
- Las OpenApi spec se pueden escribir en YAML o JSON
- Usando OpenAPI podemos generar SDK para nuestras aplicaciones.

## Validación de peticiones.

Se puede configurar una validación básica de peticiones,  antes de proceder con la petición de integración.

- La validación de peticiones en AWS API Gateway es un proceso que asegura que las solicitudes entrantes a tu API cumplen con ciertos criterios antes de ser procesadas por el backend. 

- Esto ayuda a reducir las llamadas innecesarias al backend y mejora la seguridad y la integridad de los datos.

- Tipos de validación
    - Validación de Parámetros: Verifica que los parámetros en el URI, la cadena de consulta y los encabezados estén presentes y no estén vacíos.
    - Validación del Cuerpo de la Solicitud(Payload): Verifica que el cuerpo de la solicitud cumpla con un esquema de modelo especificado, generalmente en formato JSON.
- Cuando falla la validación regresa inmediatamente un error 400
- En OpenAPI se puede configurar la validación de peticiones importando el archivo de definiciones OpenAPI


## Almacenamiento en Caché

El almacenamiento en caché en AWS API Gateway es una característica que permite almacenar en caché las respuestas de los endpoints de tu API. Esto puede reducir el número de llamadas realizadas al backend y mejorar la latencia de las solicitudes a la API.

- Este almacenamiento en caché reduce el número de llamada realizadas al backend.

- El TTL tiempo de vida por defecto es de 300 segundos varia entre 0s y 3600s

- Es posible anula la configuraicón de cache por metodo 
- Opción de cifrado de caché
- Capacidad de caché entre 0,5 GB y 237 GB.
- Usar la caché es caro, tiene sentido usarlo en prod, puede no tenerlo en dev/test

## Invalidación de caché de la API Gateway

Elimnar o modificar la caché

- Capaz de vaciar toda la caché, invalidarla totalmente.

-  Los cliente pueden invalidar la cha con la cabecera **Cache-Control:max-age=0**, con la debida autorización IAM.
-  Si no se impone una política InvalidateCache(o se elige la casilla requiere autorización en consola), cualquier cliente puede invalidar la caché en la API.

## Planes de uso y claves de api 

Es cuando se requiere poner una API a disposición de tus clientes como oferta($)

- Plan de uso
    - Quién puede acceder a una o más etapas y métodos de la API desplegada
    - Cuanto y a que velocidad pueden acceder.
    - Utiliza claves API para identificar a los clientes de la API y medir el acceso.
    - Configura los límites de estrangulamiento y de cuota que se aplican a cada cliente individual.
- Claves API/API Keys
    - Son valores  de strings alfanuméricos para distribuir entre tus clientes
    - EJ: dfaljdlj413413dljfqlrjlfaldfjladf
    - Se pueden utlizar con planes de uso para controlar acceso
    - Los limites de estrangulamientos se aplican a las claves API.
    - El estrangulamiento limita el número de solicitudes que una clave de API puede hacer en un período de tiempo específico. 

## Orden correcto para las claves API

    - Para configurar un plan de uso
        - Crea una o varias API, configura los métodos para que requieran una clave API y despliegue las API en las etapas.
        - Genera o importa claves API para distribuirlas a los desarrolladores de aplicaciones(clientes) que vayan a utilizar la API
        - Crea el plan de uso con los límites de aceleración y cuota deseados.
        - Asocia las etapas API y las claves API al plan de uso
        - Quienes llamen a la API deben proporcionar una clave de API asignada en la cabecera **x-api-key** en las peticiones a la API.
        -
        -
        -
## Logs y rastreo con API Gateway 

- Logs de cloudWatch
    - Los logs contienen información sobre el cuerpo de la petición/respuesta
    - Se deben habilitar los logs de cloudWatch en el nivel de etapa
    - Puedes anular la configuración por API
    - 
- X-ray
    - Habilita el rastreo para obtener información adiciona sobre las peticiones en api gateway
    - x-ray api gateway + aws te ofrece la imagen complenta de la arquitectura

## Métricas de cloudWatch

Las métricas son por etapa, posibilidad de activar métricas detalladas
    - CacheHitCount y CacheMissCount: eficacia de la caché
    - Count: el número de solicitude de la api en un periodo determinado, se puede filtrar
    - IntegrationLatency: El tiempo transcurrido entre el momento en que API Gateway trasmite una petición al backend y el momento en que recibe una respuesta del backen.
    - Latency: El tiempo que transcurre entre que API Gateway recibe una petición de un cliente y otros gastos generales de la API Gateway.
    - 4xxError del lado del cliente y 5xxError del lado del servidor.
## Estrangulamiento / Limitación de API Gateway
- Límite de la cuenta
    - API Gateway limita las peticiones a 10000 peticiones en todas las API
    - Límita suave que puede aumentarse abriendo un ticket
- En caso de estrangulamiento / limitación  se genra un error 429 demasiadas peticiones
- Puedes establecer limite de etapa y método para mejorar el rendimiento.
- Se puede definir planes de uso para limitar por cliente
- Si una api no se limita puede hacer que se estrangulen las demás apis.

## Errores 

- 4xx significa errores del cliente
    - 400 petición errónea.
    - 403 Acceso denegado, WAF filtrado 
    - 429 Cuota máxima supera Throttle estrangulamiento

- 5xx significa errores del lado del servidor
    - 502 Excepción de gateway incorrecto, normalmente por una salida incompatible devuelta desde un backend de intración proxy Lambda y ocasionalmente por invocaciones fuera de orden debido a cargas pesadas.
    - 503 Excepción de servicio no disponible
    - 504 Fallo de integración - ej: Endpoint RequesTimed-out-Exception
    - Las peticiones de API Gateway expiran después de un máximo de 29 segundos.
 
## CORS - Activado en la API Gateway

- Debe estar activado cuando se reciban llamadas a la API desde otro dominio

- La petición previa OPTIONS debe contener las siguientes cabeceras.
    - Acces-Control-Allow-Methods
    - Acces-Control-Allow-Headers
    - Acces-Control-Allow-Origin
- CORS puede activarse a través de la consola.
Es funciona de la siguiente manera:
    -  Una página en un s3 necesita contenido de un api gateway
    - por lo que hace un petición e prevuelo con OPTIONS/ al api gateway
    - este envía una respuesta de prevuelo con las cabeceras, Acces-Control-Allow-Headers(http s3) - Acces-Control-Allow-Origin(GET,PUT,DELETE, ETC)
    - Luego el navegador del s3 envia un peticion GET/
- Si se usa una integración con proxy -lambda se debe agregar la cabecera <Acces-Control-Allow-Origin:"*"> en los headers del cuerpo de la función lambda.
- Volver a desplegar para evidenciar los cambios.

## Seguridad en API Gateway

- Permisos IAM
    - Crea una autorización de política IAM y adjúntala a un usuario/rol
    - autenticación = iam | Autorización = política iam
    - Se aprovecha la capacidad sig v4, donde las credenciales IAM están en las cabeceras.
    - (SigV4) es el protocolo de firma de AWS utilizado para agregar información de autenticación a las solicitudes de API de AWS. Este proceso asegura que las solicitudes sean auténticas y no hayan sido alteradas durante su transmisión.
- Políticas de recursos
    - documentos JSON que controlan el acceso a tus APIs. Estas políticas especifican qué entidades (usuarios, roles, etc.) pueden invocar tus APIs y bajo qué condiciones 
    - Permite el acceso entre cuentas(Combinando con IAM), cuentas cruzadas.
    - Permite una direción ip especifica
    - Permite endpoint de vpc
- Cognito user pools

Cognito es una base de datos de usuarios.
    - Cognito gestiona completamente el ciclo de vida del usuario, el token caduca automáticamente.
    - Api gateway verifica la identidad automáticamente desde aws cognito
    - No requiere implementación personalizada
    - Autenticación = Cognito user pools | autorización = método api gateway
    - Se recupera el token del cognito user pools y se proporciona por la api rest el token 
- Autorizador de lambda, conocido previamente o antes como autorizadores personalizados
    - Autorizador basado en token , ejemplo jwt u Oauth
    - Un autorizador lambda basado en parámetros de petición(cabecera, query string, stage var).
    - Lambda debe devolver una política IAM para el usuario, la política resultante se almacena en caché
    - Autenticación = externa | autorizzción = función lambda, que asu vex consulta el siste de autenciación externa o de terceros.
    - la función lambda  autorizadora que esta en el api gateway es la valida el iam y el api gatewa y almacena la politica en cache.
## Resumen

- IAM
    - Ideal para usuarios / roles que ya están dentro de tu cuenta AWS + política de recursos para cuentas cruzadas.
    - Gestiona la autenticación + autorización.
    - aprovecha la firma v4
- Cognito user pools
    - Gestiona tu propio pool de usuarios
    - No necesita escribir código personalizado
    - Debes implementar autorización en el backend
- Autorizador personalizado
    - Ideal para tokens de terceros
    - Muy flexible en cuanto a qué política IAM se devuelve
    - Gestiona la verifiacción de autenticación + autorización de la función lambda
    - paga por invocación lambda, los resultados se almacenan en cache.

## api http vs api rest


- api http
    - No usa mapeo de datos(osea no transfoma el mensaje entre el cliente y el back end)
    - Usa protocolo de comnicación 
    - Api de tipo proxy lambda osea el backend es una labmda
    - Soporte para oidc y oAuth 2.0 y soporte integrado para CORS
    - Sin planes de usoni claves de API.

- api rest
    - todas las funciones de http api excepto la integración con openid connect /oauth 2.0
    - adicional para rest api se debe definir politica de recursos
    -
    -
- OAuth 2.0 es un protocolo de autorización que permite a las aplicaciones obtener acceso limitado a los recursos de un usuario sin exponer sus credenciales, utilizando tokens de acceso emitidos por un servidor de autorización. OpenID Connect (OIDC) es una capa de identidad construida sobre OAuth 2.0, que añade autenticación permitiendo a las aplicaciones verificar la identidad del usuario mediante un ID Token, además de obtener información adicional sobre el usuario a través del UserInfo Endpoint. Mientras OAuth 2.0 se centra en la autorización, OIDC añade autenticación para proporcionar una solución completa de identidad y acceso.


## WebSocket API

Websocket: comunicación interactiva bidireccional entre el navegador de un usuario y un servidor.

- El servidor no puede enviar información al cliente.

- Esto permite casos de uso de aplicaciones con estado

- Las aplicaciones con estado son aquellas que mantienen información sobre las interacciones pasadas con los usuarios, sistemas o elementos, y utilizan esta información para influir en las interacciones futuras

- Las API de WebSocket se utilizan a menudo en aplicaciones en tiempo real(chat, colaboración , juegos , multijugador y plataformas de comercio financiero)

- Funciona con servido de AWS(lambda, dynamodb) o enpoints http
    - Hace uso de funciones lambda llamadas **onConnect**, para establecer una conexión con el servicio
    - y para enviar mensaje se usa una lambda llamada send message
    - para desconcetarse usa lambda llamada onDisconnect.
- Conexión a la API.
    - usa un url del websocket, invoca la función lambda onConnect
    - esta función lambada usa un connectionID para el recurso
    - se reutiliza el connectionID
    - Si el servidor quiere enviar un mensae de retorno hace un mensaje de retorno
-Operaciones URL de conexión
    - POST envía un mensaje del servidor al cliente WS conectado
    - GET Obtiene el último estado de conexión del cliente WS conectado
    - DELETE Desconectar el cliente conectado de la conexión WS
    - url de conexión : wss//abcdef.execute-api.us-west-1.amazonaws.com/dev/@connections/ConnectionID
- Enrutamiento websocket
    - Los mensajes JSON entrante se enrutan a un backend diferente.
    - Si no hay rutas, se envian a $default
    - Estos enrutamiento se definen por consola
    - La ruta se conecta al back -edn
## Dudas

### Etapa (Stage)
Una **etapa** en API Gateway es una referencia específica a una implementación de una API. Es como una instantánea de la API en un momento dado. Las etapas te permiten gestionar y optimizar diferentes versiones de tu API. Por ejemplo, puedes tener una etapa para desarrollo (dev), otra para pruebas (test) y otra para producción (prod). Cada etapa puede tener configuraciones específicas, como almacenamiento en caché, límites de solicitudes y variables de etapa.

### Plan de Uso (Usage Plan)
Un **plan de uso** es una forma de gestionar y controlar el acceso a tus APIs. Define quién puede acceder a una o más etapas y métodos de una API, y establece límites de solicitudes y cuotas para controlar el uso. Los planes de uso utilizan claves de API para identificar a los clientes que pueden acceder a las etapas de la API asociadas a cada clave. Esto ayuda a evitar el uso excesivo y garantiza que los recursos de la API se utilicen de manera eficiente.

### Alias
Un **alias** en AWS Lambda es un puntero a una versión específica de una función Lambda. Los alias permiten gestionar diferentes versiones de una función Lambda sin cambiar el código de la API. Por ejemplo, puedes tener un alias "prod" que apunte a la versión estable de tu función Lambda y un alias "beta" que apunte a una versión en desarrollo. Esto facilita la implementación y el manejo de diferentes entornos (como desarrollo, pruebas y producción) en combinación con API Gateway.

: Configuración de una etapa para una API de REST en API Gateway
: Uso de variables de etapa para una API de REST en API Gateway
: Trabaje con Amazon API Gateway y los alias de AWS Lambda
    
- En el contexto de un API Gateway, habilitar CORS es crucial cuando deseas que tu API sea accesible desde aplicaciones web que se ejecutan en diferentes dominios. Por ejemplo, si tu API está alojada en https://miapi.com y quieres que una aplicación web en https://miapp.com pueda acceder a ella, necesitas habilitar CORS.

Habilitar CORS en un API Gateway permite que las solicitudes HTTP incluyan encabezados específicos que indican al navegador que la solicitud está permitida. Esto es especialmente útil para aplicaciones web que necesitan interactuar con APIs externas, ya que sin CORS, el navegador bloquearía estas solicitudes por razones de seguridad.
    -
    -