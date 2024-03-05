| Campo | Información|
|--------|-----------|
| Nombre |Notificar Cierre Automático de Cita |
| Descripción |Este caso de uso permite notificar al cliente por medio del correo electrónico suministrado que ha perdido su cita al no presentarse en los tiempos establecidos|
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