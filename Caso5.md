| Campo | Información|
| ------------- | ------------- | 
| Nombre| Sortear Fechas de Partidos |
| Autor| David Chaparro ||
| Descripción| El sistema realiza el sorteo de las fechas de partidos para el campeonato, donde mínimo deben haberse registrado 6 equipos, si el numero de equipos es impar se realizara sorteo de fechas impares donde cada fecha descansa un equipo diferente. |
| Actor| Usuario |
| Datos de entrada| Lista de equipos participantes en el campeonato.|
| Datos de salida | NA |
| Requerimiento base| El sistema debe tener acceso a la lista de equipos participantes en el campeonato.|
| Precondiciones| El administrador ha iniciado sesión en el sistema y tiene los permisos adecuados para realizar el sorteo.|
| Mockup| NA  |

Flujo 
--------------------
| Actor | Sistema|
| ------------- | ------------- | 
| 1. El administrador hace clic en "Sorteo Fechas Partidos".  |  |
| | 2. El sistema genera aleatoriamente las fechas de partidos para cada equipo.|  |
| | 3. El sistema muestra una lista con las fechas de partidos para cada equipo.|  |
|  4. El administrador puede confirmar el sorteo o realizar un nuevo sorteo.   |  |
|  5. Si el administrador confirma el sorteo, el sistema guarda las fechas de partidos para cada equipo. | |
|    |  6. Se muestra un mensaje de confirmación al usuario.   |

Excepciones
-------------------
| Paso | Solución|
| ------------- | ------------- | 
| 2a. Si no hay equipos participantes en el campeonato. | El sistema muestra un mensaje de error y no se realiza el sorteo.|
| 3a. Si hay un error durante el sorteo de las fechas de partidos. | El sistema muestra un mensaje de error y sugiere intentar nuevamente. |