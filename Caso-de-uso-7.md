| Campo | Información|
|--------|-----------|
| Nombre | Generar Reportes|
| Descripción | Este caso de uso permite con la información recopilada por el sistema generar un reporte el cual especifique el servicio más utilizado por sede, El tiempo promedio de las atenciones por servicio por sede,Identificar el empleado que más citas atiende y el que menos ,identificar el servicio mas prestado por sede |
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
||4.se guarda en los archivos del del computador el informe obtenido|

----------
## excepciones
|pasos|solucion|
|-----|--------|
|2.no se genera la ventana para visualizar datos y el reporte|Generar un mensaje en un popup("datos insuficientes")|