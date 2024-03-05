| Campo | Información|
|--------|-----------|
| Nombre | Identificar Empleados Destacados|
| Descripción | Este caso de uso permite al sistema filtrar de los datos obtenidos, por cantidad de clientes atendidos, y obtener a los empleados que mas citas atienden|
| Datos salida | Empleados que mas citas atienden 
| Actor | Sistema|
| Requerimiento base |RQ-07|
| Precondiciones | El sistema debe tener acceso a los datos de las citas atendidas por cada empleado.|
| Postcondiciones ||
| Mockup| N/A|

-------
## Flujo

|Actor|sistema|
|-------------------|-----------------|
|1.el empleado atiende una cita cambia su estado (en proceso)||  
||2.el sistema contabiliza el cliente y el tiempo que demora en la cita(hasta que el empleado cambie la cita a cerrado)|
|3.el sistema guarda la información||
|4.se da clic en generar reporte||
||5. el sistema muestra una lista con los empleado que mas citas atienden |

----------
## excepciones
|pasos|solucion|
|-----|--------|
|||