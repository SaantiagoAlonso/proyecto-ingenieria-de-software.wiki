| Campo | Información|
|--------|-----------|
| Nombre | Enviar Confirmación por Correo Electrónico|
| Descripción | Este caso de uso permite al sistema enviar automáticamente un correo electrónico de confirmación al cliente con los detalles de la cita tales como hora,sede,servicio, después de que se ha asignado un turno.|
| Datos salida | Confirmación de cita por medio del correo electrónico.|
| Actor | Sistema |
| Requerimiento base | RQ-09|
| Precondiciones | El Cliente proporciono un Correo Electrónico. Se ha asignado la cita al cliente.|
| Postcondiciones ||
| Mockup| N/A|

-------
## Flujo

|Actor|sistema|
|-------------------|-----------------|
|1.hace clic sobre confirmar cita|| 
||2.se muestra un mensaje en pantalla 'se ha asignado correctamente la cita revise su correo para ver la confirmación de la cita'|
||3.se envía un correo con los datos de hora, fecha y sede|


----------
## excepciones
|pasos|solucion|
|-----|--------|
|2.no se muestra el mensaje |Generar un mensaje en un popup("datos inválidos ")|