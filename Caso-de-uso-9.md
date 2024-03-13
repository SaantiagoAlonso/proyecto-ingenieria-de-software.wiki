| Campo | Información|
|--------|-----------|
| Nombre | Cerrar Automáticamente Cita Inactiva|
| Descripción | Este caso de uso permite al sistema cerrar la cita después de 3 minutos de espera. después del cambio de estado de la cita, el empleado quedara como disponible|
| Datos salida |notificación al empleado de la cancelación de la cita | 
| Actor | Sistema|
| Requerimiento base |cerrar cita |
| Precondiciones | haber transcurrido tres minutos|
| Postcondiciones ||
| Mockup| N/A|

-------
## Flujo

|Actor|sistema|
|-------------------|-----------------|
||1. el sistema contabiliza 3 minutos | 
||2. el sistema cierra la cita ,cambia el estado de la cita| 

----------
## excepciones
|pasos|solucion|
|-----|--------|
