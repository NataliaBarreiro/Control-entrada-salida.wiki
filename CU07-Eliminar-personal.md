### Eliminar personal
## Identificación

|Campo|Información|
|-------|------|
|Autor | Natalia Barreiro |
|Nombre|Eliminar personal|
|Descripción| Eliminar el registro del personal por medio de un botón que debe generar un mensaje de confirmación para validar la eliminación definitiva del personal, posteriormente, se debe almacenar la información del usuario eliminado en una base de datos. |
|Datos entrada| Nombre completo, número de identificación, edad, cargo, fecha de vinculación, foto, rol a ejecutar. | 
|Datos salida| Mensaje de confirmación para eliminar definitivamente el usuario registrado. | 
|Actor| Jair Stiven Rodríguez|
|Requerimiento base| RQ07 |
|Precondiciones| Se solicita ingresar los datos requeridos en pantalla. |
|Postcondiciones| Eliminar la información del usuario mediante un botón establecido, así mismo, debe mostrar un mensaje de confirmación para ejecutar correctamente la acción que se solicita. |
|Mockup| ![Mockup07](https://user-images.githubusercontent.com/79289640/118041059-f6325900-b337-11eb-9596-c544c06c06cb.png)| 

## Flujo

|Autor|Sistema|
|----|----|
|1. Ingresar nombre completo. | |
|2. Ingresar número de identificación. | |
|3. Ingresar edad. | |
|4. Ingresar cargo. | | 
|5. Ingresar fecha de vinculación. | |
|6. Adjuntar foto.| |
|7. Ingresar rol a ejecutar. | |
|8. Dar clic en el botón "Eliminar". | 9. Identificar que los campos no estén vacíos.|
|10. Dar clic en el botón "Si" para confirmar la eliminación permanente. | 11. Eliminar permanentemente el usuario registrado. |
|12. Dar clic en el botón "No" para rechazar la eliminación permanente. | 13. Evita la acción de eliminar permanentemente el usuario registrado y se cierra la página inmediatamente. |

## Excepciones

|Caso|Solución|
|----|----|
