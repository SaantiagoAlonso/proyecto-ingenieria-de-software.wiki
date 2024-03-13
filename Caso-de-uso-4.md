| Campo | Información|
|--------|-----------|
| Nombre | Seleccionar cita|
| Descripción | Permite al cliente seleccionar una hora para la cita para ello se mostrara una lista que se podrá desplegar al hacer clic sobre un botón . esta acción debe ocurrir después de que el sistema haya validado los horarios disponibles para la sede y el servicio escogido por el cliente |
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