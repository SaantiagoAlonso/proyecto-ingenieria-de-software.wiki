| Campo | Información|
|--------|-----------|
| Nombre | Generar reporte del servicio mas usado por sede |
| Descripción |El sistema busca en persistencia he identifica los servicios más utilizados en cada una de las sedes. Una vez que se obtiene esta información, el sistema devuelve una lista con los datos obtenidos y posteriormente la presenta en pantalla en la sección de informes|
| Datos salida | servicio mas utilizado en cada sede |
| Actor | Empleado |
| Requerimiento base | RQ-12/13 |
| Precondiciones |debe haber datos en persistencia sobre las citas (servicio y sede )|
| Postcondiciones | |
| Mockup| N/A|

## FLUJO
|Actor |Sistema |
|-----|----|
|1. Da clic informes |  |
|    |2.el sistema realiza la búsqueda en persistencia|
|   |3. el sistema devuelve los datos y se muestran en pantalla  |

## EXCEPCIONES
|pasos|solucion|
|---|---|
|3.no se muestra nada en pantalla  |4. se muestra un mensaje en pantalla ("no hay datos suficientes")|