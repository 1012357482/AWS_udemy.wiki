# Amazon RDS, Aurora y ElastiCache en AWS

## Visión general de AWS RDS

**Amazon Relational Database Service (RDS)** es un servicio administrado que facilita la configuración, operación y escalado de bases de datos relacionales en la nube. Con RDS, puedes desplegar motores de bases de datos populares como MySQL, PostgreSQL, MariaDB, Oracle, Microsoft SQL Server, y Amazon Aurora. RDS automatiza tareas administrativas como el aprovisionamiento de hardware, instalación de software, configuración de bases de datos, parches y copias de seguridad.

**¿Por qué usar RDS?**
- **Simplificación:** Automatiza tareas rutinarias y administrativas.
- **Escalabilidad:** Permite ajustar los recursos de la base de datos sin tiempo de inactividad significativo.
- **Disponibilidad:** Con opciones de implementación Multi-AZ, garantiza alta disponibilidad y recuperación ante desastres.
- **Seguridad:** Ofrece herramientas integradas para proteger datos en reposo y en tránsito.

## ¿Qué es una réplica de lectura?

Una **réplica de lectura** en RDS es una copia asincrónica de la base de datos principal que puedes utilizar para repartir la carga de lectura y mejorar el rendimiento. Las réplicas de lectura permiten escalar horizontalmente tus bases de datos distribuyendo las solicitudes de lectura en múltiples instancias.

**Casos de uso:**
- **Escalabilidad:** Distribuye las cargas de trabajo de lectura, especialmente en aplicaciones con muchas consultas de lectura.
- **Alta disponibilidad:** Aunque no es el propósito principal, en caso de que la instancia principal falle, puedes promover una réplica de lectura para que actúe como la instancia principal.

## Réplicas de lectura RDS vs Multi-AZ

**Multi-AZ** es una característica de alta disponibilidad en RDS que replica los datos de manera síncrona a una instancia secundaria en una zona de disponibilidad (AZ) diferente. En caso de falla de la instancia primaria o la AZ, RDS realiza automáticamente el failover a la instancia secundaria, lo que minimiza el tiempo de inactividad.

**Diferencias clave:**
- **Propósito:**
  - **Réplica de lectura:** Diseñada para escalar operaciones de lectura.
  - **Multi-AZ:** Diseñado para alta disponibilidad y recuperación ante desastres.
- **Replicación:**
  - **Réplica de lectura:** Replicación asincrónica.
  - **Multi-AZ:** Replicación síncrona.
- **Promoción:**
  - **Réplica de lectura:** Debe ser promovida manualmente.
  - **Multi-AZ:** El failover es automático.

## RDS personalizado para Oracle y Microsoft SQL

**RDS Custom** es una opción dentro de RDS diseñada para aplicaciones que requieren acceso a funciones específicas de los motores de bases de datos Oracle y Microsoft SQL Server que no están disponibles en la versión estándar de RDS. RDS Custom ofrece más control y personalización sobre el entorno, permitiéndote acceder al sistema operativo y realizar ajustes específicos.

**Casos de uso:**
- **Aplicaciones heredadas:** Donde se necesita un control detallado del entorno.
- **Requisitos de personalización:** Como configuraciones específicas de SO, parches personalizados o software adicional.

## Amazon Aurora

**Amazon Aurora** es un motor de base de datos relacional compatible con MySQL y PostgreSQL que combina la disponibilidad y el rendimiento de las bases de datos comerciales de alto nivel con la simplicidad y la rentabilidad de las bases de datos de código abierto. Aurora está diseñada para ser extremadamente duradera y escalable, con almacenamiento distribuido y replicación automática.

**¿Por qué usar Aurora?**
- **Rendimiento:** Hasta cinco veces más rápido que MySQL y tres veces más rápido que PostgreSQL.
- **Escalabilidad:** Automáticamente ajusta el almacenamiento sin afectar el rendimiento.
- **Alta disponibilidad:** Replica los datos automáticamente en seis copias en tres AZ.

## Seguridad en RDS y Aurora

La seguridad es un componente crítico en RDS y Aurora, cubriendo tanto la protección de los datos en reposo como en tránsito.

**Principales características de seguridad:**
- **Cifrado en reposo:** Usando AWS KMS, puedes cifrar las bases de datos y copias de seguridad.
- **Cifrado en tránsito:** A través de SSL/TLS para proteger los datos mientras se transfieren.
- **Control de acceso:** A través de IAM, puedes gestionar quién puede acceder a las bases de datos y qué pueden hacer.
- **Monitoreo y auditoría:** A través de CloudTrail, CloudWatch y RDS Enhanced Monitoring para registrar y monitorear actividades.

## RDS Proxy

**RDS Proxy** es un servicio administrado que optimiza la administración de conexiones de bases de datos en RDS. Al utilizar RDS Proxy, puedes manejar picos de tráfico sin sobrecargar la base de datos, mejorar la disponibilidad y la seguridad.

**Beneficios:**
- **Manejo de conexiones:** Reduce la latencia de conexión y mejora la escalabilidad.
- **Alta disponibilidad:** Ofrece failover automático y soporte para Multi-AZ.
- **Seguridad:** Integra IAM y Secrets Manager para la gestión de credenciales de manera segura.

## Visión general de ElastiCache

**Amazon ElastiCache** es un servicio administrado que permite implementar y administrar caches en memoria usando Redis o Memcached. Los caches en memoria mejoran el rendimiento de las aplicaciones al almacenar los datos más solicitados en memoria, lo que permite tiempos de respuesta muy rápidos.

**¿Por qué usar ElastiCache?**
- **Mejora del rendimiento:** Reduce la latencia al almacenar resultados de consultas y datos frecuentemente accedidos en la memoria.
- **Escalabilidad:** Permite escalar horizontalmente distribuyendo la carga de trabajo a través de varios nodos.
- **Integración:** Fácilmente integrable con aplicaciones que requieren almacenamiento temporal de datos.

## Amazon MemoryDB para Redis

**Amazon MemoryDB para Redis** es un servicio de base de datos en memoria completamente administrado que ofrece compatibilidad completa con Redis. Está diseñado para aplicaciones que requieren baja latencia y alta disponibilidad.

**Diferencias con ElastiCache:**
- **Persistencia de datos:** Mientras que ElastiCache para Redis es ideal para cachés, MemoryDB almacena los datos de manera persistente, similar a una base de datos.
- **Alta disponibilidad:** MemoryDB replica los datos en varias AZ para alta disponibilidad y durabilidad.

## Interrelación y casos de uso

- **RDS + ElastiCache:** Utiliza RDS para el almacenamiento de datos transaccionales y ElastiCache para mejorar el rendimiento de las lecturas frecuentes mediante caching.
- **Aurora + RDS Proxy:** Aurora para alta escalabilidad y rendimiento, combinado con RDS Proxy para optimizar la gestión de conexiones.
- **MemoryDB:** Ideal para aplicaciones que necesitan la rapidez de Redis pero también requieren la persistencia de datos.

Estas tecnologías se pueden utilizar en conjunto para diseñar arquitecturas robustas y escalables en AWS, optimizando tanto el rendimiento como la disponibilidad de las aplicaciones.


## Dudas.

+ Multi-AZ te ayuda a planificar la recuperación de un desastre para toda una AZ que se caiga. Si planificas la caída de toda una región de AWS, debes utilizar copias de seguridad y replicación en todas las regiones de AWS

+ La cadena de conexión (Datos de conexión entre la aplicación y el servicio en memoria), cambia cuando se cambia de región o zona de diponibilidad.

+ Las réplicas de lectura añaden nuevos endpoints con su propio nombre DNS. Tenemos que cambiar nuestra aplicación para que haga referencia a ellos individualmente para equilibrar la carga de lectura.

+ Multi-AZ mantiene la misma cadena de conexión independientemente de la base de datos que esté activa.

+ Almacenar datos de sesión en ElastiCache es un patrón común para garantizar que diferentes instancias de EC2 puedan recuperar el estado de tu usuario si es necesario.

+ Las réplicas de lectura te ayudarán, ya que ahora tu aplicación de análisis puede realizar consultas en ella, y estas consultas no afectarán a la base de datos RDS de producción principal.

+ Si se esta ejecutando un Cluster ElastiCache Redis y quieres asegurarte de su alta disponibilidad active Multi-AZ.

+ Una réplica de lectura en una región de AWS distinta de la base de datos de origen puede utilizarse como base de datos en espera y promoverse para convertirse en la nueva base de datos de producción en caso de interrupción regional. Así, tendremos una Instancia de BD RDS de alta disponibilidad (gracias a Multi-AZ) en la Región AWS de destino con disponibilidad tanto de lectura como de escritura.

+ Una Base de  datos RDS, puedes tener hasta 5 réplicas de lectura.

+ Oracle NO soporta la Autenticación de Base de Datos IAM


+ No puedes crear réplicas de lectura cifradas a partir de una instancia de base de datos RDS sin cifrar.

+ Se pueden tener 15 réplicas de lectura de Aurora puedes tener en un único cluster de BD de Aurora.

+ 5 es el número máximo de réplicas de lectura que puedes añadir en un Cluster ElastiCache Redis con el modo Cluster desactivado

+ Invalidación de Caché: Es el proceso de eliminar o marcar como obsoleto un dato almacenado en la caché para asegurarse de que las solicitudes futuras obtengan datos actualizados o frescos.

+ En una instancia de base de datos MySQL RDS en la que quieres imponer conexiones SSL debo ejecutar una sentencia SQL *REQUIRE SSL* a todos los usuarios de la BD.

| Estrategia                      | Descripción                                                                                          | Ventajas                                    | Desventajas                                    | Caso de Uso Breve                                                                                       |
|---------------------------------|------------------------------------------------------------------------------------------------------|---------------------------------------------|------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| **Escritura Directa**           | Datos se escriben en la caché y la fuente de datos principal simultáneamente.                       | Consistencia, acceso rápido.                | Sobrecarga, posible impacto en el desempeño.   | **Aplicación de mensajería en tiempo real:** Actualizaciones instantáneas en chats y mensajes.         |
| **Carga Perezosa (Lazy Loading)** | Datos se cargan en la caché solo cuando se solicitan y se almacenan para futuros accesos.        | Eficiencia, inicialización rápida.          | Retrasos en la primera solicitud, carga en la fuente de datos. | **E-commerce:** Carga de productos en caché solo cuando se accede por primera vez para reducir la carga del servidor. |
| **Tiempo de Vida (TTL)**        | Datos en la caché se eliminan automáticamente después de un tiempo predefinido.                     | Control de expiración, evita datos obsoletos. | Posible desactualización, gestión adicional necesaria. | **Noticias en línea:** Actualización periódica de noticias para garantizar que el contenido sea reciente.  |
| **Cache-Aside**                 | La aplicación consulta la caché primero. Si los datos no están en la caché, se cargan desde la fuente de datos principal, se almacenan en la caché y se retornan. | Control fino sobre qué datos se almacenan en caché. Permite que la caché se mantenga actualizada solo con datos relevantes. | La caché puede no estar actualizada con los datos más recientes si la aplicación no maneja bien las actualizaciones. | **Aplicación de reservas de vuelos:** Consulta en caché primero para datos de vuelos frecuentes; si no están, consulta la base de datos y actualiza la caché. |
| **Read-Through Cache**          | La caché se encarga de cargar datos de la fuente de datos principal cuando un dato no está disponible en la caché. | Simplifica la lógica de la aplicación, ya que la caché maneja la carga de datos. | Puede haber una carga adicional en la caché si no se gestiona adecuadamente. | **Aplicación de contenido en streaming:** La caché carga automáticamente contenido nuevo cuando no está disponible. |
| **Write-Through Cache**         | Datos se escriben en la caché y en la fuente de datos principal simultáneamente. Similar a la escritura directa, pero con un enfoque en el almacenamiento en caché. | Consistencia de datos, acceso rápido.       | Sobrecarga en escritura, posible impacto en el rendimiento. | **Sistema de gestión de inventarios:** Actualizaciones instantáneas en inventario tanto en la base de datos como en la caché. |
| **Write-Behind (Write-Back) Cache** | Los datos se escriben primero en la caché y se escriben en la fuente de datos principal en segundo plano. | Mejora el rendimiento al reducir la latencia de escritura. | Riesgo de pérdida de datos si la caché falla antes de escribir en la fuente principal. | **Aplicaciones de redes sociales:** Actualizaciones de perfiles y feeds se escriben en la caché primero y se sincronizan en la base de datos posteriormente. |
| **Refresh-Ahead Cache**         | Los datos en la caché se actualizan antes de que caduquen para asegurarse de que la caché tenga siempre datos frescos. | Minimiza el riesgo de datos obsoletos en la caché. | Puede resultar en una sobrecarga si no se gestiona adecuadamente. | **Sistema de análisis en tiempo real:** Datos analíticos se actualizan antes de que se vuelvan obsoletos para mantener los análisis actuales. |


+ La carga lenta cargaría datos en la caché sólo cuando fuera necesario (datos solicitados activamente a la base de datos).

+ Esto tiene escrituras más largas, pero las lecturas son rápidas y los datos siempre se actualizan en la caché.
