| Campo | Información|
| ------------- | ------------- | 
| Nombre| Registrar Equipo |
| Autor| Lizeth Acevedo||
| Descripción| El administrador registra un nuevo equipo para participar en el campeonato, ingresando los datos del equipo como nombre, uniforme, técnico, dirección y estadio en el que jugará. |
| Datos de salida |Na |
| Actor| Usuario |
| Datos de entrada| Nombre del equipo<br> - Detalles del equipo: uniforme, técnico y estadio.  |
| Datos de salida | NA  |
| Requerimiento base| RQ-1  |
| Precondiciones| El administrador ha iniciado sesión en el sistema y tiene los permisos adecuados para registrar equipos. |
| Mockup| NA  |

Flujo 
--------------------
| Actor | Sistema|
| ------------- | ------------- | 
| 1. El administrador hace clic en "Registrar Equipo".   |  |
| 2. Ingresa el nombre del equipo y detalles relevantes (uniforme, técnico y estadio).|  |
| 3. Hace clic en "Guardar" o "Registrar".                    |  |
| |  4. El sistema valida la información y registra el nuevo equipo. |
|   | 5. Se muestra un mensaje de confirmación al administrador. |
| 6. El administrador puede hacer clic en "Ver Registro" para revisar la lista actualizada de equipos. |  |

Excepciones
-------------------
| Paso | Solución|
| ------------- | ------------- | 
| 2a. Si el administrador omite algún campo obligatorio, el sistema muestra un mensaje de error. | El administrador debe completar todos los campos obligatorios. |
| 4a. Si hay un error durante el registro del equipo. | El sistema muestra un mensaje de error y sugiere intentar nuevamente.|
