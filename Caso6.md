| Campo | Información|
| ------------- | ------------- | 
| Nombre| Consultar Programación Partidos |
| Autor| David Chaparro ||
| Descripción| El usuario consulta la programación de partidos para el campeonato. |
| Actor| Usuario |
| Datos de entrada| NA|
| Datos de salida |Lista de partidos con la siguiente información: Fecha del partido, Hora del partido, Equipo local, Equipo visitante, Estadio|
| Requerimiento base| El sistema debe tener acceso a la programación de partidos del campeonato.|
| Precondiciones| El usuario ha iniciado sesión en el sistema.|
| Mockup| NA  |

Flujo 
--------------------
| Actor | Sistema|
| ------------- | ------------- | 
| 1. El usuario hace clic en "Consultar Programación Partidos".  |  |
| | 2. El sistema muestra una lista con la programación de partidos para el campeonato.|  |
|  3. El usuario puede filtrar la lista por equipo, fecha o estadio. |  |
|  | 4. El sistema actualiza la lista de partidos según los filtros seleccionados.    |  |
|  5. El usuario puede hacer clic en un partido para ver más detalles, como la ubicación del estadio o las estadísticas de los equipos. | |
|    |  6. El sistema muestra la información detallada del partido.   |

Excepciones
-------------------
| Paso | Solución|
| ------------- | ------------- | 
| 2a. Si no hay partidos programados para el campeonato. | El sistema muestra un mensaje de información al usuario.|
