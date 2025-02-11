# API GATEWAY 

- Ayuda a contruir desplegar y gestionar API.

- Permite construir puertas de entrada a las aplicaciónes.

- El API para conectarse con el backend , que puede ser una lambda usa un servidor proxy(solicitudes proxy).

- AWS Lamda + API Gateway(Sin infraestructura)

- versionamiento de de api

- Comptabilidad con protocolo webSocet(abre la conexión y a comunicación a diferencia de rest que se debe esperar la respuesta)

- Gestión de diferentes entornos (Desarrallo, prubas, producción)

- Gestión de la seguridad (autenticación y autorización)

- Creación de claves de API, gestión de limitación de solicitudes.

- Imporatar de swagger / open api para definir api rápidamente

## Integraciones de alto nivel 

- Funciones Lambda
- HTTP
- Servicios de AWS.

## Tipos de enpoints

- Edge-Optimized
    - Las solicitudes se encuentran a trávez de las ubicaciones de CloudFrontEdge(mejora la latencia)
    -  API Gateway sigue viviendo en una sola región 
    - Viven en la red de puntos de presencia (PoP) de CloudFront.
- Regional
    - Para clientes dentro de la misma región
    - Podría combinarse manualmente con CloudFront ()
    - Viven dentro de una región específica de AWS.
- Privada
    - solo se puede acceder desde la vpc utiliza un punto final de vpc de interfaz (ENI)
    -  Viven dentro de una Amazon VPC y solo son accesibles desde allí
    - utilizar politica de recursos para definir acceso
## Seguridad

- Autenticación de usuarios
    - Roles IAM, para aplicaciones internas.
    - Cognito(Identidad para usuarios externos)
    - Autorizador personalizado(Lógica propia)
   
- Seguridad HTTPS de nombre de Dominio
    - Integrado con AWS Certificate Manager.
    - Si se usa un Edge-Optimized, el certificado si o si debe estar en la región us-east-l
    - Si utilizas un endpoint regional, el certificdo debe estar en la región de API gateway
    - Debe configurar un registro cname o alías en route 53

    - CNAME (Canonical Name)
        - Definición: Un registro DNS que redirige las solicitudes de un nombre de dominio a otro nombre de dominio. Concepto: Funciona como un alias que apunta a otro dominio. Casos de Uso: Útil para redirigir subdominios a dominios principales, como www.example.com a example.com. No se puede usar en el vértice de zona (por ejemplo, example.com).

    - Alias
        - Definición: Un registro específico de Route 53 que permite enrutar el tráfico a recursos seleccionados de AWS. Concepto: Similar a un CNAME, pero puede apuntar a la raíz del dominio y no incurre en costos adicionales por consultas a recursos de AWS. Casos de Uso: Ideal para apuntar dominios a recursos de AWS como Elastic Load Balancers, CloudFront, S3, etc. Puede usarse en el vértice de zona.
    - CNAME: Redirige dominios a otros dominios.
    - Alias: Redirige dominios a recursos de AWS.

## Etapas de despliegue. 
    -  Hacer cambios en la API gateway no significa que sean efectivos
    - Se necesita hacer un despliegue para que tengan efecto
    - Es una fuente habitual de confusión.
    - Los cambios se despliegan en "Etapas"
    - Utiliza la nomenclatura que quiera para las etapas(dev, test, prod)
    - Cada etapa tiene sus propios parámetros de configuración.
###  Variables de etapa
Son como variables de entorno para API Gateway

Se utilizan para :

- modificar valore de configuración que cambian a menudo
- Se pueden utilzar en:
    - ARN de función Lambda
    - EndPoint HTTP
    - Plantilla de mapeo de parámetros
Casos de uso:
    - Configurar endpoints HTTP con los que hablan las etapas(dev, test, prod)
    - Pasa parámetros de configuración a AWS Lambda mediante plantilla de mapeo.
    - Las variables de etapa se pasan al objeto "contexto" en AWS Lambda.
    - Formato:${stageVariables.variableName}
### Variables de etapa y alias Lambda de API Gateway
- Se crea una variable de etapa para indicar el alias Lambda correspondiente.
- Nuestra API Gateway invocara automáticamente la función lambda correcta.

API Gateway --------etapa prod ---- lambda(PROD:Alias)------------- % --------- lambada v1
API Gateway --------etapa test ---- lambda(TEST:Alias)------------- % --------- lambada v2
API Gateway --------etapa desv ---- lambda(DEV :Alias)------------- % --------- lambada  $LATEST

### API Gateway Canary

Un despliegue canario es una estrategia de despliegue que permite introducir una nueva versión de tu API a un pequeño porcentaje de usuarios antes de desplegarla completamente a todos los usuarios.

- Casos de Uso
    - Pruebas A/B: Puedes usar despliegues canarios para realizar pruebas A/B, comparando el rendimiento de dos versiones diferentes de tu API.
    - Despliegue Seguro: Minimiza el riesgo de introducir errores en producción al probar primero con un pequeño grupo de usuarios.
    - Monitoreo y Feedback: Permite monitorear el rendimiento y obtener feedback antes de un despliegue completo.

- Cómo Funciona
    Para configurar un despliegue canario en API Gateway, sigues estos pasos:
 
        - Crear una Etapa: Primero, creas una etapa en API Gateway que represente la versión de producción de tu API.
        - Configurar el Despliegue Canario: Agregas configuraciones canarias a la etapa, especificando el porcentaje de tráfico que deseas dirigir a la nueva versión.
        - Monitorear y Ajustar: Monitoreas el rendimiento y ajustas el porcentaje de tráfico según sea necesario hasta que estés listo para un despliegue.

- Un despliegue azul-verde (blue-green) es una estrategia de despliegue que implica tener dos entornos idénticos (azul y verde). Uno de los entornos (por ejemplo, azul) está en producción, mientras que el otro (verde) se utiliza para pruebas. Cuando la nueva versión está lista, se despliega en el entorno verde y, una vez verificada, el tráfico se redirige al entorno verde, convirtiéndolo en el nuevo entorno de producción.

- Un despliegue A/B es una estrategia de despliegue que permite probar dos versiones diferentes de una aplicación o API (versión A y versión B) con diferentes grupos de usuarios al mismo tiempo. Esto te permite comparar el rendimiento y la aceptación de ambas versiones para tomar decisiones informadas sobre cuál versión implementar de manera definitiva.