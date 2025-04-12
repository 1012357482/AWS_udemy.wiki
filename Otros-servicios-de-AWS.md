# AWS SES

- Servicio ideal para el envio de e-mail mensajeria electronica masiva.
- Servicio totalmente gestionado para enviar correos electrónicos de forma segura, gloabal y a escala.
- Permite el envió de correos electrónico entrantes/salientes.
- Proporciona estadisticas.
- Soporta domainKeys identified mail(DKIM) y sender policy framework (SPF)
    - Servicio que garantiza la seguridad de los correos electrónicos.
- Despliegue de IP flexible: IP compartida, dedicada y propiedad de cliente.
- Envía correos electrónicos con tu aplicación utilizando la consola de AWS, las API o SMTP

# AWS Open Search

- Sucesor directo de aws elastic search
- Servico qde busqueda, analisis y visualización de datos en tiempo real(generalmente logs y metricas).
- En dynamo DB las consulta solo existen por clave primaria o indices
- Con openSearch puede buscar en cualquier campo, incluso coincidencias parciales.
- Es habitual utilizar open serarch como complemento de otra base de datos
- Opensearch requiere un cluster de instancias (no sin servidor)
- no soporta SQL, debido a que tiene su propio lenguaje de consulta.
- Ingestión desde Kinesis data firehose, aws iot y cloudwatch Logs
- seguridad mediante cognito & IAM , cifrado kms , tls

## patrones de opensearch
    - patron para ingerir de dyanom db
    - patron para ingerir de cloudwathlgos
    - patron Kinesis data stream 
    - patron Kinesis data firehouse 
- viene con openSearch Dashboards(visualización)

## AMS ATHENA

- Serivio en donde se analizan datos en S3 utilizando SQL sin servidor.
- Servicio de consulta sin servidor
- Precio de 5 dolares por TB
- Se usa para inteligencia empresarial
- Junto con AWS Quicksight se usa para la elaboración de reportes.
- admite varios formatos de texto plano
- Utiliza formatos de datos en columnas como ORC y Parquet.
- comprime datos para recuperaciones más pequeñas y eficiones
- se particionan los datos, de tal manera que en la url de bucket se puede filtrar por llaves.

### Consulta federada.
    - Permite ejecutar consulta SQL en datos almacenado en fuentes de datos relacionales no relacionales y de objetos y personalizadas.
    - Utiliza conectores de fuentes de datos que se ejecuta en AWS Lambda para ejecutar consutlas federadas.
    - Utiliza conectores de fuentes de datos que se ejecuta en AWS Lambada para ejecutar consulta federadas
    - Almacena los resulta de nuevo en AWS S3.

# AWS MSK

Amazon managed streaming para apache kafaka.

- Alternativa a usar AWS Kinesis
- Apache kafka totalmente administrado en AWS.
- servicio que permite gestionar clústeres de Kafka en AWS de manera totalmente administrada y que actúa como una alternativa a Amazon Kinesis
- MSK facilita la creación, actualización y eliminación de clústeres de Kafka, así como la gestión de nodos y brokers sin necesidad de manejar la infraestructura subyacente
- Permite implementar clústeres en múltiples zonas de disponibilidad y ofrece recuperación automática ante fallos comunes.
- Los usuarios pueden almacenar datos durante el tiempo que deseen, y MSK se encarga de escalar automáticamente los recursos de computación y almacenamiento.
- Se introduce la arquitectura de Kafka, donde los productores envían datos a un tema que se replica entre brokers y los consumidores leen esos datos. No se necesita experiencia previa con Kafka para integrarlo con AWS a través de MSK.

# AWS Certificate Manager.

- AWS Certificate Manager es un servicio que facilita la creación y gestión de certificados SSL/TLS, lo cual es fundamental para asegurar la comunicación en internet mediante HTTPS. El uso de HTTPS es crítico para proteger la información en tránsito entre los clientes y los servidores.

- ACM automatiza la solicitud, renovación y administración de certificados, minimizando la carga administrativa al evitar el manejo manual de certificados.

- l proporcionar certificados de seguridad, ayuda a cifrar la información sensible, asegurando que los datos no sean interceptados ni manipulados.

- Porporciona encriptación en vuelo para los sitios web https

# AWS Certificate Manager Private Certificate Authority (CA)

- ¿Qué es AWS Private CA? AWS Private Certificate Authority (CA) es un servicio que permite crear y gestionar una autoridad de certificación privada dentro de AWS. Esto es útil para organizaciones que necesitan emitir certificados para sus recursos internos, sin depender de las autoridades de certificación públicas.

- Puede emitir y desplegar certificado X509 de entidad final 
- Proporciona cuminicación tls cifrada, código de firma criptográfica.
- Autenticacion usuario , ordenadore y endpont 
- Clientes empresariale que crea una infraestructura de clave pública.




# AWS MACIE

- Amazon Macie es un servicio de seguridad de datos que utiliza machine learning y coincidencia de patrones para detectar datos confidenciales y proporcionar visibilidad sobre los riesgos de seguridad de los datos12. Macie ayuda a proteger los datos almacenados en Amazon S3 mediante la automatización de la detección y notificación de datos sensibles.

-Su principal función es ayudar a las organizaciones a manejar datos críticas y garantizar el cumplimiento normativo respecto a la privacidad y protección de información.

- Ayuda a validar que no se exponga inforamción sensible como una clave en un repo.

# AWS AppConfig

- AWS AppConfig es un servicio de AWS que permite a los desarrolladores gestionar y desplegar configuraciones de aplicaciones de manera segura y eficiente. Este servicio está diseñado para ayudar a mitigar los riesgos asociados con cambios de configuración en aplicaciones en producción.

- No se necesita reiniciar la aplicación 

- Banderas de caracteristics , ajuste de aplicaciones, lista de permitido/bloqueados

- Utilízalo con aplicaciones en instancias EC2, Lambda, ECS, EKS 

- Despliega gradualemnte los cambios ende configuración y revierte si surgen problemas

- valida los cambios de configuración antes del despliegue.

    - Esquema JSON comprobación sintáctica
    - Función Lambda. ejecuta código para realiza validación.
