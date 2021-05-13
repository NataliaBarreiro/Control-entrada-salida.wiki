### Parametrizar horario
## Identificación

|Campo|Información|
|-------|------|
|Nombre|Parametrizar horario|
|Descripción|  |
|Datos entrada| Cargo, hora entrada y hora salida | 
|Datos salida| N/A | 
|Actor| Usuario|
|Requerimiento base| RQ01 |
|Precondiciones| Se solicita ingresar los datos requeridos en pantalla. |
|Postcondiciones| Almacena por medio de un botón la parametrización del cargo, la hora de entrada y la hora de salida. |
|Mockup|![Mockup01](https://user-images.githubusercontent.com/79289640/118036003-a8b2ed80-b331-11eb-99a2-84b2588b75a1.png) | 

## Flujo

|Autor|Sistema|
|----|----|
|Ingresar cargo | | 
|Ingresar hora de entrada | | 
|Ingresar hora de salida | | 
|Dar clic en el botón "Parametrizar" | 1. Identificar que los campos no estén vacíos. |
| | 2. Validar el cargo que ingresó el usuario. |
| | 3. Reconocer que la hora de entrada sea menor que la hora de salida. |
| | 4. Reconocer que la hora de salida sea mayor que la hora de entrada. |
|Parametrizar los datos que se solicitaron en pantalla. | | 

## Excepciones

|Caso|Solución|
|----|----|
