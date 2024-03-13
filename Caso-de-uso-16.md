| Campo | Información|
|--------|-----------|
| Nombre |Generar reporte del empleado que menos citas atiende por servicio |
| Descripción |El sistema busca en persistencia el empleado que menos citas atiende por servicio y por sede. luego devuelve los datos obtenidos nombre del empleado ,identificación ,servicio ,cantidad de citas atendidas y sede luego estos datos se muestran en pantalla|
| Datos salida |tiempo promedio de las atenciones por servicio,empleado que más citas atiende,empleado que menos citas atiende,servicio mas prestado por sede|
| Actor | Empleado|
| Requerimiento base | RQ-08|
| Precondiciones | el sistema debe tener almacenados los datos (cantidad de servicios solicitados, tiempo de atención por cada cliente,cantidad de clientes atendidos por empleado)   |
| Postcondiciones | |
| Mockup| N/A|

-------
## Flujo

|Actor|sistema|
|-------------------|-----------------|
|1.hace clic sobre botón generar reporte||  
||2.se genera una ventana para visualizar datos y el reporte obtenido|
|3. Hace clic sobre descargar||
||4.se guarda en los archivos del computador el informe obtenido|

----------
## excepciones
|pasos|solucion|
|-----|--------|
|2.no se genera la ventana para visualizar datos y el reporte|Generar un mensaje en un popup("datos insuficientes")|