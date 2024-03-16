| Campo | Información|
|--------|-----------|
| Nombre | Enviar Confirmación por Correo Electrónico|
| Descripción | Una vez generado el archivo con la información del turno mediante un correo electrónico se enviara toda la información relacionada con la cita al cliente: Nombre,Id del cliente, Fecha y hora de la cita, fecha y hora de la solicitud, tipo de servicio y el turno asignado a esta.|
| Datos entrada | Nombre,Id del cliente, Fecha y hora de la cita, fecha y hora de la solicitud, tipo de servicio y turno.|
| Datos salida | N/A|
| Actor | Sistema |
| Requerimiento base | RQ-09|
| Precondiciones | El Cliente proporciono un Correo Electrónico, se ha generado el archivo de información de la cita.|
| Postcondiciones | Un correo de confirmación para el cliente. |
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