# DynamoDB

Base de datos no sql sin servidor. 

* Definición: Amazon DynamoDB es un servicio de base de datos NoSQL completamente gestionado que ofrece un rendimiento de milisegundos de un solo dígito a cualquier escala. Es una base de datos serverless, lo que significa que no necesitas gestionar servidores, y soporta replicación multi-activa, transacciones ACID, captura de datos de cambios y índices secundarios.

* Analogías

    Biblioteca: Imagina que DynamoDB es como una biblioteca gigante. Cada tabla es como una sección de la biblioteca (por ejemplo, ficción, no ficción), y cada ítem en la tabla es como un libro en esa sección. Las claves primarias son como los códigos de barras de los libros, que permiten encontrarlos rápidamente.

    Restaurante: Piensa en DynamoDB como un restaurante donde puedes pedir cualquier plato (datos) y te lo sirven rápidamente. No necesitas preocuparte por cómo se cocina (gestión de servidores), solo disfrutas de la comida (datos).

    - Casos de Uso: 

        - Aplicaciones Web y Móviles: Ideal para almacenar datos de usuario, sesiones y perfiles.

        - Juegos: Para almacenar datos de estado del juego, puntuaciones y perfiles de jugadores.

        - IoT: Para manejar grandes volúmenes de datos generados por dispositivos IoT.

        - E-commerce: Para gestionar catálogos de productos, carritos de compra y transacciones.

* Arquitectura de Amazon DynamoDB 

Amazon DynamoDB está diseñado para ofrecer alta disponibilidad, durabilidad y un rendimiento consistentemente bajo en latencia (típicamente en milisegundos de un solo dígito). Aquí hay algunos aspectos clave de su arquitectura: 

    * Particionamiento y Escalabilidad Horizontal: 

        - DynamoDB utiliza particionamiento para proporcionar escalabilidad horizontal. Cada tabla se divide en múltiples particiones, y cada partición se almacena en múltiples servidores para garantizar la disponibilidad y durabilidad. 

        - Las particiones se gestionan automáticamente en función del tamaño de los datos y el tráfico de solicitudes, lo que permite que DynamoDB escale sin problemas a medida que crecen tus necesidades. 

        * Almacenamiento en SSD: 

            - DynamoDB se ejecuta en una flota de servidores gestionados por AWS que utilizan unidades de estado sólido (SSD) para crear una plataforma de almacenamiento optimizada y de alta densidad. Esto ayuda a mantener un rendimiento constante y baja latencia, independientemente del tamaño de la tabla. 

        * Replicación Multi-Activa: 

            - DynamoDB soporta replicación multi-activa a través de Global Tables, lo que permite que los datos se repliquen automáticamente en múltiples regiones de AWS. Esto es crucial para aplicaciones globales que requieren alta disponibilidad y baja latencia en todo el mundo. 

        * Transacciones ACID: 
            - DynamoDB ofrece soporte para transacciones ACID (Atomicidad, Consistencia, Aislamiento, Durabilidad), lo que permite realizar operaciones complejas de lectura y escritura de manera segura y confiable. 

        * Streams y Eventos: 

            - DynamoDB Streams permite capturar cambios en los datos de las tablas en tiempo real. Esto es útil para desencadenar eventos y flujos de trabajo en respuesta a cambios en los datos, integrándose fácilmente con servicios como AWS Lambda y Amazon EventBridge.






--------------------------
* Seguridad

    La seguridad en DynamoDB sigue el modelo de responsabilidad compartida de AWS. Algunos aspectos clave incluyen:

        - Control de Acceso: Utiliza AWS Identity and Access Management (IAM) para controlar quién puede acceder a tus datos.

        - Cifrado: Los datos en DynamoDB pueden ser cifrados en reposo usando claves gestionadas por AWS Key Management Service (KMS).

        - Monitoreo y Auditoría: Puedes usar AWS CloudTrail para registrar todas las llamadas a la API de DynamoDB y Amazon CloudWatch para monitorear el rendimiento y las métricas de seguridad.


    
    * Integración con Otros Servicios

    DynamoDB se integra fácilmente con otros servicios de AWS:

        - Amazon S3: Para almacenar datos de respaldo.

        - AWS Lambda: Para ejecutar código en respuesta a cambios en los datos de DynamoDB.

        - Amazon Redshift: Para análisis de datos.

        - Amazon SageMaker: Para aplicaciones de machine learning.

        - Amazon EventBridge: Para crear flujos de trabajo basados en eventos.

    * Precios
    El precio de DynamoDB se basa en varios factores:

        - Capacidad de Lectura y Escritura: Puedes elegir entre capacidad provisionada (pagas por la capacidad que reservas) y capacidad bajo demanda (pagas por las lecturas y escrituras que realizas).

        - Almacenamiento: Pagas por el almacenamiento utilizado por tus datos.

        - Transferencia de Datos: Pagas por la transferencia de datos entre regiones y fuera de AWS.

        - DynamoDB Streams: Pagas por la cantidad de datos capturados por los streams.

    * Aspectos Relevantes para la Certificación

        - Modelado de Datos: Entender cómo diseñar tablas y elegir claves primarias adecuadas.

        - Índices Secundarios: Saber cuándo y cómo usar índices secundarios globales y locales.

        - Transacciones: Conocer cómo implementar transacciones ACID en DynamoDB.

        -  Streams: Comprender cómo usar DynamoDB Streams para capturar cambios en los datos.

        - Optimización de Rendimiento: Conocer las mejores prácticas para optimizar el rendimiento y el costo.

## Arquitectura tradicional

* Estos sistemas tradicionales aprovechan base de datos RDBMS.

* Su lenguaje es SQL.

* Requisitos estrictos sobre como deben moldearse los datos.

* Capacidad para realizar consultas "JOIN" agregaciones, cálculos complejos.

* Escalado vertical(CPU, RAM)

* Escalado Horizontal(se aumenta la capacidad de lectura añadiendo réplicas de lectura EC2/RDS)


## BD no SQl.

* son bd no relacionales.

* no SQL, son como MongoDB, DynamoDB ... etc.

* Estas BD, no soportan consultas "JOIN", no realizan agregaciones "SUM", "AVG"

* No escalan Horizontalmente.

* Todos los datos necesarios de una consulta están presentes en una fila.

* No hay correcto o incorrecto, para NoSQL frente a SQL, sólo se requieren modela los datos correctamente.


## Amazon DynamoDB


* Es gestionado, se replica en multiples AZ.

* Tiene tipos de tablas para acceso tipos de acceso frecuente e infrecuente.

* Bajo coste y alta capacidad de autoescalado.

* Permite la programación basada en eventos como DynamoDB Streams.

* Millotes de peticiones por segundo, billones de filas, cientos de TB de almacenamiento.

* Integra IAM para seguridad, autorización y administración.

## Conceptos Básicos DynamoDB

* Dynamo DB esta formado, por tabla, 

* Cada tabla tiene una clave primaria que debe ser definida en el momento de su creación.

* cada tabla puede tener un número infinito de elementos( filas. )

* Cada elemento tiene atributos(pueden añadirse con el tiempo - o pueden ser nulos)

* El tamaño máximo de un elemento es de **400 KB**

* Los tipos de datos soportados son:

    * Tipos escalares(un solo valor):
        - String, nyumber, boolean, binary, null
    * Tipos documento(son estructures)
        - List, Map
    * Tipos de Conjuto(conjutos de tipos de escalares)
        - String set, Number set, binary Set

## Clave primaria 

* Opción 1: Clave de partición (HASH)

    * La clave de partición debe ser única para cada elemento.
    * la clave de partición debe ser diversa para que los datos estén distribuidos.

* Opción 2: Clave de partición + Clave de ordenación (HASH + RANGO)

    * La combinación debe ser única para cada elemento.
    * Los datos se agrupan por clave de partición(hast)
    * La clave de partición se puede repetir.

## Modos de capacidad de Lectura/Escritura

* Esto define el como se gestiona la capacidad de la tabla(rendimiento de escritura y lectura)

* Modo aprovisionado (Por defecto)
    * Mas económico, se especifica el número de escrituras y lectura por segundo.
    * Se debe planificar la capacidad de antemano.
    * Paga por la unidad de RCU(lecutra) y WCU(escritura) provisionadas.
    * Posibilidad de añadir el modo de auto escalado para RCU y WCU
    * Esta la opción del escalado automático.
    * Si se supera el rendimiento, esto puede controlarse con la capacidad de ráfaga (Burst Capacity)
    * Si se ha consumiod la capacidad de ráfaga se obtendrá una excepción de tipo "ProvisionedThroughputExceededException"
    * Para lo anterior se recomienda un retroceso exponecial 
    * Burst capacity (capacidad de ráfaga) es una característica que permite a las tablas en modo provisionado manejar picos de tráfico inesperados sin ser inmediatamente limitadas (throttled).
    * Puede durar hasta 5 minutos la rafaga.

* Modo bajo demanda
    * Las lectura/escritura aumentan/disminuyen automáticamente con las cargas de trabajo.
    * No es necesario planificar la capacidad por lo tanto es más costosa.
    * Se paga por lo que se utiliza.
    * Ideal para cargas de trabajo impredecibles o con picos pronunciados.
    * las R/W aumentan/disminuyen automáticamente de acuerdo a la carga de trabajo.
    * No se necesita planificar la capacidad( WCU/RCU)
    * Es más caro por lo ilimitado de las WCU y RCU.
    * Se cobra por las lecturas/escrituras que utilizas en términos de RRU y WRU 
        * Unidades de petición de lectura RRU - rendimiento de las lecturas, igual que RCU. 
        * Unidades de petición de escritura WRU - rendimiento de las escrituras, igual que WCU.
    * 2,5 veces más caro que la capacidad provisionada.
    * Las lecturas y escrituras aumentan disminuyen de forma automatica.
* Se puede cambiar entre modos cada 24 horas.

## Unidades de capacidad de escritura(WCU)

* la unidad 1 **WCU**, representa una escritura por segundo para un elmento de tamaño de 1 KB
* Si el tamaño del elemento es un decimal o flotante se redondea al valor entero superior.
* la fórmula es:  
        número de elmentos \* ( tamaño de cada elemento en KB / 1 tamaño unidad WCU en KB)

## Lectura fuertemente consistente vs lectura eventualmente consistente.

* Lectura fuertemente consistente

    * Si se lee después de una escritura,si que se obtiene el dato actualizado.
    * Se debe poner el parámetro "ConsistentRead" en **true** en las llamadas a la API(Getltem, BatchGetlmet, Query, Scan)
    * Se consume el doble de RCU
    *

* Lectura eventualmente consistente(pro defecto)

    * Si se lee después de una escritura, puede no obtener el dato actualizado.

## Unidades de capacidad de lectura(RCU)

* Para 1 RCU, representa una lectura fuertemente consistente por segundo, o dos lecturas eventualmente consistentes por segundo, para un elemento de hasta 4 KB de tamaño.

* Esto es que si las lecturas son eventualmente consistentes  el número de lecturas se debe dividir en 2

* Si los elementos son mayores a 4 KB se consumen más RCUs

* Si son lecturas fuertemente consistentes, la formúla es:  
        número de lecturas \* ( tamaño de cada elemento en KB y si no es multiplo de 4 se debe redonde al mayor multipo de 4 / 4 que es el  tamaño unidad WCU en KB)

* Si son lecturas eventualmente consistentes, la formúla es:  
        (número de lecturas/2) \* ( tamaño de cada elemento en KB y si no es multiplo de 4 se debe redonde al mayor multipo de 4 / 4 que es el  tamaño unidad WCU en KB)

## Particiones Internas.

* Los datos se almacenan en particiones.

* Las claves de las particiones pasan por un algoritmo hash para saber a que partición van.

* Las WCUs y RCUs se reparten uniformemente por las particiones.

* Supongamos que tienes una tabla con 100 RCUs y 50 WCUs provisionados. Si la tabla se divide en 10 particiones, cada partición inicialmente recibirá 10 RCUs y 5 WCUs. 

## Throttling / Estrangulamiento

* Si se superan los recursos RCUs o WCUs provisionadas, obtenemos una excepción "ProvsisionedThroughputExceededException"

* Motivos: 

    * Claves calientes: una clave de partición que se lee demasiadas veces (Un elemento Popular)
    * Particiones calientes.
    * Elementos muy grandes.


* Solución:

    * Retroceso exponencial, cuando se encuentra una excepción(disponible en el sdk)
    * Distribuye las claves de partición tanto como sea posible.
    * Si hay problemas de RCU, se puede utilizar el acelerador de dynamoDB(Dax)
    *
    *
    *