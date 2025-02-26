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
