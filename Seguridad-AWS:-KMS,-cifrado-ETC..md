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