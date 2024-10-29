| Campo                     | Detalle                                                                                                                |
|---------------------------|------------------------------------------------------------------------------------------------------------------------|
| **ID**                    | RF–5.2 Requisitos funcionales                                                                                          |
| **Versión**               | 1.0 (2024-10-29)                                                                                                       |
| **Autores**               | • Rosa Pérez (Desarrollo de Software)                                                                                  |
|                           | • Juan Martínez (Arquitectura de Software)                                                                             |
| **Fuentes**               | • Documentación de objetivos de la plataforma educativa (Desarrollo de Software)                                       |
|                           | • Entrevistas con usuarios finales (Recursos Humanos)                                                                  |
| **Objetivos asociados**   | • OBJ–1 Cumplir con los objetivos de gestión y protección de datos                                                     |
|                           | • OBJ–2 Facilitar el acceso y manejo de contenido educativo                                                            |
| **Requisitos asociados**  | • RF–1 Gestión de autenticación y perfiles de usuario                                                                 |
|                           | • RF–3 Mantenimiento de contenidos educativos                                                                          |
| **Descripción**           | La plataforma debe contar con las funcionalidades necesarias para cubrir los objetivos planteados, desde la perspectiva de los usuarios y del sistema. |
| **Precondición**          | La plataforma debe estar en funcionamiento y accesible para los usuarios autorizados.                                  |
| **Secuencia**             | Paso   | Acción                                                                                                        |
|                           | p1     | El usuario ingresa a la plataforma y se autentica usando sus credenciales de acceso (usuario y contraseña).   |
|                           | p2     | El sistema verifica la autenticidad de las credenciales y asigna los permisos correspondientes al usuario.     |
|                           | p3     | El sistema muestra las opciones de navegación y acceso a los contenidos educativos y perfiles de usuario, en función de los permisos asignados. |
|                           | p4     | El usuario selecciona una opción de la plataforma (ej. acceso a contenido educativo o perfil personal).       |
|                           | p5     | El sistema responde a la acción seleccionada, cargando el contenido solicitado o redirigiendo al área adecuada. |
|                           | p6     | El sistema guarda un registro de las actividades realizadas por el usuario para fines de auditoría y monitoreo. |
| **Postcondición**         | El usuario accede correctamente a la funcionalidad solicitada, y el sistema mantiene registros de actividad.           |
| **Excepciones**           | Paso   | Acción                                                                                                        |
|                           | pi     | Si el usuario ingresa credenciales incorrectas, el sistema muestra un mensaje de error e indica el intento fallido. |
|                           | pj     | Si el usuario intenta acceder a una funcionalidad sin los permisos adecuados, el sistema bloquea el acceso y muestra un mensaje de acceso restringido. |
|                           | pk     | Si ocurre un error interno (por ejemplo, problema de conexión a la base de datos), el sistema muestra un mensaje de error al usuario y registra los detalles del fallo para revisión. |
| **Rendimiento**           | Paso   | Cota de tiempo                                                                                                |
|                           | q1     | Autenticación y acceso a la plataforma: menos de 2 segundos.                                                  |
|                           | q2     | Carga de contenido educativo: menos de 3 segundos por recurso, garantizando fluidez en la experiencia del usuario. |
|                           | q3     | Registro de actividad y auditoría: ejecución en tiempo real sin afectar el rendimiento general de la plataforma. |
| **Frecuencia esperada**   | Uso diario con acceso ilimitado por usuario.                                                                           |
| **Importancia**           | Alta, ya que asegura el cumplimiento de los objetivos principales de la plataforma.                                    |
| **Urgencia**              | Alta, esencial para el lanzamiento de la plataforma.                                                                   |
| **Estado**                | En desarrollo, pendiente de pruebas finales.                                                                           |
| **Estabilidad**           | Estable, sujeta a modificaciones menores según cambios en los objetivos.                                               |
| **Comentarios**           | Esta funcionalidad es clave para la interacción y satisfacción de los usuarios en la plataforma, así como para la correcta administración del contenido educativo. |