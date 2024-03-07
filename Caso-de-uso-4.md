| Campo | Información|
|--------|-----------|
| Nombre | Seleccionar cita|
| Descripción | Permite al cliente seleccionar una hora para la cita. |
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
||1. El sistema muestra los horarios.|
|2. El cliente elije el que mas guste||
||3. El sistema recibe esa información y la guarda en persistencia|  


----------
## Excepciones
| Pasos| Solución|
|-----|--------|
|1. no se muestran horarios|se genera un mensaje "no hay disponibilidad de citas"|