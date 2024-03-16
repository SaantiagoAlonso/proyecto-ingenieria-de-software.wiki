| Campo | Información|
|--------|-----------|
| Nombre | Cerrar Automáticamente Cita Inactiva|
| Descripción | Cuando una cita no se marca como iniciada 3 minutos después de la hora de inicio de la cita automáticamente se toma como cancelada y se procede a salirle una ventana al empelado para escribir observaciones de la cita, donde el podrá escribir que el cliente no se presento a la cita y marcar su estado como libre.|
| Datos salida | N/A | 
| Datos entrada | Mensaje de observaciones |
| Actor | Empleado |
| Requerimiento base | |
| Precondiciones | Haber transcurrido tres minutos. El empleado tiene una cita en esa hora. No presionar el botón de inicio de cita|
| Postcondiciones | Cambio de estado en el empleado |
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
