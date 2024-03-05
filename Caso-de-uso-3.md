| Campo | Información|
|--------|-----------|
| Nombre | Verificar Disponibilidad|
| Descripción | Este caso de uso permite al sistema verificar la disponibilidad de horarios para un servicio y una sede seleccionados por el cliente al solicitar una cita.|
| Datos salida | Confirmación de disponibilidad, Horarios disponibles para el servicio y la sede seleccionados.|
| Actor | Sistema |
| Requerimiento base | RQ-02|
| Precondiciones | El cliente ha solicitado una cita. Se ha seleccionado un servicio y una sede.|
| Postcondiciones | Se confirma la disponibilidad de horarios para el servicio y la sede seleccionados. Se muestra al cliente la lista de horarios disponibles.|
| Mockup| N/A|


-------
## Flujo

|Actor|sistema|
|-------------------|-----------------|
|1.hace clic sobre botón seleccionar hora||  
||2.se muestra una lista con los horarios disponibles|
|3. Hace clic sobre el horario que desea||


----------
## excepciones
|pasos|solucion|
|-----|--------|
|2.no se genera la lista de horarios disponibles |Generar un mensaje en un popup("no hay horarios disponibles para esta sede")|