| Campo | Información|
|--------|-----------|
| Nombre | Generar reporte del tiempo promedio de cita por sede |
| Descripción | El sistema busca en persistencia los tiempo de atención de cada cita por sede y luego realiza un promedio. los promedios obtenidos por sede serán mostrados en pantalla |
| Datos salida |tiempo promedio de las atenciones por sede|
| Actor | Empleado|
| Requerimiento base | RQ-13|
| Precondiciones | el sistema debe tener almacenados los datos (cantidad de servicios solicitados, tiempo de atención por cada cliente,cantidad de clientes atendidos por empleado)   |
| Postcondiciones | |
| Mockup| N/A|

-------
## Flujo

|Actor|sistema|
|-------------------|-----------------|
|1.hace clic sobre botón generar reporte||
||2. el sistema hace la búsqueda en persistencia | 
||3.el sistema realiza promedio de tiempo de atención por cada sede| 
||3.se genera una ventana para visualizar datos|


----------
## excepciones
|pasos|solucion|
|-----|--------|
|2.no se genera la ventana para visualizar datos y el reporte|Generar un mensaje en un popup("datos insuficientes")|