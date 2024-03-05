| Campo               | Información                                       |
| ------------------- | ------------------------------------------------- |
| **Nombre**          | Gestionar Estadios                                |
| **Autor**           | Lizeth Acevedo                                    |
| **Descripción**     | Este caso de uso permite al administrador gestionar los estadios disponibles para los partidos. Esto incluye la asignación de equipos a estadios específicos o permitir que los equipos utilicen sus propios estadios para los encuentros.|
| **Actor**           | Administrador                                     |
| **Datos de entrada**| - Equipos participantes<br> - Estadios disponibles<br> - Configuración de asignación de estadios a partidos.|
| **Datos de salida** | Confirmación de la gestión exitosa de los estadios.|
| **Requerimiento base**| RQ 1 y 2                                            |
| **Precondiciones**  | - El administrador ha iniciado sesión en el sistema.<br> - Se han registrado equipos y campeonatos en el sistema.|
| **Mockup**          | NA                        |

**Flujo Principal**
--------------------
| **Actor**           | **Sistema**                                       |
| ------------------- | ------------------------------------------------- |
| 1. El administrador selecciona la opción "Gestionar Estadios".|  |
| 2. Visualiza la lista actual de estadios y equipos registrados.   |  |
| 3. Puede realizar alguna de las siguientes acciones:<br> - **Asignar estadio a un partido:** Selecciona un partido y asigna un estadio disponible o permite que el equipo use su propio estadio.<br> - **Configurar estadios por defecto para equipos:** Asigna estadios predeterminados a equipos para todos sus partidos.<br> - **Modificar asignaciones existentes:** Realiza ajustes en las asignaciones de estadios.<br> - **Eliminar asignación de estadio:**|
|  | 4. El sistema valida la información y muestra un mensaje de confirmación. |

**Excepciones**
-------------------
| **Paso**            | **Solución**                                      |
| ------------------- | ------------------------------------------------- |
| 2a. Si no hay estadios o equipos registrados.           | El sistema muestra un mensaje indicando que no hay estadios o equipos registrados y sugiere la creación de nuevos registros.|
| 3a. Si se intenta asignar un estadio a un partido inexistente. | El sistema muestra un mensaje de error indicando que el partido seleccionado no existe.|
| 3b. Si se intenta asignar un estadio que ya está asignado para el mismo horario. | El sistema muestra un mensaje de error indicando que el estadio ya está ocupado y sugiere seleccionar otro estadio o ajustar el horario.|
| 3c. Si hay un error durante la operación (asignación, modificación o eliminación).| El sistema muestra un mensaje de error y sugiere intentar nuevamente |
