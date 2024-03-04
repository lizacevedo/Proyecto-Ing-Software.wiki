| Campo | Información|
| ------------- | ------------- | 
| Nombre| Crear campeonato |
| Autor| Lizeth Acevedo||
| Descripción| Este caso de uso permite a un usuario crear un nuevo campeonato en el sistema. |
| Datos de salida |Na |
| Actor| Usuario |
| Datos de entrada| Nombre del campeonato<br> Detalles de configuración del torneo (fecha de inicio y formato)|
| Datos de salida | Confirmación del registro del campeonato en el sistema. |
| Requerimiento base| NA|
| Precondiciones| El usuario ha iniciado sesión en el sistema y tiene los permisos adecuados para crear un campeonato.|
| Mockup| NA  |

Flujo 
--------------------
| Actor | Sistema|
| ------------- | ------------- | 
| 1. El usuario inicia el proceso haciendo clic en "Crear Campeonato".   |  |
| 2. Ingresa el nombre del campeonato y la configuración del torneo.|  |
| 3. Especifica los detalles del campeonato (fecha de inicio y formato)  |  |
|  4. Confirma la creación del campeonato.   |  |
|    |  5. El sistema valida la información y registra el campeonato. |
|    |  6. Se muestra un mensaje de confirmación al usuario.   |

Excepciones
-------------------
| Paso | Solución|
| ------------- | ------------- | 
| 2a. El usuario deja campos obligatorios en blanco. | El sistema muestra un mensaje indicando los campos obligatorios.|
| 5a. Si hay un error durante el registro. | El sistema muestra un mensaje de error y sugiere intentar nuevamente. |