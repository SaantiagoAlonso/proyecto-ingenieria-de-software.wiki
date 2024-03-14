| Campo | Información|
|--------|-----------|
| Nombre | Seleccionar cita|
| Descripción | Cuando el cliente seleccione una hora, se habilitara un botón llamado generar turno al hacer clic, se formateara la información de la cita de la siguiente forma: Nombre: x Documento: x Fecha y Hora: yyyy-MM-dd mm:ss Sede: x Servicio: x. Luego en una ventana emergente saldrá un resumen con los datos de la cita (Fecha, hora, lugar, servicio, nombre del cliente, id del cliente) Y después digitara esa información en un archivo de texto, para luego ejecutarlo como script y almacenarlo en persistencia. |
| Datos entrada | hora seleccionada por el cliente. |
| Datos salida | Detalles del turno asignado (hora, servicio, sede, empleado), Archivo de texto con los datos.|
| Actor | Cliente|
| Requerimiento base |RQ-06|
| Precondiciones | El sistema ya genero los horarios disponibles|
| Postcondiciones | |
| Mockup| N/A|

-------
## Flujo

|Actor|Sistema|
|-------------------|-----------------|
|1.el cliente selecciona una hora en el horario.||
||2. Se habilita el botón de generar turno.|
|3. El cliente hace clic en el botón de generar turno||
||4.Se genera el archivo de datos|

----------
## Excepciones
| Pasos| Solución|
|-----|--------|
|1. no se muestran horarios|se genera un mensaje "no hay disponibilidad de citas"|