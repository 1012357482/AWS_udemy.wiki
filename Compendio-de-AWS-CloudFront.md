## Visión General de CloudFront

**Definición:** 
AWS CloudFront es un servicio de red de distribución de contenido (CDN) que entrega datos, videos, aplicaciones y APIs a los usuarios de manera rápida y segura. Utiliza una red global de edge locations para minimizar la latencia al entregar el contenido desde ubicaciones más cercanas a los usuarios.

**Funcionamiento:**
- **Distribución:** Define la configuración de entrega de contenido a través de CloudFront.
- **Edge Locations:** Son servidores distribuidos globalmente donde CloudFront almacena en caché el contenido.
- **Origen:** El servidor desde donde CloudFront obtiene el contenido original si no está en caché.
              : Los tipos de origen pueden ser, buckets S3, y cualquier origen http como s3(sitios web estaticos), ALB.



**Caso de Uso:** 
Mejora la velocidad de carga de sitios web y aplicaciones distribuyendo contenido estático y dinámico a nivel global.

**Ventajas:** 
- Reducción de latencia.
- Integración con otros servicios de AWS.
- Seguridad con HTTPS, AWS Shield y AWS WAF.

**Desventajas:** 
- Costos adicionales por almacenamiento en caché y transferencias de datos.

## Almacenamiento en Caché y Políticas de Almacenamiento en CloudFront

**Definición:** 
CloudFront almacena en caché el contenido en edge locations, lo que permite una entrega rápida sin necesidad de volver al origen en cada solicitud. Las políticas de almacenamiento en caché controlan cuánto tiempo se mantiene el contenido en caché.

**Funcionamiento:**
- **TTL (Time-to-Live):** Determina cuánto tiempo se almacena el contenido en la caché antes de verificar si hay actualizaciones en el origen.
- **Políticas de Caché Personalizadas:** Permiten definir reglas específicas para el almacenamiento en caché, como cuándo y cómo invalidar la caché.
- Las políticas de cache se enfocan en detalles propios del almacenamiento de la cache como TTL(Tiempo de vida de un objeto en la cache).
      - Controla cómo y cuánto tiempo se almacena el contenido en las edge locations de CloudFront, optimizando el rendimiento para contenido estático.
- Política de petición de origen: Especifica que debe enviar al origen para hacer una solicitud, cuando Cloudfront no tiene un objeto en la cache. 
      - Controla qué información (como cabeceras, cookies y query strings) se envía al servidor de origen cuando CloudFront no tiene el contenido en caché, asegurando respuestas personalizadas o dinámicas. 
 HTTP(Tipos de cabezaras http que se pueden considerar), QueryStrings(Evalúa el contenido de las URL'S) además de las Cookies(Información sobre sesiones)

**Ventajas:** 
- Mejora de la velocidad y la eficiencia en la entrega de contenido.
- Reducción de la carga en el servidor de origen.

**Desventajas:** 
- Contenido desactualizado si el TTL es demasiado largo.

## Invalidaciones de CloudFront

**Definición:** 
La invalidación es el proceso de eliminar un objeto almacenado en caché en las edge locations de CloudFront antes de su expiración natural.

**Funcionamiento:**
- Se pueden solicitar invalidaciones para uno o varios objetos específicos, o para toda la caché de una distribución.
- Es útil cuando el contenido en el origen cambia y necesitas actualizar rápidamente lo que está en la caché.
- Invalidan la cache desde el origen.
- 

**Ventajas:** 
- Control preciso sobre el contenido almacenado en caché.
- Capacidad de actualizar contenido en tiempo real.

**Desventajas:** 
- Puede ser costoso si se realizan demasiadas invalidaciones.

## Comportamientos de la Caché en CloudFront

**Definición:** 
Los comportamientos de la caché en CloudFront definen cómo y cuándo se almacena en caché el contenido en las edge locations.

**Funcionamiento:**
- Se pueden configurar múltiples comportamientos para una distribución, cada uno con reglas específicas para diferentes rutas de URL.
- Permiten definir si un contenido se almacena en caché, cuánto tiempo se almacena y cómo se maneja el almacenamiento en caché de solicitudes dinámicas.

**Ventajas:** 
- Flexibilidad en la gestión del almacenamiento en caché.
- Optimización de la entrega de contenido basado en el tipo de usuario o solicitud.

**Desventajas:** 
- Configuración más compleja si tienes múltiples tipos de contenido.

## Integración de CloudFront con Application Load Balancer (ALB)

**Definición:** 
Integrar CloudFront con ALB permite utilizar CloudFront para la entrega global de contenido y ALB para balancear la carga de las solicitudes dinámicas entre instancias de backend.

**Funcionamiento:**
- CloudFront almacena en caché contenido estático y envía solicitudes dinámicas al ALB.
- ALB distribuye el tráfico entrante entre las instancias de backend.
- Funciona dejando por ejemplo el contenido estatico en las cache de las edgeloctions y temas que sean de contenido dinámico si se envían al origen(ALB o EC2).

**Caso de Uso:** 
Aplicaciones web que manejan contenido estático y dinámico, mejorando la eficiencia y escalabilidad.

**Ventajas:** 
- Escalabilidad global y rendimiento mejorado.
- Seguridad adicional mediante reglas de WAF y HTTPS.

**Desventajas:** 
- Costo y complejidad de configuración.

**Analogía:** 
Restaurante con autoservicio para platos comunes (CloudFront) y cocina principal para platos especiales (ALB).

## Restricciones Geográficas en CloudFront

**Definición:** 
CloudFront permite configurar restricciones geográficas para controlar el acceso al contenido basado en la ubicación geográfica del usuario.

**Funcionamiento:**
- Puedes permitir o bloquear el acceso desde ciertos países o regiones utilizando listas blancas o negras.
- Las restricciones se aplican a nivel de distribución y se configuran a través de políticas de geolocalización.
- Puede restringir quien accede a la distribución(Lista de permitidos y bloqueo).
- El país se dtermina utilizando una BD geo.ip
- Caso de uso: Leyes y derecho de autor.

**Ventajas:** 
- Control sobre dónde se distribuye tu contenido.
- Cumplimiento de regulaciones locales.

**Desventajas:** 
- Configuración adicional y posible impacto en la experiencia del usuario.

## URL Firmadas y Grupos de Claves en CloudFront

**Definición:** 
Las URL firmadas son enlaces temporales generados para proporcionar acceso controlado a recursos específicos en CloudFront. Los grupos de claves permiten gestionar las claves privadas utilizadas para crear estas URLs.

**Funcionamiento:**
- Las URLs firmadas se generan utilizando una clave privada y pueden incluir restricciones como tiempo de expiración o acceso limitado por IP.
- Los grupos de claves permiten rotar y gestionar múltiples claves privadas para mejorar la seguridad.
- URL Firmada: Acceso a archivos individuaales(URL por archivo).
      + Incluye caducidad de la URL
      + Incluye rangos de IP.
      + Firmas de confianza( qué cuentas de AWS pueden crear URL firmadas.)
      + Contenido compartido(película, música): que sea breve(minutos.)
      + Contenido privado( privado para el usuario): duración años.
- Cookie Firmada: Acceso a varios archivos y es reutilizable.

- Origin Access Control (OAC)  es una herramienta poderosa para asegurar que tus recursos en AWS, como S3 o EC2, sean accesibles solo a través de CloudFront, mejorando la seguridad y el control sobre cómo se distribuye y accede al contenido.

# Diferencias entre URL Firmada de CloudFront y URL Prefirmada de S3

## URL Firmada de CloudFront

### ¿Qué es?
Una **URL firmada de CloudFront** es una URL temporalmente autorizada que permite a un usuario acceder a un recurso distribuido a través de Amazon CloudFront, incluso si ese recurso está restringido o protegido. 

### ¿Cómo Funciona?
La URL firmada contiene un token que incluye:
- **Fecha de expiración:** Define hasta cuándo la URL es válida.
- **Firma digital:** Asegura que la URL no ha sido alterada.
- **Identificador de la clave:** Especifica qué clave privada se usó para firmar la URL.

CloudFront verifica esta firma y, si es válida y la solicitud está dentro del tiempo de expiración, permite el acceso al recurso.

### Casos de Uso
- **Contenido restringido:** Acceso a videos, documentos o archivos protegidos.
- **Eventos en vivo o streams:** Acceso temporal a streams de video.
- **Descarga de software:** Distribución controlada de software.

### Ventajas
- **Distribución global:** Entrega desde ubicaciones edge, mejorando la latencia.
- **Seguridad avanzada:** Protege contenido de accesos no autorizados.
- **Integración con políticas de restricción geográfica.**

### Desventajas
- **Complejidad en la configuración.**
- **Costo adicional por el uso de CloudFront.**

---

## URL Prefirmada de S3

### ¿Qué es?
Una **URL prefirmada de S3** es una URL que proporciona acceso temporal a un objeto en un bucket de Amazon S3. La URL incluye un token de autenticación que autoriza al usuario a realizar una acción específica.

### ¿Cómo Funciona?
Para generar una URL prefirmada de S3, especificas:
- **Acción permitida:** Puede ser `GET`, `PUT`, `DELETE`, etc.
- **Duración de la validez:** Tiempo durante el cual la URL es válida.
- **Firma digital:** Asegura que la URL fue generada por una fuente autorizada.

### Casos de Uso
- **Carga de archivos:** Permitir a los usuarios cargar archivos directamente a S3.
- **Descarga de archivos privados:** Proveer acceso a archivos en S3 que no son públicos.
- **Transferencia de datos entre servicios.**

### Ventajas
- **Simplicidad en la generación y uso.**
- **Flexibilidad en operaciones de lectura y escritura en S3.**
- **Costos bajos, sin intermediación de una CDN.**

### Desventajas
- **Mayor latencia:** No ofrece las ventajas de rendimiento de CloudFront.
- **Menos controles de acceso avanzados.**

---

## Diferencias Clave

| Característica                  | URL Firmada de CloudFront                              | URL Prefirmada de S3                        |
|---------------------------------|-------------------------------------------------------|---------------------------------------------|
| **Distribución del Contenido**  | A través de una CDN global (mejora latencia)           | Acceso directo al bucket S3                 |
| **Casos de Uso**                | Contenido protegido, distribución global               | Operaciones directas y temporales en S3     |
| **Costo**                       | Involucra costos de CloudFront                         | Solo incurre en costos de S3                |
| **Seguridad y Restricciones**   | Ofrece opciones de seguridad avanzadas                | Más básica en términos de seguridad         |

## Resumen
- **CloudFront URL Firmada:** Ideal para distribuir contenido protegido a nivel global con alta seguridad y rendimiento.
- **S3 URL Prefirmada:** Ideal para acceso temporal y directo a objetos en S3, con menor complejidad y costo.



**Caso de Uso:** 
Proveer acceso temporal a contenido exclusivo, como videos de pago o descargas de productos digitales.
- Distribución de cloud front que se quiere hacer privada.

**Ventajas:** 
- Seguridad mejorada y control sobre el acceso a contenido.
- Flexibilidad en la configuración de restricciones.

**Desventajas:** 
- Complejidad en la gestión de claves y configuración de URLs.

**Analogía:** 
Llave temporal que funciona solo durante un tiempo específico y para una puerta específica.

## Conceptos Avanzados de CloudFront

**Definición:** 
- Los conceptos avanzados de CloudFront incluyen características como políticas de caché personalizadas, integración con Lambda@Edge, y opciones avanzadas de seguridad como AWS Shield y WAF.

**Lambda@Edge y  CloudFront Functions**
Funcionalidades encargadas de ejecutar código en respuesta a eventos de cloudFront.
- **Lambda@Edge**: Se utiliza para tareas más robustas, acceso a la red. Soporta lenguajes(Pyton y Node.JS), 

- ** CloudFront Functions**: Capacidad de procesamiento livianda ideal para cargas livianas 

- hay tres clases de precio(Todas, todas menos las caras y solo las económicas.)
- De acuerdo a los comportamientos de la cache se puede enrutar a distintos orígenes, esto basado en un patrón de ruta(/*, /imagenes , etc), se puede enviar a varios destinos EC2.
- Multiples origenes: Se puede configurar tener varios origenes (ejemplo EC2 y S3) si falla un origen y le da código de respuesta al cloudfront se puede configurar de inmediato otro.

- CloudFront siempre valida primero la cache 
- Valida cada objeto  de la cacha mediante la clave de cache.
- Si se actualiza el origen, se debe tambien actualizar la cache, esto no se hace inmediatamente se debe hacer una invalidación de cache.
- Una forma de invalidar la cache es usar la api CreateInvalidation
- La clave de cache es un id, su estructura es hostname+ parte recurso url.
- La cache tiene un tiempo de duración el milisegundos se denomina timetolive(ttl)
- La cache puede estar basada en :
  - Cabeceras HTTP:  No se debe especificar alguna o se puede usar una lista blanca(ip's, dns, e-mail etc).
  - Cookies: no especifica cual, o lista blanca o inlcuir todas excepto
  - Strings de consulta: 
  - El ttl puede varia de 0 sgundos a 1 años uno establece el origen en algo llamado cache-contrl 

**Funcionamiento:**
- **Lambda@Edge:** Ejecuta funciones Lambda en las edge locations para personalizar la entrega de contenido. Deben ser creadas en us-east-1, Utilizada usualmente para respuestas y solicitudes del origen.
- **Políticas de Caché Personalizadas:** Permiten un control detallado sobre cómo y cuándo se almacena en caché el contenido ideal para solicitudes HTTP no tiene acceso a archivos.
- **AWS Shield y WAF:** Protegen contra ataques DDoS y amenazas de aplicaciones web.

**Ventajas:** 
- Personalización y seguridad mejorada.
- Optimización avanzada de la entrega de contenido.

**Desventajas:** 
- Mayor complejidad y costo.

## CloudFront Logs en Tiempo Real

**Definición:** 
CloudFront puede generar logs en tiempo real que proporcionan información detallada sobre las solicitudes realizadas a la distribución.

**Funcionamiento:**
- Los logs en tiempo real incluyen datos como la URL solicitada, el código de estado HTTP, y la ubicación geográfica del solicitante.
- Estos logs se pueden integrar con herramientas de análisis en AWS como CloudWatch o S3 para monitoreo y análisis.

**Ventajas:** 
- Monitoreo en tiempo real y visibilidad completa sobre el tráfico.
- Capacidad de respuesta rápida ante incidentes o problemas de rendimiento.

**Desventajas:** 
- Generación de gran cantidad de datos, lo que puede aumentar los costos de almacenamiento y procesamiento.

## Detalles Importantes para la Certificación AWS Developer Associate

- **Conceptos Clave:**
  - **CloudFront:** Funcionamiento general, edge locations, integración con otros servicios de AWS como ALB, S3, y Lambda@Edge.
  - **Políticas de Caché:** Configuración de TTL, invalidaciones, y comportamientos personalizados.
  - **Seguridad:** Uso de AWS WAF, Shield, y HTTPS para proteger las distribuciones de CloudFront.
  - **Restricciones Geográficas y URL Firmadas:** Control de acceso al contenido y manejo de grupos de claves.
  - **Monitoreo:** Uso de logs en tiempo real y herramientas de análisis como CloudWatch.

- **Recomendaciones:**
  - Familiarízate con la consola de CloudFront y cómo configurar distribuciones, invalidaciones, y políticas de caché.
  - Practica la configuración de URL firmadas y grupos de claves para entender cómo controlar el acceso al contenido.
  - Estudia la integración de CloudFront con otros servicios como S3 y ALB para comprender cómo optimizar la entrega de contenido a nivel global.

- **Conclusiones**
  - Las URL firmadas de CloudFront se utilizan habitualmente para distribuir contenido de pago a través de URL firmadas generadas dinámicamente.
  ## Par de Claves de CloudFront y Grupo de Claves de Confianza

### 1. Par de Claves de CloudFront

#### Definición:
Un par de claves de CloudFront consiste en una **clave pública** y una **clave privada** usadas para firmar URLs y cookies en CloudFront.

#### Por Qué:
- **Seguridad:** Protege el acceso a los recursos distribuidos por CloudFront.
- **Control de Acceso:** Permite definir políticas precisas de acceso.

#### Para Qué:
- **Generar URLs Firmadas:** Acceso controlado a recursos.
- **Generar Cookies Firmadas:** Control de acceso a múltiples recursos.

#### Casos de Uso:
1. **Protección de Contenido Premium:** Asegurar acceso solo a usuarios autorizados.
2. **Restricción Geográfica:** Control de acceso basado en la ubicación del usuario.

### 2. Grupo de Claves de Confianza

#### Definición:
Un grupo de claves de confianza es un conjunto de pares de claves públicas y privadas que CloudFront utiliza para verificar la autenticidad de URLs y cookies firmadas.

#### Por Qué:
- **Autenticación y Verificación:** Asegura que las firmas en las solicitudes sean válidas.
- **Escalabilidad:** Facilita la gestión y rotación de claves.

#### Para Qué:
- **Validar Firmas:** Verificación de firmas en URLs y cookies.
- **Gestión de Claves:** Administra y actualiza claves de manera eficiente.

#### Casos de Uso:
1. **Administración de Accesos a Contenido Dinámico:** Gestión segura en escenarios con múltiples pares de claves.
2. **Seguridad en Grandes Distribuciones:** Gestión eficiente de claves en implementaciones grandes.
 
