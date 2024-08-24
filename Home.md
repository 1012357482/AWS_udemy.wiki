## Welcome to the AWS_udemy wiki!

# 1. Elastic load balancer y Auto escaling group.
 Para este tema se identifican los siguiente componentes. 
+ alta diponibilidad y escalabilidad
+ elastic load balancer
+ clasic load balancer
+ aplication load balancer
+ Network load balancer 
+ gateway load balancer
+ elb sessiones persistentes sticky sessions
+ elb balanceo de carga entre zonas
+ elb certificados ssl/tls
+ elb drenaje de conexiòn
+ auto escalig group
+ politicas de escalado autoescalig group
## 2. **Explícalo como si se lo Estuvieras Enseñando a un Niño**
   
La escalabilidad significa que una aplicación o sistema se puede adaptar a mayores cargas en su funcionalidad, se distinguen dos (Horizontal y vertical)
+ Escalabilidad vertical : Se aumentan características, ejemplo aumente capacidad de computa de una instancia, se usa en sistemas no distribuidos.
+ Escalado Horizontal : Se aumenta el número de instanacias/sistemas para una aplicación, es disribuida.
Ahora alta disponibilidad significa que una aplicación o sistema se ejecuta en al menos dos zonas de disponibilidad, su objetivo es sobrevivir a una perdida de centro de datos.

Los controles de salud se realizan en un puerto y ruta especifica.


Ahora un ELB y ASG ayudan son servicios de aws  a gestionar el aumento, disminución o terminación de las instancias.

### ELB
un ELB son servidores que reenvía el trafico a varios servidores(EC2) de forma descendente, i.e distribuye la carga, expone un unico punto de acceso DNS en vez de enviarla a una sola instancia, realiza comprobaciones periódicas de la salud, impone adherencia de cookies, tiene alta disponibliad entre zona y separa el tráfico público del privado. tampoen resibe solicitudes https. 

### ALB

Es un ELB que funciona en la capa 7 http, su destino puede ser ec2, contenedores etc.
Sus tabla de enrutamiento puede ser por:
+ url
+ host
+ cabeceras
Y apuntana a grupo de de destino(EC2'S o contenedores, lambda , ip ), son ideales para microservicios y contenedores.

Las comprobaciones de salud es a nivel de grupos de destino (target groups)

### NLB

Ahora estos dispositivo trabajan en la capa 4 usan protocolo TCP/UDP para redistribuir el trafic.

Su grupo objetivo son:
+ Ec2
+ Direcciones IP privadas.
+ Application Load balancer 

Sus controles de salud se hacen o soportan los protocolo TCP, HTTP y HTTPS.

### GLB

El gateway load balancer Opera en la capa 3, capa de red(Paquetes de IP)trabaja como un portero de un edificio que revisa absolutamente que todo lo que ingrese sea seguro
no le importa su destino solo le importa que lo que ingrese sea seguro. Puede administrar dispositivos virtuales de red de terceros.
(FIREWAL, IPS, IDS, PAYLOA), este inspecciona el tráfico.

Para las comprobaciones de salud, utiliza el protocolo **Geneve**, en el puerto 6081.

Sus grupos objetivos pueden ser:
+ Ec2
+ Direcciones IP privadas.
### Sesiones persistentes.
Un ELB, usa cokies de adherencia para recordar que clientes se direccione a un misma instancia.

### Balanceo de carga entre zonas.
Existe  el balance de carga entre zonas

### Finalmente..

ALB tiene el cruzado activado pero para el NLB y GLB esta desactivado y cobra su usuo.

+ Cruzado: se distribuye uniformemente entre todas las instancias independiente de la zona de disponibilidad.
+ No cruzada: se distribuye la carga de acuerdo a la asignación por nodo, es decir puede que sea igual para todas las instancias.

### Certificados SSL.
Acá los certificados se configuran en el ELB,  y para el ALB se puede adjuntar varios certificados SSL para múltiples dominios esto usando
el protocolo SNI, 

### ASG
Se refiere al aumento o disminución de recursos (ejm EC2) de acuerdo a las necesidades del sistema. 


### Políticas de escalados en los ASG.

## 3. **Revisa lo que No Entiendes**
  + Sólo el Network Load Balancer proporciona tanto un nombre DNS estático como una IP estática. Mientras que el Application Load Balancer proporciona un nombre DNS estático, pero NO una IP estática. El motivo es que AWS quiere que tu Elastic Load Balancer sea accesible mediante un endpoint estático, aunque cambie la infraestructura subyacente que gestiona AWS.

+ Cuando utilices un Application Load Balancer para distribuir el tráfico a tus instancias EC2, la dirección IP desde la que recibirás las peticiones serán las direcciones IP privadas del ALB. Para obtener la dirección IP del cliente, el ALB añade una cabecera adicional llamada X-Forwarded-For que contiene la dirección IP del cliente.

+ Cuando activas las comprobaciones de estado del ELB, tu ELB no enviará tráfico a instancias EC2 que no estén sanas (colapsadas).


+ Network Load Balancer proporciona el mayor rendimiento y la menor latencia si tu aplicación lo necesita.

+ Los Application Load Balancer *NO* soportan los protocolos TCP y UDP.

+ Los ALB pueden dirigir el tráfico a diferentes grupos de destino en función de la ruta URL, el nombre de host (hostname), las cabeceras HTTP y las strings de consulta.

+ No se pueden adjuntar IP elastticas a un ALB.

+ Los siguientes nombres de cookies están reservados por el ELB (AWSALB, AWSALBAPP, AWSALBTG).

+ Un aplication load balancer no le puede apuntar a un Grupo de destion que sea o network load balancer.

+ Cuando el Load Balancer entre zonas está activado, el ELB distribuye el tráfico uniformemente entre todas las instancias EC2 registradas en todas las AZ.

+ La indicación del nombre del servidor SNI es una función que permite a los Application Load Balancer y de los Network Load Balancer  cargar varios certificados SSL en una escucha.

+ La Indicación de Nombre de Servidor (SNI) te permite exponer varias aplicaciones HTTPS, cada una con su propio certificado SSL, en el mismo receptor. Más información: https://aws.amazon.com/blogs/aws/new-application-load-balancer-sni/

+ El Auto Scaling Group no puede superar la capacidad máxima (que hayas configurado) durante los eventos de escalado.

+ Puedes configurar el Auto Scaling Group para que determine el estado de las instancias EC2 basándose en las comprobaciones de estado del Application Load Balancer en lugar de en las comprobaciones de estado de EC2 (por defecto). Cuando una instancia EC2 no supera las comprobaciones de estado del ALB, se marcará como no saludable y se cerrará mientras el ASG lanza una nueva instancia EC2.

### Políticas de Escalado en Auto Scaling Groups

1. **Política de Escalado Simple (Simple Scaling):**
   - Escala el número de instancias en respuesta a la activación de alarmas de CloudWatch.

2. **Política de Escalado por Pasos (Step Scaling):**
   - Ajusta el número de instancias en niveles o pasos según umbrales específicos de métricas. Ejemplo si supera cierto uso i.e 70% se agregan nuevas instancias.

3. **Política de Escalado Programado (Scheduled Scaling):**
   - Ajusta el número de instancias en momentos específicos según un calendario predefinido.

4. **Política de Escalado Basada en Seguimiento de Destino (Target Tracking Scaling):**
   - Mantiene una métrica específica en un nivel objetivo ajustando automáticamente el número de instancias. uso promedio de cpu 50% por ejemplo


## 4. **Simplifica y Usa Analogías**
   

## 5. **Repite y Enseña**
  