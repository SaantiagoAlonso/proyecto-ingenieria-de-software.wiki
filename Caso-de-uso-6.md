| Campo | Información|
|--------|-----------|
| Autor | Daniel Andrade |
| Nombre | Terminar Cita |
| Descripción | El empleado termina una cita después de brindar el servicio correspondiente y el sistema automáticamente lo vuelve a marcar en estado disponible.|
| Datos salida | Confirmación de fin de la cita.|
| Actor | Empleado |
| Requerimiento base | RQ-06 |
| Precondiciones | El empleado esta en estado ocupado.|
| Postcondiciones | La cita se marca como terminada.|
| Mockup| N/A|

## FLUJO
|Actor |Sistema |
|-----|----|
|1. Da clic en el botón terminar cita.|  |
|    |2. Marcar la cita como terminada.|
|   |3. Cambiar el estado del empleado como disponible.|

## EXCEPCIONES
|pasos|solucion|
|---|---|
|1. Desconexión con el sistema. | Generar una advertencia de desconexión.|