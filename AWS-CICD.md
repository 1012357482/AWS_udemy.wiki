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

    -

    -

    -