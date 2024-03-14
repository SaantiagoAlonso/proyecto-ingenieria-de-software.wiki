| Campo | Información|
|--------|-----------|
| Nombre | Verificar Disponibilidad|
| Descripción | El sistema busca en la base de datos del sistema los horarios que se encuentren ocupados para un servicio y una sede seleccionados por el cliente al solicitar una cita. luego devuelve los horarios que quedan disponibles teniendo en cuenta que el horario de atención es de 8am a 4pm  |
| Datos Entrada |sede seleccionada por el cliente (norte, sur, centro o aeropuerto) y servicio( servicio de caja, asesoría, obtener nuevos productos.)|
| Datos salida |horarios disponibles y Confirmación de disponibilidad.|
| Actor | Sistema |
| Requerimiento base | RQ-03/4|
| Precondiciones | El cliente ha solicitado una cita, Se ha seleccionado un servicio y una sede.|
| Postcondiciones | Se confirma la disponibilidad de horarios para el servicio y la sede seleccionados.|
| Mockup| N/A|


-------
## Flujo

|Actor|Sistema|
|-------------------|-----------------|
|1. Selecciona la sede y el servicio requerido.||  
||2. Se muestra una lista con los horarios disponibles|
|3. Hace clic sobre el horario que desea||


----------
## Excepciones
| Pasos| Solución|
|-----|--------|
|2.no se genera la lista de horarios disponibles |Generar un mensaje en un popup ("no hay horarios disponibles para esta sede")|