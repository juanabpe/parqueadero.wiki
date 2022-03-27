**Registrar entrada y salida de vehículos**

**Identificación**

| Campo| Información|
| -----| ---- |
| Autor | Juanabpe - 27/03/2022 |
| Nombre | Registrar |
| Descripción | Construir una aplicación para la gestión de un Parqueadero. Se cuenta con 20 espacios para parqueo de vehículos. Se desea registrar la entrada y salida de un vehículo. Los datos para ingreso son placa, fecha y hora del ingreso, identificación del conductor. Para salir con la placa. |
| Datos entrada| nombre, identificación y fecha de Nacimiento del paciente, fecha de la cita y tipo de cita |
| Datos salida| N/A |
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![mockupmedicos](https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que la fecha de nacimiento menor a hoy|
| | 5. Validar la fecha de cita sea mayor a hoy|
| | 6. Validar el tipo de fecha según la edad del paciente|
| | 7. Generar el mensaje de creación de la cita. |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de crear cita|

—----------------------------- - *-- - - - - - 
