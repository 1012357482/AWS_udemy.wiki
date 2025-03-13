# AWS CDK

## ¿Qúe es...?

- Es un marco o framework de código abierto para aprovisionar infrastrauctura de aws tambien serverles a diferencia de SAM, mediante lenguajes de programación conocidos como Python, Java, C# y .Net

- CDK facilita la creación de aplicaciones en la nube mediante la utilización de constructos reutilizables y preconfigurados.

- Esto sustituye cloud formation con un lenguaje de programación.

- Utiliza constructs

- Los construct son abstracciones de los servicios de aws los cuales usando la cli cdk permitira crear plantillas de cloud formation para desplegarlas en el servicio de cloudFormation. 

- Su diferencia con Sam, es que sam es enfocado a serveless.


- Se puede desplegar junto la infraestructura y el código de tiempo de ejecución de la aplicación.
    - Ideal para funciones lambda
    - Genial para contenedores Docker en ECS/EKS


## ¿Qué es un constructo? 
- Es un componente que encapsula tolo que CDK necesita para crear el stack final de cloudFormation
- Un constructo en AWS CDK, es el bloque básico de construcción de una aplicación CDK, representa uno o más recursos de AWS y su configuración 
- Los constructos son clases que puedes importar en tus aplicaciones CDK desde la biblioteca de constructos de AWS.
- Cada constructo representa un recurso especifico de AWS.
- Los constructos se categorizan en niveles, ofreciendo diferentes niveles de abstracción.
- Existe algo llamado Biblitoeca de constructs
    - Colección de contructs incluida en AWS CDK que contiene constructs para cada recurso de AWS.
    - Contiene 3 niveles diferentes de constructs disponibles:

    - L1
        - Pueden llamarse recursos CFN que representa todos los recursos directamente disponibles en CloudFormation.
        - Los constructo se generan periódicamente a partir de la especificación de recursos de cloudFormation.
        - Los nombre de los constructs empiezan por Cfn, ejemplo CfnBucket.
        - Se deben definir explicitamente en el código las propiedades de los recursos.
        - Son los constructos más básicos y representan directamante recuros de cloudformation.
        - No tienen una abstracción adicional.
        - Ejemplo CfnBucket representa un recurso AWS::S3::Bucket
        - Requiere más experiencia con cloudFormation.
    - L2
        - Similar a L1, pero con valores por defecto.
        - No se necesita conocer todas las propiedades de los recursos(valores por defecto).
        - Ofrecen una abstracción más alta, proporciona una API intuitiva basa en intenciones.
        - Estos constructos son desarrollados por el equipo CDK y son los más utilizados.
        - Menos código necesario para definir recursos.
    - L3
        - Pueden llamarse patrones, representan múltiples recursos relacionados.
        - Ayuda a completar tareas comunes en AWS.
        - Constructos de nivel superior que combinan múltiples recursos y configuraciones.
        - Proporciona soluciones completas y listas para usar.
        - Integración de múltiples recursos en un solo constructo.
        - Ejemplos:
                - aws-apigateway.LambdaRestApi: representa una API Gateway respaldada por un función lambda.
                - aws-ecs-patterns.ApplicationLoadBalcerFargateService: Representa una arquitectura que incluye un cluster Fargate con application load balancer.
                - Todo esto sirve para encapsular pilas.
- Construct Hub
    - Contiene construct adicionales de AWS, de terceros y de la comunidad CDK de código abierto.

### Comandos importantes que se deben conocer


| Comando | Descripción |
|-----------|-----------|
| npm install -g aws-cdk-lib   | Instala la CLI y las bibliotecas CDK   |
| cdk init app    | Cra un nuevo proyecto CDK a partir de una plantilla especifica    |
| cdk synth    | Sintetiza e imprime la plantilla de CloudFormation    |
| cdk bootstrap    | Despliega el stack del kit de heramiientas CDK    |
| cdk deploy    | Despliega el/los stack(s)    |
| cdk diff    | Ver las diferencias entre el CDK local y el stack desplegado    |
| cdk destroy    | Destruye los stacks    |

### CDK Bootstrapping

- El proceso de aprovisionamiento de recursos para CDK antes de que puedas implementar aplicaciones CDK en un entorno AWS.
- Ayuda a asegurarse de que tu cuenta de AWS tiene ciertos recursos y permisos configurados. Esto es lo que hace el bootstrapping.
- Entorno AWS = cuenta y región
- Se crea el stack de cloudFormation llamado CDKToolkit y contiene:
    - S3 Bucket: para almacenar archivos.
    - Roles IAM para conceder permisos para realizar despliegues.
- Debes ejecutar el siguiente ocmando para cada nuevo entorno:
    - cdk bootstrap aws://<aws_account>/<aws_region>
- De lo contrario obtendrá un error "La política contiene una declaración con uno o más principales no válidos"

### Testing en AWS CDK: 

- Es el proceso de verificar que la infraestructura definida en tu aplicación CDK se comporta como esperas. AWS CDK permite escribir pruebas automatizadas para tu infraestructura utilizando frameworks de prueba populares como Jest para TypeScript y JavaScript, y Pytest para Python.

- Pruebas Unitarias: Verificar que los recursos definidos en tu aplicación CDK tienen las propiedades correctas.

- Pruebas de Integración: Asegurarse de que los recursos interactúan correctamente entre sí.

- Pruebas de Regresión: Detectar cambios no deseados en la infraestructura cuando se realizan modificaciones.

- Hay dos tipos de Test
    - Aserciones de grano fino(comunes): 
        - Testean aspectos específicos de la plantilla de cloudformation. 
        - por ejemplo si un recurso tiene un propiedad con un valor especifico
    - Test de Snapshot:
        - Testea la plantilla CloudFormation sintetizada frente a un plantilla de referncia almacenada previamente.
- Para importar una plantilla
        - Template.fromStack(MyStack): stack construido en CDK.
    -
## Casos de uso CDK.
- Definición de la infraestructura, 
- Automatización, crea scripts para automatizar el aprovisionamiento.
- Integración CI/CD.

