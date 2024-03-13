| Campo | Información|
|--------|-----------|
| Nombre | Reservar Cita en base de datos|
| Descripción | El sistema recibe la información de la cita programada por el cliente como nombre del cliente , sede seleccionada (norte sur,centro aeropuerto), hora y servicio estos datos deben ser  almacenados  en persistencia.|
| Datos Entrada | nombre del cliente, sede, hora ,servicio |
| Datos salida | |
| Actor | Sistema |
| Requerimiento base | RQ-06|
| Precondiciones | Un cliente genero una cita. |
| Postcondiciones | Queda la cita en persistencia. |
| Mockup| N/A|

-------
## Flujo

|Actor|sistema|
|-------------------|-----------------|
|1. el cliente diligencia los datos de la cita| |
|2. el cliente de clic sobre confirmar cita||
||3. el sistema valida que los datos sean validos|
||4. si los datos son validos se almacenan en la base de datos del sistema|

----------
## Excepciones
| Pasos| Solución|
|-----|--------|
|3. los datos no son validos|se genera una advertencia sobre el dato que es invalido|
|4. no se almacenan los datos|se genera un mensaje "fallo en conexión con el servidor"|