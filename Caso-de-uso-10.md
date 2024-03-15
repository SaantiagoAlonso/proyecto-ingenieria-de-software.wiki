| Campo | Información|
|--------|-----------|
| Nombre |Notificar Cierre Automático de Cita |
| Descripción |permite al sistema enviar una notificación por correo electrónico al cliente que ha perdido su cita debido a su ausencia en los tiempos establecidos. El sistema realiza un seguimiento de las citas programadas y verifica si el cliente se presentó en el tiempo programado. En caso de que el cliente no se presente a la cita en el horario acordado, el sistema genera automáticamente un correo electrónico de notificación utilizando la dirección de correo electrónico proporcionada durante la programación de la cita. 
| Datos salida |correo electrónico con notificación de cierre | 
| Actor |Cliente|
| Requerimiento base |RQ-06|
| Precondiciones ||

-------
## Flujo

|Actor|sistema|
|-------------------|-----------------|
||1. el sistema espera 3 min para cambiar el estado de la cita|  
||2.se envía un correo al cliente indicando que su cita se ha perdido|


----------
## excepciones
|pasos|solucion|
|-----|--------|
|||