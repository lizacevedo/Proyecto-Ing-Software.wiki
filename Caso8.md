| Campo | Información|
| ------------- | ------------- | 
| Nombre| Consultar Tabla Posiciones |
| Autor| David Chaparro ||
| Descripción| El usuario consulta la tabla de posiciones del campeonato. |
| Actor| Usuario |
| Datos de entrada| NA |
| Datos de salida | Tabla de posiciones con la siguiente información para cada equipo: Posición, Puntos, Partidos jugados, Partidos ganados, Partidos empatados, Partidos perdidos, Goles a favor, Goles en contra, Diferencia de goles|
| Requerimiento base| El sistema debe tener acceso a la tabla de posiciones del campeonato.|
| Precondiciones| El usuario ha iniciado sesión en el sistema.|
| Mockup| NA  |

Flujo 
--------------------
| Actor | Sistema|
| ------------- | ------------- | 
| 1. El usuario hace clic en "Consultar Tabla Posiciones".  |  |
| | 2. El sistema muestra la tabla de posiciones del campeonato.|  |
|  3. El usuario puede ordenar la tabla por diferentes criterios, como la posición, los puntos o los goles.|  |
|  | 4. El sistema actualiza la tabla de posiciones según los criterios seleccionados.   |  |
|  5. El usuario puede hacer clic en un equipo para ver más detalles, como las estadísticas del equipo o los próximos partidos. | |
|    |  6. El sistema muestra la información detallada del equipo.    |

Excepciones
-------------------
| Paso | Solución|
| ------------- | ------------- | 
| 2a. Si no hay información disponible para la tabla de posiciones. | El sistema muestra un mensaje de información al usuario.|
