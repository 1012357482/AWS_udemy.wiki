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