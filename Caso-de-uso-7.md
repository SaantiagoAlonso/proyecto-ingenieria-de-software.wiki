| Campo | Información|
|--------|-----------|
| Nombre | Asignar cita a un empleado|
| Descripción | el sistema recibe la cita y hace los siguientes procedimientos: Filtrar por sede y luego servicio, luego mira por empleados disponibilidad horaria para asignarle la cita, el trabajador tendrá una tabla donde tiene 3 columnas (Hora/Estado: que tiene 2 posibles valores: Ocupado y libre/Turno) por cada media hora es una fila; después el sistema tendrá que buscar empleado por empleado en las filas de hora buscando la disponibilidad para la nueva cita que llego al sistema y cuando encuentre el espacio debe fijarse por la columna de la hora donde debe reemplazar el estado libre por estado ocupado y la columna de turno asignar el turno de la cita que llega.|
| Datos Entrada | Archivos de texto con datos de la cita. |
| Datos salida | N/A |
| Actor | Sistema |
| Requerimiento base | RQ-06|
| Precondiciones | Un cliente genero una cita. |
| Postcondiciones | Queda una cita asignada a un empleado. |
| Mockup| N/A|

-------
## Flujo

|Actor|sistema|
|-------------------|-----------------|
|1. el cliente diligencia los datos de la cita| |
|2. el cliente de clic sobre confirmar cita||
||3. el sistema valida que los datos sean validos|
||4. si los datos son validos se almacenan en la base de datos del sistema|

----------
## Excepciones
| Pasos| Solución|
|-----|--------|
|3. los datos no son validos|se genera una advertencia sobre el dato que es invalido|
|4. no se almacenan los datos|se genera un mensaje "fallo en conexión con el servidor"|