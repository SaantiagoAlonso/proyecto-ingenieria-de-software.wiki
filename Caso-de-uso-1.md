| Campo | Información|
|--------|-----------|
| Nombre | Registrar Cliente|
| Descripción | Permitir a un cliente registrarse en el sistema proporcionando la siguiente información : Nombre Completo, Numero de Identificación y Correo Electrónico) el cliente digitara estos campos en un formulario. |
| Datos salida | Confirmación de registro exitoso|
| Actor | Cliente|
| Requerimiento base | RQ-02|
| Precondiciones | N/A|
| Postcondiciones | |
| Mockup| N/A|

## Flujo
|Actor|Sistema|
|----|----|
|1. El usuario diligencia el formulario | |
|  |  2. El sistema valida |
||3. permite generar citas |

----------
## Excepciones
| Pasos| Solución|
|-----|--------|
|2.no valida |Generar un mensaje ("datos no validos") revise los campos de información|