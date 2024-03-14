| Campo | Información|
|--------|-----------|
| Nombre | Solicitar Cita|
| Descripción | permitir al cliente por medio de un botón solicitar una cita; el cliente deberá que elegir una sede (tendrá 4 opciones: norte, sur centro, aeropuerto) y un servicio (tendrá 3 opciones: servicio de caja, asesoría, obtener nuevos productos). El sistema filtra en persistencia la información de los horarios disponibles por la sede seleccionada, y luego por servicio también seleccionado. luego devuelve esa información en forma de calendario donde se verán los horarios disponibles para ese servicio, teniendo en cuenta que el horario de atención es de 8am a 4pm y la duración promedio por cita es de 30 minutos|
| Datos Entrada | Sede y Servicio |
| Datos salida | Fecha, hora, sede, servicio |
| Actor | Cliente |
| Requerimiento base | RQ-03 |
| Precondiciones | El cliente debe estar autenticado.|
| Postcondiciones | |
| Mockup| N/A|

-------
## Flujo

|Actor|Sistema|
|-------------------|-----------------|
|1. Hace clic sobre botón generar cita.||  
||2. Se genera una ventana para que el cliente pueda determinar sede y servicio.|
|3. El cliente selecciona en las casillas la sede y el servicio.||
||4. El sistema busca en persistencia disponibilidad de horarios para la sede y servicio seleccionado por el cliente.  ||
||5.Muestra al cliente los horarios disponibles para la sede y servicio seleccionado.|
|6. El cliente escoge la hora que mas guste.||
||7. El sistema reserva la hora.|

----------
## Excepciones
|Pasos| Solución|
|-----|--------|
|2. No se genera la ventana para determinar sede,  servicio|Generar un mensaje en un popup("sistema caído intente mas tarde ")|