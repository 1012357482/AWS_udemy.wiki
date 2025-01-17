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
*
*
*
**
