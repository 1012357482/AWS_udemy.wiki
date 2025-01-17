# AWS SQS, SNS, Kinesis



- una app se implementa de forma automatizada con beanstalk, respaldad por cloud formation en la nube

y monitoreada por cloudwatch, x-trail y cloudtrail.



- Cuando se despliegan varias aplicaciones , es inevitable su comunicación entre si.



- hay dos patrones de comunicación entre aplicciones:

			+ Sincronas de aplicación a aplicación.

			+ Asincrona/basada en eventos (de aplicación a cola(Queue) y la cola a la aplicación)



- la sincronización entre aplicaciones puede ser problematia si hay picos de trafico 

		

		+ ejemplo:

				+ Qué pasa si de repente se codifican 100 videos..

				+ pero antes eran 10.



- En ese aso se de desacoplar la aplicación.



		+ usar SQS: Modelo de cola 

								+ Permite desacoplar y escalar microservicios

								+ Gestion de trabajos en segundo plano

								+Actua como buffer(Espacio temporal en memoria para almacenar datos) para suavizar picos de trafico

								+ el buffer es para almacenar datos mientras se envia a otro lado.

								+ la cache es para almacentar datos a los que se accede con frecuencia.

								+ los mensajes estan encriptados en transito y reposo 

								+ Siempre que hablen de desacoplar piensa en SQS.

								+ rendimiento ilimitado almacena número ilimitado de mesaje en cola.

								+ retencion, minimo 4 días y max 14 días guarda en cola

								+ baja latencia 10 milisgs

								+ limitación 256 kbs por mensaje enviado

								+ pueden haber mensajes duplicados

								+ no hay orden necesariamente.

								+ Estructura mensaje productores y consumidores.

								

		+ usra SNS: Modelo publicación /subscripcion ()

								+ Envio de notificaciones en tiempo real 

								+ permite comunicación entre si, si se esta suscrito a un tema.

								+ las publicaciones envian mensajes a temas.

								+ soporta http/s, e-mail, sms, sqs, lambda.

								+ los suscriptores pueden filtrar mensajes basados en atributos.

		+ usar Kinesis: Modelo de flujo de datos en tiempo real.

								+ Processa y analiza datos en tiempo real.

								+ Captura de grandes volumenes de datos como logs, clicks e iot.

									+ Kinesis Stream: Captura y almacenamiento de datos en tiempo real.

									+ Kinesis Firehose: Carga automatica de datos de trasmiesion destino como S3, redfis y elasticSearch.

									+ Kinesis Analitics: Permite ejecutar consulta sql en datos de transmision en tiempo real

		





### SQS





- Muchos productores pueden enviar mensaje a la misma cola, la cola envia mensaje a consumidores.

- Los consumidores envian mensaje de encueta para saber que tien ela cola.

- Servicio FIFO.

			+ Conserva el orden de los mensajes.

- Servicio Standar:

	+ oferta mas antigua 10 años

	+ Retraso de entrega puede estar en 0 sg y 15 min

	+ Puede no conservar el orden de los mensajs.

	+ servicio gestiona utilizado para desacoplar aplicacioness

	+ para marcar un mensaje como procesado se debe eliminar.

	+ para eliminar todos los mensajes de una cola, se debe purgar la cola.

	+ Atributos

			+ rendiiento ilimitado

			+ retencion de mensajes 4 dias defecto, max 14 dias

			+ baja latencia

			+ Limitación de 256 por mensaje enviado

			+ posible mensajes duplicados y fuer ade orden

	+ productores	

			+ producción sqs usado el sdk usa api send message

			+ el mensaje se conserva en sqs hata que el consumidor lo elimina

			+ retención 4 - 14 dias.

			+ se pueden definir varios atributos

			+ rendimiento ilimitado

	+ Consumidores

			+ Pueden ser intancia EC2, servidores o AWS lambda.etc

			+  hacen sondeos o encudtas en busca de mensajes(recibir hasta 10 mensajes a la vez)

			+ el consumidor puede recibir hasta 10 mensaje a al a vez

			+ procesa los mensajes.

			+ elimian los mensje utilizando la api deletemessage

- Una cola puede recibir en paralelo varias encuentas de varios consumidores, ej ec2

- Habra al menos una entrega, si un consumidor tarda en reponder la entrega se enviara a otro consumidor.

- ordención de mensaje al mejor esfuerzo

- se puede escalar horizontalmente los consumidores.

- se pueden utilizar autoescaling group para sqs.

- se debe definir un metrica con cloud watch metric para dar la longitud de la cola

- y segun la longitud se programa con cloudwatch alarm 

- para levantar mas instancias en un grupo de autoescalado en sqs

- sqs desacopla niveles aplicaciones

- Seguridad: 

			+ Cifrado

					|+ Proporciona cifrado en vuelo mediante api https

					|+ cifrado en reposo mediante clav kms

					|+ cifrado del lado del cliente si el cliente desa realiza cifrado/descifrado por si mismo

			+ Controles de acceso

					+ Politica IAM para regula el acceso a la API SQS.

			+ Politicas de acceso a SQS.

					+ útil para el acceso entre cuentas  a las colas sqs.+

					+ util para permitir a otros servicios escribir en una cola sqs.

					

#### Politicas de acceso



+  Parecidas a politicas bucket s3, politicas basados en recurosso

	+ Acceso cruzado entre cuentas.

		+ sqs cola en una cuenta y ec2 en otra cuenta. Se debe definir politica para que se habilita el acceso

	+ Publicar notificaciones de eventos S3 a la cola SQS.

		+ buckete se le cargaran objetos y se envia mensaje a cola sqs, por lo que en el bucket se debe definir una poitica e acceso.



#### Tiempo de espera de visibilidad de mensajes.



	+ Periodo de tiempo en el cual un mensaje se vuelve invisible cuando es recibido por un cosumidor

	+ Esto para no ser consumido por otro y tener doble procesamiento

	+ Cuando el consumidor recibe el mensaje sqs proporciona un identificador unico ReceipHandle.

	+ Elt iempo de espera se puede modificar con la API ChangesMessagesVisibility

				+ caso 1, tiempo de espero en horas, el consumidor se bloquera porque llevara tiempo.

				+ caso 2, tiempo de espera pocos segundo, puede haber duplicados

	+ Despues de que un consumidar sondee un mensaje este se vuelve invisble para otros.

	+ Por defecto el tiempo de visibilidad es de 30 sg

	+ El consumidor tiene 30 sg para procesar el mensaje

	+ Una vez transcurrido el tiemo de espera el mensaje es visible en SQS.

	+ Si no se procesa dentro del tiempo de visibilidad, se procesara dos veces.

	

#### Colas de mensajes fallidos. 

	+ si un conaumisoe no procesa un mensaje dentro del tiempo de espera de visbilidad el mensaje regresa a la cola.

	+ por lo que se puede establecer un umbral de cuantas veces puede volver un mensaje a la cola.

	+ Una vez superado el umbral de Maximun receives..

	+ el mesane pasa a una cola de mesajes fallidos llamada (DLQ)

	+ Es util para depurar

	+ DLQ puede ser una cola FIFO ó una cola Estándar.

	+ Se debe asegurar d eprocesar los mensaje de la DLQ antes de que caduquen.

	+ Conviene fijar una retención de 14 días en la DLQ(ya que por defecto es de 4 días).

	+ se puede redirigir mensajes fallido a una cola sqs de origen, esto garantiza que se pueda consumir.



#### Colas de espera

	+ Retrasa mensaje(los consumidores no lo ven inicialmente, deben pasar 15 min)

	+ El valor pod defecto es 0, mensaqj inmediato 

	+ Se puede establecer un valor por defecto a nivel de Cola

	+ Puede anular el valor por defecto en el envio utlizando el parmetro DelaySeconds



#### SQS Conceptos para developer associate



	+  Sondeo largo(Long Polling) Aumentar eficiencia y reducir latencia en sqs piensa en esto:

						- cuando un consumidor solicita mensaje  puede opcionalmente esperar, a que lleguen mensajes.

						- Esto disminuye el número de llamadas a la api.

						- Esto porque ya no se pregunta(sondeo), si no que se esta esperando

						- El tiempo de spera es entre 1 y 20 seg

						- El sondeo largo es preferible al sonde corto

						- El sondeo corto usa la funcion receiveMessage del SDK, la cual consulta si hay mensajes|.

						- El sondeo largo usa la función receiveMessage del SDK, la cual espera a ver si hay mensaje con tiempo de espera maximo.

						- el sonde largo pueactivar a nivel de cola o anivle de api utilizando WaitTImeSeconds

						- son max 20 par que la cola no quede abierta y si no hay mesajes se cierra.

	

	+ Cliente extendido SQS:

						- Como enviar mensjes mayores a 256 KB, ejemplo 1 GB.

						- Se utiliza cliente extendido sqs, es una biblioteca de JAVA.

						- Funciona más o menos así.

						

						

						Productor  -> Pequeño mensaje metadatos ->  Cola -> pequeño mensaje metadatos -> Consumidores

						    |                                                                                |                           

							|                                                                                |                                          

							|__________________envia a s3________ Bucket S3_______recuper mensaje de s3______|

							

						- Se envia el mensje a s3, se envian metadatos hacia la cola, la cola envia eso metadatos hacia el consumidor indicando como recuperar eso datos de s3



	+ Llamadas imprescindibles a la API.

						- CreateQueue : Crear una cola.

								+ parametros:

										- MessageRetentionPeriod: define periodo de retención.

						- DeleteQueue : Borra cola.0

						- PurgeQueue:  borra todo los mensaje de l cola.

						- SendMessage: Enviar mensaje

								+ parametros:

										- DelaySeconds: Define segundos de retraso.

						- ReceiveMessage: Recibir mensajes.

						- Delete message: eliminar mensajes.

						- ReceiveMessageWaitTimeSeconds: para hacer sondeo largo

 						- ChangeMessageVisibility: Cambia tiempo de espera de mensaje.

	+ Las Api por lotes SendMessage(Send_Message_baech), DeleteMessage, ChangeMessageVisibility ayudan a reducir costes.

						- Esto porque permiten hacer multiples operaciones con una sola llamada a la API.

						- se pueden agrupar hasta 10 mensajes en un solo llamado a la API.

						

#### SQS - COLAS FIFO

	+ Se recibe en orden los mensajes al consumidor.

	+ Tiene rendimiento limitado 300 msg/s sin lotes 

	+ 3000 msg/ procesamieto por lotes.

	+ Capacidad de envio exacamtene una vez se eliminan los duplicados

	+ Se consumen en orden

	+ la cola debe tener en su nombre la extención .fifo

	+ Se les asiga un id de grupo de mesnaje.

	+ 

#### SQS - COLAS FIFO AVANZADO

	+ Intervalo de deduplicación evita que se envien mensaje duplicados

	+ es decir dentro de la cola cada mensaje tien un id de deduplicado unico

	+ este intervalo es de 5 min

	+ esto evita que se entregue mensaje duplicados entre un periodod de deduplicación de 5 min

	+ Dos metodos de deduplicación:

				+ basada en contenido: hará un hash sha-256 del cuerpo del mensaje, y buscar si hay otro hash para ver si esta duplicado 

				+ se proporiciona explicitamente el Id de deduplicación. por el usuario.

	+ Agrupación de mensajes: 	

				- Si se especifica un valor de messageGroudID en una cola SQS FIFO, sólo puede tener un consumidor

				- todos los mensajes estaran ordenados.

				- cada id de grupo puede tener un consumidor diferentes(Procesamiento paralelo)

				- no se garantiza el orden entre gurpos

#### SQS - AMAZON SNS		

	

	- Sirve para enviar un mesanje amucho destinatarios.

	- usa sistema de Publicador/subscritor

			+ usa sns topic(punto de acceso logico de los endpoint(suscriptore) hacia sns)

	- productor de eventos, el cual envia mensajes a un tema sns

	- un tema(sns topic) en un punto de acceso logico que actua como canal de comunicación a multiples suscriptores.

	- hay tantos receptores de eventos(suscriptores) como queramos

	- cada suscriptor al tema recibira todos los mensajes.

	- hasta 12.500.000 suscriptores por tema.

	- hay un limite de 100.000 temas

	- muchos serviicos puede enviar datos directamente a sns para notificacióesn (cloudwatch alar, budgest, lambda, asg, s3, dynamo db, cloudfromation, dms, rdsevents.)

	- como publicar en sns

				+ Publicr temas por sdk	

						+ craar un tema

						+ crear una suscripcion 

						+ publicar temas

				+ publicar directamente(aplicacione moviles SDK.)

						+ crear una aplicación de plataforma

						+ crear un punto final de plataforma

						+ publicar en el putno final de plataforma

						+ funcion con google gcm, apple, apns, aws adm.

	- Seguridad 

		+ Se puede realizar cifrado.

						+ en vuelo mediante api https

						+ en reposo mediante claves KMS

						+ cifrado del lado del cliente si el cliente reliza el cifrado/descifrado por si mismo.

		+ controles de acceso:

						+ politicas iam para regula el acceso a la api sns

		+ politica de acceso:

						+ similare a bucke s3

						+ util para el acceso entre cuantas a temas sns

		

	

### SNS + SQS: Fan out



	+ Sirve para cuando se envia un mensaje a multiples colas SQS.

	+ una sola vez push en sns y los suscriptores  sqs reciben elmesnaje	

	+ Totalemente desacoplado, sin perdida de datos.

	+ SQS permite persistencia de datos, procesamiento diferido y reintentos de trabajo.

	+ Posibilidad de añadir más suscriptores SQS con el tiempo.

	+ Permite manejar tareas en paralelo.

	+ Asegurar que la politica de accesos a la cola SQS permite que sns pueda escribir.

	

	+ Se puede aplicar a EVentos S3 a múltiples colas.

		- los  eventos s3 son productores en un SNS Topic y los suscriptores son colas o lambda.

	

	+ SnS a s3 a tra vez Kinesis

		servicio de compras -> tema (sns topics) -> datos de kinesis firehose(datos en servicios de aws) -> s3

	

	+ sns -tema(topic) fifo 

		- temas fifo que permite ordenar los mensaje.

		- ordenación por id de gurpo 

		- deduplicaicón mediante ID de deduplicación.

		- solo para cola sqs fifo como suscriptores.



	+ sns fifo + sqs fifo:fan out

	+ sns filatrado de mensajes: 

		- politica json utiliza para filtrar los mensajes enviados a los suscriptores del tema

		- si una suscripción no tiene una plitica de filtrado, recibe todos los mensajes.

		- las polticas de filtrado se adjuntan a los suscriptores en este caso cola sqs.



#### Kinesis

	

	

	+ Visión general

				+ Facilita recoplacion , procsamiento y analis de atos de fljo continu entiempo real.

				+ hay cuatro tipos de componetes:

							+ Kinesis data streams(kds): Enfocado caputra de flujos de datos. IOT, clics , monitores de applicaciones.

							+ Kinensis data firehouse Carga de flujos de datos en AWS y fuera de AWs, osea según destinos.

							+ Kinesis data analitics: Analiza datos con sqls, apache , java

							+ Kinesis video streams: trabaja con flujos de video 

	+ Visión gneral de los stream de datos de Kinesis

	+ Productores Kinesis

	

	++ Kinesis data streams(kds)

	

		- Productores (registro)-> kinesis -> consumidores

		- Sirve para transmitir BigData en nuestros sistemas.

		- Un flujo de datos kinesis se componte de multiples fragmentos

		- esto se define con kinesis el fluo se divide en fragmentos.

		- Pueden haber multiples productores que envian datos a kinesis

		- Un registro que es lo que se envia de productor a kinesis se compone de una clave de partición y de un bloque de datos de hasta 1 mb

		- Este ayuda a identificar en que fragmento va el registro de datos

		- estos datos datos van a una velocis de 1 mb por segundo o 100 megabytes por segundo productor a kinesis

		- una vez en kinesis puede ser consumidos por muchos consumidores.

		- estos datos datos van a una velocis de 1 mb por segundo o 100 megabytes por segundo  kinesis a consumidor

		- hay retencion entre  1 y 365 días.

		- una vez que los datos se registran en kinesis, no se pueden borrar.(inmutabilidad)9

		- Los datos que comparte la misma partición van al mismo fragmento

		- productores: Se envian datos mediante el sdk, biblioteca producroe kinesis kpl o agente skinsis

		+ la cantidad e consuidores en paralelo depende de cuantas parciones hay.

		+ puede recibir hasta 5mb/s de datos

		- consumidores: 

						+ Podemos escribir uno propio usando kinesis client library (KCL), AWS SDK.

						+ Hay consumidores administrados,como lambda, y kinesis kpd y firehouse

						

		- Kinesis dataStreams tiene dos modos de capacidad.

		

				- Modo aprovisionado:

						- número de fragmento a aprovisionar 

						- se puede escalar manualemnte con la api

						- cada fragmento recib 1 mb/s (1000 reg por segundo)

						- cada framento recibe 2 mb/s de salida (fan-out mejorado )

						- Se paga pro cada fragmento aproviso por hora

				- Modo bajo demanda

						- no es necsario aprovisonar ni gestionar la capacidad.

						- capacidad provisionad por defecto 4 mb/s

						- escala segun el pico de rendimiento durante ultimo 30 dias

						- pago flujo por horay y entra y salida de datos medido en Gb

		+ Seguridad

				- controla mediante polticas iam

				- cidfrado de datos en vuelo https, reposo en kms

				- el cifrado es imporatnet

				- el cifrado en lado del cliente es dificil 

				- punto final vpc disponible para que kinesis acceda dentro de vpc

				- supervisión de la llamada a la api con cloud trail.

				

		+ Productores Kinesis.

				- colocar regisro de datos en streams de datos.

				- un registro de datos consta de: 

												+ numero de secuancia (unico por clave de partición)

												+ clave de partición  (se especifica al poner los registros en el stream)

												+ bloque de datos (1 mb)

				- Productores: 

					- AWS SDK: productor simple

					- biblioteca de producres kiensis (kpl): c++, java , por lotes, compresión , reintentos, etc

					- Agente kinesis: monitoriza logs y trasmite a stream de datos 



		+ Velocidad de escritura: 1 mg/s o 1000 reg por fragmento.

		+ para enviar datos a kinesis hay que usar la API PutRecord

		+ Utiliza el procesamieot por lotes con la api putrecords ayuda a reducri costes y aumentar el rendimiento.

		+ Se toma el id(clave partición) para con una función hash cifrar y enviar a un fragmento en kinesis especificio.

		+ hay que saber distribuir la clave de partición para que este bien repartido

		+ para evitar abrumar a un fragmento utilizar provisionedThroughputExcedded(mas de 1mb/s o 1000 registros7s)

				+ hay que saber distribuir la clave de partición para que este bien repartido en los fragemento

				+ configurar reintento con backoo exponencial(se hace reintentos esperando un tiempo y si se repiten el periodo de tiempo de espera va aumentando)

				+ Aumentar los fragmentos.



		+ Consumidores de Kinesis data streams

				+ su objetivo es obtener registros de datos de streams de datos y procesarlos.

							+ como: lambda, kinesis dta analytics y firehose, consumidor personalizado(skd) - fan out, clasico y mejorado

								+ fan-out compartido clasico: todos los consumidores compartae la velocidad por fragemento.

								+ fan out mejorado: cada consumidr tiene su propia velocidad por fragmente.

											

				+ tambien puede usar Kinesis client library.

				+ Tipos de consumidores: 

								+ Consumidor en fan -out -pull

										* compartido (clásico) - pull

													+ el consumidor debe hacer llamados solicitudes a los datos desde las particiones.

													+ Bajo número de aplicaciones consumidoras.

													+ Rendimiento de lectura de 2mb/ por framgmento

													+ Max 5 llamada a la api getrecors/s3

													+ latencia  200 ms

													+ ayuda a minimizar el coste.

													+ los consuidres conslta los datos kinesis mediante la api getRecords

													+ Devuelve hasta 10 mb, luego ralentiza 5s o hasta 10000 registros

										* Fan-out mejorado -push

													+ Se reciben los datos cuando ya estan disponibles.a los consumidores registrados.

													+ multiples aplicacione socnsumidoras del mismo stream

													+ 2 mb/s por consumidor por fragmento

													+ Latencia  70 ms

													+ Mayor coste

													+ Kinesis envía datos a los consumidores a travez de http2(api subscribe to shard)

								+ consumidor lambda

													+ con el metodo getBactch las lambda obtiene los fragmentos en kinesis data stream.

													+ los almacena en un bd DynamoDB.bd sin servidor

													+ soporta consumidores en fan out clasico y mejorado

													+ lee regisgros por lotes

													+ Puedes configurar el tamaño del lote y la ventana del lote

													+ si se produce un error, lambda reintenta hasta que tenga éxito o los datos caduquen.

													+ puedes procesar hasta 10 lotes por framente simultaneamente.

								+ Analogía: Imagina que tienes una biblioteca con varias estanterías (particiones):



													+ Capacidad de Escritura: 

																	- Es como la cantidad de libros que puedes colocar en las estanterías cada segundo. 

																	-Si cada estantería puede recibir 1 libro por segundo, +

																	- y tienes 5 estanterías, puedes colocar 5 libros por segundo en total.

													+ Capacidad de Lectura: 

																	- Es como la cantidad de libros que puedes sacar de las estanterías cada segundo. 

																	- Si cada estantería permite sacar 2 libros por segundo, y tienes 5 estanterías, 

																	- puedes sacar 10 libros por segundo en total.

								+ el sharditerator es el puntero que se usa para identificar y  consmur el o leer los datos

								



#### Kinesis clien library (KCL)



	+ Libreria Java que ayuda a leer los registros de un stream de kinwsis data.

	+ Es ideal cuuando hay multiples consumidores que comparten la carga de lecutra.

	+ Cada fragmento debe ser leido por una y solo instancia de KCl, pero cada instacia puede leer mas de un fragemento.

	+ Utiliza un worker, que es un una intacia de kcl que se ejecuta pra procesa datos de kinesis

				+ ejemplo 4 fragmentos -> entonces habra un Maximo de 4 instacias KCL.

	+ El progreso de estas lectura se va a almacenar en Dynamo DB.(deben haber permisos de IAM)

	+ en dynamo db puedo rastrear lo que hace cada trabajador o instancia , registrando el progreso 

	+ KCL puede ejcutarse en EC2, EBS y en propias intalciones.

	+ versiones:

			v1 : soporta consumidor compartido(leer al mismo tiempo multiples aplicaciones).

			v2 : soporta consumidor compartido y fan out mejorado(espera al que kinesis tenga la data solicitida por el consumidor)

	+ Elprogreso si falla una kcl se reanudara desde dynamo db

	+ se reasigna el cosnumo entre las instacias kcl que siguen funcionando si alguna falla.

#### División y unión de fragmentos.



	+ División de framentos: Se una para dividir un fragmento en 2

	-				- cuando se divide se aumenta el rendimiento de trasmisión en 1 mb/s esto se suma la existente.

					- se usa para aumentar la capacida de stream 

					- se usa para dividir un fragemtno caliente (activido)

					- el antiguo fragmento se cierra y se elimina cuando caducan los datos.

					- no hay esacalado automatico, esto se hace aumenta/disminuye manualmente.

					- no se puede hacer mas de dos fragmento en una división 

					- los shards antiguos se cierran y se borran cuando caduquen los datos.

	+ Merge(fusión de fragmentos)

					- Reduce la capacidad del estream y ahorra costes.

					- Puede usarse para ajustar dos fragementso con poco tráfico.(disminuy capacidad y coste.)

					- los shards antiguos se cierran y se borran cuando caduquen los datos.

					- no se pueden fusionar mas de dos shards o particiones en una operación.

#### Kinesis Data Firehose



	- Servicio que toma datos de productores(aplcacion , KPL(Produce datos en kinesi data streams), clientes sdk, kpl, agente kinesisincluido kinesis data streams, cloud watch) envian registros a  kinesi data firehose(aca puede escogre una funcion lambda para tranformar datos)

	- despues de eso se puede escribir en lotes a distintos destionos.

	- hay tres tipos de destinos:

					- Destinos de AWS: 

								* amazon s3, 

								* amazon redshift(bd en pethabytes almacena datos en columnas, copia por medio de s3)

								* ElasticSEarch(indexa información para su consulta)

					- Destinos asociados a terceros:

								* Datadog, mongo , splunk, new Relic

					- Destinos personalizados

								* http endpoint

	- Una vez estos datos son enviados alos destinos hay dos opciones

			- enviar los datos a un bucket s3 todso como copia de seguridad

			- solo enviar los datos fallidos.

	- es un servicio gestionado por aws, serveless, escalado automatico

	- solo se paga por datos que pasar por firehose

	- casi en tiempo real, minimo 60 s en latencia para lotes.

	- un minimo de 1 mb de datos a la vez

	- admite muchos formatos de datos.



#### Diferencias entre kinesis data stream y firehose



	* kinesis data stream 

				+ servico de steraming para ingesta a escala

				

				+ Escribe codigo personaliza para productores y consmidroes 

				

				+ 200 ms de latencia

				

				+ gestion y escalado (división, fusión de fragmento)

				

				+ almacenamiento de datos de 1 a 365 días, en los fragmentos

				

				+ Capacidad de reproducción(fragemntos lectura multiple y paralela).

	

	* kinesis data firehose 

				+ servicio de ingestion, carga de data en s3, redshif , terceros http personalizado

				+ totalmente gestionado

				+ casi en tiempo real

				+ escalado automatizado

				+ No almacena datos

				+ no soporta repetición(no hay fragmentos).



#### SQS: 

	+ Ideal para colas de mensajes donde los consumidores necesitan procesar mensajes de manera asincrónica y desacoplada.



#### Kinesis dataanlaitics



		+ Servicio de AWS, que permite processar  y analizar datos de streaming en tiempo real

		+ Utiliza SQL o Apache Flink

		

		+ Para SQL: 	

					+ hay dos fuentes de datos kinesi datastream y firehose

					+ luego en kinesis dataalitics se aplica sql para anlisise en tiempo real

					+ se puede enriquecer los datos en tiempo real usando s3

					+ ahí se puede enviar datos a dos destinos(kinesis data stream(aca se envia a lambda) o firehose(se envia a s3 o redshift u otrso destinos))

					+ se anidan sus funcionalidadies 

					+ escalado automatico

					+ servicio gestionado 

					+ paga por la tasa de consumo

					+ salida

							+ kinesis data stream: crea flujos a partir de la consulta analitica en tiempo realizar

							+ Kinesid data firehose: envio de resultados de consulta nalticas a destinos.

					+ Casos de uso:

							+ Análisis de series temporales.

							+ Dashboards en tiempo real.

							+ Metricas en tiempo real.

							

		+ Para Apache flink:

					+ al usar flink (java, Scala o sql)

					+ se usa para procesa y a datos en streaming

					+ datos kinesis streams u otra fuentes -> kiensi data analitica para apache flink

					+ ejecuta cualquier aplicación en apache flink en aws. 

					+ Aprovisión de recursos informaticos

					+ computación paralela

					+ escalado automatico

					+ backups de aplicacions 

					+ flink no lee e firehose

					

					

#### Ordenación de datos en kinesis

	

	+ como se deben enviar los datos a kinesis?

	+ utilizar un valor de particións

	+ Enviar utilizando un valor de "partition key" (identificador de datos)

	+ y la clave siempre ira al mismo fragmento(Shard)

#### Ordenación en SQS

	+ Para SQS no hay ordenación.

	+ Para ordenar los paquetes que llegue a colas sqs, se usa sqs fifo

	+ en caso de que no se use un id de grupo los datos se consumen en el orden de envio con solo un consumidor.

	+ Si se desea escalar el número de consumidores se debe unsa un id de grupo(similar clave partición)

	+ para sqs fifo :

			+ cada dato tienne un id de grupo

			+ pueden haber tantos id de grupo como consumidores como maxximo

			+ hay 300 mensajes por segundo

			+ con batching ose cada envio con 10 habran 300x10= 3000 por segundo.







#### Comparaciones:



	+ SQS:

		* lso consumidores tiran, traen (pull) los datos

		* lo datos se borran depues de ser consumidos

		* Pueden haber tantos consumidores, trabajadores como se requiere

		* no es neceserio aprovionsar rendimiento.

		* Garantia de ordenación solo en fifo

		* Capacidad de retardo de mensajes individuales.

	+ SNS

		* modelo publicador / suscriptor

		* Envio de datos a muchos suscriptores 

		* max 12'500.000 suscriptures y 100.000 temas

		* los datos se pierden si no se entregan 

		* se integra sns +sqs: fan out para conservar los datos

		* no es necesario aprovisionar el caudal(rendimiento)

		* Capacidad fifo y se integra con sqs fifo

							* solo se integra con colas de tipo fifo

	+ Kinesis

		* Estandar pull: extracción de 2mb por fragmento.

		* Fan Out reforzaddo datos push : 2 mb por fragmento y consumidor

		* Posibilidad de reproducir datos(fragemntos lectura multiple y paralela).

		* Pensado para big data en tiempo real, análisis y ETL.

		* ordenación a nivel de fragmento

		* datos caducan a x dias.

		* Mod aprovisionado o bajo demanda



#### SNS: 

	+ Mejor para notificaciones en tiempo real

	+ Distribución de mensajes a múltiples suscriptores.

#### Kinesis: 

	+ Óptimo para la ingesta y procesamiento de datos en tiempo real a gran escala.

	

#### Ordenación kinesis vs sqs.

	+

	

##### Estos sevicios pueden escalar de forma independiente a la aplicación. Todos son serveless