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
    -
    -
    -
    -
    -
    -
    -
    -