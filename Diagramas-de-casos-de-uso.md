| **Campo**              | **Detalles**                                                                                                      |
|------------------------|--------------------------------------------------------------------------------------------------------------------|
| **ID**                 | RF–01                                                                                                             |
| **Nombre Descriptivo** | Alta de Usuario                                                                                                   |
| **Objetivos Asociados**| OBJ–01 Gestionar el registro de usuarios con perfiles únicos basados en blockchain                                |
| **Requisitos Asociados** | RI–01 Información sobre el usuario y perfil NFT                                                                |
| **Descripción**        | El sistema deberá permitir a nuevos usuarios registrarse y crear un perfil único que se autentique mediante un token NFT específico. |
| **Precondición**       | El solicitante no está registrado en la plataforma y tiene su documentación disponible para verificación.         |
| **Secuencia Normal**   | 1. El usuario solicita unirse a la plataforma educativa y accede a la opción de registro.                         |
|                        | 2. El sistema solicita los datos necesarios del nuevo usuario: nombre, correo electrónico, identificador de wallet, y preferencias de aprendizaje. |
|                        | 3. El sistema genera un token NFT único que representa el perfil educativo del usuario.                           |
|                        | 4. El usuario verifica su identidad mediante el enlace de autenticación enviado a su correo electrónico.          |
|                        | 5. El sistema confirma la identidad y almacena los datos proporcionados en blockchain, generando el perfil NFT.   |
|                        | 6. El sistema envía una confirmación de registro al usuario e indica que el perfil NFT ha sido emitido exitosamente. |
| **Postcondición**      | El usuario tiene un perfil verificado en la plataforma representado por un NFT.                                  |
| **Excepciones**        | - Paso 4: Si el usuario no verifica su identidad en el tiempo establecido, el sistema cancela la solicitud de registro. |
|                        | - Paso 3: Si el sistema detecta que la wallet del usuario ya está registrada, informa al usuario para modificar los datos o contactar soporte. |
| **Rendimiento**        | Paso 3: Generación del NFT en 5 segundos                                                                         |
| **Frecuencia Esperada**| 50 registros nuevos/día                                                                                           |
| **Estabilidad**        | Alta                                                                                                              |
| **Comentarios**        | La frecuencia de registros puede aumentar en el periodo de inicio de la plataforma.                               |
