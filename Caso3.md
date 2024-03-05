| Campo               | Información                                       |
| ------------------- | ------------------------------------------------- |
| **Nombre**          | Gestionar Estadios                                |
| **Autor**           | Lizeth Acevedo                                    |
| **Descripción**     | Este caso de uso permite a un usuario gestionar los estadios disponibles para el campeonato, incluyendo la creación, modificación y eliminación de registros de estadios.|
| **Actor**           | Usuario                                           |
| **Datos de entrada**| - Nombre del estadio<br> - Capacidad del estadio<br> - Ubicación del estadio<br> - Otras características relevantes |
| **Datos de salida** | Confirmación de la gestión exitosa del estadio.   |
| **Requerimiento base**| RQ-XYZ                                            |
| **Precondiciones**  | - El usuario ha iniciado sesión en el sistema.     |
| **Mockup**          | [Adjuntar mockup si aplica]                        |

**Flujo Principal**
--------------------
| **Actor**           | **Sistema**                                       |
| ------------------- | ------------------------------------------------- |
| 1. El usuario selecciona la opción "Gestionar Estadios".|  |
| 2. Visualiza la lista actual de estadios registrados.   |  |
| 3. Puede realizar una de las siguientes acciones:<br> - **Crear un nuevo estadio:** Ingresa los detalles del nuevo estadio y confirma su creación.<br> - **Modificar un estadio existente:** Selecciona un estadio, realiza las modificaciones necesarias y confirma.<br> - **Eliminar un estadio:** Selecciona un estadio y confirma la eliminación.|
| 4. El sistema valida la información y muestra un mensaje de confirmación. |  |

**Excepciones**
-------------------
| **Paso**            | **Solución**                                      |
| ------------------- | ------------------------------------------------- |
| 2a. Si no hay estadios registrados.                     | El sistema muestra un mensaje indicando que no hay estadios registrados y sugiere la creación de uno nuevo.|
| 3a. Si se intenta crear un estadio con datos incompletos. | El sistema muestra un mensaje de error indicando los campos incorrectos o faltantes.|
| 3b. Si se intenta modificar o eliminar un estadio inexistente. | El sistema muestra un mensaje de error indicando que el estadio seleccionado no existe o no se puede modificar/eliminar.|
| 3c. Si hay un error durante la operación (creación, modificación o eliminación).| El sistema muestra un mensaje de error y sugiere intentar nuevamente o contactar al soporte técnico.|

