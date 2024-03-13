| Campo | Información|
|--------|-----------|
| Nombre | Solicitar Cita|
| Descripción | Permitir al cliente solicitar una cita (dando clic en el botón solicitar cita) para recibir servicios ,después el cliente  podrá escoger la sede tendrá 4 opciones (norte, sur centro, aeropuerto) y para servicio tendrá 3 opciones( servicio de caja, asesoría, obtener nuevos productos).|
| Datos Entrada | Sede y Servicio |
| Datos salida | N/A|
| Actor | Cliente|
| Requerimiento base |RQ-03 |
| Precondiciones | El cliente debe estar autenticado.|
| Postcondiciones | Se genera una solicitud para ver la disponibilidad de horarios.|
| Mockup| N/A|

-------
## Flujo

|Actor|Sistema|
|-------------------|-----------------|
|1. Hace clic sobre botón generar cita||  
||2. Se genera una ventana para que el cliente pueda determinar sede, hora y servicio|
|3. Hace clic sobre confirmar cita||
||4. Se genera una ventana con texto "cita asignada,hora:00:00,sede:"",serviico:""|
||5. El sistema reserva la hora|

----------
## Excepciones
|Pasos| Solución|
|-----|--------|
|2. No se genera la ventana para determinar sede, hora y servicio|Generar un mensaje en un popup("sistema caído intente mas tarde ")|
