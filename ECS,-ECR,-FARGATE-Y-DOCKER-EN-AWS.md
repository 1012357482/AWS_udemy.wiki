# Resumen de Conceptos para la Certificación AWS Developer Associate

## 1. Introducción a Docker
- **¿Qué es?** Plataforma que permite crear, desplegar y ejecutar aplicaciones en contenedores.
- **¿Para qué es?** Asegura que las aplicaciones se ejecuten de manera consistente en diferentes entornos.
- **Caso de uso:** Implementación de microservicios.
- **Ventajas:** Portabilidad, aislamiento, escalabilidad.
- **Desventajas:** Curva de aprendizaje, complejidad en orquestación.
- **Analogía:** Una caja que contiene todo lo necesario para una receta.
### Aspectos importantes.
+ Varios contenedores en una mismo servidor.
+ Doker
      + Imagen: Fichero que permite la creación de un contenedor, la imagen se almacena en un repositorio(Docker Hub(público),  Aws ECR(Repo privado ó publico si se usa la galeria pública), )
      +  Diferencia con una maquina virtual: muchos contenedores comparten un mismo servidor, i.e los recursos se comparten con el host.
      + Dockerfile: Fichero que permite crear una imagen, Estas instrucciones especifican cómo se debe configurar el entorno dentro del contenedor, incluyendo qué sistema operativo usar, qué aplicaciones instalar, y cómo configurar las aplicaciones. 
             + Paso 1 se toma el docker file y se le aplica un comando build 
             + Paso 2 ce una imagen docker se le aplica un comando push
             + Paso 3 se agrega a un repositorio Docker.  
             + Paso 4 se puede ejecutar un comando pull para recuperar la imagen del repositorio 
             + Paso 5 se ejecuta comando run en la iamgen y se crea un contenedor.
       + Gestion de contenedores en aws 
            + ECS: Plataforma de contenedores propia de amazon para su despliegue y gestión, mas simple que el uso de kubernetes.
            + EKS: Kubernetes administrado por amazon código abierto
            + Fargate: Plataforma de contenedores sin servidor propía de Amazon es servless, evita el uso de ECS.
            + ECR: Almacena imagenes de contenedores.


## 2. Amazon ECS (Elastic Container Service)
- **¿Qué es?** Servicio de orquestación de contenedores en AWS.
- **¿Para qué es?** Gestiona la infraestructura para despliegue y gestión de contenedores.
- **Caso de uso:** Despliegue de aplicaciones distribuidas.
- **Ventajas:** Integración con AWS, alta disponibilidad, flexibilidad.
- **Desventajas:** Complejidad en grandes despliegues.
- **Analogía:** Un director de orquesta para contenedores.
### Aspecto importantes.
    + Tipo de lanzamiento EC2: se debe aprovisonar la infraestructura que son isntancias EC2, cada 
                               + Cada instancia EC2 debe ejecutar el Agentes ECS, para registrarse en el cluster ECS.
                               + AWS se encarga de iniciar o detener los contenedores.
    + Tipo de lanzamiento Fargate: 
                               + Se crean definicione de tareas(ejemplo cuanta RAM, cuanta CPU )
                               + Es Serveless.
                               + AWS ejecuta las tareas ECS por mi.

## 3. ¿Qué es la UI de ECS?
- **¿Qué es?** Interfaz gráfica para gestionar ECS.
- **¿Para qué es?** Facilita la gestión y visualización de recursos ECS.
- **Ventajas:** Acceso rápido, visualización clara.
- **Desventajas:** Menor control comparado con CLI.
### Aspecto importantes.
    + Permite lanzar contenedores Docker en AWS.
    + 

## 4. Cambios en la UI de ECS
- **¿Qué son?** Mejoras continuas en la UI para una mejor experiencia de usuario.
- **¿Por qué son importantes?** Facilitan la gestión eficiente de ECS.

## 5. ECS Autoescalado
- **¿Qué es?** Ajuste automático de instancias de tareas según la demanda.
- **¿Para qué es?** Gestiona el rendimiento al escalar recursos según necesidades.
- **Ventajas:** Mejora en rendimiento y costos.
- **Desventajas:** Configuración compleja, riesgo de escalado excesivo.
### Aspecto importantes.

## 6. ECS Actualizaciones Continuas
- **¿Qué es?** Actualizaciones de servicios sin interrumpir la disponibilidad.
- **¿Para qué es?** Mantiene los servicios actualizados sin tiempos de inactividad.
- **Ventajas:** Sin tiempos de inactividad.
- **Desventajas:** Requiere configuración cuidadosa.
### Aspecto importantes.

## 7. ECS Arquitectura de Soluciones
- **¿Qué es?** Estructura de servicios, tareas y clústeres en ECS.
- **¿Para qué es?** Optimización para rendimiento, seguridad y escalabilidad.
- **Caso de uso:** Aplicaciones de microservicios.
### Aspecto importantes.

## 8. Definición de Tareas de Amazon ECS (Inmersión Profunda)
- **¿Qué es?** Archivo JSON que describe cómo ejecutar un contenedor.
- **¿Para qué es?** Estandariza la ejecución de contenedores.
- **Ventajas:** Consistencia en el despliegue.
- **Desventajas:** Complejidad en aplicaciones con muchas dependencias.
### Aspecto importantes.

## 9. Amazon ECS Colocación de Tareas
- **¿Qué es?** Cómo ECS decide en qué instancias ejecutar tareas.
- **¿Para qué es?** Optimiza el uso de recursos en el clúster.
- **Ventajas:** Mejor uso de recursos.
- **Desventajas:** Configuración compleja en casos avanzados.
### Aspecto importantes.

## 10. Amazon ECR (Elastic Container Registry)
- **¿Qué es?** Servicio para almacenar y gestionar imágenes de contenedores.
- **¿Para qué es?** Almacena y versiona imágenes de forma segura.
- **Ventajas:** Integración con ECS y EKS, seguridad.
- **Desventajas:** Costos de almacenamiento.
- **Analogía:** Una biblioteca digital para imágenes de contenedores.
### Aspecto importantes.

## 11. Visión General de AWS Copilot
- **¿Qué es?** Herramienta CLI que facilita la creación y gestión de aplicaciones en contenedores.
- **¿Para qué es?** Simplifica el desarrollo de aplicaciones en contenedores.
- **Ventajas:** Facilidad de uso, automatización.
- **Desventajas:** Puede ser limitado para usuarios avanzados.
### Aspecto importantes.

## 12. AWS Copilot
- **¿Qué es?** Herramienta para desplegar aplicaciones en contenedores usando ECS y Fargate.
- **¿Para qué es?** Reduce la complejidad de despliegue y gestión de aplicaciones.
- **Caso de uso:** Desarrollo rápido de aplicaciones.
- **Ventajas:** Despliegue sencillo, integración con AWS.
- **Desventajas:** Menor flexibilidad en casos complejos.
### Aspecto importantes.

## 13. Amazon EKS (Elastic Kubernetes Service)
- **¿Qué es?** Servicio administrado para ejecutar Kubernetes en AWS.
- **¿Para qué es?** Orquestación de contenedores a gran escala.
- **Caso de uso:** Migración a la nube de sistemas Kubernetes on-premise.
- **Ventajas:** Orquestación potente, integración con AWS.
- **Desventajas:** Mayor complejidad, requiere conocimiento de Kubernetes.
- **Analogía:** Un sistema operativo que gestiona la ejecución de contenedores.
### Aspecto importantes.


## 14. AWS Fargate
- **¿Qué es?** Servicio de computación sin servidor que permite ejecutar contenedores sin gestionar la infraestructura subyacente.
- **¿Para qué es?** Ejecuta contenedores sin necesidad de administrar instancias EC2.
- **Caso de uso:** Despliegue de microservicios donde no se desea gestionar servidores.
- **Ventajas:** Simplificación operativa, pago por uso.
- **Desventajas:** Costos más altos en comparación con EC2 en algunos escenarios.
- **Analogía:** Un chef que cocina la receta por ti, sin que tengas que preocuparte por los utensilios.
### Aspecto importantes.
