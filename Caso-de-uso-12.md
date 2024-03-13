| Campo | Información|
|--------|-----------|
| Nombre | Terminar Cita |
| Descripción | El empleado termina una cita después de brindar el servicio correspondiente y el sistema automáticamente guarda los datos relacionados con la cita como nombre del empleado que atendió la cita, identificación del empleado, duración de la cita,observaciones  posteriormente el sistema  vuelve a marcar al empleado en estado disponible.|
| Datos salida | Confirmación de fin de la cita.|
| Actor | Empleado |
| Requerimiento base | RQ-11 |
| Precondiciones | El empleado esta en estado ocupado.|
| Postcondiciones | La cita se marca como terminada, se guardan datos relacionados con la cita en persistencia (duración de la cita, empleado que atando la cita ).|
| Mockup| N/A|

## FLUJO
|Actor |Sistema |
|-----|----|
|1. Da clic en el botón terminar cita.|  |
|    |2. Marcar la cita como terminada.|
|    |3. Guarda datos de la cita en persistencia (nombre del empleado que atendió la cita, identificación del empleado que atendió ,duración de la cita ).|
|   |4. Cambiar el estado del empleado como disponible.|

## EXCEPCIONES
|pasos|solucion|
|---|---|
|1. Desconexión con el sistema. | Generar una advertencia de desconexión.|