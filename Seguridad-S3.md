# Seguridad en S3

## 1. Cifrado S3
- **Definición**: El cifrado S3 es el proceso de proteger los datos almacenados en Amazon S3 mediante la conversión de los datos en un formato que solo puede ser descifrado por usuarios autorizados. Amazon S3 ofrece varias opciones de cifrado para proteger tus datos.
- **Métodos**:
  - **Cifrado en el lado del servidor (SSE)**: S3 cifra los datos después de recibirlos y los descifra cuando se recuperan. Hay tres tipos de SSE:
   

  - **Cifrado en el lado del cliente**: Los datos se cifran antes de enviarlos a S3, y el cliente es responsable de la gestión de las claves.
- **Casos de uso**: Cualquier escenario en el que se manejen datos sensibles o regulados, como información financiera o de salud, que requieren cifrado para cumplir con normativas de seguridad.
### Diferencias en el Cifrado en el Lado del Servidor (SSE) en S3

### 1.1. SSE-S3 (Server-Side Encryption with S3 Managed Keys)
- **Características**:
  - **Gestión de Claves**: Las claves de cifrado son gestionadas completamente por Amazon S3.
    + El objeto esta cifrado en el lado del servidor.
    + El tipo de cifrado es AES -256
    + Debe establecerse la cabecera "x-amz-server-side-encryption":"AES256"
  - **Automatización**: Amazon S3 maneja automáticamente el cifrado de los datos cuando se almacenan y el descifrado cuando se recuperan.
  - **Simplicidad**: No se requiere configuración adicional por parte del usuario; es la opción más sencilla de usar.
  - **Costo**: No hay costos adicionales por usar SSE-S3, ya que está incluido en el servicio S3.
- **Casos de uso**: Ideal para escenarios donde la simplicidad es clave y no se necesita un control granular sobre las claves de cifrado.

### 1.2. SSE-KMS (Server-Side Encryption with AWS Key Management Service Managed Keys)
- **Características**:
  - **Gestión de Claves**: Las claves de cifrado son gestionadas por AWS KMS, lo que permite un control más granular.
    + El objeto esta cifrado en el lado del servidor.
    + Ventaja de KMS: Control de usuario + auditoria del uso de las claves mediente CloudTrail
    + Debe establecerse la cabecera "x-amz-server-side-encryption":"aws:kms"
    + Desventajas:
      + Cuando se sube algo se llama a la API KMS, **GenerateDataKey**.
      + Cuando se sube descarga se llama a la API KMS, **Decrypt**.
      + Por lo que esta limitado a cuotas de servicio 
  - **Control de Acceso**: Ofrece la posibilidad de definir políticas de control de acceso detalladas y auditoría a través de AWS KMS.
  - **Rotación de Claves**: AWS KMS permite la rotación automática de claves para aumentar la seguridad.
  - **Integración con IAM**: Permite integrar con las políticas de IAM para un control preciso de quién puede acceder a las claves.
  - **Costo**: Hay costos adicionales asociados con la gestión de claves en AWS KMS.
- **Casos de uso**: Adecuado para organizaciones que requieren un control detallado sobre las claves de cifrado y que desean auditar el acceso a esas claves.

### 1.3. SSE-C (Server-Side Encryption with Customer Provided Keys)
- **Características**:
    + El objeto esta cifrado en el lado del servidor, totalmente gestionadas por el cliente. **fuera** de AWS.
    + Amazon S3 no almacena la clave de cifrado.
    + Se debe usar si o si HTTPS.
    + la clave de cifrado debe proporcionarse si o si en la cabezara HTTPS para cada solicitud.
  - **Gestión de Claves**: Las claves de cifrado son proporcionadas y gestionadas por el cliente, no por AWS.
  - **Flexibilidad**: El cliente tiene control total sobre las claves, incluyendo la rotación y la gestión de las mismas.
  - **Responsabilidad**: AWS no almacena las claves; por lo tanto, si se pierden las claves, los datos cifrados no pueden recuperarse.
  - **Cifrado/Descifrado**: AWS S3 cifra los datos con la clave proporcionada y la descarta después de la operación.
  - **Costo**: No hay costos adicionales por el uso de SSE-C, pero el cliente debe gestionar su propia infraestructura de claves.
- **Casos de uso**: Ideal para empresas con re


## 2. Cifrado S3 por Defecto
- **Definición**: El cifrado S3 por defecto permite configurar un bucket de S3 para que todos los objetos nuevos sean cifrados automáticamente sin necesidad de especificar opciones de cifrado durante la carga.

- **Por qué y para qué**: Simplifica la aplicación de políticas de cifrado, asegurando que todos los datos están protegidos sin intervención manual.
- **Caso de uso**: Configurar un bucket para almacenar datos personales donde cada objeto nuevo debe estar cifrado automáticamente según políticas de cumplimiento.
    - Las políticas de bukets se evaluan antes que las políticas de cifrado.
    - Uno puede forzar el cifrado de los objetos con una pólitica de bucket.
    - Es por eso que se usa la opción de cifrado por defecto en S3.

## 3. S3 CORS (Cross-Origin Resource Sharing)
- **Definición**: CORS en S3 permite a los recursos en un bucket ser accedidos desde dominios externos al dominio de origen, respetando las reglas de seguridad del navegador.
- **Métodos**: Configuración de políticas CORS en el bucket S3 para definir qué dominios pueden acceder y qué métodos HTTP pueden usar.
- **Casos de uso**: Cuando necesitas que una aplicación web cargue recursos como imágenes o videos desde un bucket S3 que está en un dominio diferente.
- **caracteristicas**
   - CORS: Compartición de recursos por orgien cruzado, i.e se hace una petición a un servidor externo.
   - Origen = esquema (Protocolo) + host (Dominio) + puerto ejemplo(https\\www.example.com:80)
   - Mecanismo basado en el navegador web.
   -  Se deben tener habilitadas las cabeceras CORS correctas en el bucket s3, cuando el cliente hace una petición de origen cruzado.

## 4. S3 MFA Delete
- **Definición**: MFA Delete es una característica de S3 que requiere autenticación multifactor (MFA) para eliminar versiones de objetos o cambiar la configuración del bucket.
- **Métodos**: Configurar MFA en un bucket y habilitar MFA Delete, lo que exige la autenticación con un dispositivo MFA para realizar ciertas acciones.
- **Por qué y para qué**: Protege contra eliminaciones accidentales o maliciosas de objetos, especialmente en escenarios de alta seguridad.
- **Caso de uso**: Ideal para datos críticos donde la eliminación accidental o malintencionada debe ser altamente controlada.
                 + Eliminar permanentemente la versión de un objeto.
                 + Suspender el contro de versiones en el bucket.
                 + Para usar MFA delete el control de versiones debe estar activado en el bucket.
                 + Solo el propietario del bucket (root) puede activar/desactivar MFA delete.
   + Pero MFA, no será necesario para :
                 + Habilitar el control de versiones.
                 + Listar las versiones eliminadas.
## 5. S3 Access Logs
- **Definición**: Los Access Logs de S3 registran todas las solicitudes realizadas a un bucket, proporcionando un historial detallado de las acciones realizadas en los objetos.
- **Métodos**: Configurar los logs de acceso en un bucket, indicando un bucket de destino donde se almacenarán los registros.
- **Por qué y para qué**: Útil para auditorías, monitoreo de acceso y análisis de seguridad, permitiendo rastrear quién accede a los datos y cuándo.
- **Caso de uso**: Cuando necesitas mantener un historial detallado de accesos para cumplir con políticas de seguridad o de auditoría.

## 6. URL Prefirmadas de S3
- **Definición**: Las URL prefirmadas permiten a los usuarios compartir acceso temporal a un objeto S3 sin necesidad de hacer el bucket o el objeto público.
    + Tienen tiempo de vida .
    + Se heredan los permisos del usuario que creo la url con GET/PUT.
- **Métodos**: Generar una URL prefirmada utilizando las credenciales de IAM, especificando un tiempo de expiración.
- **Por qué y para qué**: Controla el acceso a los objetos, permitiendo compartir archivos de forma segura y por un tiempo limitado.
- **Caso de uso**: Cuando necesitas compartir un archivo con un cliente o colaborador sin  exponer todo el bucket o el objeto indefinidamente.

## 7. Puntos de Acceso (S3 Access Points)
- **Definición**: Los puntos de acceso en S3 son una forma de gestionar el acceso a un bucket de S3 mediante la creación de endpoints con políticas personalizadas.
   + Debe tener una dns
   + Debe usar políticas de punto de acceso.
   + Se puede definir el punto de acceso solo para ser accesible dentro de la VPC.
        + Se debe crear un VPC endpoint, para acceder al punto de acceso.
        + La política de endpoint de la VPC debe permitir el acceso al bucket de destino y al punto de acceso..
- **Métodos**: Crear y configurar puntos de acceso para un bucket S3, cada uno con su propia política de acceso.
- **Por qué y para qué**: Simplifica la gestión de acceso a grandes entornos multiusuario, permitiendo definir reglas de acceso más específicas.
- **Caso de uso**: Útil en entornos donde múltiples aplicaciones o equipos necesitan acceder a los mismos datos, pero con diferentes permisos.

## 8. Objeto S3 Lambda
- **Definición**: Esta característica permite activar una función Lambda en respuesta a eventos en un bucket S3, como la carga de un nuevo objeto.
    + Debe poder configurársele un punto de acceso lambda de objeto S3.
    + 
- **Métodos**: Configurar un bucket S3 para enviar notificaciones a una función Lambda en respuesta a eventos específicos.
- **Por qué y para qué**: Automatiza el procesamiento de datos, como la transformación de archivos o la ejecución de validaciones, inmediatamente después de que ocurran ciertos eventos.
- **Caso de uso**: Procesamiento automático de imágenes o documentos después de ser subidos a S3, como convertir formatos de archivo o realizar análisis de contenido.

## Interrelación y Analogías
Todos estos elementos de seguridad de S3 están interrelacionados para crear un entorno robusto y seguro para la gestión de datos. Por ejemplo, podrías usar el cifrado S3 para proteger datos, mientras que S3 Access Logs te permiten auditar quién accede a esos datos. Las URL prefirmadas controlan el acceso temporal a esos objetos cifrados, y los puntos de acceso permiten definir políticas de acceso más detalladas.

Una analogía sería imaginar S3 como una gran bóveda de seguridad. El cifrado es como poner candados en cada caja dentro de la bóveda, mientras que las URL prefirmadas son como llaves temporales que puedes dar a alguien para abrir una caja específica durante un tiempo limitado. Los Access Logs son el guardia de seguridad que anota cada vez que alguien abre una caja, y MFA Delete es una doble cerradura que solo se puede abrir con un código adicional.

Estos elementos se combinan para garantizar que tus datos estén seguros, sean accesibles solo por quienes deben tener acceso y estén protegidos contra amenazas internas y externas.
