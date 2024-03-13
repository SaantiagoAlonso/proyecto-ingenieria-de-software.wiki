| Campo | Información|
|--------|-----------|
| Nombre | Registrar Cliente|
| Descripción | Permitir a un cliente registrarse en el sistema diligenciando un formulario con la siguiente información: Nombre Completo, Numero de Identificación y Correo Electrónico, después el sistema debe hacer una validación en persistencia para verificar que la identificación del usuario no se encuentre en el sistema, después de la verificación, los datos quedaran guardados en el sistema para próximos registros. |
| Datos entrada | Nombre completo, numero de identificación, correo electrónico. |
| Datos salida | Un mensaje al usuario diciendo que el registro fue exitoso. |
| Actor | Cliente |
| Requerimiento base | RQ-02|
| Precondiciones | No existe un usuario con el mismo documento de identidad. |
| Postcondiciones | Queda la información de un nuevo usuario en el sistema. |
| Mockup| N/A|

## Flujo
|Actor | Sistema|
|----|----|
|1. El usuario diligencia el formulario | |
|  |  2. El sistema valida por numero de identificación |


----------
## Excepciones
| Pasos| Solución|
|-----|--------|
|2.no valida |Generar un mensaje ("datos no validos") revise los campos de información|