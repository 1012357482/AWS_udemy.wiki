## Porque Lambda.

Es un servicio sin servidor, serveless.

* no hay servidor que gestionar

* Limitado por el tiempo.

* Ejecución bajo demanda.

* El escalado es automatizado.

**Beneficios de AWS Lambda**

Precios sencillos.

* Paga por solicitud y tiempo de computación.
     
* Capa gratuita de 1'000.000 de solicitudes y 400.000 gb de tiempo de computación.

* Integrado con todo el conjunto de servicios de aws.

* Dirigido por eventos, i.e la lambda se invocan por eventos.

* Integrado con muchos lenguajes de progración 

* Posee una falic monitorización desde cloud watch.

* Por funciones se ofrecen hasta 10 GB de RAM.

* lambda puede llegar a como maximo 15 minutos de ejecución

* En la parte de monitoreo de la lambda, es donde se evidencia la conexión de lambda con sus logs (cloudWatch).

* CloudWatch registra todos los eventos de la función lambda.

* Es proporcional la ram aumenta la CPU y la red.

**Soporte del lenguaje en AWS**
*Node, python, java, C#, golang
*PowerShell, ruby
*API de tiempo de ejecución.

    * Imagen del contenedor Lambda.
        
		* lA Imagen del contenedor debe implementar la API de tiempo de ejecución Lambda
        
		* Esto porque la API permite que el contenedor se comunique con el servicio Lambda.
        
		* Se prfiere ECS/Fargate para ejecutar ímagenes Docker arbitraria

**Precios lambda**

* Primer millon de llamda es gratis, despues se paga.

* 0.20 $ por cada millon de solicitudes despues del millon.

* Pago por duración (en incrementos de 1 miliseg)
    
	* 400.000 GB segundo de tiempo del calculo al mes  es gratis.
    
	* osea 400.000 segundo si la funcion es de 1 GB de ram.
    
	* o tambien 3.200.0000 segundios si la función es de 128 MB de ramo
    
	* Despues de este umbral, 1 dolár por 600.000 GB segundos.

 * Suele ser muy economico, por lo que este servicio es muy popular.


## Lambda - Invocacione sicrona ó sincronicas

*  Invocación síncrona: Se hace desde CLI, SDK, API Gateway y ALB.
    
	* Cuando se habla de síncrono,  se habla de que los resultados se devuelben inmediatamente.
    
	* Si el resulta falla o da un error, la gestión de los errores se hace del lado del cliente(reintento o reproceso exponencial).
* Cuando hablamos de invocaciónes síncronas o sincronicas, se puede referir al tipo servicios que se invocan.
    * Servicios invocados por el usuario:
    
        
		* ALB
        
		* Amazon API Gateway
        
		* CludFront(Lambda@Edge)
        
		* S3 Batch
         
    * Servicio invocados por el cliente.
    
        
		* AWS Cognito
        
		* AWS Step Functions
    
    * Otros servicios
        
		* Amazon Lex
        
		* Amazon Alexa
        
		* Amazon Kinesis data fire hose

## Integración de lambda con ALB

* Integración potente que me permite exponer una Lambda con un endpoint (http/s)

*  Se hace mediante lambda con ALB o un API GATEWAY

* Para esto la función lambda debe estar registrada en un grupo de destino(targetGroup)

    * Target group: conjunto de recursos (como instancias EC2, direcciones IP o funciones Lambda)

cliente ->https-> ALB -> invokaciones syncronas -> Lambda.

## De ALB a Lambda es un payloda de HTTP a JSON

Donde se debe tener en cuenta: 

    * tener en cuenta el valor del target group

    * metodo y ruta http

    * Parametros de cadena de consulta(pares clave/valor)

    * Cabeceras como clave valor 

    * Cuerpo(post put) base &$

##  De Lambda a ALB: JSON a HTTP

    * tener en cuenta el codigo de estado status,eje 0200

    * luego cabeceras con claves par y valor

    * finalemnte el cuerpo del mensaje

## Encabezados Multivalores en ALB.

    * ALB soporta multivalores de cabecera(Info sobre el servidor, conexión, caracteristicas del contenido, Cache, etc).

    * Cuando se habilitan estos parámetros, se muestran como arrays dentro de los objetos de evento y respuesta de AWS Lambda.

        * las cabezeras son los valores indexados en una url y se dejan en un objeto json.

    * Estos valores de multicabezeras se evidencian en la secciòn Atributos del target-groupo o grupo de destino configurado para la funciòn lambda.
     

## Lambda invocaciones asíncronas

    * usualmente se usa para S3, SNS, cloudWatch Events

    * Los eventos se coloca en una cola de evetntos sqs

    * Se espera que el proceso se lleve a cabo con exito

    * Lambda intenta reintentar en caso de error.

         
		 * 3 intentos en to    
         
		 *  1 minuto de espera despues del primero, luego 2 minutos de espe    
         
		 * Asegurarse de que el procesamiento es idempotente(en caso de reintentos el resultado es le mismo), i.e ejecutra el mismo evento varias vec    
         
		 * Si se reintenta la función se veran entrada de log duplicadas en cloud watch lo    
         
		 * Se puede definir un a cola DLQ, para almacenar los mensaje que no se han podrido procesar, es **importante** definir permiso IAM para este propost    
         
		 * Esto debido a que SQS y SNS puede utilizar DLQ.
      
        
		* Las invocaciones asincronas permitirán acelerar el procesamiento  si no se necesita eseprar el resulta    
        
		* i.e mayor procesamiento mientras espera la respues    
        
		* Ejemplo 1000 archivos procesasd    
        
		* uso de sqs, sns y despues eventos fallidos DLQ.
  
   
    *  Servicios que usen invocaciones asíncronas.

        * S3          
		
        * SNS
		
        * Cloud Watch Events / Event Bridge
		
        * Code Commit
		
        * Code Pipeline
		
        * Cloud watch logs
		
        * Simple email service
		
        * cloud formation
		
        * config
		
        * iot, iot events

## Integrar CloudWatch Events ó EventBridge con Lambda.

Integrar EventBridg con Lambda permite automatizar tareas y responder a eventos en tu infraestructura  de aws. 

Hay dos maneras de hacerlo :

* Establec un CRON o tasa de regla de EventBridge: Cron -> triger cada hora -> función AWS Lambda

    * analogia reloj despertados a una hora para hacer algo.

    * Ideal para tareas repetitivas o programadas.

* Establece en CodePipelne: Codepipeline Regla eventBridge -> trigger en cambios de estado -> función Lambda.

    * analogica construcción obra cuando algo se finaliza se inicia los detalles.

    * Ideal para proyectos complejos con multiples etapas.



Los pasos serían: 


## Pasos para Integrar CloudWatch Events/EventBridge con Lambda

1. **Crear una Función Lambda**:
   
   - Ve a la consola de AWS Lambda.
   
   - Haz clic en "Create function" y configura tu función Lambda con el código necesario.

2. **Configurar una Regla en EventBridge (CloudWatch Events)**:
   
   - Ve a la consola de Amazon EventBridge.
   
   - Haz clic en "Create rule".
   
   - Asigna un nombre y una descripción a la regla.
   
   - En "Define pattern", selecciona el tipo de evento que deseas capturar (puede ser un evento de un servicio de AWS, un evento personalizado, o un evento programado).

3. **Seleccionar el Destino**:
   
   - En la sección "Select targets", elige "Lambda function".
   
   - Selecciona la función Lambda que creaste anteriormente.

4. **Configurar Permisos**:
   - EventBridge necesita permisos para invocar tu función Lambda. AWS generalmente configura estos permisos automáticamente, pero puedes verificar y ajustar los permisos en la política de IAM asociada a tu función Lambda.

5. **Guardar la Regla**:
   - Revisa la configuración y haz clic en "Create" para guardar la regla.

## Notificaciones de eventos de S3

 * En un bucket S3, se pueden realizar varias acciones:

    * S3:objectCrate, objectremoved, objectrestore, replicacion

    * se pueden filtrar estos objetos por el nombre.

    * Generar miniaturas de images subidas a s3.

    * las notificaciones de eventos S3 suelen entregar eventos en segundo, pero a veces suelen tardar mas de un minuto.

    * si se realiza dos escrituras en un mismo objeto(archivo imagen, documento , audio) no versionado al mismo tiempo, puede que solo se envié una notificación de evento.

    * para solucionar lo anterior hay que activar el versionado en el bucket.

    * Pueden haber patrones de eventos en S3. ejemplo la sincronización de metadatos(actualizar metadatos de un objeto cada vez que se modifica, por ejemplo).

    * La función lambda haria la sincronización de metadas, actualizariad data de metadatos en tablas de rds o dynamoDB.

## Lambda - mapeo de fuente de eventos

Lambda tiene procesamiento sincrono, asincrono, pero también tiene **Mapeo de fuentes de eventos** que es otra forma de procesamiento de eventos.
Esto aplica a servicios de fuentes de eventos como:

* Kinesis Data Streams

* SQS Y SQS FIFO

* DynamoDB Streams

En el mapeo de fuentes de eventos, lambada solicita registros a las fuentes de eventos.

Por lo que landa hace un sondeo en los servicios para obtener estos registros.

Se crea algo llamado Event Soruce Mapping en lambda el cual hace un pull o solicitud a kinesisi y kinesis retorna un batch de kinesis.

Este batch se usa para invocar la función lambda y ejecutar la operacion, hay dos procesamientos de fuentes de eventos los streamas y las colas:

* Streams y Lambda

    * Para Kinesis y Dynamo DBStrims

    * El mapeo crea un iterador para cada fragmento(shard), procesa en orden los elementos.

    * El mapeo siempre comienza con los nuevos elementos en el shard, o desde una marca de tiempo si se creo.

    * Los elementos procesados no se elimina del stream ya que puede ser necesario para algunos consumidores

    * Si hay poco trafico ,  se crea una ventana de lotes para acumular registros antes de procesarlos.

    * Se pueden procesar varios lotes en paralelo.
 
        *  Hasta 10 lotes por fragmento.
        
        *  El procesamiento en orden sigue estando garantizado para cada clave de partición 

    * **Tratamiento de errores**

        * Por defecto si la función regresa un error, todo el lote se vuelve a procesar hasta la función tenga éxito o los elementos caduquen.

        * Para garantizar el orden en el procesamiento,  el procesamiento del fragmento afectado se pausa hasta que resuelva el error.

        * Se puede configurar el mapeo de la fuente de eventos para que:
        
            * descartar eventos antiguos.

            * Restringir el número de reintentos.

            * Dividir el lotes en caso de error.

        *  Los eventos descartados se pueden configurar para ir a un destino especifico.



* Lambda y Event Source Mapping SQS y SQS FIFO.

    * Lambda hace un poll a SQS, este returna un batch en la lambda que tiene el mapeo de fuentes de evetos.
    
    * El mapeo en lambda puede hacer un sondeo largo También especifica el tamño del batch(1-10)
    
    * Se recomienda establecer el tiempo de espera de visibilidad de la cola en 6 vece el tipo de espera de la función lambda.
    
    * Para usar DLQ, esta debe configurarse en SQS no en lambda, 
    
    * Lo anterior, porque DLQ para lambda es solo para invocaciones asíncronas.
    
    * O utilizar un destino lambda para los mensajes fallidos
    
    * Lambda también soporta el procesamiento en orden para colas FIFO, escalando hasta el número de grupos de mensajes activos.
    
    * En colas estandar los elementos no se procesan necesariamente en orden.
    
    * Lambada escala rapidamente para procesar una cola estandar.
    
    * otro escenario es que cuando se procesa un batch y falla , lo elementos se regresan a la cola y se pueden procesar en un batch diferente.
    
    * ocasionalmente en el mapeo de la fuente de eventos  se podria recibir el mismo elemento de la cola dos veces, aunque no se haya producido ningún error de función.
    
    * Lambda elimina los elementos de la cola después de que se hayan procesado correctamente.
    
    * Puede configura la cola de origen para que envió los items a una cola de mensajes fallidos si no se pueden procesar.

* **Escalado del lambda Event Mapper**

Para Kinesis Data Stream y DinamoDBStreams.
                
    * Un invocación lambada por framgento de stream  

    * Si se utiliza paralelización hasta 10 lotes procesado por shard simultáneamente. 

Para SQS Standard

    * Lambda añade 60 instancias más por minuto para escalar 

    * hasta 1000 lotes de mensje procesado simultaneamente.

SQS FIFO 
    
	* Los mensajes con el mismo GroupID se procesarán en orden.

	* La función Lambda se adapta al número de grupo de mensajes activos.

## Objetos de evento y de contexto 

Cuando se ejecuta una función Lambda, a esa función lambda se le pasa un evento y contexto, a eso se le conoce como Objetos de evento y contexto.

* El event es el primer parámetro y contiene los datos de entrada que recibe la función. Su estructura varía según el servicio que invoca a Lambda.

    * Documento Json

    * Contiene información del servicio invocador.

    * El tiempo de ejecución lambda convierte el evento en un objeto.

    * La estructura varía según el servicio que invoca Lambda

    * Puede contener datos binarios (codificados en base64)

    * Tiene un tamaño máximo de 6MB

    * Debe ser un objeto JSON válido

* El context es el segundo parámetro y proporciona información sobre el entorno de ejecución de la función, invocación y función.

    * Se pasan a lambda en tiempo de ejecución
    
    * No cambia durante la ejecución de la función
    
    * Es útil para logging y debugging
    
    * Proporciona información sobre la identidad y recursos
    
    * Es inmutable

* Mejores Prácticas:


    * Siempre validar el evento de entrada

    * Usar el awsRequestId para rastreo

    * Verificar el tiempo restante en operaciones largas

    * Implementar manejo de errores adecuado

El objeto de contexto es una estructura que proporciona información y métodos uties **Durante la ejecución de la función lambda**, 
da a conocer propiedades importante como:

* functionName: Nombre de la función Lambda

* functionVersion: Versión de la función ($LATEST, v1, v2, etc.)

* memoryLimitInMB: Memoria asignada a la función

* awsRequestId: ID único de la invocación

* logGroupName: Nombre del grupo de logs en CloudWatch

* logStreamName: Nombre del stream de logs

* identity: Información sobre la identidad de invocación (para funciones invocadas a través de Cognito)

* clientContext: Información del cliente (para invocaciones desde aplicaciones móviles)


## Destinos Lambda

* Se pueden enviar casos de éxito o casos de error a algún destinos(asincronas).

    * SQS
    
    * SNS
    
    * LAMBDA
    
    * EVENT BRIDB
    
    * AWS,recomienda usar destinos en vez de u una cola DLQ (Pero ambos pueden establecerse al mismo tiempo)
    
        * DLQ, Solo almacena mensajes fallidos.
    
 * En el caso de haber fallas en el Mapping de fuente de eventos, los destinos pueden ser: 

    * SQS, SNS

    *  Donde se pueden enviar eventos a un DLQ directamente desde SQS

* En invocaciones asíncronas se puede definir destinos para eventos exitosos y fallidos.


## AWS Serveless Lambda.

* Roles de Ejecución (IAM Role): El rol de ejecución es el permiso principal que necesita Lambda para ejecutarse y acceder a otros servicios AWS.
    * Se adjunta A LA FUNCIÓN LAMBDA
    
    * Es como el "permiso de trabajo" que tiene la función Lambda para poder hacer su trabajo
    
    * Define lo que la función Lambda PUEDE HACER con otros servicios AWS

    *  cundo se usa lambda con un mapa de fuente de eventos,  lambda utiliza el rol de ejecución  para leer datos de evntos .

    * **Buena práctica es crear un rol de ejecución de Lambda por función.**, para cada función utilizar un rol difernte.

* Políticas de Recursos (Resource Policy): Las políticas de recursos controlan qué servicios o cuentas pueden invocar la función Lambda.

    * Se adjunta a la función lambda
    
    * Pero define quién PUEDE INVOCAR la función Lambda
    
    * Es como una "lista de invitados" que controla quién puede llamar a tu función

    * da permisos a otras cuenta o servicios de aws para utlizar los recursos lambda.

    * El princial IAM(), puede acceder a lambada si 👍 
        
        * Sí la política IAM adjnta al principa lo autoriza.

        * O si la politca basada en recursos lo autoriza
     * Ejemplo, como cuando un S3 llama a la lambda, la politica basada en recursos le da acceso.

* Rol de Ejecución:

    * Define qué puede hacer la función

    * VA DE LAMBDA HACIA OTROS SERVICIOS

    * Es OBLIGATORIO

* Política de Recursos:

    * Define quién puede invocar la función
    
    * VA DE OTROS SERVICIOS HACIA LAMBDA
    
    * Es OPCIONAL

## Variables de entorno Lambda.

* Es u par de clave= valor en forma de string.
 
* Ajusta el comportamiento de la función sin actualizar el código 

* La variables de entorno está disponible para el código.

* Configuración: Puedes configurar variables de entorno a través de la consola de Lambda, AWS CLI, AWS SAM o SDKs de AWS.

* Seguridad: Para información sensible como credenciales, se recomienda usar AWS Secrets Manager en lugar de variables de entorno.

* Uso: Las variables de entorno se utilizan para pasar configuraciones y parámetros a las funciones Lambda, lo que permite cambiar el comportamiento de la función sin redeployar el código.

## Logs y Monitorización de Lambda

* Logs de cloudWatch

    * Los logs de ejecución de Lambda se almacena en AWS, CloudWatch Logs.

    * **Importante**: Asegurarse que la función lambda, tiene un rol de ejecución con una política IAM que autoriza las escritura en clodWatch logs.

* Métircas cloudWatch

    * Las métricas de AWS Lambda se muestra en AWS Cloud Watch Metrics.

    * Proporcionan información de la función lambda sobre invocaciones, duraciones, ejecuciones concurrentes

    * Tambien hace un recuento sobre errores y tasas éxito.

    *  fallos de entrega asíncrona

* Rastreo Lambda con x-ray: 



    * x-ray registra información sobre cada solicitud que la función procesa.

        * inicialización: como se inicia la función.

        * invocación: que hace la función durante su ejecución.

        * Sobrecarga: Tiempo adicional que Lambada necesita para gestión la función

* X-ray hace operación de rastreo sobre lambda.

* En la configuración de lambda se activa el rastreo activo, lo cual ejecuta el demonio x-ray por el usuario

* Si se usa   x-ray en el código, se debe usar el sdk 

* Asegurar que la función lambda tenga un rol IAM correcto, "AWSRayDaemoWritteAcces."

* Variables de entorno para comunicarse con X-ray

	* AWS_XRAY_DAEMON_ADDRESS:
    
	    * Define la dirección y el puerto del daemon de X-Ray. Por defecto, Lambda configura esto automáticamente, pero puedes sobrescribirlo si es necesario.
    
	* AWS_XRAY_CONTEXT_MISSING:
    
	    * Controla cómo maneja X-Ray los errores cuando falta el contexto de rastreo. Los valores posibles son LOG_ERROR, RUNTIME_ERROR, y IGNORE_ERROR. Por defecto, está configurado en RUNTIME_ERROR.
    
	* AWS_XRAY_TRACING_NAME:
    
	    * Establece el nombre del rastreo para las solicitudes entrantes. Esto es útil para identificar y agrupar rastreos específicos.
    
	* AWS_XRAY_SDK_ENABLED:
    
	    * Habilita o deshabilita el SDK de X-Ray. Los valores posibles son true o false. Por defecto, está habilitado

        * _X_AMZN_TRACE_ID:
    
	    * Contiene la cabecera de rastreo.

## AWS Lambda@Edge y Funciones de CloudFront

### Definiciones

**AWS Lambda@Edge**: Es una extensión de AWS Lambda que permite ejecutar funciones Lambda en ubicaciones de borde de Amazon CloudFront. Esto permite personalizar el contenido que se entrega a los usuarios finales con baja latencia.

**Funciones de CloudFront**: Son funciones ligeras que se ejecutan en ubicaciones de borde de CloudFront para realizar tareas sencillas y rápidas, como manipulación de encabezados, redirecciones de URL y autorización de solicitudes.

### Casos de Uso

**AWS Lambda@Edge**:
- **Personalización de contenido**: Modificar el contenido basado en la ubicación del usuario o el dispositivo.
- **Autenticación y autorización**: Validar tokens de autenticación en las solicitudes.
- **Manipulación de solicitudes/respuestas**: Modificar las solicitudes HTTP antes de que lleguen al origen o las respuestas antes de que lleguen al usuario.

**Funciones de CloudFront**:
- **Normalización de claves de caché**: Transformar atributos de solicitudes HTTP para mejorar la tasa de aciertos de caché.
- **Manipulación de encabezados**: Insertar, modificar o eliminar encabezados HTTP.
- **Redirecciones de URL**: Redirigir a los usuarios a otras páginas basadas en la información de la solicitud.
- **Autorización de solicitudes**: Validar tokens de autorización en las solicitudes.

### Analogías

- **Lambda@Edge** es como un chef personal que puede preparar comidas complejas y personalizadas en cualquier lugar del mundo, utilizando ingredientes locales y técnicas avanzadas.
- **Funciones de CloudFront** son como un vendedor de comida rápida que puede preparar comidas sencillas y rápidas en cualquier lugar, asegurando que los clientes obtengan su comida rápidamente.

### Detalles Importantes para la Certificación

1. **Duración de la Función**:
   - **Lambda@Edge**: Puede ejecutarse hasta 30 segundos para solicitudes de origen.
   - **Funciones de CloudFront**: Submilisegundos, ideal para tareas rápidas.

2. **Acceso a Recursos**:
   - **Lambda@Edge**: Acceso a la red, sistema de archivos y cuerpo de la solicitud.
   - **Funciones de CloudFront**: No tiene acceso a la red ni al sistema de archivos.

3. **Lenguajes de Programación**:
   - **Lambda@Edge**: Node.js y Python.
   - **Funciones de CloudFront**: JavaScript (ECMAScript 5.1).

### Cuadro Comparativo

| Característica                  | Lambda@Edge                          | Funciones de CloudFront               |
|---------------------------------|--------------------------------------|---------------------------------------|
| **Duración de la Función**      | Hasta 30 segundos                    | Submilisegundos                       |
| **Lenguajes de Programación**   | Node.js, Python                      | JavaScript                            |
| **Acceso a la Red**             | Sí                                   | No                                    |
| **Acceso al Sistema de Archivos**| Sí                                   | No                                    |
| **Acceso al Cuerpo de la Solicitud** | Sí                               | No                                    |
| **Escalabilidad**               | Hasta 10,000 solicitudes por segundo | 10,000,000 solicitudes por segundo    |
| **Tamaño Máximo de la Función** | 50 MB                                | 10 KB                                 |
| **Casos de Uso**                | Personalización, autenticación       | Manipulación de encabezados, redirecciones |

### Cuándo Usarlas

- **Usa Lambda@Edge** cuando necesites realizar tareas complejas que requieran acceso a la red, sistema de archivos o cuerpo de la solicitud, como personalización avanzada de contenido o integración con otros servicios de AWS.
- **Usa Funciones de CloudFront** para tareas rápidas y ligeras que no requieran acceso a recursos externos, como manipulación de encabezados o redirecciones simples.

## AWS Lambda y su Relación con Amazon VPC

### Definición

**Amazon VPC (Virtual Private Cloud)**: Es un servicio que permite lanzar recursos de AWS en una red virtual que has definido. Esta red virtual se asemeja a una red tradicional que operarías en tu propio centro de datos, con los beneficios de usar la infraestructura escalable de AWS.

**AWS Lambda**: Es un servicio de computación sin servidor que ejecuta tu código en respuesta a eventos y gestiona automáticamente los recursos de computación subyacentes.

## Relación entre AWS Lambda y Amazon VPC

Cuando configuras una función de Lambda para acceder a recursos en una VPC, Lambda crea interfaces de red elásticas (ENIs) en los subnets especificados dentro de la VPC. Estas ENIs permiten que la función Lambda se comunique con otros recursos en la VPC, como bases de datos RDS, instancias EC2, y servicios internos.

* Por defecto lambada se lanza fuera de la propia VPC.

* por lo que no se puede acceder a los recursos de la VPC.

* Lambda -cloudwatch Logs funciona inclusi sin endpoint o gateway NAT.

* Hay qu defini rel id de la vpc, las subredes y grupos de seguridad.

* Lambda creara una ENI(Elasti network interface) es un endpoint de infarce en la subre para comunicarse con vpc

* Una función lambada en la vpc no tiene por deffecto acceso a internet.

* Por lo tanto se debe implemtnar en una subredpublic un instacia/gateway NAT

* Tambien se puede usar endpoints de VPC para acceder de forma privada a los servicios de AWS sin NAT.

Un **VPC Endpoint** permite establecer una conexión privada entre tu VPC y los servicios de AWS sin necesidad de un Internet Gateway, NAT device, VPN connection o AWS Direct Connect. Los endpoints de VPC son de dos tipos:

1. **Gateway Endpoints**: Para servicios como Amazon S3 y DynamoDB.
2. **Interface Endpoints**: Para la mayoría de los otros servicios de AWS, incluyendo Lambda, utilizando AWS PrivateLink.


#### Pasos para Configurar Lambda con VPC

1. **Crear una VPC**: Define una VPC con los subnets y tablas de rutas necesarias.
2. **Asignar Subnets y Grupos de Seguridad**: Configura subnets privados y públicos, y define grupos de seguridad para controlar el tráfico de red.
3. **Configurar la Función Lambda**:
   - En la consola de Lambda, selecciona la función que deseas configurar.
   - En la configuración de red, selecciona la VPC, los subnets y los grupos de seguridad.
4. **Permisos IAM**: Asegúrate de que la función Lambda tenga los permisos necesarios para crear y gestionar ENIs.
5.  Asegurarse de lambda  tener esta politica en su rol iam **AWSLambdaVPCAccessExecutionRole**. 

#### Detalles Importantes

- **Duración de la Función**: La función Lambda puede ejecutarse hasta 15 minutos.
- **Acceso a Recursos**: Lambda puede acceder a recursos dentro de la VPC, pero esto puede aumentar la latencia de inicio.
- **ENIs**: Lambda crea y gestiona ENIs en los subnets especificados, lo que permite la comunicación con otros recursos en la VPC.
- **Permisos**: Necesitas permisos específicos en IAM para permitir que Lambda cree y gestione ENIs.

#### Casos de Uso

- **Acceso a Bases de Datos**: Conectar a bases de datos RDS que están en subnets privados.
- **Servicios Internos**: Acceder a servicios internos que no están expuestos a Internet.
- **Seguridad**: Aislar la función Lambda en una red privada para mejorar la seguridad.

#### Analogía

Piensa en una VPC como una oficina privada con varias habitaciones (subnets). AWS Lambda es como un empleado que necesita acceder a diferentes habitaciones para realizar su trabajo. Las ENIs son como tarjetas de acceso que permiten al empleado moverse entre las habitaciones y acceder a los recursos necesarios.

### Cuadro Comparativo

| Característica                  | Lambda en VPC                        | Lambda fuera de VPC                   |
|---------------------------------|--------------------------------------|---------------------------------------|
| **Latencia de Inicio**          | Mayor debido a la creación de ENIs   | Menor                                 |
| **Acceso a Recursos**           | Recursos dentro de la VPC            | Recursos públicos de AWS              |
| **Seguridad**                   | Mayor aislamiento y control          | Menor aislamiento                     |
| **Configuración**               | Más compleja                         | Más sencilla                          |

### Cómo una Lambda en una Subnet Privada Obtiene Acceso a Internet

Cuando una función Lambda está en una subred privada, no tiene acceso directo a Internet. Para que una función Lambda en una subred privada pueda acceder a Internet, se necesita configurar un **NAT Gateway** o una **NAT Instance** en una subred pública. Aquí están los pasos detallados:

1. **Crear una Subnet Pública y una Subnet Privada**:
   - La subnet pública tendrá una ruta a un **Internet Gateway**.
   - La subnet privada será donde se ejecutará la función Lambda.

2. **Crear un Internet Gateway**:
   - Adjunta el Internet Gateway a tu VPC.

3. **Crear un NAT Gateway**:
   - Coloca el NAT Gateway en la subnet pública.
   - Asegúrate de que el NAT Gateway tenga una ruta al Internet Gateway.

4. **Configurar las Tablas de Rutas**:
   - **Tabla de Rutas de la Subnet Pública**: Añade una ruta para 0.0.0.0/0 que apunte al Internet Gateway.
   - **Tabla de Rutas de la Subnet Privada**: Añade una ruta para 0.0.0.0/0 que apunte al NAT Gateway.

#### Ejemplo de Configuración de Rutas

- **Tabla de Rutas de la Subnet Pública**:
  - Destino: 0.0.0.0/0
  - Target: Internet Gateway (igw-xxxxxxxx)

- **Tabla de Rutas de la Subnet Privada**:
  - Destino: 0.0.0.0/0
  - Target: NAT Gateway (nat-xxxxxxxx)

#### Consideraciones

- **NAT Gateway vs. NAT Instance**: Un NAT Gateway es un servicio gestionado por AWS y generalmente es preferido por su alta disponibilidad y escalabilidad. Una NAT Instance es una instancia EC2 configurada para actuar como un NAT, pero requiere más gestión manual.
- **Costos**: El uso de un NAT Gateway implica costos adicionales, así que asegúrate de considerar esto en tu arquitectura.

#### Analogía

Imagina que la subnet privada es una oficina sin acceso directo a Internet. El NAT Gateway actúa como un intermediario que permite que los empleados (funciones Lambda) en la oficina puedan acceder a Internet a través de una puerta controlada (subnet pública con Internet Gateway).

### Consideraciones para la Certificación

- **Permisos IAM**: Asegúrate de entender los permisos necesarios para que Lambda acceda a VPC.
- **Latencia de Inicio**: Conoce cómo la latencia puede verse afectada cuando Lambda se ejecuta en una VPC.
- **ENIs**: Comprende el rol de las ENIs y cómo se gestionan.
- **NAT Gateway**: Entiende cómo configurar y utilizar un NAT Gateway para proporcionar acceso a Internet a subnets privadas.

## Rendimiento de la función Lambda.

Para hablar del performance de una función lambda hay que hablar de la RAM.

* **RAM**

    * RAM: Varia de 128 MB a 10 GB en incrementos de 1 MB.

    * Cuanta más RAM añadas más créditos de vCPU obtendrás.

    * Una vCPU(unidad de procesamiento virtual) es una medida de la capacidad de procesamiento asignada a una función. Representa una fracción de un núcleo de CPU Físico en los servidores.

    * Lo anterior significa que cada vez que se añada 1792 MB de RAM a una función Lambda equivale a un vCPU completa.

    * Por lo tanto las vCPU se aumenta, aumentando la RAM.

    * Después de 1792 MB, obtiene más de una CPU y necesitas utilizar multihilo en el código para beneficarte de eso(máx 6 vCPU). 

    * Por lo tanto si la cpu, está ligada al desarrollo(pesado), se debe aumentar la RAM.
    
    * el timeOut de Lambda por defecto es de 3 seg, el máximo es de hasta 900 segundos(15 minutos)

    * Por lo tanto si el trabajo es superior a 15 minutos utilizar otras opciones ec2, fargate, ecs
 
* **Contexto de ejecuión de lambda** 
Supongamos que se necesita que lambda use o se conecta a un bd. Como se hace?  

    * El contexto de ejecución es un entorno temporal de tiempo de ejecución que inicializa cualquier dependencia externa del código.

    * Ideal para conexiones a bd, clientes http,  clietes sdk.
    
    * El contexto de ejecución se mantiene durante algún tiempo en previsión de otra invocación a la función lambda.
    
    * Con lo anterior se busca reutilizar el contexto, tiempo de ejecución y ahorrar tiempo en la inicialización de objetos de conexión.

    * El contexto de ejecución incluye el directorio \tmp, este directorio es efímero y existe temporalmente en el entorno de ejecución de la función.

* **Funciones lambda en el espacio /tmp**

    * Si tu función Lambda necesita descargar un archivo grande para trabajar.

    * o necesita espacio en disco para realizar operaciones se puede usar el directorio /tmp

    * su tamaño máximo es de 10 GB

    * El contenido del directorio permanece hsta cuando se congela el contexto de ejecución, es útil para comprobar el trabajo.

    * Para la persistencia permante del objeto osea no temporal, utilizar S3.

* **Capas en Lambda**

Layer Usualmente tienen dos casos de uso:

    * Tiempos de ejecución personalizados (Según el lenguaje de programación permite personalizar el entorno de ejecución.) 

    * Externalizar las dependencias para reutilizarlas.

* **Montaje de sistemas de archivos**

Permite a las funciones Lambda acceder a un sistema de archivos compartido utilizando Amazon Elastic File System (EFS). 

[Esto es útil para almacenar y compartir datos entre diferentes invocaciones de funciones Lambda y otros servicios de AWS]

* Lo anterior funciona si se ejecuta en una VPC

* Se recomiendo configurar Lambda para monstar sistemas de archivo EFS en el directorio local durante la inicialización 

* Debe usar los puntos de acceso EFS, el directorio local de una función Lambda es el espacio de almacenamiento temporal para la función.
    
* Entre sus limitaciones estan los limites de conexión, una instancia de función es una de conexión y los limites de refagas de conexión.

* Las funciones lambda se pueden integrar con sistemas de archivo.


| | Almacenamiento efímero /tmp | Capas de Lambda | Amazon S3 | Amazon EFS |
|---------------------|-----------------------------|-------------------------------------|-----------------------------------------------|-----------------------------------------------|
| **Tamaño máximo** | 10,240 MB | 5 capas por función hasta 250 MB total | Elástico | Elástico |
| **Persistencia** | Efímero | Duradero | Duradero | Duradero |
| **Contenido** | Dinámico | Estático | Dinámico | Dinámico |
| **Tipo de almacenamiento** | File System | Archive | Objeto | File System |
| **Operaciones soportadas** | Cualquier operación del File System | Inmutable | Atómica con versionado | Cualquier operación del File System |
| **Precios** | Incluido en Lambda | Incluido en Lambda | Almacenamiento + Peticiones + Transferencia de datos | Almacenamiento + Transferencia de datos + Rendimiento |
| **Uso compartido/Permisos** | Sólo para función Lambda | IAM | IAM | IAM + NFS |
| **Velocidad relativa de acceso a los datos desde Lambda** | Más rápido | Más rápido | Rápido | Muy rápido |
| **Compartido en todas las invocaciones** | No | Sí | Sí | Sí |

* **Concurrencia y estrangulamiento de Lambda**

Limite de concurrencia de hasta 1000 ejecuciones concurrentes.

Se puede establer una concurrencia reservada a nivel función que es un límite para que cada vez que se supere es limite se provoque un 
"Estrangulamiento"
    
El estrangulamiento  funciona de la siguiente manera:

    * Si la invocación es síncrona => regresa un ThrottleError - 429 

    * Si la invocación es asíncorna => reintenta automáticamente y luego pasa a DLQ.
    
* Si se necesita un límite mayor se debe abrir un ticket de soporte de AWS.

* Puede haber problemas, si no se reserva o limita la concurrencia, puede ocurrir lo siguiente.
    
    * En una arquitectura con varios punto de entrada una de las aplicaciones podria consumir todas los 1000 llamdos lambda y dejar sin recursos al resto de aplicaciónes que invoquen la función lambda.

* Concurrencia e invocaciones asíncronas:

    * Si la función no tiene suficiente concurrencia disponible para procesar todos los eventos , se estrangulan las peticiones.
    
    * Otro escenario es que para los errores 429 síncronos y errores se sistema (500), lambda regresa el evento a la cola e intenta volver a ejecutar la función durante un máximo de 6 horas. 

    * El retroceso exponencial de reintento es de 1 minuto hasta un máximo de 5 minutos.

* **Arranques en frío y concurrencia**


**Arranque en frío.**

* es cuando una nueva instancia se carga después de mucha inactividad, y se ejecuta fuera del init.

* si el init es grande es proceso puede llevar mayor tiempo.

* tiene Mayor latencia la primera peticiones. 


**Concurrencia aprovisionada**

* La capacidad de respuesta se asigna antes de invocar la función.

* De esta forma nunca se produce el arranque en frío.

* hay baja lantencia.

* Esta se ajusta según los patrones de tráfico de autoescalado.

Concurrencia reservada: Capacidad máxima de instancias simultáneas asignadas exclusivamente a una función Lambda.

Concurrencia aprovisionada: Entornos de ejecución preinicializados para una función Lambda, listos para manejar solicitudes de inmediato]




Concurrencia reservada:

* Funciones críticas: Garantiza que funciones importantes siempre tengan suficiente capacidad para manejar solicitudes.

* Control de costos: Evita que funciones menos importantes consuman recursos críticos

Concurrencia aprovisionada:

* APIs de baja latencia: Ideal para aplicaciones que requieren respuestas rápidas y consistentes.

* Aplicaciones de alto tráfico: Sitios de comercio electrónico y otros con alto volumen de solicitudes.

**Dependencias de la función lambda**

Si la función Lambda depende de biblitoecas externa : AWS X-ray , bases de datos, etc


Es necesrio instalar los paquetes junto al código y comprimirlos.

    * Para Node usa npm y el directorio node_modules

    * Para Python, utiliza las opciones pip --target.

    * Para Java incluye los archivos .jar correspondientes.
 Subir el zip directamente a Lambda si pesa menos de 50 mb si no primero a s3.

* Las bibliotecas nativas funcionan: deben compilarse en Amazon Linux.

* AWS SDK viene por defecto con cada función Lambda.   

* Cuando creas una función Lambda que depende de bibliotecas nativas (es decir, bibliotecas que no están escritas en Python, Node.js, etc., sino en lenguajes como C o C++).


## Lambda y CloudFormation

En aws lambda una función in-line, se dice al código de una función incrustada en una plantilla de cloudformation.

En lugar de estar en un archivo separado o bucket s3-

* Utiliza Code.ZipFile: Propiedad de AWS CloudFormation que permite especificar el código de una función Lambda directamente en la plantilla.


## Lambda y CloudFormation en S3

* Almacena el archivo .zip de tu función Lambda en un bucket de S3, 

*  Utiliza la propiedad Code para referenciar el bucket y la clave del archivo en S3 en la plantilla bucket.

    * usa S3Bucket

    * S3Key: ruta compelta al zip.

    * S3ObjectVersion: Si se trata de un bucket versionado .

    * Si se actualiz el código en S3, pero no se actualiza S3Bucket, S3Key o S3ObjectVersion, CloudFormation no actualizará la función.

* Utiliza CloudFormation para desplegar la plantilla que define tu función Lambda y otros recursos necesarios12

## Lambda y CloudFormation en S3 - Multicuentas.
    
* Utiliza S3 para almacenar el código de tus funciones Lambda y referencia estos archivos en tus plantillas de CloudFormation en diferentes cuentas.

* Define y despliega funciones Lambda junto con otros recursos de AWS utilizando CloudFormation y S3 para gestionar el código de las funciones en un entorno de múltiples

  *  si de la cuenta 2 con cloudFormation necesito acceder a un  Bucket s3 con código de la función lambda en una cuenta 1, en la cuenta 2 necesito un rol de ejecución y en la cuenta 1 se necesita una politica de bucket en donde se especifique los **AccountsId** habilitados.

## Imágenes de contenedores en lambda
AWS Lambda permite ejecutar funciones utilizando imágenes de contenedores. 

Esto proporciona flexibilidad adicional para empaquetar dependencias y configuraciones específicas que no están disponibles en los entornos de ejecución estándar de Lambda.


* El tamaño es de hasta 10 GB desde ECR.

* Empaqueta dependencias complejas, dependencias grandes en un contenedor.
 
* AWS implementa imágenes base por defecto disponibles para Python, Node.js, NET, Go, Ruby.
    
* Uno puede crear su propia imagen siempre y cuando implemente la API Lambda Runtime.

* Lambda runtime: En AWS Lambda, un runtime proporciona un entorno específico para un lenguaje de programación que permite la ejecución de funciones Lambda. 
    
* Se debe testear los contenedores localmente utilizando el Emulador de interfaz de Tiempo de ejecución Lambda.

* Proporciona un flujo de trabajo unificado: Proceso estructurado que abarca desde el desarrollo hasta el despliegue y la gestión de aplicaciones, utilizando herramientas y servicios de AWS.

* Estrategias para optimizar las imágenes de contendor

    * Utiliza imágenes base proporcionadas por AWS(Amazon linux 2), esto porque ya están almacenadas en cache por el servicio de Lambda.

    * Utilizar compilaciones multietapa: Construye código en imágenes preliminares más grandes. Solo cope las artefactos necesarios, descarta otras cosas. 

    * Construir desde lo estable hasta los cambios frecuentes.

    * Utiliza un único repositorio para funciones con grandes capas, esto porque ECR compara cada capa de una imagen, de contenedor cuando se envía para evitar subir y almacenar duplicados.

    
*    Solo utilizarlo para cuando se utilicen funciones lambda de gran tamaño.
 
## Versiones y alias de lambda.


* Versión de Lambda: Instantánea inmutable del código y configuración de una función Lambda en un momento específico12.

* Alias de Lambda: Puntero a una versión específica de una función Lambda que se puede actualizar para apuntar a diferentes versiones

Cuando se trabaja con lambda se trabaja con una función que tiene la versión $LATEST(Última versión), es una versión que no es inmutable, i.e versión que puede cambiar.

* Para cuando deseemos que sea inmutable, lo que haces es publicar creando una versión.

* Las versiones tienen números de versión crecientes.

* Cada versión tiene su propio arn 

* Verión = código + configuración (no puede cambiar nada - inmutable)
    
* Se puede acceder a cada versión de la función lambda.

* Los alias son punteros a version de lambda
    
* Los Alias son mutables.

* Los alias permiten el despligue en canary proporcionando pesos a las distintas versiones de la función.
    
*    Despliegue Canary (Canary Deployment): Es una estrategia de despliegue de software que introduce una nueva versión de una aplicación a un pequeño subconjunto de usuarios antes de hacerla disponible para todos, esto por medio de pesos.
 
* Los alias tiene sus propios ARN.
    
* Los alias no pueden hacer referencia a otro alias.

## Lambda y CodeDeploy

* AWS CodeDeploy: Es un servicio que automatiza el despliegue de aplicaciones en diferentes entornos, como instancias de Amazon EC2, AWS Lambda, y Amazon ECS. CodeDeploy se encarga de gestionar el proceso de despliegue, asegurando que las nuevas versiones de tu aplicación se implementen de manera controlada y sin tiempos de inactividad.

* CodeDeploy puede ayudar a automatizar el cambio de tráfico para los alias de Lambda.

* La función esta integrada en el framework SAM.

* Codedeploy varia los porcentajes de los alias a cada versión de la función lambda usando diferentes estrategias.

    * Lineal: Crece el tráfico cada N minutos hasta el 100%

    * Canary : Prueba X % y luego 100%, y agrega Canary 10% cada 5 minutos y así. 

    * AllAtOnce: inmediato.
    
    * Se pueden crear hooks para comprobar la salud de la función lambda.

        * Hooks pre tráfico: Scripts o funciones que se ejecutan antes de que el tráfico sea redirigido a la nueva versión de la aplicación.

        * Hooks post tráfico: Scripts o funciones que se ejecutan después de que el tráfico ha sido redirigido a la nueva versión de la aplicación


* **AppSpec.yml** 

    * Es un archivo de especificaciones de aplicación utilizado por AWS CodeDeploy para gestionar el proceso de despliegue de aplicaciones. 

    * Este archivo define qué se debe instalar, cómo se debe configurar y qué scripts o funciones se deben ejecutar en diferentes puntos del ciclo de vida del despliegue. 

    * Utiliza cuatro parametros oblitarios
    
        * Name: Nombre de la función lambda a desplegar.

        * Alias: El nombre de alisa de la función lambda.
    
        * CurrentVersion: la versión de la función lambda a la que apunta actualmente.

        * TargetVersion: la vesión de la función lambda a la que se desplaza el tráfico.

## Háblame sobre la URL de la función lambda
 
Forma de exponer una lambda sin necesidad de exponer un http.endpons

* Es un punto de conexión HTTP(S) dedicado para una función Lambda. 

* Permite invocar la función directamente a través de una URL única generada por AWS Lambda, sin necesidad de configurar un API Gateway.
   
* Compatible con ipv4 y ipv6
 
* Invoca con cualquier cliente http, solo se puede acceder en internet público
    
* No soporta privateLink, osea la url no accede a un vpc privda para esto  aws lambda debe integrase con private link

* soporta politicas basadas en recursos y configuraciónes cors
    
* CORS es un mecanismo de seguridad que permite a los servidores controlar cómo los recursos en una página web pueden ser solicitados desde otro dominio distinto al que los sirve. Esto es crucial para aplicaciones web que necesitan interactuar con APIs externas

* Puede aplicarse a cualquier alias de función o $LATEST (no puede aplicarse a otras versión de función.) solo a dolar latest
    
* Las politicas se  cofnigura a travez de pliticas.

* Si se necesitamos limitar el acceso y controlar cuando se ejecuta una lambda , se usa la función de concurrencia de lambda.
    
* Concurrencia Reservada: Es la cantidad máxima de instancias simultáneas asignadas a una función específica. Esto garantiza que la función siempre tenga suficientes recursos para manejar las solicitudes entrantes, sin ser afectada por otras funciones.

**Seguridad de la URL de la función**



* Politica Basada en recursos

    * Autoriza a otras cuenta / CIDR específicos(IP's) / IAM principales.

    * AuthType NONE: Es un campo en las políticas que permiten el acceso público y no autenticado a la url.

    * Effect: Permite el acceso público

    * Auth Type AWS_IAM - IAM se utiliza para autenticar y autorizar peticiones.

        * Se evalúan tanto la política basada en identidad como la política basada en recursos del principal.
        
        * El principal debe tener permisos Lambda:InvokeFunctionUrl
        
        * Misma cuenta - Pólitca basada en la identidad O política basda en recursos como ALLOW.
         
* Política Basada en Identidad: Esta política se adjunta a una identidad de IAM (usuario, grupo o rol) y define qué acciones puede realizar esa identidad en uno o más recursos.  
        
* Política Basada en Recursos: Esta política se adjunta directamente a un recurso específico (como un bucket de S3) y define quién puede acceder al recurso y qué acciones pueden realizar lleva campo principal en el json.

* Compartir recursos entre origenes (CORS)

    * Si llamas la URL de la función Lambda desde un dominio diferente. 

    *  se debe establecer la configuración CORS en la url de la lambda.
## Lambda y CodeGuru Profiling 

* CodeGuru profiler, es un servicio que permite monitorear el rendimiento del código en la función lambda.

* CodeGuru ayuda a identificar y optimizar las  partes de código que consumen más recursos.

* CodeGuru crea un grupo de perfiles para la función lambda.


* Un grupo de perfiles en Amazon CodeGuru Profiler es una colección de datos de rendimiento recopilados de una o más funciones Lambda (o aplicaciones) que se están perfilando. Este grupo permite organizar y analizar los datos de rendimiento de manera estructurada.

* Facilita la comparación del rendimiento entre diferentes versiones de una función Lambda o entre diferentes funciones.

* CodeGuru Profiler puede enviar métricas y datos de rendimiento a CloudWatch para un monitoreo continuo.

* Amazon CodeGuru Profiler soporta tiempos de ejecución en Java y Python, lo que significa que puede analizar y optimizar el rendimiento de aplicaciones escritas en estos lenguajes. 

*  Cuando activas Amazon CodeGuru Profiler para una función Lambda, se realizan varias configuraciones para asegurar que el perfilado funcione correctamente. Aquí te explico cada uno de estos elementos y por qué son necesarios:

    1. Añadir una Capa de CodeGuru Profiler 
        * Definición: Una capa en Lambda es un archivo ZIP que contiene bibliotecas, dependencias o incluso código personalizado que puedes incluir en tus funciones Lambda.
         *Propósito: La capa de CodeGuru Profiler contiene el agente de perfilado que recopila datos de rendimiento de tu función Lambda. Sin esta capa, el agente no podría ejecutarse y, por lo tanto, no se podrían recopilar datos de perfilado

    2. Configurar Variables de Entorno 

        * Definición: Las variables de entorno son pares clave-valor que puedes usar para configurar el comportamiento de tu función Lambda sin modificar el código. 

        * Propósito: Las variables de entorno específicas para CodeGuru Profiler (como AWS_CODEGURU_PROFILER_GROUP_ARN y AWS_CODEGURU_PROFILER_ENABLED) indican al agente de perfilado cómo y dónde enviar los datos recopilados. Estas variables son esenciales para que el agente sepa a qué grupo de perfiles debe enviar los datos y para habilitar el perfilado

    3. Añadir la Política AmazonCodeGuruProfilerAgentAccess 

        * Definición: Una política de IAM (Identity and Access Management) define los permisos que se otorgan a una identidad (usuario, grupo o rol) en AWS. 

        * Propósito: La política AmazonCodeGuruProfilerAgentAccess otorga a la función Lambda los permisos necesarios para interactuar con CodeGuru Profiler. Esto incluye permisos para enviar datos de perfilado a CodeGuru y acceder a los recursos necesarios para el perfilado3.

## Limites AWS Lambda

Los limites están enfocados por región.

* Límites de Ejecución 
    * Duración Máxima: Una función Lambda puede ejecutarse hasta un máximo de 15 minutos(900 s) por invocación. 

    * Memoria: Puedes asignar entre 128 MB y 10 GB de memoria a una función Lambda( se puede incrementar de a 1 MB). 

    * Concurrencia: El límite predeterminado de ejecuciones concurrentes es de 1,000 por región, pero puedes solicitar un aumento1. 

    * Variables de entorno: Solo 4 KB de variables de entorno.

    * Capacidad de disco en el "contenedor de funciónes" en (/tmp): 512 MB a 10 GB

    * Concurrencia de ejeuciones : 1000 (puede aumentarse con u ticket)

* Límites de Despliegue 

    * Tamaño del Paquete de Despliegue: El tamaño máximo del archivo ZIP de una función Lambda es de 50 MB cuando se sube directamente y 250 MB cuando se sube desde Amazon S3(código + dependencias.). 

    * Capas: Puedes añadir hasta 5 capas a una función Lambda. 

    * Almacenamiento Temporal: Cada función Lambda tiene acceso a 512 MB de almacenamiento temporal en el directorio /tmp.
  
    * Se puede usar el directorio /tmp para cargar otros archivos al incio.

    * Variables de entorno: Solo 4 KB de variables de entorno.
    
## Mejores prácticas en AWS Lambda


* Reutilizar el entorno de ejecución: 
    
* Minimizar el tamaño del paquete de despliegue: 

    * Descomponer la función si es necesario

    * Recuerda los limites de AWS Lambda.

    * Utilizar capas cuando sea necesario.


* Configurar variables de entorno: 

    * Usarlas para String de conexión a BD, S3, etc no poner estos valores en el código.

    * Contraseñas o valores sensibles.. se pueden cifrar utilizando KMS.

    * 

    *

    *
    
* Monitorear y asegurar la función: 

* Optimizar el uso de recursos: 
    
* Realizar trabajos pesados fuera del controlador de funciones(Handler).
    
    * Conéctate a la BD fuera del controlador de funciones. 

    * Inicializar el SDK de AWS fuera de tu controlador de funciones.

    * Introducir dependencias o conjuntos de datos fuera de tu controlador de funciones.

* Evita utilizar código recursivo, nunca hagas que una función Lambda se llame a sí misma.

*

*

*

  *
    
    *

    *
    
    *

    *
    
    *
    
    *


        *
        
        *
        
        *
        
        *
        
        *
        
        *
* Lambda reintenta un procesamiento fallido, si es sincrona el cliente decide, si es asincrona se reintenta dos veces primero 1 min y luego 2, y si es mapeo de fuente de eventos.(kinesis, dynamoDB Stream) se intenta hasta que se procese bn o los datos caduquen. 