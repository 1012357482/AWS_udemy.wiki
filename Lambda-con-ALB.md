# Configuración de una Función Lambda con Application Load Balancer (ALB)

## Paso 1: Crear la Función Lambda
1. **Accede a la consola de AWS Lambda**.
2. **Crea una nueva función Lambda**:
   - Selecciona "Crear función".
   - Elige "Autor desde cero".
   - Asigna un nombre a tu función.
   - Selecciona el tiempo de ejecución (por ejemplo, Python, Node.js, etc.).
   - Configura los permisos necesarios.

## Paso 2: Crear un Target Group
1. **Accede a la consola de EC2**.
2. En el menú de navegación, selecciona "Target Groups".
3. Selecciona "Crear target group".
4. Configura el target group:
   - Tipo de destino: Selecciona "Lambda".
   - Nombre: Asigna un nombre a tu target group.
   - Selecciona la función Lambda que creaste anteriormente.
   - Configura las opciones adicionales según tus necesidades.

## Paso 3: Crear un Application Load Balancer (ALB)
1. **Accede a la consola de EC2**.
2. En el menú de navegación, selecciona "Load Balancers".
3. Selecciona "Crear load balancer".
4. Configura el ALB:
   - Tipo de load balancer: Selecciona "Application Load Balancer".
   - Nombre: Asigna un nombre a tu ALB.
   - Esquema: Selecciona "Internet-facing" o "Internal" según tus necesidades.
   - Configura las zonas de disponibilidad y los grupos de seguridad.

## Paso 4: Configurar Listeners y Reglas
1. **Configura un listener**:
   - Selecciona el protocolo y el puerto (por ejemplo, HTTP/80).
2. **Configura las reglas del listener**:
   - Añade una regla para redirigir el tráfico al target group que creaste.
   - Configura las condiciones y acciones según tus necesidades.

## Paso 5: Permisos para Invocar la Función Lambda
1. **Añade permisos para que el ALB pueda invocar la función Lambda**:
   - Utiliza el comando `add-permission` de AWS CLI:
     ```bash
     aws lambda add-permission --function-name <nombre-de-tu-función> --statement-id <id-de-la-declaración> --action "lambda:InvokeFunction" --principal "elasticloadbalancing.amazonaws.com" --source-arn <arn-del-target-group>
     ```

## Paso 6: Probar la Configuración
1. **Prueba tu configuración**:
   - Accede al DNS del ALB y verifica que las solicitudes se redirigen correctamente a la función Lambda.

Para más detalles, puedes consultar la documentación oficial de AWS.
