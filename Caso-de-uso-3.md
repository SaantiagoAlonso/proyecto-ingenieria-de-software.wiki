| Campo | Información|
|--------|-----------|
| Nombre | Verificar Disponibilidad|
| Descripción | Permite al sistema verificar la disponibilidad de horarios para un servicio y una sede seleccionados por el cliente al solicitar una cita.|
| Datos salida | Confirmación de disponibilidad.|
| Actor | Sistema |
| Requerimiento base | RQ-02|
| Precondiciones | El cliente ha solicitado una cita, Se ha seleccionado un servicio y una sede.|
| Postcondiciones | Se confirma la disponibilidad de horarios para el servicio y la sede seleccionados.|
| Mockup| N/A|


-------
## Flujo

|Actor|sistema|
|-------------------|-----------------|
|1. Selecciona la sede y el servicio requerido.||  
||2. Se muestra una lista con los horarios disponibles|
|3. Hace clic sobre el horario que desea||


----------
## excepciones
| pasos| solución|
|-----|--------|
|2.no se genera la lista de horarios disponibles |Generar un mensaje en un popup ("no hay horarios disponibles para esta sede")|