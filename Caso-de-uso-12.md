| Campo | Información|
|--------|-----------|
| Nombre |reservar cita en base de datos|
| Descripción |el cliente al haber generado la cita y confirmado los datos para la misma el sistema debe almacenar los datos (hora,servicio,sede,nombre del cliente ,correo , tipo de servicio)|
| Datos salida | Confirmación de registro exitoso|
| Actor |sistema |
| Requerimiento base | RQ-04, RQ-06
| Precondiciones |el cliente debe haber estar registrado y debe haber generado la cita|
| Postcondiciones | |
| Mockup| N/A|

## Flujo
|actor|sistema|
|----|----|
|1. El usuario da clic en confirmar cita | |
|  |  2. El sistema almacena los datos ingresados por el cliente en una tabla|


----------
## excepciones
|pasos|solucion|
|-----|--------|
|2.no se logra almacenar la informacion en la base datos |Generar un mensaje ("no hay conexión con la base de datos ")|