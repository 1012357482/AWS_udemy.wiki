# aws CICD

Hacer push del código y desplegarlo en producción CICD.

- Integración Continua (CI): Es el proceso de automatizar la integración del código de múltiples desarrolladores en un repositorio compartido. Cada cambio se verifica mediante la construcción y pruebas automáticas. 

- Entrega Continua (CD): Es el proceso de automatizar la entrega de cambios de código a un entorno de producción. Incluye pruebas adicionales y aprobaciones manuales antes del despliegue. 

- Despliegue Continuo: Similar a la entrega continua, pero sin necesidad de aprobaciones manuales. Los cambios se despliegan automáticamente en producción.

- AWS CodeCommit: Un servicio de control de versiones que permite almacenar y gestionar el código fuente en repositorios Git seguros.

AWS CodePipeline: Orquesta el flujo de trabajo de CI/CD, integrando servicios como CodeCommit, CodeBuild y CodeDeploy. 

AWS CodeBuild: Compila el código fuente, ejecuta pruebas y produce artefactos listos para el despliegue. 

AWS CodeDeploy: Automatiza el despliegue de aplicaciones en varios servicios de AWS, como EC2, Lambda y ECS.