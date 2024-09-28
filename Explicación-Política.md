# Elementos de una Política JSON de IAM en AWS
## Elementos y sus Valores
 1. __Version__:
    * ```"2012-10-17"```: La versión más común y recomendada.
    * ```"2008-10-17"```: Una versión más antigua, menos común.
2. **Id**:
    * Cualquier cadena de texto que sirva como identificador único para la política.
3. **Statement**:
    * Un array de declaraciones (statements).
4. **Sid**:
    * Cualquier cadena de texto que sirva como identificador único para la declaración dentro de la política.
5. **Effect**:
    * ```"Allow"```: Permite la acción especificada.
    * ```"Deny"```: Deniega la acción especificada.
6. **Principal**:
    * ```"AWS"```: Especifica una cuenta, usuario o rol de AWS. Ejemplo: ```"arn:aws:iam::123456789012:user/Alice".```
    * ```"Service"```: Especifica un servicio de AWS. Ejemplo: "ec2.amazonaws.com".
    * ```"Federated"```: Especifica una entidad federada. Ejemplo: "cognito-identity.amazonaws.com".
7. **Action**:
    * Una o más acciones de servicio de AWS. Ejemplo: ```"s3:ListBucket"```, ```"ec2:StartInstances"```.
8. **Resource**:
    * ARN (Amazon Resource Name) de los recursos a los que se aplican las acciones. Ejemplo: ```"arn:aws:s3:::example_bucket"```, ```"arn:aws:ec2:region:account-id:instance/instance-id"```.
9. **Condition**:
    * Operadores: ```"StringEquals"```, ```"StringLike"```, ```"NumericEquals"```, ```"Bool"```, etc.
    * Claves de Condición: Dependen del servicio. Ejemplo para S3: ```"s3:prefix"```, ```"s3:x-amz-acl"```.
## Ejemplo de Política JSON con Valores
```json
JSON

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Stmt1",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:user/Alice"
      },
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::example_bucket",
      "Condition": {
        "StringEquals": {
          "s3:prefix": "home/"
        }
      }
    }
  ]
}
```
## Explicación de los Valores
+   **Version**: ```"2012-10-17"``` es la versión más reciente y recomendada.
+   **Sid**: ```"Stmt1"``` es un identificador único para esta declaración.
+   **Effect**: ```"Allow"``` permite la acción especificada.
+   **Principal**: ```"AWS": "arn:aws:iam::123456789012:user/Alice"``` especifica que la política se aplica al usuario Alice.
+   **Action**: ```"s3:ListBucket"``` permite la acción de listar el contenido del bucket S3.
+   **Resource**: ```"arn:aws:s3:::example_bucket"``` especifica el bucket S3 al que se aplica la acción.
+   **Condition**: ```"StringEquals": {"s3:prefix": "home/"}``` añade una condición que restringe la acción a objetos con el prefijo ```"home/"```.


