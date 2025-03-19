# AWS Step Functions

- Servicio que modela los flujos de trabajo(workflows) como máquinas de estado (una por flujo)
    - Cumplimiento de pedidos, procesamiento de datos.
    - Aplicaciones web, cualquier flujo de trabajo.
    - Es similar a un diagrama de flujo solo que acá se escribe o define en JSON
    - Inicia el flujo de trabajo con una llamada al SDK, API Gateway, Event Bridge.
## Estado de tareas

- Estas Step functions son un servicio de orquestación de procesos para ejecutar flujos de trabajo.
- Opciones para ejecutar
    - Invocación de servicios
        - Puede invocar una función lambda
        - Ejecuta un trabajo por lotes de AWS.
        - Ejecuta una tarea ECS y esperar a que se complete.
        - Insertar un elemento desde Dynamo DB
        - Publicar un mensaje en SNS, SQS
        - Lanzar otro flujo de trabajo de Step Functions.
       
    - Ejecutar una activdad
        - Una actividad es una tarea que se ejecuta fuera de Step Functions, pero que Step Functions coordina. 
        - Esto es útil cuando necesitas integrar procesos que no están directamente soportados por los servicios de AWS.
        - EC2, Amazon ECS, en las instalaciones
        - Las actividades preguntan a las steps funcion si esta trabajando 
        - Las actividades regresan los resultados a las step functios.

## Estados en Step Functions

- Choice
    - Testea una condición para enviar a una rama(o rama por defecto)
- Fail o Succeed
    - Detiene la ejecución con fallo o éxito
- Pass
    - Simplemente pasa su entrada a su salida o inyecta algún dato fijo, sin realizar trabajo.
- Wait
    - Proporciona un retraso durante un cierto tiempo o hasta un hora/fecha especifica.
- Map
    - Itera pasos dinámicamente
- Parallel
    - Inicia ramas paralelas de ejecución
 
## Flujo de trabajo visual en step functions

En el diagrama de flujo se evidencia en cada estado los siguiente colores
        -  verde: success
        - Failed: rojo
        - Cancelled: gris
        - In progress: Azul
## Tratamiento de errores en step funcions

- Un estado puede fallar por multiples escenarios:
    - Problemas de definición de la máquina de estado
    - Fallos de tareas
    - Problemas transitorios
- Utiliza Retry para reintentar el estado fallido.
- Utiliza Catch para caputra un excepción y transitar a la ruta de fallo 
- Código de error predefinidos.
        - States.ALL: coincide con cualquier nombre de error.
        - States.Timeout: la tarea se ejecutó más de TimeoutSeconds o no se recibió ningún heartbeat(señal de estar vivo)
        - State.TaskFailed: fallo de ejecución
        - State.Permissions: Privilegios insuficiente para ejecutar código 
- El estado puede informar de sus propios errores.
- Los catch: se evaluan de arriba a abajo y tienen las siguiente funcionalidades
        - ErrorEquals: valida si el error coincide con uno especifico.
        - Next: estado en la plantilla a donde se envia
        - ResultPath: ruta que determina qué entrada se envía al estado especificado en el campo Next.
# Tareas de Actividad vs Token de Tarea en AWS Step Functions

## Tareas de Actividad

**Definición**: Las tareas de actividad permiten que el trabajo se realice fuera de Step Functions, en un proceso externo conocido como **trabajador de actividad**.

**Funcionamiento**:
1. **Creación de la Actividad**: Se crea una actividad en Step Functions, generando un ARN único.
2. **Sondeo de la Actividad**: Un trabajador de actividad sondea Step Functions para obtener tareas utilizando el ARN de la actividad.
3. **Realización del Trabajo**: El trabajador realiza el trabajo necesario.
4. **Finalización de la Tarea**: El trabajador informa a Step Functions sobre el resultado utilizando el token de tarea.

**Casos de Uso**:
- Integración de procesos no soportados directamente por AWS Lambda.
- Tareas que requieren recursos específicos fuera de AWS.

## Token de Tarea

**Definición**: El token de tarea es un identificador único que permite pausar la ejecución de un flujo de trabajo hasta que se reciba una respuesta de un proceso externo.

**Funcionamiento**:
1. **Generación del Token**: Step Functions genera un token único y lo envía junto con la solicitud a un servicio externo.
2. **Pausa del Flujo de Trabajo**: Step Functions espera a que el servicio externo complete la tarea y devuelva el token.
3. **Retorno del Token**: El servicio externo devuelve el token junto con los resultados.
4. **Reanudación del Flujo de Trabajo**: Step Functions reanuda la ejecución del flujo de trabajo desde el punto donde se había pausado.

**Casos de Uso**:
- Manejo de tareas asíncronas y procesos que pueden tardar en completarse.
- Integración con servicios externos que requieren tiempo para completar tareas.

## Diferencias Clave

- **Tareas de Actividad**: Se enfocan en permitir que el trabajo se realice fuera de Step Functions, en procesos externos.
- **Token de Tarea**: Se utilizan para pausar y reanudar flujos de trabajo basados en la finalización de tareas externas.

## Analogía

Piensa en las tareas de actividad como un trabajador externo que realiza tareas específicas y luego informa sobre el resultado. El token de tarea es como un "ticket de espera" que permite pausar el flujo de trabajo hasta que el trabajador externo complete su tarea y devuelva el ticket. 


## Step funcions - standard vs Express

- Standard: diseñado para flujo de trabajo de larga duración.
    - Mas costoso debido a su durabilidad
    - Alta durabilidad y seguimiento detallado.
    - Generalmente asíncrono.
    - Dura hata un año.
    - Ejecución exacta una vez.
    - más de 2000/segundo
    - Cobro en funión del # número de trasnsacciones.
    - Casos de uso, transacciones no idempotente(como un cobro de factura, en pagos no hay idempotencia.).
    -
    -
- Express: Perfecto para flujos de trabajo de corta duración y alta frecuencia.
    - Más económico para tareas rápidas.
    - Menor durabilidad y seguimiento básico
    - Puede ser síncrono o asíncrono.
    - Duración de hasta 5 minutos
    - Ejecución de mas de 100.000 / seg    
    - Historial en cloud watch logs
    - Cobro en función del número de ejecuciones, duración y consumo de memoria.
    - Casos de uso , iot, sensores, streaming ...etc
    - Syncrono 
        - Syncrono espera que el flujo de trabajo de cumpla.
        - Necesita una respuesta inmediata
        - Ejemplo, orquestar microservicios.
        - Puede invocarse desde API Gateway o función lambda.
        -
    - Asyncrono
        - Asyncrono significa que no espera a que el proceso termine.
        - NO necesita una respuesta inmediata, ideal para servicios de mensajeria.



## AWS AppSync
    -
    -
    -
    -
    -
    -

        -
        -
        -
    -
    -
    -

## AWS Amplify
    - Servicio que permite crear API de GraphQL para acceder, manipular y combinar datos de múltiples fuentes de datos.
    - facilita la sincronización en tiempo real y la progración sin conexión.
    - GraphQL(api) facilita que la aplicaciones obtengan exactamente los datos que necesitan
        - Almacenes de datos NoSQL, BD sql, API's http etc
        - Se integra con DynamoDB, Aurora, OpenSearch y otros
        - Fuentes personalizadas con AWS Lambda.
    - Esto incluye combinar datos de una o varias fuentes
    - Recupera datos en tiempo real con WebScoket o MQTT en WebSocket
    - Lo anterior es un remplazo para cognitosync para la syncronización de datos locales y el acceso a datos.
    - Parea aplicaciones móviles: acceso a datos locales y sincronización de datos.
    - Todo comienza con la carga de un GraphQL schema(si o si)
    - Todas las metricas van a cloudwatch
    - la seguridad para que las aplicación interactuen con GRAPHQL de aws appsync, usa 4 forma de autorización
        - API_KEY
        - AWS_IAM: usuario iam
        - OPENID_CONNECT: proveedor de OpenID Connect/ jwt
        - AMAZON_COGNITO_USER_POOLS:
        - Para dominios personalizados se usa cloudfront delante de appSync

## AWS Amplify 

Servicio que sirve para crear aplicaciones móviles y web.
- Incluye bibliotecas, componentes de UI, una CLI y un servicio de hosting.
- Amplify Studio: cosntruye front y backend
    - Conjunto de herramientas para iniciarse en la creación de aplicaciones web.
    - Es como un "Elastic Beanstalk" para aplicaciones móviles web
    - funciones imprescindibles como:
        - Almacenamieto de datos
        - Autenticación
        - Almacenamiento
        - Machine learning
    - Bibliotecas front-end con componentes lsitos para usar para React.js, Vue, Javascript, IOS, Android,Flutter etc
    - Incorpora las mejores prácticas de AWS para la fiabilidad, seguridad y escalabilidad.
    - Construye y despliega con Amplify CLI o Amplify Studio.
    - usa el comando: amplify init
- Autenticación,usa: amplify add auth
    - Aprovecha Amazon cognito 
    - Realiza registro de usuarios, autenticación, recuperación de cuenta y otras operaciones.
    - Soporta MFA, Social Sign-in, etc...
    - Componente de interfaz de usuarios prediseñados
- Almacenamiento almacen de datos; aplify add api
    - Aprovecha amazon appsync y dynamo db para almacenar datos.
    - trabaja con datos locales y concronizalos automáticamente en el cloud sin código complejo.
    - Potenciado por GraphQL
    - Capacidades offline y en tiempo real
Alojamiento, amplify add hosting :
    - Crea y aloja aplicaciones web modernas.
    - CICD 
    - Previsualización de peticiones
    - Dominios personalizados
    - supervisión 
    - Redirección y cabeceras personalizadas
- Testing   
    - Ejecuta test de extremo a extremo (E2E) en la fase de test en Amplify 
    - Detecta regresiones ante de pasar el código a producción
    - Utiliza el paso test para ejecutar cualquier comando de prueba en tiempo de compilación
    - usa el archivo amplify.yml
    - Integrado con el framwork de test cypress.
    - te permite generar informes de interfaz de usuario para tus test
    -

- Amplify CLI: Configura un backend de Amplify con un flujo de trabajo CLI guiado
    - 
    -
    -
    - 
    -
    -
- Amplify Libraries: Conecta tu aplicación a los servios AWS existentes(Cognito, S3  y más)
    - 
    -
    -
    - 
    -
    -
- Amplify Hosting: Aloja aplicaciones web o sitios web seguros, fiables y rápidos a travéz de la red de entrega de contenido de AWS.
    - 
    -
    -
    - 
    -
    -

        -
        -
        -
    -
    -
    -