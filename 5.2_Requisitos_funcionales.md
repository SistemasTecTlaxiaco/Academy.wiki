| **Campo**               | **Detalles**                                                                                                   |
|-------------------------|---------------------------------------------------------------------------------------------------------------|
| **ID**                  | RF–01                                                                                                         |
| **Nombre Descriptivo**  | Registro y Validación de Documentos Académicos como NFTs                                                      |
| **Versión**             | 1.0 (2024-10-29)                                                                                              |
| **Autores**             | Equipo de Desarrollo de Plataforma Educativa (EduTech Inc.)                                                   |
| **Fuentes**             | Requerimientos de Usuario (EduTech Inc.)                                                                      |
| **Objetivos Asociados** | OBJ–01: Garantizar la autenticidad y seguridad de documentos académicos mediante NFTs                         |
| **Requisitos Asociados**| RF–02: Actualización de Documentos, RF–03: Consulta de Documentos, RNF–01: Copias de Seguridad               |
| **Descripción**         | El sistema deberá permitir el registro, validación y generación de documentos académicos como NFTs. Cada documento validado quedará almacenado en blockchain, garantizando su autenticidad y accesibilidad.                                             |
| **Blockchain Específica** | Ethereum                                                                                                    |
| **Tipos de NFT Soportados** | Diploma, Certificado de Curso, Transcripción de Notas                                                     |
| **Precondición**        | Usuario autenticado en la plataforma con perfil verificado                                                    |
| **Secuencia Normal**    | p1: El usuario selecciona la opción para registrar un nuevo documento académico.                              |
|                         | p2: El sistema solicita cargar el documento en formato compatible (PDF, JPEG).                                |
|                         | p3: El sistema verifica la validez del documento con bases de datos externas y procede a su registro en blockchain. |
|                         | p4: El documento se convierte en un NFT y se asocia al perfil del usuario.                                    |
| **Postcondición**       | El documento queda registrado como NFT y se almacena en blockchain. El usuario puede verificar su autenticidad en cualquier momento.  |
| **Excepciones**         | pi: Si el documento no cumple con los requisitos, se muestra un mensaje de error y no se registra en blockchain. |
| **Rendimiento**         | La validación y registro deben completarse en menos de 5 segundos                                            |
| **Frecuencia Esperada** | 50 registros de documentos académicos al día                                                                  |
| **Importancia**         | Crítico para la autenticación de documentos                                                                   |
| **Urgencia**            | Inmediato, necesario para lanzamiento inicial                                                                 |
| **Estado**              | En desarrollo                                                                                                |
| **Estabilidad**         | Alta                                                                                                          |
| **Comentarios**         | Se planea implementar soporte para más formatos de documentos en futuras versiones.                          |
