# aws CICD

Hacer push del código y desplegarlo en producción CICD.

- Integración Continua (CI): Es el proceso de automatizar la integración del código de múltiples desarrolladores en un repositorio compartido. Cada cambio se verifica mediante la construcción y pruebas automáticas. 

    - Los desarrolladores hacen push a un repositorio(GitHub, CodeCommit, Bitbucket)

    - Luego se envia a un servidor de test/construcción donde se comprueba el código en cuando se envía(CodeBuild, Jenkins)

    - Luego el desarrollador recibe información sobre los test y comprobaciones que se han superado o fallado

    - Encuentra errores pronto y corregirlos

    - Entrega rapida y se va probando el código

    - Se despliega a menudo.

- Entrega Continua (CD): Es el proceso de automatizar la entrega de cambios de código a un entorno de producción. Incluye pruebas adicionales y aprobaciones manuales antes del despliegue. 

    - Garantiza que el software se puede liberar de forma fiable siempre que sea necesario

    - primero se hace integración conitunua y luego se va a la entrega y depsliegue esto se hace en un servidor(servidor de aplicaciones)

    - Esto garantiza que los despliegues sean frecuentes y constantes.
 
    - Eso suele significar un despliegue automatizado por ejemplo(CodeDeploy, Jenkins CD, Spinnaker)


- Despliegue Continuo: Similar a la entrega continua, pero sin necesidad de aprobaciones manuales. Los cambios se despliegan automáticamente en producción.

- AWS CodeCommit: Un servicio de control de versiones que permite almacenar y gestionar el código fuente en repositorios Git seguros.

AWS CodePipeline: Orquesta el flujo de trabajo de CI/CD, integrando servicios como CodeCommit, CodeBuild y CodeDeploy. Esto hasta su despliegue ejemplo Elastic Beanstalk

AWS CodeBuild: Compila el código fuente, ejecuta pruebas y produce artefactos listos para el despliegue. 

AWS CodeDeploy: Automatiza el despliegue de aplicaciones en varios servicios de AWS, como EC2, Lambda y ECS.

AWS CodeStar: Gestionar las actividades de desarrollo de software en un solo lugar.

AWS CodeArtifact: Almacena y publicar y compartir paquetes de software.

AWS CodeGuru: Revisiones de código automatizadas mediante Machine Learning.

Acá se trata sobre la automatización del despliegue y se agrega una mayor seguridad

## Stack Tecnologico CICD


    - Almacenamiento de código (Github, CodeCommint, BitBucket)

    - Construcción y testo(AWS Codebuild, Jenkins CL)

    - Despiegue(Code Deploy)

    - Ahora donde se despliega: entre el despliegue y el aprovisionamiento(AWS Beanstalk) se usa ec2, o lambda o ecs.

    - Y para orquestar este o todo este proceso se usara AWS CodePipeline.


## Code Commit

Es para tener un control de versiones.

Se usa un repositorio GIT, el código es visible  y auditable.

AWS CodeCommit, usa repos privados y sin límite de tamaño, se le puede agregar seguridad y se puede integrar con otros servicios.

- Seguridad: 
    - Las interaciiones se realizan mediante git,

    - La autenticación se hace mediante SSH claves, HTTPs

    - Autorización : Políticas IAM para gestionar los permisos de usuarios/roles a los repositorios.

    - Cifrado: Los repositorios se cifran automáticamente en reposo utilizando KMS, o en vuelo usando ssl o https

    - Acceso entre cuentas: Usar roles IAM o aws sts para proporcionar un token de acceso temporal.

        - La API AssumeRole de AWS STS (Security Token Service) permite obtener credenciales de seguridad temporales que puedes usar para acceder a recursos de AWS
## AWS CodePipeline  

- Es un flujo de trabajo visual para orquestar tu CICD

    - Fuentes: Repositorio de código (CodeCommit, GitHub, Bitbucket). 
    - Construcción: Compilación y empaquetado del código (CodeBuild). 
    - Testing: Pruebas unitarias, de integración y de seguridad. 
    - Implementación: Despliegue en entornos de prueba y producción (CodeDeploy).


- Fuentes: Codecommit, ECR, S3, Bitbucket, Github
- Construcción del pipelilne: Codebuild, jenkins, cludbees
- Testing: CodeBuild, AWS DEvice farm, herramiento de terceros.
- Implementación: usa codedeploy, elastick beans stalk cloudformation.
- El servicio code pipleine Consta de diferentes etapas:
    - Pueden tener acciones secuenciales o paralelas.

    - Ejemplo: Construcción -> Test -> Deploy -> Test de carga  ->

    - Si el test por ejemplo falla no se hara el deploy.

    - Cada etapa tiene una aprobación manual: En el contexto de un pipeline de CI/CD es un paso en el que se requiere la intervención humana para revisar y aprobar los cambios antes de que se desplieguen en el entorno de producción.  

### Artefactos

Cada estapa del pipeline crea un artefacto, y los almacena en bucket S3 y se pasa a la siguiente etapa.
- Cada artefacto de salida es el entrante de la siguente etapa

### Solución de problemas.

- Se debe usar cludwatch events(AWS EventBridge), para crear evento en pipeline fallidos o etapasa canceladas.

    - Si el codepipeline falla una etapa, el pipeline se detiene y se puede obtener información en la consola.

    - Si el pipeline no puede realizar una acción, asegúrate de que el "rol de servicio IAM" adjunto tiene suficientes permisos IAM.

    - AWS cloudTrail puede utilizarse para auditar las llamadas a la API de AWS.

    - A un pipeline se le conoce como canalización.

- En AWS CodePipeline, un grupo de acción es un conjunto de acciones que se ejecutan en una etapa específica de la canalización. Las acciones dentro de un grupo pueden ejecutarse en serie (una después de otra) o en paralelo (al mismo tiempo).

- En CodePipeline se puede iniciar un pipeline:

    - Eventos : AWS CodePipeline puede iniciar una canalización en respuesta a eventos específicos. Estos eventos pueden ser configurados utilizando Amazon CloudWatch Events o Amazon EventBridge. Por ejemplo, puedes configurar un evento para que se dispare cuando se realiza un commit en un repositorio de código fuente, como AWS CodeCommit
        - Ideal para integraciones con otros servicios de AWS y para automatizar flujos de trabajo basados en eventos específicos, como la finalización de una compilación o la creación de una nueva versión de una aplicación.

    - Webhooks: Los webhooks permiten que servicios externos, como GitHub(sirve con eventos generalmente), notifiquen a CodePipeline cuando ocurre un evento, como un push a un repositorio. Cuando se configura un webhook devolución http, CodePipeline puede iniciar una canalización inmediatamente después de recibir la notificación del evento. Esto es útil para integraciones con sistemas de control de versiones externos y para asegurar que las canalizaciones se ejecuten en tiempo real.
        - erfecto para integraciones con repositorios de código externos como GitHub, asegurando que las canalizaciones se ejecuten inmediatamente después de un cambio en el código.


    - Polling: El polling es un método en el que CodePipeline verifica periódicamente si hay cambios en la fuente de código. Si se detecta un cambio, se inicia la ejecución de la canalización. Este método es menos eficiente que los eventos y los webhooks, ya que implica consultas regulares a la fuente de código, pero puede ser útil en situaciones donde los eventos o webhooks no están disponibles.

        - Útil como método de respaldo cuando no se pueden utilizar eventos o webhooks, aunque es menos eficiente.

### Propietarion en Codepipeline 

- AWS: para servicios de AWS.
- 3ra parte: Github o alexa skills
- Personalizado: Jenkins

### Tipos de accion:
Las acciones cuyo propietario es AWS son proporcionadas y gestionadas directamente por los servicios de AWS.
- Fuente: S3, ECR, GitHub
- Build/Construir: CodeBuild, Jenkins
- Test: CodeBuild, Device Farm, Jenkins
- Aprobación: Manual
- Invocar: Lambda
- Deploy : S3, CloudFormation, CodeDeploy, ElasticBeanstalk, OpsWorks, ECS, Service, Catalog


Se debe destacar que la aprobación manual el propietarios es aws y la aprobación es manual, y se puede desencadenar un trigger a un tema SNS a su vez se envía un correo a un usuario, el usuario debe tener IAM y necesita dos permisos en ele action: "codepipeline:GetPipeline\*" y "codepipeline:PutApprovalResult\*" 

## AWS CodeBuild

- Nos permite tomar el código de una fuente: CodeCommit,S3, Github
- usa Instrucciones de compilación: mediante un yml  buildspec.ymo o insertando en la consola.
- Los logs de salida se almacenan en s3 o cloud watch logs
- Utiliza métricas de cloudwatch para supervisar  las estádisticas de compilación.
- Utiliza cloudwatch Events para detectar compilaciones fallidas y activar notificadiones.
- Utiliza las Alarmas de cloudWatch para notificar si se neceista umbrales de fallos
- Los proyectos de construcción pueden definirse dentor de codepipeline o codebuild.

### Soporta de entornos

- Java
- Ruby
- Python
- Go
- Node.js
- Android
- Net Core
- PHP
- Docker

### Como  funciona.

    - En el repo o fuente esta el codigo fuente + el archivo buildspec.yml
        -  El archivo builspec.yml debe estar en la raiz del código. y se compone de las siguientes partes:
        -  env: define variables de entorno
        -  parameter-store: varaibles almacenada en almacén de parametros ssm(El almacén de parámetros de AWS Systems Manager (SSM) es un servicio que permite almacenar y gestionar de forma segura datos de configuración y secretos. )
        -  secrets-manager: variables almacenada en en aws secrets manager.
        -  fases - especifica los comandos a ejecutar 
            - install: instala dependencias que puedas necesitar para la compilación
            - pre_build: comando finales para ejecutar antes de construir
            - Build - comandos de construcción actual
            -  post_build - toques finales (por ejemplo salida zip )
        -  artefactos: que subir a s3 (cifrado con kms)
        -  caché - archivos que almacenar en caché (normalmente dependencias) en s3 para acelerar la construcción en el futuro.
    - CodeBuild: usa el código en donde se ejecuta la construcción, esto usa docker y una imagen.
        -  usa docker para el preempaquetado
        -  usa bucket s3 como cach opcional(almacen y recupera piezas reutilizables)
        -  almacena los logs en s3, o cloudwatch logs
        -  finalmente esto da un artefacto que se almacenara en un bucket S3.  
### Construcción local.

Para solucionar problemas profundos más alla de los logs, se debe ejecutar CodeBuild localmente, se debe usar docker y usar el agente codebuild

### CodeBuild - Dentro de VPC

Por defecto, los contenedores CodeBuild se lanzan fuera de la VPC.
    - No pueden acceder a los recursos de una VPC.
    - se puede especificar una configuración de una vpc
        - VPC ID
        - ID de subred
        - ID de grupos de seguridad
    - Entonces la compilación podrá acceer a los recursos de tu VPC(RDS, ElasticCache, EC2)
    - Casos de uso: Test de integración, consulta de datos, balanceadores de carga.

### Integración con CludFormation

- CloudFormation se utiliza para desplegar infraestructura complejas mediante una API. Hay dos llamadas importantes en cloudformation
    - CREATE_UPDATE: Crea o actualiza un stack existente , en cualquier ambiente
    - DELETE_ONLY: Elimina un stack existente.

## AWS CodeDeploy

- Imagina que la aplicación se dese desplegar de forma automática en muchas instancias EC2

- Imagina que muchas instancias tiene la v1 y se desean pasar a la versión 2.

- Existen varias formas de gestionar los despliegues utilizando herramientas de código abierto.

- Pero para esto existe CodeDeploy.

- Pasos para que funcione code deploy
    - Si se va a desplegar en instancias ec2, cada una debe tener el agente Codedeploy(el cual constantemente hace pulling al código fuente).
    - El agente está continuamente sondeando a AWS CodeDeploy .
    - La aplicaicón usando appspec.yml se extrae de github o el recpo 
    - Las instancias EC2 ejecutarán las instrucciones de despliegue en appspec.yml
    - El Agente codeDeploy informará del éxito/fracaso del despliegue.

### Componentes principales.

- Aplicación: Un nombre unico funciona como contenedor(lo que vamos a desplegar)
- Plataforma informática: ec2 u onpremise, lambda, aws ecs
- Configuración de despliegue: Conjunto de reglas de despliegue
    - EC2/OnPremise: especifica el número mínimo de instancias sanas para el despliegue:
    - AWS Lambda o ECS: Especifica cómo se enruta el tráfico a tus versiones actualizadas.
- Grupo de despliegue: Grupo de instancias ec2 etiquetadas
- Tipo de despliegue: Metodo para desplegar la aplicación 
    - In situ: método de implementación que actualiza la aplicación en una flota de servidores existente sin reemplazar los componentes de la infraestructura.(Se detiene todo y se actualiza)
    - Blue/gree, solo ec2, lambdam ecs: estrategia de implementación que crea dos entornos idénticos, uno para la versión actual de una aplicación y otro para la nueva
- Perfil de instancia IAM: dar permiso a ec2 para acceder a s3 o github
- Revisión de la aplicación: código de la aplicación + archivo yml
- Rol de servicio: un rol IAM  para que codeDeploy realice opeaciones en instancias EC2, ASG, ELB
- Revisión de destino: la revisión más reciente que quieres desplegar en un grupo de despliegue.
### appspec.yml

- Files: Cómo crear y copiar desde s3/github al sistema de archivos
    - source(fuente)
    - destination(Destino)
- hooks: Conjunto de instrucciones a realiza para desplegar la nueva versión(estos pueden tener time out), el orden es:
    - ApplicationStop
    - DownloadBundle
    - BeforeInstall
    - Install
    - AfterInstall
    - ApplicationStart
    - ValidateService

### Configuración del despliegue.
- Configuraciones:
    - Uno a la vez: Una instancia EC2 a la vez, si falla una instancia se detiene el despliegue.
    - Medio a la vez: 50%
    - Todos a la vez: Rápido pero sin host "sano"=tiempo de inactividad. Es bueno para desarrollo.
    - Personalizada: host sanom ejemplo mínimo 75%
- Fallos:
    - Las instancias EC2 permanecen en estado "Fallido"
    - Los nuevos despliegues se desplegarán primero en instancias fallidas.
    - Para revertir, se vuelve a desplegar el despliegue anterior o actio la reversión automatica de fallos.
- Grupos de despliegue:
    - Un consjunto de instancias EC2 etiquetadas.
    - Directamente a un ASG.
    - Mezcla de ASG/ Etiquetas para que puedas construir segmentos de despliegue.
    - Personalización en scripts con variables de entorno DEPLOYMENT_GROUP_NAME
- Despiegue en situ mitad a mitad. la mitada versión 1 y la versión 2 la otra mitad
- Blue/Green un ASG escala mas instancias y el load balacer apunta a la versión antigua.

### CodeArtifact

- Los paquetes de software dependen unos de otros para construirse, a esto se le llamada dependencias de código.
- Almacenar y recuperar estas dependencias se denomina **Gestión de artefactos**
- Tradicionalmente se debe configurar el propio sistema de gestión de artefactos.
- CodeArtifact es una gestión de artefactos segura, escalable y rentable para el desarrollo de software.
- Funciona con herrameintas comunes de gestión de dependencias como Maven, Gradlle, nmp, arn, twine, pipo y NuGet.
- Los desarrolladores y codeBuild pueden recuperar las dependencias directamente desde CodeArtifact.
- Todos los artefactos viven en un vpc, o pueden vivir fuera de amazon.
- Aws code artifact tiene un dominio en una vpc estos dominios tienen varios repositorios.
- A su vez estos repositorios se conectan por un proxy a los repositorios púuublicos de artefactos(ejemplo npm, pip)
- Estas dependcias quedan almacendas en la cache de codeARtifact
    - npm java
    - pip en python
    - Nuget .Net
    - Maven Java
- Se puden impulsar los propios artefactos que pueden enviar a code artifact para no usar 
- Codebuild acude a codeartifact

### CodeArtifact Integración con eventBridge

- ¿Como los cambios como codeArtifact, Pueden desecandenar acciones en aws?

- Estos eventos en code artifact pueden ser:
    - Cuando se crea un paquete
    - Cuando se elimina un paqute
    - Cuando modifica una versión del paquete.
- Las anteriores acciones crean eventos y se registran en un repositorio de eventos, llamado eventBridge, se pueden invocar varios servicios lambda, stepfuncions, sns, sqs, codePipeline(CodeCommit, Codebuild, CodeDeploy).

- CodeArtifact, tiene una politica de recursos.
    - Puede utilizarse para autorizar a otra cuenta a acceer a CodeArtifact.
    - Una entidad de seguridad determinada puede leer todos los paquetes de un repositorio o ninguno de ellos.

### CodeArtifact - Repositorios Upstream

- Pueden haber repositorios anidados los upstream son los que estan más arriba

- En AWS CodeArtifact, un repositorio upstream es un repositorio que se configura como fuente de - ---paquetes para otro repositorio, conocido como repositorio downstream.

- Un repositorio upstream permite que un repositorio downstream acceda a los paquetes almacenados en él. 

- Permite a un cliente gestor de paquetes acceder alos paquetes contenidos en más  de un repositorio utilizando un único endpoint.

- Pueden haber hasta 10 repositorios ascendentes.

- Solo una conexión externa

### Para que una conexión externa.

Una conexión externa en una conexión entre codeARtifact y un repo externo

- Un repo tiene como máximo una conexión externa.

- El repo upstream almacenara en cache los paqutes en vez de cada repo downstream

### Retención de paquetes.

Si una versión de paquete solicitada se encuentra en un repositorio upstream, se conserva una referencia a ella y siempre está disponible en el repositorio downstream.

La versión del paquete conservada no se ve afectada por cambios en el repositoro  Upstream(borrado, actualización del paquete)

Los repositorios intermendios no conservan el paquete. solo lo tienen el downstream(bajo) y el upstream que se conecta al repo externo, los intermedios no.

### Dominios de codeArtifact

- Almacenamiento deduplicados - el activo sólo debe almacenarse una vez en un domino aunque esté disponible en muchos repositorios.

- Copia rápida: solo se actualiza el registro de metadasto cuando se extraen paquete de un repositorio Upstream codeartifact a un repo dowstream

- Compartir fácilmente entre repositorios y equipos: todos los archivos y metadatos se cifran con una única clave de aws kms.

- Aplicar políticas en múltiples repositorios: El administrador del dominio puede aplicar políticas en todo el dominio, como por ejemplo: 
    - Restringir qué cuentas tiene acceso a los repositorios del dominio.
    - Quién puede configurar conexiones a repositorio públicos para utilizarlos como fuentes de paquetes.

- 