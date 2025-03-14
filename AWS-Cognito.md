## ¿Que es AWX Cognito?

- Servicio de autenticación, autorización y gestión de identidades para aplicaciones web y móviles.
- Permite fácilmente a los desarrolladores agregar fácilmente registro, inicio de sesión y control de acceso a usuarios en las aplicaciones.

## Componentes principales

- User Pools (CUP):
    - Permite crear una base de datos de usuarios sin servidor para tus aplicaciones web y móviles
    - Es como una lista de invitados a una fiesta en donde solo los registrados pueden ingresar.
    - Inicio de sesión sencillo.
    - Verificación de email y núm telefono
    - Uso de MFA
    - Identidades federadas: usuarios de facebook , googles , SAM
    - Ayuda a bloquear usuarios si tiene claves comprometidas 
    - El inico de sesión devuelve un token web json jwt
    - Directorios de usuarios que ayudan a gestionar el registro y la autenticación de usuarios.
    - Proporcionan funcionalidades como inicio de sesión y control de acceso de usuarios de aplicaciones.
    - Autenticación Multifactor.
    - Es una funcionalidad de inició de sesión para usuarios de aplicaciones.
    - Integración API Gateway y ALB.
    -
    -
- Identity Pools

    - Otorga acceso a usuarios autenticados y anónimos a los recursos de AWS
    - Usa roles IAM para controlar el acceso a los recursos de AWS.
    - Identidad federada de cognito
    - Se puede integra con cognito USRE POOLS COOMO PROVEEDOR DE IDENTIDADES.
 - Cognito vs IAM
    - Cognito admite cientos de usuarios.
    - Usuarios móviles
    - Autenticación SAML(xml para autenticaciones.)

## Cognito User Pools - Triggers de Lambda.

- Estos triggers permite personalizar y extender la funcionalidad de los flujos de trabajo de autenticación.

    - Sirve para realizar validaciones personalizadas
    - Migrar usuarios desde un directorio externo a Cognito User Pools
    - Modifica mensajes de verificación
    - Se puede invocar funciones sincornicas sobre estos activadores:
        - Eventos de autenticación
        -  sign-up / Inscripción
        -  Mensajes
        -  Creación de Token
- Interfaz de usuario de autenticación alojada

    - Cognito proporciona una interfaz de usuario de autenticación alojada que puedes añadir a tu aplicación. 
    - Utilizando la IU alojada tienes una base para la integración con inico de sesión sociales, OIDC o SAML.
    - Se puede personalizar mediante un logotipo y un CSS
    - Se puede crear un domino presonalizado debe crearce en us-east-l

- Autenticación Adaptativa
    - Bloquea los inicios de sesión o exige MFA si el inicio de sesión parece sospechoso.  
    - Cognito examina cada intento de inicio de sesión y genera  una puntuación de riesgo(bajo, medio, alto) según la probabilidad de que la petición de inicio de sesión proceda de un atacante malintencionado.
    - Solo se slicita a los usuario una segunda MFA cuando se detecta un riesgo.
    - Comprueba si hay credenciales comprometidas, protección contra la toma de control de cuentas y verificación por teléfono y e-mail.
    - Integración con logs de CloudWatch(Intentos de inicio de sesión, puntuación de riesgo, desafíos fallidos)
- Descodificación de un token de identificación JWT
    -  CUP emite token JWT(Codificados en base64)
        - Header / cabecera:
        - Payload / carga útil:
        -  Signature / firma :

    - La firma debe verificarse para garantizar que se puede confiar en el JWT
    - Las bibliotecas puede ayudar a verificar la validez de los JWT emitidos por CUP
    - El payload tiene la información del usuario 
    - A partir del sub UUID, puedes recuperar todos los detalles de los usuarios de Cognito / OIDX
    
- ALB y autenticación de usuarios

La integración de Amazon Cognito con ALB se utiliza para autenticar usuarios de manera segura antes de permitirles acceder a aplicaciones web. Algunos casos de uso incluyen:

    - Autenticación de usuarios: Utilizar Cognito para gestionar el registro e inicio de sesión de usuarios.
    - Autorización de acceso: Controlar el acceso a aplicaciones basadas en roles y permisos definidos en Cognito.
    - Simplificación de la gestión de identidades: Delegar la autenticación y gestión de usuarios a Cognito, reduciendo la carga en la aplicació

## Cognito Identity Pools

Amazon Cognito Identity Pools se utiliza para proporcionar credenciales temporales de AWS a los usuarios de tu aplicación, ya sean autenticados o no autenticados. Algunos casos de uso incluyen:

    - Acceso a recursos de AWS: Permitir que los usuarios accedan a servicios de AWS como S3 y DynamoDB de manera segura.
    - Autenticación de usuarios invitados: Proporcionar acceso limitado a usuarios no autenticados (invitados) y acceso completo a usuarios autenticados.
    - Integración con proveedores de identidad externos: Utilizar proveedores de identidad como Google, Facebook, SAML o tu propio proveedor personalizado
    - Se puede usar el usaurio id para elegir el rol de cada usuario.
    - Las credenciales IAM se obtienen para Cognito Indentity pools a travez de STS(servicio web que permite solicitar credenciales de seguridad temporales con privilegios limitados para usuarios y aplicacioneS) 
    - Los roles deben tener una política de "confianza" de cognito identity pools

- Cognito user pools vs identity pools

CUP + CIP = autenticación + autorización
        - 
        - 
        - 
    -
    -
    -
    -
    -