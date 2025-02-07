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

## Operaciones Basicas en Dynamo DB

### Escritura de datos
* Putltem
    * Crea o ingresa un nuevo elemento, o lo sustituye totalmente un elemento antiguo(Misma clave primaria)
    * Consume WCUs 
* UpdateLtem
    * Edita los atributos de un elmento existente o añade uno nuevo si no existe
    * Puede utilizarse para implementar contadores atómicos(atributo número que se incremente incondicionalmente)
* Conditional Writes
    * Acepta una escritura/actualización/borrdo sólo si se cumplen las condiciones de lo contrario devuelve un errror
    * No afecata el rendeimiento.

### Lectura de datos.

* GetItem
    * Lectura basada en clave primaria(hash ó has +range)
    * Lectura eventualmente consistente.(lecturas por defecto que es más economica y mejor rendimeinto a diferencia de la fuertemente consistenten qu e es la que siempre obtiene los datos más recientes.)
    * Opción de utilizar lecturas fuertemente consistentes(más rcu puede más)
    * Se puede especificcar una projectionExpresión para recuperar sólo determinados atributos(similar a la columnas que se escogen de una tabla en sql).

* Consulta: la consulta regresa elementos basados en:
    * KeyConditionExpression
        * Valor de clave de partición se usa el operador "=", es obligatorio.
        * Valor de clave de ordenación se usa "=, <,<=,>,>=, Entre, empieza por", son opcionales
     
   * FilterExpressión 
        * Filtrado adicional después de la operación de consulta(antes que regrese los datos)
        * Utilizado solo con atributos que no sean clave(no permite atributos HASH O RANGE)
        * Devuelve:
            * El número de elementos especificados en Limit
            * O hasta 1 MB de datos.       
        * Se puede hacer paginación de resultados.        
        * se pueden hacer consultas en una tabla, un índice secundario local o un índice secundario global.

* Escaneado
    * Escanea toda la tabla y luego filtra los datos.
    * Devuelve hasta 1 MB de datos - utiliza paginación para seguir leyendo.
    * consume mucha RCU
    * Limita el impacto utilizando Limit o reduce el tamaño del resultado.
    * Para un rendimiento más rápido, utiliza escaneado paralelo.
    * Utilizar ProjectionExpression y FilterExpresion 

### Eliminación de datos.

* DeleteItem
    * Elimina un solo dato a la vez.
    * se puede hacer eliminación condicional
* DeleteTable
    * Se elimina una tabla y la información 
    * más rapida que deleteItem

### Operaciones por lotes. 

* Aumenta la latencia porque reduce el número de llamadas a la api.
* Las operaciones se realizan en paralelo(varias a la vez)
* parte de un lote puede fallar, por lo que debe volver a intentarlo con elementos fallidos.
* BatchWriteItem
    * hata 25 PutItem y/o DeleteItem en una llamada
    * no sirve para actualizar información para ellos utilizar (UpdateItem)
    * Hasta 16 mb de datos escritos, hasta 400 KB de datos por elemento
    * UnprocessedItems para operaciones de escrituras fallidas(backoff/retrocesso exponecia o agregar WCU)
* BatchGetItem
    * Regresa elementos de una o varias filas.
    * Hasta 100 elementos, hasta 16 mb de datos.
    * lo elementos se recuperan en paralelo para minimizar latencia.
    * UnprocessedKeys para operaciónes de lectura fallidas se hace backoff o agregar Rcu

### PartiQL

* Lengua SQL compatible con DynamoDB
* lo unico es que no se pueden hacer joins
* Ejecuta consultas en varias tablas.
* se puede usar desde:
    * Consola admin aws
    * NoSql Workbench para dynamoDB
    * API de DynamoDB
    * AWS CLI

### Consulta (Query) 
* Uso: Se utiliza para recuperar ítems específicos basados en el valor de la clave primaria (partición y, opcionalmente, clave de ordenación). 

* Eficiencia: Es más eficiente que el escaneo porque solo busca en las particiones que coinciden con la clave primaria. 

* Condiciones: Requiere una KeyConditionExpression para especificar las condiciones de la clave. 

* Velocidad: Generalmente, las consultas son rápidas y pueden devolver resultados en milisegundos1. 

### Escaneo (Scan) 
Uso: Se utiliza para examinar todos los ítems en una tabla o índice secundario. 
Eficiencia: Menos eficiente porque analiza toda la tabla, lo que puede ser costoso y lento para tablas grandes. 
Condiciones: Puede usar una FilterExpression para filtrar los resultados después de escanear, pero esto no reduce el consumo de unidades de capacidad de lectura. 
Velocidad: Puede ser lento, especialmente para tablas grandes, ya que debe leer cada item. 

### Cuándo Usar Cada Uno 
* Consulta: Úsala siempre que sea posible, especialmente si conoces los valores de la clave primaria. Es más rápida y eficiente. 

* Escaneo: Úsalo solo cuando necesites recuperar todos los ítems de una tabla o cuando no puedas usar una consulta debido a la falta de un valor de clave primaria. Considera usar índices secundarios globales (GSI) para mejorar la eficiencia1.




## Escrituras condicionales

Son utilizadas con las operaciones **PutItem** **UpdateItem** **DeleteItem** y  **BatchWriteItem**, para modificarla  osea operaciones de de escritura y determinan si debe modificarse las mas usuales son : 

* attribute_exists
* attribute_not_exists
* attribute_type
* contains(para String)
* begins_with(para String)
* ProductCategory In
* Size
*between

* Como diferencia se aclara que las expresiones de filtro se usan para lectura, las de condición para escritura.
* Una buena practica es hacer comparaciones de String


## Indicees en DynamoDB

### Indice secundario local lsi

* Aporta una nueva clave de ordenación se ocnserva las otras.
* consiste en un atributo escalar (String, number o binary)
* hasta 5 índices secundario local por tabla
* Deben definirse al crear la tabla
* Se pueden usar proyecciones de atributos, KEYS_ONLY, INCLUDE , ALL.. i.e solo llaves, incluye llaves y algunos atributos o todo.

### Indice secundario global gsi

* Es proporciona una nueva clave primaria alternativa, (HASH Ó HASH +RANGE) de la tabla base.
* Acelera las consultas sobre atributos no clave.
* la clave indice consiste en atributos no escalares.
* Se pueden usar proyecciones de atributos, KEYS_ONLY, INCLUDE , ALL.. i.e solo llaves, incluye llaves y algunos atributos o todo.
* Deben proporciona RCUs y WCUs para el índice.
* Puede añadirse/modificarse tras la creación de la tabla.

### Indices y strangulamiento

El estrangulamiento ocurre cuando las solicitudes a DynamoDB exceden la capacidad provisionada de lectura o escritura. [Cuando esto sucede, DynamoDB rechaza las solicitudes adicionales y devuelve un error

* GSI: 
    * Si se estrangula las escrituras en GSI, se estrangulará la tabla principal.
    * Aunque las WCU de las tablas principales estén bien 
    * Elige con cuidad la calve de partición.
    * Asigna cuidadosamente la capacidad de tu WCU. 

* LSI: 
    * Utiliza las WCUs  RCUs de la tabla principal
    * Sin considreanciones especiales de estrangulamieto.

## Bloqueo Optimista en Dynamo DB


* El bloqueo optimista es una estrategia utilizada en DynamoDB para evitar conflictos de escritura y asegurar que los datos no sean sobrescritos accidentalmente por múltiples usuarios o procesos. 

* Este método se basa en el uso de un número de versión que se incrementa cada vez que un ítem es actualizado. 

### Cómo Funciona el Bloqueo Optimista 

* Número de Versión: Cada ítem tiene un atributo que actúa como número de versión. 

* Lectura del Ítem: Cuando un cliente lee un ítem, también obtiene el número de versión actual. 

Actualización del Ítem: El cliente puede actualizar el ítem solo si el número de versión en el servidor coincide con el número de versión que el cliente tiene. Incremento del Número de Versión: Si la actualización es exitosa, el número de versión se incrementa en el servidor. 


## DAX en Dynamo DB.


* Servicio gestionado de Cache en memoria
* Servicio de alta disponiblidad y sin fisuras.
* ttl de 5 minutos
* multiple az, de hasta 11 nodos por clusterse recomiendo usar minimo 3 nodos en ambientes de producción
* Resuleve problemas de clave caliente(Muchas lecutras.)
* Tiene integración para el cifrado seguro.
* Se diferencia este servicio de elasticCache en que Dax es solo para dinamoDB y elasticCache es para cualquier bd, soporta redis y memcache.


## Dynamo DB Streams

Servicio de aws que caputra y procesa los cambios de una tabla en aws en tiempo real y los envia como un stream de información.

* Stream ordenado de modificaciones a nivel de elemento(CREATE UPDATE DELETE) en una tabla.

*  Los registros del stream puede ser enviados a :
    * Enviados a Kinesis Data Stream
    * Leídos por AWS Lambda.
    * Leídos por aplicaciones de la biblioteca de cliente de Kinesis.
* Hay retención de datos de hasta 24 horas.
* Casos de uso:
    * Reaccionar a los cambios en tiempo real.
    * Analíticas
    * Insertar en tablas derivadas.
    * Inserción en elasticSearch
    * Implementar replicación entre regiones.
* Posibilidad de elegir la información que se escribe en el streams, usa:
    * KEYS_ONLY soló atributos clave del elemento modifiacdo
    * NEW_IMAGE el elemento completo tal y como aparece después de ser modificado.
    * OLD_IMAGE el elemento completo, tal y co aparecía antes de ser modificado.
    * NEW_AND_OLD_IMAGES   tanto la imagen nueva como la antigua.
* DynaDB Streams se compone de fragmentos, al igual que Kinesis Data Streams.
* Tú no aprovisiona los fragmetnos, estos se aprovisionan y gestionan AWS.
* Una vez se activa en una tabla DynamoDB Stream, es a partir de ese momento que se registran los cambios en el stream, antes no i.e no es retroactivo.

### Dyanmo deb streams y lambda

En el escenario de conecatr estos dos servicios se debe hacer lo siguiente

    1. Tener la tabla que recoge sus operaciones de modificación y nutrir el DynamoDB Stream.
    2. Definir un mapeo de fuente de eventos para leer de un DynamoDB Stream
    3. Asegurarse que la función lambda tiene permisos adecuados.
    4. Toda función lambda se invoca de forma sincrona(espera respuesta antes de continuar.)

## DynamoDB TTL

Funcion que elimina los elementos despues de una fecha de caducidad

* No consume nunguna WCU

* El atributo TTl debe ser de dato "number" CON VALOR "Unix Epoch tinestamp"

* Los árticulos caducados se eliminan en las 48 horas siguientes a su caducidad.

* Los elementos caducados, que no se han borrado, aparecen  en las lecutaras/consutla/ escaneos(si no se quieren se pueden filtar) 



### CLI de DynamoDB - Conviene saber

* --projection-expression: uno o más atributos a recuperar
    * Una projection expression (expresión de proyección) en DynamoDB se utiliza para especificar qué atributos de los elementos deben ser devueltos en una operación de lectura (GetItem, Query, Scan). 
    * Esto permite recuperar solo los atributos necesarios, en lugar de todos los atributos del elemento
    * Ejemplo: Supongamos que tienes una tabla de productos y solo quieres recuperar los atributos Title y Price de los productos
* --filter-expression: filtra los elementos antes de devolvértelos.
    * Una filter expression (expresión de filtro) en DynamoDB se utiliza para refinar los resultados de una consulta (Query) o escaneo (Scan). 
    * Esta expresión determina qué elementos dentro de los resultados de la consulta deben ser devueltos. 
    * Los elementos que no cumplen con la expresión de filtro son descartados.
    * Ejemplo: Supongamos que tienes una tabla de productos y quieres recuperar solo aquellos productos cuyo precio sea mayor a 100:

*  --page-size Especifica que la CLI de aws recuperar la lista completa de elementos, pero con un mayor número de llamadas a la API en lugar de una sola(1000 elementos)

    * En DynamoDB, cuando realizas una operación de consulta (Query) o escaneo (Scan), los resultados se dividen en páginas de datos. 
    * Cada página puede tener un tamaño máximo de 1 MB. Si los resultados de tu consulta superan este tamaño, DynamoDB devuelve una página de resultados y un indicador (LastEvaluatedKey) que puedes usar para solicitar la siguiente página.


* --max-items: Limita el número total de elementos devueltos en la salida de un comando.
    * Es como un límite en la cantidad de artículos que puedes llevar en una sola compra en una tienda. Aunque la tienda tiene más artículos disponibles, solo puedes llevar un número limitado en cada visita.
    * Acá si no se regresa el número total de elementos se proporciona un string que es un token, llamado NextToken

*  --starting-token : Reanuda una operación de paginación desde un punto específico utilizando un token obtenido de una operación anterior.
    * Es como un marcador en un libro. Si no terminas de leer el libro en una sola sesión, puedes usar el marcador para continuar leyendo desde donde lo dejaste.
    * El valor que se proporciona se utiliza para reanudar la operación de escaneo desde ese punto

### Transacciones en DynamoDB

Son operaciones en conjunto que o se realizan todas(añadir, actualizar , eliminar ) o no se realiza ninguna, en varios elementos de una o varias tablas.
* Proporcional atomicidad, consistencia, aislamiento y durabilidad(ACID)
* Modos de lectura:
    * Consistencia eventual: Puede devolver datos más antiguos, pero es más eficiente. Consume 1 RCU por cada dos lecturas de hasta 4 KB.
    * Consistencia fuerte: Garantiza que siempre lees los datos más recientes. Consume 1 RCU por cada lectura de hasta 4 KB.
    * Consistencia transaccional:Garantiza la consistencia ACID. Consume 2 RCUs por cada lectura de hasta 4 KB
* Modos de escritura:
    * Estándar: Consume 1 WCU por cada escritura de hasta 1 KB.
    * Transaccional:Garantiza la consistencia ACID. Consume 2 WCUs por cada escritura de hasta 1 KB
* Tiene dos operaciones 
    * TransactGetItems: Recupera múltiples elementos de manera atómica.
    * TransactWriteItems: Agrupa múltiples acciones de escritura en una sola operación atómica, incluyendo PutItem, UpdateItem y DeleteItem.
* Casos de uso : transacciones financiera , gestión de pedidos, juegos multijugador.

* Calculo de capacidad para escritura: nun de escrituras X (tamaño elemento kb / 1 kb) * 2(transaccional cost)

* Calculo de capacidad para lectura: nun de escrituras X (tamaño elemento kb mas cercano a multiplo de 4 / 4 kb) * 2(transaccional cost)

### Dynanmo DB como caché de estado de sesión.

Es común utilizar dynamoDB para almacenar estados de sesión, pero existe ElasticCache para este propósito.

ElastiCache es un servicio de caché en memoria totalmente gestionado que soporta Redis y Memcached. Está diseñado para mejorar el rendimiento de las aplicaciones al almacenar datos frecuentemente accedidos en memoria.

* DyanmoDB vs ElastiCache
    * ElasticCache es en memoria, pero DynamoDB es sin servidor.
    * Ambos son almacen de claves/valor
* DyanmoDB vs EFS
    * EFS debe conectarse a las instancias EC2 como una unidad de red.
* DyanmoDB vs EBS vs Intance Store
    * Ambas solo pueden utilizarse para el almacenamiento en caché local, no para el almacenamiento en caché compartido.
* DynamoDB vs S3
    * S3 tiene mayor latencia y no está pensado para objetos pequeños.
### Fragmentación de escritura en DynamoDB.

Esto sucede cuando digamos se tiene la siguiente estructura : Clave de partición + Clave de ordenación + Atributo

* Supongamos hace que se repita la clave de partición muchas veces y genera problemas de partición en caliente
* Los puntos calientes ocurren cuando muchas operaciones de escritura se dirigen a la misma clave de partición o a un pequeño conjunto de particiones.
* Esto puede causar un desequilibrio en la carga de trabajo, donde algunas particiones están sobrecargadas mientras que otras están subutilizadas.
* Se soluciona agregando un sufijo aleatorio: Se agrega un número aleatorio al final de los valores de la clave de partición para distribuir los elementos entre particiones.
* Se soluciona agregando un sufijo calculado: Se agrega un número calculado en función de un atributo específico del elemento para distribuir los elementos entre particiones.


### Tipos de escritura DynamoDB

* Escrituras concurrentes
    * Es cuando digamos dos personas actualiza un campo de un elemento por lo cual se sobreescribe el segundo.(no recomendada)
* Escrituras condicionales
    * Soluciona el tema de escrituras concurrentes, actualiza un valor de un campo si digamos tiene un valor especifico actualmente.
* Escrituras atómicas
    * Es cuando digamos hay dos personas que actualizan un campo que aumente, si la primera aumenta 1 unidad y la segunda 2 unidades, entonces finalmente quedara actualizada con 3 unidades.
* Escrituras por lotes.
    * Es cuando se actualizan o escriben muchos elementos a la vez.


### Patrones de DynamoDB con S3.

* Patrón de objetos grandes.
    * Se sabe que dynamoDB tiene un tamañao de 400 kb por elmento.
    * DynamoDB funciona bn con objetos pequeños, por lo que para objetos grandes se debe almacenar en un bucke s3, esto se referncia en la tabla de dynamoDB usando metadata(url de imagen , video etc en s3).
    *
* Indexación de metadatos de objetos en s3.
    *  Se puede almacenar datos de cargas en s3 que invacoa una lambda que almacena info de la carga y la data en una tabla de DynamoDB.
    *  Se logra usando Bucket s3 y tabla de Dynamo DB.
### Operaciones en Dynamo DB.

* Limpieza de tablas.
    * Opción 1: Escanear + DeleteItem
        * Es muy lento consume RCU y WCU, es caro
    * Opción 2: Eliminar tabla + Recrear tabla
        * Rápido, eficiente y barato.
* Copiar una tabla DynamoDB 
    * Opción 1: Utilizar AWS Data Pipeline
        * AWS Data Pipeline es un servicio web que permite automatizar el movimiento y la transformación de datos entre diferentes servicios de AWS. 
        * Puedes usar Data Pipeline para exportar datos de una tabla de DynamoDB a un bucket de S3 y luego importarlos a otra tabla de DynamoDB.
        * Piensa en AWS Data Pipeline como una cinta transportadora automatizada en una fábrica. La cinta transportadora mueve productos (datos) de una sección (DynamoDB) a otra (S3) y luego a su destino final (otra tabla de DynamoDB) sin intervención manual.

    * Opción 2: Copiar y restaurar en una nueva tabla. 
        *
    * Opción 3: Escanear + PutItem o BatchWriteItem
        * Escribir tu propio código.

## Dynamo DB seguridad y otras características.

* Seguridad
    * Endpoints para acceder a dinaamo DB sin usar internet.
    * Uso de grupos IAM
    * Cifrado en reposo con KMS, y en transijo mediante SSL/TLS
* Función de copia de seguridad y cifrado
    * La recuperación puntual (Point-In-Time Recovery, PITR) en Amazon RDS permite restaurar una instancia de base de datos a un momento específico en el pasado. 
    * Esto es útil para recuperar datos después de un error o pérdida de datos, asegurando que puedes volver a un estado anterior de la base de datos.
    * Sin impacto en el rendimiento.
* Tablas globales.
Son utilizadas para hacer replicaicón multiregión son multiactivas y de alto rendimiento
* DynamoDB local 
    * Desarroll y teste aplicaciones localmente sin acceder al servidio web de Dynamo DB.
* AWS Database Migration Service
    * Servicio que puede utilizarse para migrar a DynamoDB desde MongoDB, Oracle, Mysql y S3.
### Para cuando los usuarios deban interactuar directamente con DynamoDB
    * Se debe uar un proveedor de identidad como (aws cognito, google, facebook, opeid, saml) para proporcionar credencia tempora de aws, obtener un rol con persmio y ahí si acceder a la tabla de DynamoDB
* utilizando web identity federation o cognito identity pools, cada usuario obtine credenciales de AWS.
* puede asignar un rol iam a esto usuaro con condión para limitar us acceso api a dynamoDB
* LeadingKeys limita el acceso a nivel de fila para los usuario en la clave primaria(osea el id del usuario debe estar en la clave primaria)
* Atributos - limita los atributos específico que el usuario  puede ver.