**Identificación**

| Campo| Información|
| -----| ---- |
| Nombre | Registrar salida del vehículo|
| Descripción | Se registra la salida de un vehículo del parqueadero. El dato para la salida es la placa, y debe mostrar el valor que debe pagar, el valor del minuto es 77 pesos.   |
| Datos entrada| placa. |
| Datos salida| Mensaje  "Puede retirar su vehículo" y el valor que debe pagar.|
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup | ![interfaz parqueadero](https://user-images.githubusercontent.com/100535295/168792281-91646590-b56a-4a6a-909a-107167fb010a.jpg)|
| Autor | Juan Abril - 27/03/2022 |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| |4. Validar que la fecha sea igual a hoy|
| |5. Mostrar en pantalla el mensaje de éxito|  ## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de crear cita

