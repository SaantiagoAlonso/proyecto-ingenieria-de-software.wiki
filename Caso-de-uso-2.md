| Campo | Información|
|--------|-----------|
| Nombre | Solicitar Cita|
| Descripción | Este caso de uso permite a un cliente solicitar una cita para recibir servicios el cliente podrá escoger la sede, hora  y servicio   del Banco DINER.|
| Datos salida | Confirmación de solicitud de cita, Detalles de la cita (hora, servicio, sede).|
| Actor | Cliente|
| Requerimiento base |RQ-02 |
| Precondiciones |El cliente debe estar autenticado|
| Postcondiciones | Se registra la solicitud de cita en el sistema, El cliente recibe una confirmación de la solicitud de cita , se reserva el turno y la hora|
| Mockup| N/A|

-------
## Flujo

|Actor|sistema|
|-------------------|-----------------|
|1.hace clic sobre botón generar cita||  
||2.se genera una ventana para que el cliente pueda determinar sede, hora y servicio|
|3. Hace clic sobre confirmar cita||
||4.se genera una ventana con texto "cita asignada,hora:00:00,sede:"",serviico:""|
||5. el sistema reserva la hora|

----------
## excepciones
|pasos|solucion|
|-----|--------|
|2.no se genera la ventana para determinar sede, hora y servicio|Generar un mensaje en un popup("sistema caído intente mas tarde ")|
