| Campo | Información|
|--------|-----------|
| Nombre | Seleccionar cita|
| Descripción | Cuando el cliente seleccione una hora, se habilitara un botón llamado generar turno al hacer clic, se formateara la información de la cita de la siguiente forma: Nombre: x Documento: x Fecha y Hora: yyyy-MM-dd mm:ss Sede: x Servicio: x. y la digitara en un archivo de texto, |
| Datos entrada | hora en que el cliente dese tomar la cita|
| Datos salida | Detalles del turno asignado (hora, servicio, sede, empleado).|
| Actor | Cliente|
| Requerimiento base |RQ-06|
| Precondiciones | El sistema ya genero los horarios disponibles|
| Postcondiciones | En persistencia se reserva el espacio de la cita|
| Mockup| N/A|

-------
## Flujo

|Actor|Sistema|
|-------------------|-----------------|
|1.el cliente hace clic sobre seleccionar horario||
||2. El sistema muestra los horarios en una lista seleccionable .|
|3. El cliente elije el que mas guste||
|4.el ciente hace clic sobre confirmar  ||
||3. El sistema recibe esa información y la guarda en persistencia|  


----------
## Excepciones
| Pasos| Solución|
|-----|--------|
|1. no se muestran horarios|se genera un mensaje "no hay disponibilidad de citas"|