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
## 3. **Revisa lo que No Entiendes**
  
## 4. **Simplifica y Usa Analogías**
   

## 5. **Repite y Enseña**
  