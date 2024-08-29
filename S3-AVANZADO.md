# S3 Avanzado

## 1. Reglas de Ciclo de Vida de S3 con S3 Analytics
- **Definición:** Permiten gestionar el ciclo de vida de los objetos en S3, moviéndolos entre diferentes clases de almacenamiento en función del uso.
- **Casos de Uso:** Migrar datos a almacenamiento de bajo costo cuando no se accede frecuentemente.
- **Interrelación:** S3 Analytics analiza patrones de acceso para optimizar las reglas de ciclo de vida.
- **Analogía:** Similar a una limpieza automática de archivos viejos de tu computadora según su antigüedad y uso.
- **Beneficio:** Reducción de costos de almacenamiento.

### Acciones de Transición y Acciones de Caducidad
- **Acciones de Transición:** 
  - **Definición:** Mueven objetos automáticamente a diferentes clases de almacenamiento en función de su antigüedad o patrones de acceso.
  - **Clases de Almacenamiento Comunes:** S3 Standard, S3 Standard-IA (Acceso Infrecuente), S3 Glacier, S3 Glacier Deep Archive.
  - **Ejemplo:** Mover objetos a S3 Glacier después de 90 días sin acceso.
  - **Beneficio:** Reducción de costos al utilizar almacenamiento de menor costo para datos menos utilizados.

- **Acciones de Caducidad:**
  - **Definición:** Elimina automáticamente los objetos cuando alcanzan una antigüedad específica. o cuando sufrieron algun probrela en la carga y quedaron incompletos.
  - **Ejemplo:** Configurar una regla para borrar versiones anteriores de un objeto después de 365 días.
  - **Beneficio:** Limpieza automática de datos obsoletos, liberando espacio y reduciendo costos.

## 2. Notificaciones de Eventos con S3 y su Integración con EventBridge
- **Definición:** Configuración de notificaciones basadas en eventos específicos (ej. carga de objetos) que pueden disparar acciones en EventBridge.
- **Casos de Uso:** Automatización de flujos de trabajo como procesamiento de imágenes o análisis de logs.
- **Interrelación:** EventBridge gestiona y enriquece las notificaciones, permitiendo integraciones complejas.
- **Analogía:** Como recibir notificaciones en tu teléfono cuando algo ocurre en tu hogar inteligente.
- **Beneficio:** Mejora la automatización y la eficiencia operativa.

## 3. Rendimiento de S3
- **Factores Clave:**
  - **Distribución de Prefijos:** Mejora la paralelización de las solicitudes.
  - **Multipart Upload:** Acelera la carga de archivos grandes, dividiendo los archivos y cargandolos sincrónicamente. u
  - **S3 Transfer Acceleration:** Reduce latencia en transferencias globales. Hace uso de las edge locations, las conexión es publica desde el origen o cliente hasta la edge location y privda de la edge location hacia el S3.
  - **S3 Object Lambda:** Procesa datos sobre la marcha sin almacenamiento adicional.
  - **S3 Recuperación del rango de bytes.:** Paraleliza get solicitando rango de byte especificos. Puede usarse para acelerar descargas. Solo se usa para recuperar datos parciales.
  - **S3 Intelligent-Tiering:** Optimiza costos moviendo datos automáticamente entre niveles de acceso.
- **Casos de Uso:** Grandes volúmenes de datos, aplicaciones con acceso frecuente.
- **Interrelación:** La elección de la técnica depende de las necesidades de la aplicación.
- **Beneficio:** Aumenta la eficiencia y reduce costos.

## 4. S3 Select y Glacier Select
- **S3 Select:**
  - **Tipos de Datos:** CSV, JSON, Parquet.
  - **Definición:** Permite ejecutar consultas SQL sobre objetos en S3, extrayendo solo los datos necesarios.
  - **Casos de Uso:** Análisis de logs, procesamiento de big data.
  - **Beneficio:** Reducción de tiempos y costos de transferencia.

- **Glacier Select:**
  - **Tipos de Datos:** CSV, JSON, Parquet.
  - **Definición:** Similar a S3 Select, pero para datos almacenados en S3 Glacier.
  - **Casos de Uso:** Auditorías, análisis retrospectivo.
  - **Beneficio:** Acceso económico y rápido a datos archivados sin restauraciones completas.

## 5. Etiquetas y Metadatos de Objetos S3
- **Definición:** Etiquetas son pares clave-valor asignados a objetos, mientras que los metadatos son información adicional sobre los objetos.
- **Casos de Uso:** Gestión de acceso, clasificación, búsqueda y organización de datos.
- **Interrelación:** Las etiquetas y metadatos facilitan la gestión de datos a gran escala.
- **Analogía:** Como etiquetas y notas adhesivas en un archivo físico.
- **Beneficio:** Mejora la organización y administración de los datos.

### Metadatos Creado por el Usuario y Metadatos Creado por Objetos S3
- **Metadatos Creado por el Usuario:**
  - **Definición:** Metadatos personalizados definidos por el usuario al subir un objeto.
  - **Ejem
