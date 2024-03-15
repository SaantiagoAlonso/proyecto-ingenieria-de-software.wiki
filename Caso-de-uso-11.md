| Campo | Información|
|--------|-----------|
| Nombre | Inicio de cita|
| Descripción | El cliente asiste a la cita programada. El empleado, encargado de la atención, verifica la presencia del cliente y confirma su asistencia en el sistema por medio de un checkbox . Posteriormente, el empleado da inicio a la cita al cambiar el estado de la misma (usando para ello un boton), indicando que la atención ha comenzado. Este cambio de estado activa el seguimiento de tiempo para la duración de la cita y permite al sistema mantener un registro preciso del tiempo transcurrido durante la atención al cliente|
| Datos Entrada |Confirmación de presencia cliente enmarcando el checkbox |
| Datos salida | Cita iniciada.|
| Actor | Sistema |
| Requerimiento base | RQ-09 |
| Precondiciones | El cliente tenia una cita programada. |
| Postcondiciones | El empleado cambia de estado de libre a ocupado, la cita cambia de estado|
| Mockup| N/A|

-------
## Flujo

|Actor|sistema|
|-------------------|-----------------|
|1. el cliente asiste a caja||
|2. el empleado marca el checbox ||
|3. el empleado cambia el estado de la cita (en proceso) dando clic en un botón||
||3. el sistema empieza a contabilizar el tiempo|


----------
## Excepciones
| Pasos| Solución|
|-----|--------|
|||