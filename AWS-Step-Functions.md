# AWS Step Functions

- Servicio que modela los flujos de trabajo(workflows) como máquinas de estado (una por flujo)
    - Cumplimiento de pedidos, procesamiento de datos.
    - Aplicaciones web, cualquier flujo de trabajo.
    - Es similar a un diagrama de flujo solo que acá se escribe o define en JSON
    - Inicia el flujo de trabajo con una llamada al SDK, API Gateway, Event Bridge.
## Estado de tareas

- Estas Step functions son un servicio de orquestación de procesos para ejecutar flujos de trabajo.
- Opciones para ejecutar
    - Invocación de servicios
        - Puede invocar una función lambda
        - Ejecuta un trabajo por lotes de AWS.
        - Ejecuta una tarea ECS y esperar a que se complete.
        - Insertar un elemento desde Dynamo DB
        - Publicar un mensaje en SNS, SQS
        - Lanzar otro flujo de trabajo de Step Functions.
       
    - Ejecutar una activdad
        - Una actividad es una tarea que se ejecuta fuera de Step Functions, pero que Step Functions coordina. 
        - Esto es útil cuando necesitas integrar procesos que no están directamente soportados por los servicios de AWS.
        - EC2, Amazon ECS, en las instalaciones
        - Las actividades preguntan a las steps funcion si esta trabajando 
        - Las actividades regresan los resultados a las step functios.

## Estados en Step Functions

- Choice
    - Testea una condición para enviar a una rama(o rama por defecto)
- Fail o Succeed
    - Detiene la ejecución con fallo o éxito
- Pass
    - Simplemente pasa su entrada a su salida o inyecta algún dato fijo, sin realizar trabajo.
- Wait
    - Proporciona un retraso durante un cierto tiempo o hasta un hora/fecha especifica.
- Map
    - Itera pasos dinámicamente
- Parallel
    - Inicia ramas paralelas de ejecución
 
## Flujo de trabajo visual en step functions

En el diagrama de flujo se evidencia en cada estado los siguiente colores
        -  verde: success
        - Failed: rojo
        - Cancelled: gris
        - In progress: Azul
## Tratamiento de errores en step funcions

- Un estado puede fallar por multiples escenarios:
    - Problemas de definición de la máquina de estado
    - Fallos de tareas
    - Problemas transitorios
- Utiliza Retry para reintentar el estado fallido.
- Utiliza Catch para caputra un excepción y transitar a la ruta de fallo 
- Código de error predefinidos.
        - States.ALL: coincide con cualquier nombre de error.
        - States.Timeout: la tarea se ejecutó más de TimeoutSeconds o no se recibió ningún heartbeat(señal de estar vivo)
        - State.TaskFailed: fallo de ejecución
        - State.Permissions: Privilegios insuficiente para ejecutar código 
- El estado puede informar de sus propios errores.
- Los catch: se evaluan de arriba a abajo y tienen las siguiente funcionalidades
        - ErrorEquals: valida si el error coincide con uno especifico.
        - Next: estado en la plantilla a donde se envia
        - ResultPath: ruta que determina qué entrada se envía al estado especificado en el campo Next.
# Tareas de Actividad vs Token de Tarea en AWS Step Functions

## Tareas de Actividad

**Definición**: Las tareas de actividad permiten que el trabajo se realice fuera de Step Functions, en un proceso externo conocido como **trabajador de actividad**.

**Funcionamiento**:
1. **Creación de la Actividad**: Se crea una actividad en Step Functions, generando un ARN único.
2. **Sondeo de la Actividad**: Un trabajador de actividad sondea Step Functions para obtener tareas utilizando el ARN de la actividad.
3. **Realización del Trabajo**: El trabajador realiza el trabajo necesario.
4. **Finalización de la Tarea**: El trabajador informa a Step Functions sobre el resultado utilizando el token de tarea.

**Casos de Uso**:
- Integración de procesos no soportados directamente por AWS Lambda.
- Tareas que requieren recursos específicos fuera de AWS.

## Token de Tarea

**Definición**: El token de tarea es un identificador único que permite pausar la ejecución de un flujo de trabajo hasta que se reciba una respuesta de un proceso externo.

**Funcionamiento**:
1. **Generación del Token**: Step Functions genera un token único y lo envía junto con la solicitud a un servicio externo.
2. **Pausa del Flujo de Trabajo**: Step Functions espera a que el servicio externo complete la tarea y devuelva el token.
3. **Retorno del Token**: El servicio externo devuelve el token junto con los resultados.
4. **Reanudación del Flujo de Trabajo**: Step Functions reanuda la ejecución del flujo de trabajo desde el punto donde se había pausado.

**Casos de Uso**:
- Manejo de tareas asíncronas y procesos que pueden tardar en completarse.
- Integración con servicios externos que requieren tiempo para completar tareas.

## Diferencias Clave

- **Tareas de Actividad**: Se enfocan en permitir que el trabajo se realice fuera de Step Functions, en procesos externos.
- **Token de Tarea**: Se utilizan para pausar y reanudar flujos de trabajo basados en la finalización de tareas externas.

## Analogía

Piensa en las tareas de actividad como un trabajador externo que realiza tareas específicas y luego informa sobre el resultado. El token de tarea es como un "ticket de espera" que permite pausar el flujo de trabajo hasta que el trabajador externo complete su tarea y devuelva el ticket. 
       -