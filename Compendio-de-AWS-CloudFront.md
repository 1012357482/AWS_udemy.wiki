## Visión General de CloudFront

**Definición:** 
AWS CloudFront es un servicio de red de distribución de contenido (CDN) que entrega datos, videos, aplicaciones y APIs a los usuarios de manera rápida y segura. Utiliza una red global de edge locations para minimizar la latencia al entregar el contenido desde ubicaciones más cercanas a los usuarios.

**Funcionamiento:**
- **Distribución:** Define la configuración de entrega de contenido a través de CloudFront.
- **Edge Locations:** Son servidores distribuidos globalmente donde CloudFront almacena en caché el contenido.
- **Origen:** El servidor desde donde CloudFront obtiene el contenido original si no está en caché.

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

**Caso de Uso:** 
Proveer acceso temporal a contenido exclusivo, como videos de pago o descargas de productos digitales.

**Ventajas:** 
- Seguridad mejorada y control sobre el acceso a contenido.
- Flexibilidad en la configuración de restricciones.

**Desventajas:** 
- Complejidad en la gestión de claves y configuración de URLs.

**Analogía:** 
Llave temporal que funciona solo durante un tiempo específico y para una puerta específica.

## Conceptos Avanzados de CloudFront

**Definición:** 
Los conceptos avanzados de CloudFront incluyen características como políticas de caché personalizadas, integración con Lambda@Edge, y opciones avanzadas de seguridad como AWS Shield y WAF.

**Funcionamiento:**
- **Lambda@Edge:** Ejecuta funciones Lambda en las edge locations para personalizar la entrega de contenido.
- **Políticas de Caché Personalizadas:** Permiten un control detallado sobre cómo y cuándo se almacena en caché el contenido.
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
