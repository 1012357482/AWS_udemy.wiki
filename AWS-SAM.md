### AWS SAM

- Marco de código abierto para desarrollar y desplegar aplicaciones sin servidor.
- Toda la configuración es por YAML
- Este YAML SAM genera un archivo CloudFormation 
- Usa solo dos comandos para desplegar en AWS.
- SAM puede utilizar CodeDeploy para desplegar funciones Lambda.
- SAM puede usar codedeploy para desplegar funciones lambda.
- SAM puede ayudar a ejecutar Lambda, API Gateway, Dynamo DB Localmente.
- SAM tiene comandos simplificados a diferencia de Cloud Formation.
- SAM es una extensión de cloudformation para crear, simplificar y acelerar el desarrollo de aplicaciones sin servidor.

### Receta

Es un plantilla

- Transform en la cabecera indica que es la plantilla SAM.
    - Transform :: 'AWS::Serveless-2016-10-31'
- Escribe código (define recursos)ejemplo:
    - AWS::Serveless::Function
    - AWS::Serveless::Api
    - AWS::Serveless::SimpleTable
- Empaquetar y desplegar(Package & Deploy):
    - aws cloudformation package /sam package, hacen los mismo ambos comandos.
    - aws cloudformation deploy / sam deploy
### Imersión

(Plantilla sam + código aplicación) -> tranform(Contruye la app localmente sam build) ->(PlantillaCloudFormation + cod aplicación) ->Empaqueta la aplicación(Paquete sam ó paquete AWS Cloud Formation) -> Comprime o carga -> Bucket S3 -> Despliega la app(depliegue sam o cloudformation, se crea o ejecuta el change set)- > CloudFormation(StackCloudFormation: Lambda, API gateway, Dynamo DB)

### SAM - Depuración CLI

- Construye, testea y depura localmente tus aplicaciones sin servidor definidas meindainte SAM de AWS.
- Proporciona localmente un entorno de ejecución tipo lambda.
- SAM CLI + AWS Toolkits => paso a paso y depura tu código.
- Soporta IDEs:AWS Cloud9, Visual Studio Code, Jetabrains, pycharmel, intellij
- Kits de herammientas de AWS: Complementos IDE que te permiten construir, testear, depurar, desplegar e invocar funciones Lambda construidas con AWS SAM.

### Plantilllas de políticas SAM
- S3ReadPolicy: Da permisos de sólo lectura a objetos en S3.
- SQSPollerPolicy: Permite Sondear una cola SQS.
- DynamoDBCrudPolicy: CRUD=crear leer actualizar eliminar.

### SAM y CodeDeploy

- El Fmrk SAM utiliza de forma nativa CodeDeploy para actualizar las funciones Lambda.
- Función de cambio de tráfico(usa alias para cambiar el uso de versiones de función lambada)
- Funciones Pre y Pos traffic hooks para validar el despliegue(Antes de que comience el desplazamiento de tráfico y después de que termine)
- Reversión fácil y automatizada mediante alarmas cloudWatch
- Un “hook” es una función Lambda que se ejecuta en ciertos puntos del ciclo de vida de una implementación. Estos hooks permiten realizar acciones específicas, como pruebas de validación, antes o después de ciertos eventos en el proceso de implementación.

### Capacidades locales de SAM

Permite a los desarrolladores probar funciones Lambda y endpoints de API Gateway en sus máquinas locales, reduciendo el tiempo de desarrollo y los costos asociados a las pruebas en la nube.

- Permite iniciar localmente un funcion lambda con el comando 
    - sam local start-lambda
    - Inicia un endpoint local que emula AWS Lambda
    - Puede ejecutar pruebas automatizadas contra este endpoint local
- Invocar localmente una función Lambda
    - sam local invoke
    - Util para generar casos de test
    - Si la función realiza API a AWS, asegúrate de que estás utilizando la opción --profile correcta

- Iniciar localmente un endpoint de API Gateway
    - sam local start-api
    - Inicia un servidor HTTP local que aloja todas tus funciones
    - Los cambios en las funciones se recargan autmáticamente.
- Genera eventos de AWS para funciones Lambda 
    - sam local generate-event
    - Genera cargas útiles de muesra para fuentes de eventos
    - S3, API Gateway, SNS, Kinesis, DynamoDB

### Resumen SAM

- SAM se basa en cloudFormation: Es una extensión simplificada de aws cloud formation
    - Se usa la sintaxis simplificada SAM, para definir los recursos sin servidor.
    - 

- SAM requiere las secciones **Transform** y **Resources**
    - Transform indica que efectivamente se usara la plantilla SAM para AWS.
    - Resoruces, acá se definene los recursos de la aplicación, como funciones lambada, etc

- Comandos que se deben conocer
 
    - sam build: obtener dependencias y crear artefactos de despliegue locales.
    - sam package: empaquetar y subir a Amazon S3, generar plantilla CF
    - sam deploy: despliega en CloudFormation
    - sam deploy: despliega en Cloud formation

- Plantilla de política SAM para definir fácilmente la política IAM

- SAM se integra con CodeDeploy para desplegar en alias Lambada.

### Serveless Application Repository (SAR)

Respositorio gestionando para aplicaciones sin servidor, permite a equipos, organizaciones y desarrolladores individuales almacenar y compartir aplicaciones reutilizables. Facilita la creación y despliegue de arquitectura sin servidor de manera eficiente.

- Las aplicaciones se empaquetan utilizando SAM
- Construye y publica aplicaciones que puedan ser reutilizadas por las organizaciones.
    - Se pueden compartir públicamente
    - Puedes compartirse con cuentas específicas de AWS
- Esto evita duplicar el trabajo y pasar directamente a la publicación.
- La configuración y el comportamiento de la aplicación pueden personalizarse mediante variables de entorno

Casos de uso:

    - Compartir aplicaciones: Publicar aplicaciones sin servidor para que otros desarrolladores las utilicen.
    - Despliegue rápido:
    - Reutilización:


-

-

-