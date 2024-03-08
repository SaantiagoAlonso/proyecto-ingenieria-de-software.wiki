| Campo | Información|
|--------|-----------|
| Nombre | Asignar turno a empleado |
| Descripción | El sistema consulta a persistencia si hay citas sin programar a empleados y las programa. |
| Datos salida |  |
| Actor | Sistema |
| Requerimiento base | RQ-08 |
| Precondiciones | Hay citas en persistencia |
| Postcondiciones |  |
| Mockup| N/A|

-------
-------
## Flujo

|Actor| Sistema|
|-------------------|-----------------|
||1. el sistema verifica que empleado esta libre|
||2. obtiene las citas que están por ser atendidas|
||3. asigna la cita al empleado que esta libre (si hay mas de un empleado libre asignara aleatoriamente al empleado)|



----------
## Excepciones
| Pasos| Solución|
|-----|--------|
|||