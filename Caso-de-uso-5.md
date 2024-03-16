| Campo | Información|
|--------|-----------|
| Nombre | Generar turno|
| Descripción | Una vez generado el archivo de texto con la información de la cita, este se ejecutara mediante script en persistencia en una tabla llamada "citas", donde se guardara toda la información de la cita (Nombre del cliente, Id del cliente, Fecha y lugar de la cita) y cuando se vaya a guardar se deberá generar el turno de la cita con un formato alfanumérico: (Letra)-(Numero). |
|Datos Entrada | información de la cita: sede,servicio,hora|
|Datos salida| |
| Actor | Sistema |
| Requerimiento base | RQ-06 |
| Precondiciones | el cliente tiene que estar registrado,y haber diligenciado todos los campos para la asignación de citas|
| Postcondiciones |queda almacenado en persistencia la cita con un numero de cita  asignado|
| Mockup| N/A|

-------
## Flujo

|Actor|Sistema|
|-------------------|-----------------|
|||

----------
## Excepciones
|Pasos| Solución|
|-----|--------|
