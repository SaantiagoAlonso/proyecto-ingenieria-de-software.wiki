| Campo | Información|
|--------|-----------|
| Nombre | Solicitar Cita|
| Descripción | permitir al cliente solicitar una cita (dando clic en un botón) para recibir un servicio a escoger ,después el cliente escogerá la sede tendrá 4 opciones (norte, sur centro, aeropuerto) y para servicio tendrá 3 opciones (servicio de caja, asesoría, obtener nuevos productos). El sistema busca en la base de datos del sistema los horarios que se encuentren ocupados para un servicio y una sede seleccionados por el cliente al solicitar una cita. luego devuelve en forma de calendario los horarios disponibles para ese servicio, teniendo en cuenta que el horario de atención es de 8am a 4pm y la duración promedio por cita es de 30 minutos|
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
|1. Hace clic sobre botón generar cita||  
||2. Se genera una ventana para que el cliente pueda determinar sede, servicio|
|3. El sistema busca en persistencia disponibilidad  de horarios para la sede y servicio seleccionado por el cliente  ||
||4.Muestra al cliente los horarios disponibles para la sede y servicio seleccionado|
||5. El sistema reserva la hora|

----------
## Excepciones
|Pasos| Solución|
|-----|--------|
|2. No se genera la ventana para determinar sede,  servicio|Generar un mensaje en un popup("sistema caído intente mas tarde ")|
