# Monitorización y auditoria AWS: CloudWatch, X-ray y CloudTrail.Visión a alto nivel.




# Monitorización y auditoria AWS: CloudWatch, X-ray y CloudTrail.


Visión a alto nivel.


## CludWatch
- Se encarga de monitorear recursos de aws, crea logs, alarmas y eventos.

- Metricas, recopila y realiza un seguimiento de las metricas.

### Metricas CloudWatch

   + Proporciona metricas para todos los servicios de AWs.   
         
		  + La metricas es una variable a monitorizar(uso de cpu, red etc).   

		  + Las metricas pertenecen a espacios de nombres, ejemplo AWS/EC2 habla sobre metricas de instancia, AWS/Lambda sobre metricas de lambda.   

		  + "Dimension" es un atributo de metrica(id de instancia, entorno etc)   

		  + La metricas tiene marcas de timpo    

		  + EC" tiene metricas cada t min   

		  + Con monitorización detalla (Costo) se obtiene datos cada minuto   

		  + El uso de monitorización detallada debe hacerce si se quiere escala mas rapido un ASG   

		  + La capa gratuita permite 10 métricas de monitorización detallada.   

		  + El uso de memoria de EC2 no se envia por defecto, debe enviarse desde dentro de la instanica como métrica personalizada.   

### Metricas personalizadas   		

		  + Es la posibilidad de definir y enviar tus propia s metricas a clouwatch	
		  
		  + ejemplo, uso de ram, espacio en disco, número de usuarios, logs.	
		  
		  + Utiliza la llamada a la API PutMetricData.	
		  
		  + Posibilidad de utilizar dimensiones (Atributos) para segmentar las métricas.	
		  
		  + Acepta puntos de datos métricos dos semana en el pasado	+ y dos horas en el futuro(Debe configurarse correctamente la hora de la EC2)	
		  
		  + Se usa la cli para declarlas.	
		  
		  + Esto ayuda a automatizar respuestas.	
		  
		  + Consultar la doc de aws para ver los parametros de la metrica.

## X-ray
- Crea traces de eventos que pasan en cuanto al redimiento de una aplicación distribuida

- Rastreo de microservicios, detecta latencia demoras y cuellos de botella.

## AWS  CloudTrail

- Registra y monitarza llamadas a la API de AWS, 

- Se usa cloudTrail para asegurar que las acciones cumplen con una politica de la empresa.

- Todo esto al nivel de cuenta de AWS.

- Investiga incidentes de seguridad.











## CludWatch
- Se encarga de monitorear recursos de aws, crea logs, alarmas y eventos.


- Metricas, recopila y realiza un seguimiento de las metricas.

### Metricas CloudWatch   


	+ Proporciona metricas para todos los servicios de AWs.     
	
	+ La metricas es una variable a monitorizar(uso de cpu, red etc).     
	
	+ Las metricas pertenecen a espacios de nombres, ejemplo AWS/EC2     habla sobre metricas de instancia, AWS/Lambda sobre metricas de lambda.     
	
	+ "Dimension" es un atributo de metrica(id de instancia, entorno etc)     
	
	+ La metricas tiene marcas de timpo      + EC" tiene metricas cada t min     
	
	+ Con monitorización detalla (Costo) se obtiene datos cada minuto     
	
	+ El uso de monitorización detallada debe hacerce si se quiere escala mas rapido un ASG    

	+ La capa gratuita permite 10 métricas de monitorización detallada.     
	
	+ El uso de memoria de EC2 no se envia por defecto, debe enviarse desde dentro de la instanica como métrica personalizada.      


### Metricas personalizadas   


	+ Es la posibilidad de definir y enviar tus propia s metricas a clouwatch
	
	+ ejemplo, uso de ram, espacio en disco, número de usuarios, logs.
	
	+ Utiliza la llamada a la API PutMetricData.
	
	+ Posibilidad de utilizar dimensiones (Atributos) para segmentar las métricas.
	
	+ Acepta puntos de datos métricos dos semana en el pasado
	
	+ y dos horas en el futuro(Debe configurarse correctamente la hora de la EC2)
	
	+ Se usa la cli para declarlas.
	
	+ Esto ayuda a automatizar respuestas.

	+ Consultar la doc de aws para ver los parametros de la metrica.## X-ray
			- Crea traces de eventos que pasan en cuanto al redimiento de una aplicación distribuida
			
			- Rastreo de microservicios, detecta latencia demoras y cuellos de botella.## AWS  CloudTrail
			
			- Registra y monitarza llamadas a la API de AWS, 
			
			- Se usa cloudTrail para asegurar que las acciones cumplen con una politica de la empresa.
			
			- Todo esto al nivel de cuenta de AWS.- Investiga incidentes de seguridad.
			
### Registros de CloudWatch.

+ Flujos de registro: Es una secuencia de eeventos de registro que comparten la misma fuente.

+ normalmente son:


+ Instancias dentro de la aplicación.


+ Archivos de registro.

+ Contenedores.

+ Grupos de registro: Registro de actividad que ocurren en una aplicación.

+ Se pueden definir politicas de expiración de logs, por temas como auditorias, esto en actions y retention.

+ Se pueden enviar los logs a s3, kinesis, kinesis data firehose y lambda.

+ Fuentes.

		- SDK, agente cloudWatck	
		
		- Elastic Beanstalk.		
		
		- ECS		
		
		- Lambda		
		
		- Registros de flujo de VPC		
		
		- API Gateway		
		
		- CloudTrail basado en filtro		
		
		- Route53, registro de consultas DNS. 
		
				+ Se pueden aplicar expresiones de flitro en cloudwatch logs. 
				
				+ Tiene niveles, ERROR, DEBUG, LOG. 
				
				+ Exportación a S3.

+ Los datos de registro pueden tardar hasta 12 horas en estar disponible.

+ La llamda a la API es CreateExportTask 

+ se pueden agregar regla que define como los eventos de registro deben ser enviados a un registro especifico   esto se llama Filtro de Suscripción. 

+ Suele usar Kinesis data streams que procesas y analiza datos en tiempo real  

+ Los envia a Kinesis Data firehouse esto ideal para la entrega de datos de streaming a destinos especificos en tiempo real.

### Agente de Cloud Watch y Agente de Cloud Watch logs


+ Esto para EC2,

		+ Hay que configurar un agente  para que los logs vayan a cloudwatch ya que o si no no iran.
		
		+ Se debe ejecutar el agente en ec2 para enviar lo logs
		
		+ Asegurarse de que los permisos IAM son correctos y se puedan enviar.
		
		+ El Agente cloud Watch tambien puede configurar en un servidor local

### Hay un agente de cloudwatch y otro unificado

		+ Ambos sirve para servidores virtuales.
		
				- Versión antigua del agente.
				
				- Solo puede enviar a cloudWatch logs.
				
		+ Agente nificado cloudWatch.
		
				- Recoge metricas adicionale a nivel de sistema como ram, procesos, etc.
				
				- Recoge logs para enviarlos a CloudWatch Logs.
				
				- Configuración Centralizada mediante alamcen de parametros SSM.






- Un almacen de parametros Es una función de AWS Systems Manager que permite almacenar 

		- datos como cadenas de texto, listas, contraseñas, IDs de AMI, claves de licencia, y más 

- Los parámetros pueden ser cifrados usando AWS Key Management Service (KMS) para proteger datos sensibles1.

- Puedes controlar el acceso a los parámetros mediante políticas de IAM, 

- asegurando que solo usuarios y servicios autorizados puedan acceder a ellos




### Métricas del Agente unificado.

+ Recopilados directamente en el servidor Linux son: .

		- CPU (Activa, huesped, inactiva sistema , usuario)
			
		- Métricas de disco (libre usado, total), IO de disco.		
		
		- RAM (Gratis , incativa , usada)		
		
		- Netstat(número de conexiones TCP y UDP, paquetes netos)
				
		- Procesos (totales, muertos, bloqueados, inactivos)
		
### Filtro de Métricas

- Es una herramienta de CloudWatch logs, el cual usa una expresión de filtro como un palabra.

- Los filtros no filtran datos retroactivamente, ie en el momento de su creación a partir de ahí hace el filtro en los logso

- Suelen usarse para activar alarmas.

	+instancia EC2(Agente de los CloudWatch) -> CW Logs -> Filtros de metricas -> CW Alarm -> SNS
	
### Alarmas de cloudWatch.

- Se utilizan para activar notificacione spara cualquier métrica.

- Varias opciones (Muestreo, %, máx, mín, etc...)

- Estados de alarma.

		- OK
		
		- DATOS_INSUFICIENTES
		
		- ALARMA

- Periodo:

- Tiempo en segundo para evaluar la métrica.

- Métricas personalizadas de alta resolución 10s, 30s o múltiplos de 60s

- Objetivo de la alarma.

	- Detener, terminar reiniciar una instancia EC2.
	
	- Activar la acción de Autoescalado.

	- Enviar notificación SNS(con esto se puede hacer cualquier cosa).
	
	- hay alamar sobre una metrica
	
	- hay alarmas compuestas(alarmas con otras alarmas uso de AND y OR)
	
	- Una alarma compuesta reduce el ruido de alguns alarmas.
	
	- Sirve para recuperar instancias EC2.
	
	- Recuperación: La mista IP privada, pública



## CloudWatch Synthetics Canary 

		- Es un agente que simula un usuaria 
		
		- Se define mediante un script, ie el script simula un usuario
		
		- Esto es para testear
		
		- Si el script falla es porque se detecto un problema.
		
		- Se integra con alarmas cloudwatch
		
		- Estos scripts esta scritos con python o node.js


### Blueprints Synthetics Canary

		- Son plantillas preconfiguradas, que sirve como punto de partida para crear scripts de Canaries.
		
		- Estos blueprints tiene como forma base, pruebas especificas como 
				
				+ Monitor de latidos: carga de url, almacena captura de pantalla y un archivo http.
				
				+ API Canary: Prueba funciones de lectura y scritura de las API REST
					
					+ realizar comprobaciones de API Rest
					
					+ validar contenido de una pagina web.
				
				+ Comprobador enlaces rotos: Comprueba todo los enalces de una URL.
				
				+ Monitorización visual - Compara una captura de pantalla dura una ejecución con una caputra de referencia
				
				+ Canary Recorder: Es un graador sintetica de cloud watcha que graba mis acciones y genera un script.
				
				+ GUIWorkflow Builder: verifica que se puede realizar acciones en una paigan web 
					
					+ Por ejemplo prueba la pagina web con formulario de inicio de sesión.
			

## EventBridge

	- Servicio Serveless para la gestión  de eventos, que permite conectar aplicaciones , servicios de aws median reglas basadas en eventos .
	
	- Es un conmutador que  recibe eventos de diversa fuentes y según reglas de eventos dirige evetnos a otros lugares como funciones lambada , sqs, sns etc
	
	- A lo anterior se le conoce como bus de eventos que pueden ser de:
			
			+ bus por defecto: Eventos generados por servicios de AWs.
			
			+ Bus socio: linea especial que conecta el sistema con servicios externos como proveedor SaaS
			
			+ Bus personalizado: linea privada creada por uno para gestionar eventos especificos del sistema.
			
			+ Otra cuentas de AWS pueden acceder a estos buse de eventos mediente politcas baadas en recuross
			
			+ Se debe crear la politica basada en recursos en el cuanta que contiene el bus de eventos ya que las otras cuentas tienen las reglas de evnto.
	
	- En sus casos de uso: 
	
			
			+ Integración con microservicios: Permite que microservicios interactuen  mediante evetntos sin acoplamiento fisico.
			
			+ Automatización de procesos:  Ejecucion automatica de eventos del sistema, como crear tickets al detectar fallos.
			
			+ Monitorización y notificaciones: Envia alertas cuando ciertos eventos ocurran.
			
			+ Sincronización entre sistemas: Corrdina eventos entre apliacion on-prmises y en la nube.
		
	- Evolución de Cloud Watch Events:
			
			+ Programar jobs(-scritp programadas)
			
			+ Patron de evento: Reglas de eventos cuando pasa algo
			
			+ Se puede crear un filtro e eventos.
			
	- Registro de esquemas.

			
			+ EventBridge puede analiza eventos del bus e inferir un esquema.
			
			+ Este registro de esquemas permite generar código para la aplicación.
			
			+ Esto sabra de antemano como se estructuran datos en el bus de eventos.
			
			+ Por ejemplo si hay un json con datos de eventons en python se crea una clase que acceda a estos datos de manera eficiente.
			
			+ Este esquema puede versionarse.


## AwS XRay 

-
- Depura en producción era:
		
		+ test localmente
		
		+ añade logs por todas partes.
		
		+ volver a desplegar en produccción.

- Los formatos de logs difieren entre las arquitectura.


- x-rayDiseñado para rastrear flujo de solicitudes y entender interacciones entre servicios.

- Analisis de latencia, erores y dependencias.

- Es imporante para depurar arquitectura distribuidad.

- Trabaja a nivel de solicitudes y no reemplaza cloudwatch

- Muestra un mapa visual de los servicios que interactuan en tu aplicación.

- Diseñado para aplicaciones modernas que utilizan microservcios , colas bases de datos.

- Eliminal cuello de botella.

- Se pueden encontrar errores y excepciones.

- Se puede cumplir el nivel de servicio

+ Que se puede rastrear 
	+ Peticines
	+ Muesra de peticion 
+ Seguridad x_ray

	+IAM para autorizacion
	
+ para activar s-ray hay que usar el sdk de aws-xary, el cual capturará

	
	+ llamadas a servicios de AWS.
	
	+ Petinicones HTTP/HTTPS
	
	+ LLamadas a Bases de datos.
	
	+ Llamadas  a colas.

+ se debe instalar el daemon x-ray o activa la integración x-ray en aws
		- El demonio x-ray funciona como interceptor de paquetes udp de bajo nivel 
		
		- servicios como lambda,  y otros aws ya ejecutan el daemon de forma automatica.

+ Si x-ray no funciona en ec2.
		
		+ asegurar de que el rol IAM de ecw tiene los permisoso
		
		+ asegurarse que la ec2 este ejecutando el demonio x-ray
		
		+ En aws lambada se habilita con el rol de ejecución IAM con la politica AWSX-RayWriteOnlAccess.
		
		+ Asegurse que x-ray se importa en el código.
		
		+ Habilitar el rastreo activo de x-ray en lambda.
		







### X-ray Instrumentación y conceptos.

		- Instrumentar significa medir el rendimiento del producto, diagnosticar errores y escribir información de rastreo.

		- Para instrumetar el código de la aplicación, utilizar el SDK de X-ray.

		- Muchos SDK, sólo requieren cambios de configuración.

		- Puedes modificar el código de la aplicación para personalizar y anotar lo datos que el SDK, envia a x-ray		- Usando:					- interceptores					- filtros					- middleware.					- manejadores.

		- Conceptos:	
			
			- Segmentos    : Cada aplicación y servicio los envia, datos recopilados sobre una solicitud especifica.	
			
			- Subsegmentos : Detalles adicionales sobre llamadas a servicios downstream(otros servicios)	
			
			- Rastreo      : Segmentos reunidos para formar un rastreo de extremo a extremo.	
			
			- Muestreo     : Disminuye la cantidad de peticiones enviadas a x-ray, guarda muestra representativa de las solicitudes.	
			
			- Anotaciones  : pares clave-valor utilizdos para indexar las traza y utilizarlas con filtros.	
			
			- Metadatos    : Pares de valores clave, no indexados, no utilizados para búsquedas.	
			
			- El demonio / agente x-ray : Configuración para enviar trazas a cuentas cruzadas.			
			
			- Asegúrate de que hayan permisos IAM, el agente asumira el rol.			
			
			- Esto permite tener una cuenta central para las trazas de la aplicación.
			
#### Reglas de muestreo.	

			- controla la cantidad de datos que registra.	
			
			- se puede modificar las reglas de muestreo sin cambiar el código.	
			
			- Por defecto, el SDK de X-ray registra la primera peticia cada segudo y 5% de las peticiones adicionales.	
			
			- El deposito o reservoir, es el registro de al menos una traza cada segundo mientras el servicio este sirviendo peticiones.	
			
			- El 5% es el rate(tasa) a la que se muestrean las peticiones que se superan el tamaño de reserva.	
			
			- Se pueden crear las propias reglas de muestreo con las funciones reservoir(deposito) y el rate (tasa)	
			
### API de escritura de X-ray.
	
			- Esta API es utilizada por el demonio x-ray	
			
			- Entre las acciones que se pueden realizar desde una poltica estan:		
			
			- De escritura.					
					
					+ PutTraceSegmentes: sube documentos a x-ray			
					
					+ PutTelemetryRecords: Es utilizada por el demonio de x-rey para telemetrica(Cantidad de segmentos recibidos, rechazados y errores de conexión con el backend)					
					
			- SegmentsReceivendCount  : Indica cantidad de segmentos recibidos. 					
					
			- Segments RejectedCounts : Indica cantidad de segmentos rechazados.					
					
			- BackendConnectionErrors : Errores de conexión con el backend.			
				
					+ GetSamplingRules: Recupera todas las reglas de muestreo(son las que determinan, cuando enviar datos a x-trail)			
					
					+ GetSamplingTargets & GetSamplingStaticsSummaries: Permiten obtener información sobre los objetivos y estadisticas de rastreo.			
					
					+ El demonio de x-ray necesita una politica iam , que autorize las llamadas correcat a la API, o si no no funciona.					
					
			- De lectura.							
					
					+ GetServiceGraph: Recupera el Gráfico principal, en x-ray represeanción visual de todos los componentes.			
					
					+ BatchGetTraces.: Recupera una lista de trazas especicadas por ID. 			
					
					+ GetTraceSumaries: Recupera ID y anotaciones de las tranzas durante un periodo.(solo resumenes)			
					
					+ GetTraceGraph: recupera un grafico de servico para uno o mas ID de traza especificos.					
					
							- Las plataformas AWS Beanstalk incluyen el demonio X-ray.	
							
							- Se puede ejecutar el demonio estableciendo una opción en la consola EBS.	
							
							- Se puede tambien ejecutar desde un archivo .ebextensions/xray-daemon.config	
							
							- Asegurarse que el código de la aplicación está instrumentado con el sdk de X-ray.	
							
							- Nota: El demonio X-ray no está disponible para docker multicontainer.


### Opciones de integración de ECS  con X-ray
 
		- Es en un cluster ECS y en cada ecs hay un demonio x-ray 
		
		- En contenedor en cada instancia, cada instancia tiene el demonio x-ray adjunto.(sidecar) 
		
		- y Si es serveless como con fagate, se usara un contenedor de x-ray que actua como sidecar, tarea fargate > contenedor>dameommon 
		
		- Nota: un sidecar es un patrón de diseño en el que un componente adicional se despliega junto a la aplicación principal para proporcionar funcionalidades complementarias. 
		
		- para relacionar el daemon se usa un archivo de configuración donde			
		
				+ En port Mapping se define el puerto del contenedor y su protocolo udp.			
				
				+ Luego en las variables de entorno se crea la variable AWS_XRAY_DAEMON_ADDRES y se le asigna la configuración del contenedor.			
				
				+ finalemente se crea un link para linkear el daemon con la applicación
				
### AWS CloudTrail
 
	- Servicios qu proporciona gobernzanza, normativa y auditoria d e aws,  
	
	- Servicio activado por defecto. 
	
	- Obtiene un hitorial de eventos/ llamadas a la API realizadas de tu cuenta de aws por :		
			
			+ Consola		
			
			+ SDK		
			
			+ CLI		
			
			+ Servicios de AWS 
			
	- Registra todas las llamadas a la API. 
	
	- Puedes poner logs de cloudtrail en cloudwath logs o s3. 
	
	- un rasto un (trail) se puede aplicar a todas las regiones (defecto) o solamente una región. 
	
	- Si se elimina un recurso de AWS, se debe investigar cloudtrail 
	
	- Ayuda a inspeccionar y auditar la actividad 
	
	- Eventos		
			
			+ Gestión : operación que se realizan en los recursos de la cuenta AWS(Configuraciones sobre los recursos, operciones administrativias sobre los recursos).					
	
	- Por defecto los trails esta configurados para logs de eventos de gestión.					
	
	- se pueden separar los eventos de lectura( estos no modifican recursos) de eventos de escritura(que puede modificar los recursos)				
	
			+ Datos :  Por defecto estos eventos no se registran(operaciones de gran volumen ),					
	
	- son actividades a nivel de:							
	
			+ actividades en s3, actividad de ejecuiones en aws lambda.							
			
			+ Acciones y actividades realizadas sobre los recursos de AWS.									
			
			+ CloudTrail Insights Events: Eventos que ayudan a detectar anomalia y posible problemas de seguridad										
			
			+ Responde a actividades inusuales.										
			
			+ Aprovisionamiento inexacto de recursos										
			
			+ superación de los limites de servicios 										
			
			+ rafagas de acciones AWS IAM.										
			
			+ laguna en las actividad de mantenimiento periodico.				
			
	- Los eventos se almacenan en cloudtrail durante 90 días.		
	
	- Para conservar los eventos más de este periodo se deben registra en S3. Y UTILIZAR ATHENA(uso sql en s3).						
	
### cloudwatch vs cloudtrail vs x-ray	

###Amazon CloudWatch
+ Propósito:

		- Monitorear y gestionar métricas, registros y eventos de tus recursos y aplicaciones en AWS.

+Conceptos Clave:

		- Métricas: Datos numéricos sobre el rendimiento de los recursos.		- Alarmas: Notificaciones basadas en umbrales de métricas.		- Logs: Registros de eventos y actividades.		- Eventos: Notificaciones de cambios en el estado de los recursos.

+ Analogías:

		- Tablero de Control: Como un tablero de control de un coche, proporciona una visión en tiempo real del rendimiento y estado de tus recursos.		- Sistema de Alarma: Similar a un sistema de alarma que te avisa cuando algo va mal.

+ Casos de Uso:

		- Monitoreo del rendimiento de aplicaciones y recursos.		
		
		- Configuración de alarmas para detectar y responder a problemas.		
		
		- Análisis de registros para solucionar problemas operativos.

+ Integración con Otros Servicios:

		- AWS Lambda: Ejecuta funciones en respuesta a alarmas y eventos.		
		
		- Amazon SNS: Envía notificaciones basadas en alarmas.		
		
		- AWS CloudTrail: Monitorea eventos registrados por CloudTrail.

+ Certificación Developer Associate:

		- Configuración de métricas y alarmas.		
		
		- Integración con otros servicios.		
		
		- Análisis de registros y eventos.

### AWS X-Ray+ Propósito:

		-Analizar y depurar aplicaciones distribuidas, proporcionando visibilidad sobre el flujo de solicitudes.
				
				+ Conceptos Clave:

					- Segmentos y Subsegmentos: Datos detallados sobre solicitudes y operaciones específicas.		
					
					- Traces: Colección de segmentos que comparten el mismo ID de trace.		
					
					- Service Graphs: Visualización de la interacción entre componentes.
+ Analogías:
		- Inspector de Tráfico: Supervisa y dirige el flujo de solicitudes.		
		
		
		- Cinta Transportadora: Lleva datos de rastreo desde la aplicación hasta el servicio X-Ray. + Casos de Uso:
		
		- Monitoreo de microservicios.		
		
		- Depuración de aplicaciones distribuidas.		
		
		- Optimización del rendimiento.
		
	+ Integración con Otros Servicios:
		- Amazon CloudWatch: Monitoreo y alertas basadas en datos de rastreo.		
		
		- AWS Lambda: Rastrear invocaciones de funciones Lambda.		
		
		- Amazon ECS y EKS: Rastrear aplicaciones en contenedores.
		
+ Certificación Developer Associate:

		- Instrumentación de aplicaciones con el SDK de X-Ray.		
		
		- Configuración del demonio de X-Ray.		
		
		- Interpretación de datos de rastreo.		
		
		- Configuración de reglas de muestreo.
		
### AWS CloudTrail
+ Propósito:
		-Realiza auditorías operativas y de riesgos, gobernanza y cumplimiento de la cuenta de AWS.
+ Conceptos Clave:
		- Eventos de Gestión: Acciones en el plano de control.		
		
		- Eventos de Datos: Acciones en el plano de datos.		
		
		- Eventos de Actividad de Red: Acciones realizadas mediante endpoints de VPC.		
		
		- Eventos de Insights: Detectan actividades inusuales.		
		
+ Analogías:
		
		- Cámara de Seguridad: Registra todas las acciones realizadas en la cuenta.		
		
		- Libro de Registro: Documenta cada acción realizada en la cuenta.
+ Casos de Uso:
		
		- Auditoría y cumplimiento.		
		
		- Seguridad y monitoreo.		
		
		- Solución de problemas operativos.
		
+ Integración con Otros Servicios:
		
		- Amazon CloudWatch: Monitoreo y alertas basadas en eventos.		
		
		- Amazon EventBridge: Reglas que responden a eventos específicos.		
		
		- Amazon Athena: Consultas y análisis de registros de CloudTrail.		
		
		- AWS Config: Visibilidad completa de los cambios en la configuración de recursos.
		
+ Certificación Developer Associate:

		- Configuración de trails.		
		
		- Integración con otros servicios.		
		
		- Análisis de eventos.		
		
		- Seguridad y cumplimiento.- Resumen
	
		-CloudWatch es ideal para monitorear y gestionar métricas, registros y eventos de recursos y aplicaciones.	
		
		-X-Ray proporciona visibilidad y depuración de aplicaciones distribuidas.	
		
		-CloudTrail se centra en la auditoría, seguridad y cumplimiento de la cuenta de AWS.

#### CloudTrail vs CloudWatch vs x-ray
		
		- cloudTrail					
		
				+ auditoria llamadas a la api realizada por usuario/servicios / consola AWS.					
				
				+ útil para detectar llamadas no autorizadas 		
		
		- cloudwatch					
		
				+ cloud watch metrics: monitorización a lo largo del tiempo.					
				
				+ clud watch logs: para almacenar logs de aplicaciones.					
				
				+ cloud watch alarms: para enviar notificaciones en caso de metricas inesperadas.		
		
		- x-trail						
		
				+ Analisis de trazas automaticado y visualización de mapas servicios centrales.					
				
				+ análisis de latencia, errores y fallos.					
				
				+ Seguimiento de peticiones en sistemas distribuidos.