**Registrar entrada y salida de vehículos**

**Identificación**

| Campo| Información|
| -----| ---- |
| Nombre | Salir vehículo|
| Descripción | Se desea registrar la salida de un vehículo del parqueadero. El dato para la salida es la placa.  |
| Datos entrada| placa. |
| Datos salida| Mensaje  "Puede retirar su vehículo" y el valor que debe pagar.|
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup |![Salir](https://user-images.githubusercontent.com/100535295/160715940-f877986b-4115-4682-a84b-7240045ec96c.jpg) 
![interfaz parqueadero](https://user-images.githubusercontent.com/100535295/168792281-91646590-b56a-4a6a-909a-107167fb010a.jpg)
|
| Autor | Juan Abril - 27/03/2022 |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| |4. Validar que la fecha sea igual a hoy|
| |5. Mostrar en pantalla el mensaje de éxito|  
