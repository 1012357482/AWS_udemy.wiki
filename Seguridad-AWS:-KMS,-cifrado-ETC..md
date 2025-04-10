# Cifrado en vuelo

- Los datos se cifran antes de enviarlos y se descifran después de recibirlos.
- Los certificados SSL ayudan al cifrado (HTTPS)
- El cifrado en vuelo garantiza que no pueda producirse un ataque MITM(man in the middle attack)

# Cifrado de lado del servidor en reposo

- Los datos se cifran después de ser recibidos por el servidor 
- Los datos se descifran antes de ser  enviados por el servidor
- Para los anteriores procesos se usa una clave de datos.
- Las claves de descifrado/cifrado deben gestionarse en algún lugar y el servidor debe tener acceso a ellas.

# Cifrado del lado del cliente.

- Los datos son cifrados por el cliente y nunca por el servidor.
- Los datos son descifrados por un cliente receptor.
- El servidor no podrá o no debería poder descifrar los datos.

# AWS KMS

- Servicio de administración de claves.
- Cada vez que se oiga de cifrado para un servicio de AWS, lo más probable es que sea KMS.
- AWS gestiona las claves de cifrado por nosotros.
- Se audita el uso de claves KMS mediante cloudTrail
- Se integra en la mayoría de los servicios de AWS.
- Nunca almacenar los secretos en texto plano 
    - El cifrado KMS también esta disponible a travéz de llamadas a la API (SDK, CLI)
    - Los secretos cifrados puedes almacenarse en código / variables de entorno.

# Tipos de claves KMS

- Claves KMS es el nuevo nombre de la clave maestra de cliente KMS.
- Simétrica
    - Clave de cifrado única que se utiliza para cifrar y descifrar.
    - Nuca se tiene a acceso a al clave KMS sin sifrar , se debe llamar a la API KMS para utilizarla.
    - Los servicios de AWS integrados con KMS utilizan CMK Símetricas.
    -  CMK simétrica: representa una única clave de cifrada secreta de 256 bits que nunca sale de AWS KMS sin cifrar
- Asimétrica (pares claves RSQ Y ECC(curva éliptica))
    - Par de claves pública cifrar y privada (descifrar)
    - Se utiliza para operaciones de cifrar/Descifrar o firmar verificar.
    - La clave pública se puede descargar per no se puede acceder a la clave privada sin cifrar.

# AWS KSM servicio de administración de claves

- Hay tres tipos de clave KMS
    - Clave administrada por AWS: gratis(aws/nombre-servicio) , cradas por AWS
    - Clave gestionadas por el cliente (CMK) creadas en KMS: 1 $ /mes, creadas por el cliente.
    - Claves gestionadas por cliente importadas(deben ser simétricas de 256 bits): 1 $ mes
- Se adiciona (+) pago por llamada API a KMS (0.03 $/10000 llamadas)
- Rotación automática de claves:
    - Clave KMS gestionada por AWS: automática cada 1 año.
    - Clave KMS gestionada por cliente: (debe estar activa) automática cada 1 año.
    - Clave KMS importada: sólo es posible la rotación manual mediante alias(nombre facil de recordar para una clave KMS)
- Entender que la misma clave KMS no puede vivir en dos regiones.

# Políticas clave de KMS

- Similar a las políticas de bucket s3.
- Diferencia: no se puede controlar el acceso sin ellas.
- Las políticas de clave en AWS KMS son documentos que definen los permisos y el control de acceso para una clave KMS específica. Estas políticas son esenciales para determinar quién puede usar la clave y cómo pueden usarla.
    - Política de claves KMS por defecto:
        - Se crea si no proporciona un política de clave KMS especifica.
        - Acceso completo a la clave para el usuario root= toda la cuenta de AWS.
    - Política de claves KMS personalizada:
        - Define los usuario y roles que puede acceder a la clave KMS.
        - Define quien puede administrar la clave.
        - Útil para el acceso entre cuentas de tu clave KMS.

# Copiar Snapshots entre cuentas

- Las políticas son utiles para permitir un acceso cruzado entre cuentas de AWS.
- El acceso cruzado en AWS permite que los recursos y usuarios de una cuenta de AWS accedan a recursos en otra cuenta de AWS. Esto es útil para organizaciones que tienen múltiples cuentas de AWS y necesitan compartir recursos entre ellas de manera segura y controlada.

1. crea un spasho  cifrada con la propia clave kms(gestionada por el cliente).
2. Adjunta una política de clave KM para autorizar el acceso entre cuentas.
3. Comparte la snapshot cifrada.
4. en destino , se crea una copia de la snapshot, cifrada con una CMK en la cuenta.
5. Crea un volumen a parta de la snapshot.

 # Resumen de Explicaciones sobre AWS KMS

## Tipos de Claves KMS

- **Claves KMS:** Son esenciales para la gestión de cifrado en AWS.
  - **Simétricas:** Utilizan una única clave para cifrar y descifrar datos. Ejemplo: Claves utilizadas por servicios como S3, EBS y RDS.
  - **Asimétricas:** Consisten en un par de claves (pública y privada). Ejemplo: Claves utilizadas para cifrar mensajes y verificar firmas digitales.

## CMK (Customer Master Key)

- **CMK Simétrica:** Utiliza una única clave secreta de 256 bits para cifrar y descifrar datos. Ejemplo: Cifrado de archivos en S3.
- **CMK Asimétrica:** Utiliza un par de claves (pública y privada) para cifrar y descifrar datos. Ejemplo: Cifrado de mensajes seguros.

## Tipos de Claves en AWS KMS

- **Clave Administrada por AWS:** Gratis, creada y gestionada automáticamente por AWS. Ejemplo: `aws/s3`.
- **Clave Gestionada por el Cliente (CMK):** $1 USD por mes, creada y gestionada por el cliente. Ejemplo: Claves personalizadas para aplicaciones.
- **Clave Gestionada por el Cliente Importada:** $1 USD por mes, creada fuera de AWS y luego importada. Ejemplo: Claves generadas por sistemas externos.

## Políticas de Bucket en S3 vs. Políticas de IAM

- **Política de Bucket:** Controla el acceso a los objetos dentro de un bucket de S3. Ejemplo: Permisos de solo lectura para usuarios anónimos.
- **Política de IAM:** Controla el acceso de identidades de IAM a los recursos de AWS. Ejemplo: Permisos de administración para usuarios.

## Políticas de Clave KMS

- **Política de Clave:** Define los permisos y el control de acceso para una clave KMS específica. Ejemplo: Permisos para administrar y usar la clave.

## Acceso Cruzado en AWS

- **Acceso Cruzado:** Permite que los recursos y usuarios de una cuenta de AWS accedan a recursos en otra cuenta. Ejemplo: Desarrolladores en la cuenta de desarrollo accediendo a datos en la cuenta de producción.

## Patrones de Cifrado KMS

- **Cifrado de Datos en Reposo:** Protege los datos almacenados. Ejemplo: Cifrado de registros médicos en S3.
- **Cifrado de Datos en Tránsito:** Protege los datos durante la transferencia. Ejemplo: Uso de TLS para cifrar transacciones bancarias.
- **Cifrado de Claves de Datos:** Genera claves de datos temporales para cifrar grandes volúmenes de datos. Ejemplo: Cifrado de archivos de video en S3.

## Cifrado de Paquetes

- **Cifrado de Paquetes:** Creación de archivos cifrados para transferir datos de manera segura. Ejemplo: Envío de documentos financieros a un auditor externo.

## API de Cifrado y Descifrado

- **Encrypt:** Cifra datos en texto plano utilizando una clave KMS. Límite de 4,096 bytes.
- **Decrypt:** Descifra datos cifrados utilizando una clave KMS.

## GenerateDataKey vs. GenerateDataKeyWithoutPlaintext

- **GenerateDataKey:** Genera una clave de datos en texto plano y cifrada.
- **GenerateDataKeyWithoutPlaintext:** Genera solo la clave de datos cifrada.

## SDK de Cifrado

- **AWS Encryption SDK:** Facilita el cifrado y descifrado de datos en aplicaciones, siguiendo las mejores prácticas del sector.

# KMS Simétrica 

- Encrypt:
    - Cifra hasta 4 kb de datos a través de KMS
    - Esta operación toma texto plano y lo convierte en datos cifrados utlizando la clave simetrica.

- GenerateDataKey:
    - Genera una única clave simétrica de datos (DEK)
    - Devuelve una copia en texto plano de la clave de datos.
    - y una coía cifrada con la CMK que especifiques
    - la clave de texto plano se usa para cifrar datos fuera de kms,
    - la cifrada se alacena junto con los datos cifrados para cuando se necesite descifrar los datos, se usa la clave cifrada.
- GenerateDataKeyWithoutPlainText:
    - Genera una DEK para utilizarla en algún momento(no inmediatemante)
    - DEK cifrado con la CMK que especifiques (se debe utilizar descifrar después)
    - No devuelve la clave en texto plano.

- Decrypt:
    - Descifra hasta 4 KB de datos(incluida las claves de cifrado de datos)

## Resumen de Clave de Bucket S3 SSE-KMS

### ¿Qué es la clave de bucket S3 SSE-KMS?

La **clave de bucket S3 SSE-KMS** es una característica de Amazon S3 que utiliza claves gestionadas por AWS Key Management Service (KMS) para cifrar datos en el lado del servidor. En lugar de generar una clave de cifrado individual para cada objeto, se utiliza una clave de nivel de bucket que se mantiene temporalmente en S3.

### Beneficios

1. **Reducción de costos**: Disminuye el tráfico de solicitudes a AWS KMS, lo que puede reducir los costos de cifrado hasta en un 99%.
2. **Mejor rendimiento**: Menos solicitudes a AWS KMS significa un acceso más rápido a los objetos cifrados.
3. **Simplicidad**: Se puede configurar fácilmente en la consola de AWS, sin necesidad de modificar las aplicaciones de cliente.

### Configuración

Puedes configurar tu bucket para utilizar una clave de bucket de S3 para SSE-KMS mediante la consola de Amazon S3, la API de REST, los SDK de AWS, la AWS Command Line Interface (AWS CLI) o AWS CloudFormation.

### Analogía

Piensa en la clave de bucket S3 como una llave maestra que abre muchas cerraduras (objetos) en lugar de tener una llave diferente para cada cerradura. Esto hace que el proceso sea más eficiente y económico.

## Resumen de Cuotas de Servicio de AWS KMS

### Cuotas de Servicio de AWS KMS

AWS KMS aplica dos tipos de cuotas para asegurar que el servicio sea eficiente y responda adecuadamente a todos los usuarios:

1. **Cuotas de Recursos**: Estas cuotas se refieren a los límites en la cantidad de recursos que puedes crear y gestionar, como claves, alias y concesiones. Por ejemplo, hay un límite en el tamaño del documento de política de claves y en la cantidad de almacenes de claves del AWS CloudHSM.

2. **Cuotas de Solicitud**: Estas cuotas se refieren a la cantidad de solicitudes que puedes realizar a la API de AWS KMS por segundo. Cada cuota se calcula de forma independiente para cada región y cuenta de AWS.

### Precios de AWS KMS

1. **Almacenamiento de Claves**: Cada clave que creas en AWS KMS cuesta $1 USD al mes, prorrateado por hora. Este costo es el mismo para claves simétricas, asimétricas, HMAC, de varias regiones, claves con material de claves importado y claves con origen de AWS CloudHSM o un almacén de claves externo (XKS).

2. **Nivel Gratuito**: AWS KMS ofrece un nivel gratuito de 20,000 solicitudes al mes, calculadas en todas las regiones donde el servicio está disponible. Las solicitudes a ciertas operaciones de API, como GenerateDataKeyPair y Sign, están excluidas del nivel gratuito.

## Ejemplos de Precios

- **Ejemplo de Amazon EBS**: Si utilizas AWS KMS para cifrar volúmenes de Amazon EBS, se te cobrará por las solicitudes de API enviadas a las claves de KMS utilizadas.

## Analogía

Piensa en las cuotas de servicio de AWS KMS como las reglas de uso de una biblioteca. Tienes un límite en la cantidad de libros (recursos) que puedes pedir prestados y en la cantidad de veces que puedes pedir ayuda al bibliotecario (solicitudes) por día.

Este tipo de cuotas que se sobrepasa genera una excepción de tipo ThrowblingException, este error se solventa con un intente de retrocesso exponencial.
- se puede manejar con la cache DEK del SDK para GenerateDataKey
- O se solicita el aumento a travez de la API o de AWS SUpport.

## Políticas de Clave KMS y Principals IAM

### Políticas de Clave KMS

**Políticas de clave KMS**: Son documentos JSON que definen los permisos y controlan el acceso a las claves de AWS KMS. Cada clave KMS debe tener una política de clave que determine quién tiene permiso para usar la clave y cómo debe usar dicho permiso.

#### Tipos de Políticas de Clave

1. **Política de clave predeterminada**: Se crea automáticamente cuando no se especifica una política al crear una clave KMS. Esta política otorga permisos al propietario de la cuenta para usar las políticas de IAM y gestionar la clave.
2. **Política personalizada**: Puedes crear políticas personalizadas para definir permisos específicos y controlar el acceso a las claves KMS mediante la consola de AWS, la API de AWS KMS, o AWS CloudFormation.

### Principals IAM

**Principals IAM**: Son entidades que pueden realizar solicitudes para acciones u operaciones en recursos de AWS. Los principals incluyen usuarios IAM, roles IAM, usuarios federados, aplicaciones y servicios de AWS.

#### Tipos de Principals

1. **Usuarios IAM**: Identidades individuales que tienen permisos para interactuar con los recursos de AWS.
2. **Roles IAM**: Identidades con permisos que pueden ser asumidas por usuarios, aplicaciones o servicios para realizar acciones específicas.
3. **Usuarios Federados**: Usuarios que acceden a AWS mediante credenciales temporales proporcionadas por un proveedor de identidad externo.
4. **Servicios de AWS**: Servicios como Amazon EC2 o Lambda que pueden asumir roles para realizar operaciones en otros recursos de AWS.

### Analogía

Piensa en las políticas de clave KMS como las reglas de acceso a una caja fuerte, donde defines quién puede abrirla y qué puede hacer con su contenido. Los principals IAM son las personas o entidades que tienen la llave para abrir la caja fuerte y realizar acciones con los recursos dentro.

# AWS CloudHSM

## Concepto y Definición

**AWS CloudHSM**: Es un servicio que proporciona módulos de seguridad de hardware (HSM) en la nube de AWS. Un HSM es un dispositivo que realiza operaciones criptográficas y ofrece almacenamiento seguro para claves criptográficas.

## Analogía

Piensa en AWS CloudHSM como una caja fuerte digital en la nube. Esta caja fuerte no solo guarda tus llaves (claves criptográficas) de manera segura, sino que también realiza operaciones complejas de cifrado y descifrado por ti.

## Casos de Uso

1. **Cumplimiento Normativo**: Empresas que necesitan cumplir con estándares de seguridad pueden usar AWS CloudHSM para gestionar claves privadas que protegen datos altamente confidenciales.
2. **Cifrado de Datos**: AWS CloudHSM se utiliza para cifrar y descifrar datos en tránsito y en reposo, asegurando que los datos estén protegidos en todo momento.
3. **Procesamiento SSL/TLS**: Descarga el procesamiento de SSL/TLS para servidores web, reduciendo la carga computacional y mejorando la seguridad de las conexiones HTTPS.
4. **Gestión de Claves de CA**: Protege las claves privadas de una autoridad certificadora (CA) y firma pedidos de certificados para actuar de manera segura como CA.
5. **Cifrado Transparente de Datos (TDE)**: Utiliza AWS CloudHSM para almacenar la clave maestra de cifrado de TDE para bases de datos de Oracle.

## Cómo se Usa

1. **Configuración Inicial**: Crea una cuenta de AWS y accede a la consola de AWS CloudHSM.
2. **Creación de Clústeres**: Configura clústeres de HSM en modo FIPS o no FIPS según tus necesidades de seguridad.
3. **Generación y Gestión de Claves**: Utiliza las herramientas de línea de comandos de CloudHSM para crear usuarios, generar claves y proteger datos.
4. **Integración con Aplicaciones**: Integra AWS CloudHSM en tus aplicaciones utilizando los SDKs proporcionados por AWS.

## Para Qué Sirve

AWS CloudHSM sirve para proporcionar un entorno seguro y controlado para realizar operaciones criptográficas y gestionar claves criptográficas. Ofrece alta disponibilidad, baja latencia y una raíz de confianza segura que automatiza la administración de los HSM.

## Qué Soluciona

AWS CloudHSM soluciona varios problemas relacionados con la seguridad de datos:

1. **Seguridad de Claves**: Proporciona almacenamiento seguro para claves criptográficas, protegiéndolas de accesos no autorizados.
2. **Cumplimiento Normativo**: Ayuda a las empresas a cumplir con regulaciones de seguridad como FIPS 140-2 y PCI DSS.
3. **Rendimiento**: Mejora el rendimiento de aplicaciones que requieren operaciones criptográficas intensivas, como el procesamiento de SSL/TLS.

## AWS CloudHSM
AWS CloudHSM es un servicio que proporciona módulos de seguridad de hardware (HSM) de un solo inquilino, validados por FIPS 140-2 Nivel 32. Estos HSMs están bajo tu control en tu Amazon Virtual Private Cloud (VPC). Puedes generar y usar claves en tu HSM utilizando herramientas de línea de comandos de CloudHSM o SDKs compatibles con estándares como C, Java y OpenSSL2.

## AWS KMS
AWS KMS es un servicio de gestión de claves que facilita la creación, gestión y uso de claves criptográficas. AWS KMS está integrado de manera nativa con la mayoría de los servicios de AWS y es generalmente más fácil de usar y más económico de operar2.

## Integración de AWS CloudHSM con AWS KMS
- La integración se realiza mediante la creación de un custom key store en AWS KMS que está respaldado por un clúster de AWS CloudHSM.

- Creación del Custom Key Store: Cuando creas una clave KMS en un custom key store, AWS KMS genera y almacena el material de la clave en un clúster de AWS CloudHSM que tú posees y gestionas.
- Operaciones Criptográficas: Las operaciones criptográficas se realizan en los HSMs del clúster de CloudHSM.
 - Esto proporciona un control adicional sobre el material de la clave y permite cumplir con requisitos de seguridad específicos.
- Gestión de Claves: Puedes gestionar las claves KMS en el custom key store de la misma manera que gestionas cualquier clave KMS, utilizando la consola y las API de AWS KMS. Esto incluye la generación de claves de datos, el cifrado de datos y el uso de las claves con servicios de AWS que soportan claves gestionadas por el cliente.
- Control y Auditoría: Tienes control total sobre el clúster de CloudHSM, incluyendo la creación y eliminación de HSMs y la gestión de respaldos1. Además, puedes auditar el uso de tus claves de manera independiente de AWS KMS o AWS CloudTrail.
- Esta integración te permite aprovechar la conveniencia y la amplia integración de AWS KMS, mientras mantienes el control sobre los HSMs que almacenan el material de las claves.


| Función | AWS KMS | AWS CloudHSM |
|----------|----------|----------|
| Alquiler   | multiinquilino   | un unico inquilino   |
| Estandard    | FIPS 140-2 Level 2   | FIPS 140-2 Level 3   |
| Claves maestras  | CMK Propia de aws  | CMK gestionada por el cliente   |
|			| CMK administrada por AWS		|			|
|			| CMK administrada por el cliente		|			|
| Tipos de claves    | Simétrica  | Simétrica   |
|			|	Asimétrica		|	Asimétrica		|
|			|	Firma digital		|	Firma digital y hashing		|
| Accesibilidad de clave    | Accesible en varias regiones de AWS   | Desplegada y gestionada en un VPC   |
|			| No puede acceder a la claves fuera de la región en la que se crea	| Puede compartirse en VPC's(VPC Peering)			|
| Aceleración criptográfica    | N/A   |  aceleración SSL/TLS  |
|			|			|	Aceleración Oracle TDE		|
| Acceso y autenticación    | AWS IAM   | Se crean usuarios y gestionan los permisos   |
| Alta disponibilidad    | Servicio gestionado de AWS   | Añade varios HSM en diferentes AZ   |
| Capacidad de auditoría    | CloudTrail   | CloudTrail   |
|			|	CloudWatch		|	CloudWatch		|
|			|			|	Soporte MFA		|
| Nivel gratuito    | sí  | no   |

 # AWS Systems Manager Parameter Store
Propósito: Proporciona almacenamiento seguro y jerárquico para datos de configuración y secretos1. Es ideal para almacenar configuraciones de aplicaciones, credenciales y otros datos sensibles que necesitan ser accedidos de manera dinámica.

Características:

- Almacenamiento de Configuración: Almacena datos como contraseñas, cadenas de conexión a bases de datos, IDs de AMI y claves de licencia1.
- Control de Acceso: Utiliza políticas de IAM para controlar el acceso a los parámetros1.
- Versionado y Auditoría: Permite el versionado de parámetros y la auditoría de accesos1.
- Integración: Se integra con otros servicios de AWS, como AWS Lambda y Amazon EC
- SDK serveless escalable duradero y sencillo para este propósito.
- Notificaciones con Amazon EventBridge
- Integración con CloudFormation
- El alamce de parámetros cifra y descifra con KMS
- Se puede acceder a los parámetros del almacen de parámetros mediente  funciones Lambda.
- Los parametros pueden tener un ttl

# Parámetros Estándar y Avanzados en AWS Systems Manager Parameter Store

## Parámetro Estándar

**Parámetro Estándar**: Es el tipo de parámetro predeterminado en AWS Systems Manager Parameter Store. Los parámetros estándar son adecuados para la mayoría de las necesidades de configuración y almacenamiento de secretos.

### Características

1. **Tamaño Máximo**: Hasta 4 KB por parámetro.
2. **Costo**: No tienen costo adicional.
3. **Políticas de Parámetros**: No admiten políticas de parámetros.
4. **Cifrado**: Utilizan AWS Key Management Service (KMS) para cifrar y descifrar valores de parámetros SecureString.

## Parámetro Avanzado

**Parámetro Avanzado**: Es un tipo de parámetro que ofrece capacidades adicionales y es adecuado para necesidades más complejas de configuración y almacenamiento de secretos.

### Características

1. **Tamaño Máximo**: Hasta 8 KB por parámetro.
2. **Costo**: Tienen un costo adicional.
3. **Políticas de Parámetros**: Admiten políticas de parámetros, lo que permite definir reglas como la expiración automática y la rotación de valores.
4. **Cifrado**: Utilizan una forma de cifrado diferente y más avanzada que los parámetros estándar.

## Analogía

Piensa en los parámetros estándar como una libreta de notas básica donde puedes escribir información importante. Los parámetros avanzados son como una libreta de notas con características adicionales, como más espacio para escribir, la capacidad de establecer recordatorios y la opción de cifrar las notas de manera más segura.

## Casos de Uso

1. **Parámetros Estándar**:
   - Almacenar configuraciones simples como nombres de bases de datos y URLs.
   - Guardar claves API y otros datos de configuración que no superen los 4 KB.

2. **Parámetros Avanzados**:
   - Almacenar configuraciones y secretos que requieren más espacio, hasta 8 KB.
   - Utilizar políticas de parámetros para gestionar la rotación y expiración de secretos.
   - Almacenar datos que requieren un nivel de cifrado más avanzado.

## Cómo se Usa

1. **Creación de Parámetros**: Puedes crear parámetros estándar y avanzados en la consola de AWS Systems Manager, la AWS CLI, los SDKs de AWS, o AWS CloudFormation.
2. **Cambio de Nivel**: Puedes cambiar un parámetro estándar a un parámetro avanzado en cualquier momento, pero no puedes revertir un parámetro avanzado a un parámetro estándar.

## Para Qué Sirve

Los parámetros estándar y avanzados en AWS Systems Manager Parameter Store sirven para proporcionar un almacenamiento seguro y centralizado para datos de configuración y secretos. Esto mejora la seguridad al separar los datos de configuración del código y facilita la gestión de estos datos en entornos de desarrollo y producción.

## Qué Soluciona

1. **Seguridad**: Proporciona almacenamiento seguro para datos sensibles, protegiéndolos de accesos no autorizados.
2. **Centralización**: Facilita la gestión de configuraciones y secretos desde un único lugar, mejorando la eficiencia y reduciendo errores.
3. **Automatización**: Permite la automatización de tareas de administración y configuración, mejorando la productividad.

## Secrets Manager.

- Servicio que administra, recupera y rota credenciales de base de datos , aplicaciones, tokens y claves de API y otros secretos 
- Servicio que permite almacenar los secretos de forma segura y acceder a ellos de forma dinamica, cuando se necesiten.
- Esto evita que se incluyan credenciales en el código fuente. 
- Rotación de genración de secretos(Lambada)
- Los secretos se cifran mediante KMS.
- Pensado principalmente para la integración con RDS(MySQL, PostgresSQL,Aurora).
- Se usa para usar secretos entre regiones(Réplicas de lectura sincronizadas con el secreto principal).

## Secrets manager integración con cloudFormation

- Facilita la creación y gestión de secretos dentro de las plantillas.
- Esto se hace en la plantilla con el recurso AWS::SecretsManager::Secret en tu plantilla de CloudFormation
- Para habilitar la rotación automática de secretos, puedes usar el recurso AWS::SecretsManager::RotationSchedule
- utiliza dentro de la po.itca  el recuros ManageMasterUserPassword:true, para que la bd creee y gestione la clave y usuario
- Usualmente se integra con RDS o aurora
- Permite usar referencias dinamicas.
- Las referencias dinámicas en AWS CloudFormation permiten acceder a credenciales o secretos que ya están almacenados en AWS Secrets Manager. No necesitas definir estos secretos directamente en tu plantilla de CloudFormation; en su lugar, puedes referenciarlos dinámicamente.

-¿Cómo Funciona?
    - Almacenamiento de Secretos: Primero, almacenas tus credenciales o secretos en AWS Secrets Manager.
    - Referencia en CloudFormation: Luego, en tu plantilla de CloudFormation, utilizas la sintaxis de referencia dinámica para acceder a esos secretos.


| **Característica**                      | **AWS Systems Manager Parameter Store** | **AWS Secrets Manager**                |
|-----------------------------------------|-----------------------------------------|----------------------------------------|
| **Propósito Principal**                 | Almacenamiento y gestión de parámetros de configuración y secretos. | Gestión, recuperación y rotación de secretos. |
| **Tipos de Datos**                      | Texto plano, datos cifrados.             | Credenciales de bases de datos, claves de API, tokens OAuth, etc. |
| **Rotación Automática**                 | No soporta rotación automática.(se debe usar eventos cloud watch y lambda)          | Soporta rotación automática de secretos. |
| **Integración con Otros Servicios**     | Integrado con otros servicios de AWS como EC2, Lambda, etc. | Integrado con servicios como RDS, Redshift, DocumentDB, etc. |
| **Control de Acceso**                   | Control granular mediante IAM.           | Control granular mediante IAM.         |
| **Costos**                              | Sin costo adicional por uso básico.      | Costos basados en número de secretos y llamadas API. |
| **Auditoría y Cumplimiento**            | Permite auditoría y control de acceso.   | Cumple con estándares de seguridad y auditoría. |
| **Casos de Uso Comunes**                | Almacenamiento de configuraciones, AMI IDs, cadenas de conexión. | Gestión de credenciales, rotación de claves de API, almacenamiento seguro de secretos. |
| **Referencias Dinámicas**               | Soporta referencias dinámicas.           | Soporta referencias dinámicas.         |
| **Escalabilidad**                       | Escalable y sin necesidad de gestionar servidores. | Escalable y sin necesidad de gestionar servidores. |
|Cifrado |El cifrado KMS es opcional |El cifrado KMS  es obligatorio|
|Precion|Economico |Mas costoso|

## CloudWatch Logs -cifrado

- Puedes cifrar logs de cludWatch con claves KMS
- El cifrado se activa a nivel de grupo de logs, asociado un CMK a un grupo de logs, ya sea cuando creas el grupo de logs o después de que exista.
- no se puede asociar una cmk a un grupo de logs utilizando la consola de cloudWatch
- Se debe utilizar la API de logs de cludWatch:
    - associate-kms-key: si el grupo de logs ya existe.
    - create-log-group: si el grupo de logs aún no existe.

## Seguridad CodeBuild

- Para acceder a los recursos de la VPC, asegurese d eespecifiar una configuración de VPC para tu CodeBuild
- Secretos en codeBuild
    - No almacenarlos como texto plano en variables de entorno.
    - En cambio las varibles de entorno se puede hacer referencia a los parámetros de Paramter Store.
    - Las varibles tambien podrian hacer refernica a los secretos de secrets manager.

## AWS Nitro Enclaves.

- Siempre que se hable de procesamiento de datos sensibles, pensar en nitro enclave.
- Procesa datos altamente sensibles en un entorno informático aislado.
- Son maquinas virtuales totalmente aisladas reforzadas y alamten regisrindas
    - No es un contenedor, ni almacenamiento persistenten, acceso interactivo , ni red externa.
- Ayuda a reduri la superficie de ataque de la aplicacione de procesamiento de datos sennsibles.
    - Declaración criptográfica: sólo el código autorizado puede ejecutarse en tu Enclve
    -  sólo los enclaves pueden acceder a datos sensibles (integración con KMS)
- Casos de uso: protección de claves privadas, procesamiento de tarjetas de crédito, cálculo seguro entre múltiples partes...