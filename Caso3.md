| Campo               | Información                                       |
| ------------------- | ------------------------------------------------- |
| **Nombre**          | Registrar Resultado de Partido                    |
| **Autor**           | Lizeth Acevedo                                    |
| **Descripción**     | Este caso de uso permite a un usuario registrar el resultado de un partido, incluyendo el marcador, goles, y otros detalles relevantes.|
| **Actor**           | Usuario                                           |
| **Datos de entrada**| - Equipos participantes<br> - Marcador final<br> - Detalles del partido (jugadores destacados, incidentes, etc.) |
| **Datos de salida** | Confirmación del registro del resultado del partido. |
| **Requerimiento base**| RQ-XYZ                                            |
| **Precondiciones**  | - El usuario ha iniciado sesión en el sistema.<br> - El partido ha sido previamente registrado en el sistema. |
| **Mockup**          | [Adjuntar mockup si aplica]                        |

**Flujo Principal**
--------------------
| **Actor**           | **Sistema**                                       |
| ------------------- | ------------------------------------------------- |
| 1. El usuario selecciona la opción "Registrar Resultado de Partido".|  |
| 2. Ingresa los equipos participantes y el marcador final del partido.|  |
| 3. Detalla información adicional sobre el partido (jugadores destacados, incidentes, etc.).|  |
| 4. Confirma y registra el resultado del partido.             |  |
| 5. El sistema valida la información y muestra un mensaje de confirmación. |  |

**Excepciones**
-------------------
| **Paso**            | **Solución**                                      |
| ------------------- | ------------------------------------------------- |
| 2a. Se ingresan datos incorrectos o incompletos.        | El sistema muestra un mensaje de error indicando los campos incorrectos o faltantes.|
| 4a. Si hay un error durante el registro.                | El sistema muestra un mensaje de error y sugiere intentar nuevamente o contactar al soporte técnico.|



