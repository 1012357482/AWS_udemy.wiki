## Porque Lambda.

Es un servicio sin servidor, serveless.
> * no hay servidor que gestionar
> * Limitado por el tiempo.
> * Ejecución bajo demanda.
> * El escalado es automatizado.

**Beneficios de AWS Lambda**

> Precios sencillos.

     * Paga por solicitud y tiempo de computación.
     
* Capa gratuita de 1'000.000 de solicitudes y 400.000 gb de tiempo de computación.

> Integrado con todo el conjunto de servicios de aws.

> Dirigido por eventos, i.e la lambda se invocan por eventos.

> Integrado con muchos lenguajes de progración 

> Posee una falic monitorización desde cloud watch.

> Por funciones se ofrecen hasta 10 GB de RAM.

> lambda puede llegar a como maximo 15 minutos de ejecución

> En la parte de monitoreo de la lambda, es donde se evidencia la conexión de lambda con sus logs (cloudWatch).

> CloudWatch registra todos los eventos de la función lambda.

> Es proporcional la ram aumenta la CPU y la red.

**Soporte del lenguaje en AWS**
     *Node, python, java, C#, golang
     *PowerShell, ruby
     *API de tiempo de ejecución.
     *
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

          * 3 intentos en total

          *  1 minuto de espera despues del primero, luego 2 minutos de espera.

          * Asegurarse de que el procesamiento es idempotente(en caso de reintentos el resultado es le mismo), i.e ejecutra el mismo evento varias veces.

          * Si se reintenta la función se veran entrada de log duplicadas en cloud watch logs.

          * Se puede definir un a cola DLQ, para almacenar los mensaje que no se han podrido procesar, es **importante** definir permiso IAM para este propostio.

         * Esto debido a que SQS y SNS puede utilizar DLQ.
       
         * Las invocaciones asincronas permitirán acelerar el procesamiento  si no se necesita eseprar el resultado.

         * i.e mayor procesamiento mientras espera la respuesta.

         * Ejemplo 1000 archivos procesasdos 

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

                *
                *
                *

*
