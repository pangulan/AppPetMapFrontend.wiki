
## Requerimientos Funcionales (RF)

| Código | Descripción | Rol | Usuario Funcional | Prioridad |
|---|---|---|---|---|
| RF01 | El sistema debe permitir a los usuarios registrarse e iniciar sesión | Publicador | Persona que desea usar la aplicación | Alta |
| RF02 | El sistema debe permitir a los usuarios editar su perfil (nombre, foto, teléfono de contacto). | Publicador | Usuario registrado que actualiza sus datos de contacto | Alta |
| RF03 | El sistema debe distinguir entre dos roles: publicador (usuario común) y administrador, restringiendo las funciones de moderación exclusivamente al rol administrador. | Publicador / Administrador | Sistema de control de acceso | Alta |
| RF04a | El sistema debe permitir a un publicador crear una publicación de mascota perdida, indicando especie, descripción física, foto (si dispone de una), última ubicación conocida y fecha en que se perdió. Queda en estado "pendiente de revisión". | Publicador | Dueño que perdió su mascota (buscador) | Alta |
| RF04b | El sistema debe permitir a un publicador crear una publicación de mascota encontrada, indicando especie, descripción, foto tomada al momento del hallazgo, ubicación donde fue vista y fecha del avistamiento. Queda en estado "pendiente de revisión". | Publicador | Persona que encontró una mascota (encontrador) | Alta |
| RF05a | El sistema debe permitir al publicador editar los siguientes campos de su propia publicación, mientras esté en estado "pendiente de revisión" o "aprobada": foto, descripción y ubicación. No se permite editar la especie ni el tipo de publicación una vez creada. | Publicador | Autor de la publicación (buscador o encontrador) | Alta |
| RF05b | El sistema debe permitir al publicador eliminar su propia publicación, solicitando obligatoriamente un motivo. El motivo debe quedar registrado para trazabilidad. | Publicador | Autor de la publicación (buscador o encontrador) | Alta |
| RF06a | El sistema debe permitir marcar una publicación de tipo "perdida" como "resuelta" únicamente al publicador que reportó la mascota como perdida, confirmando que fue recuperada. | Publicador | Dueño que perdió su mascota (buscador) | Media |
| RF06b | El sistema debe permitir marcar una publicación de tipo "encontrada" como "cerrada" únicamente al publicador que la reportó, indicando que la mascota ya fue reclamada o entregada. | Publicador | Persona que encontró la mascota (encontrador) | Media |
| RF07 | El sistema debe permitir al administrador visualizar el listado de publicaciones pendientes de revisión. | Administrador | Moderador del sistema | Alta |
| RF08 | El sistema debe permitir al administrador aprobar una publicación, haciéndola visible públicamente. | Administrador | Moderador del sistema | Media |
| RF09 | El sistema debe permitir al administrador rechazar una publicación, indicando un motivo. | Administrador | Moderador del sistema | Media |
| RF10 | El sistema debe permitir al administrador eliminar o dar de baja una publicación ya publicada. | Administrador | Moderador del sistema | Alta |
| RF11 | El sistema debe mostrar en un mapa únicamente las publicaciones aprobadas, según la ubicación del usuario. | Publicador | Cualquier usuario autenticado que busca mascotas cerca de su ubicación | Alta |
| RF12 | El sistema debe permitir filtrar publicaciones por especie, fecha, zona geográfica y tipo (perdida/encontrada). | Publicador | Cualquier usuario autenticado que busca información específica | Alta |
| RF13 | El sistema debe notificar al publicador cuando su publicación sea aprobada o rechazada. | Publicador | Autor de la publicación en revisión | Alta |
| RF14 | El sistema debe notificar a los usuarios cercanos cuando se apruebe una nueva publicación en su zona. | Publicador | Usuarios ubicados en la misma zona de la publicación aprobada | Alta |
| RF15 |El sistema debe permitir a los usuarios comentar en una publicación y contactar directamente al autor (teléfono/WhatsApp) | Alta |



|| Requerimientos No Funcionales RNF||
|--------|------------|----------|
| Código| Descripción | Categoria |
|RNF01| La interfaz debe ser intuitiva, permitiendo a un usuario nuevo crear una publicación en menos de 3 pasos.| Usabilidad|
|RNF02| El sistema debe cargar las publicaciones cercanas en un tiempo menor a 3 segundos bajo condiciones normales de red.| Rendimiento|
|RNF03| Las contraseñas de los usuarios deben almacenarse cifradas (hash) y nunca en texto plano.| Seguridad |
|RNF04|El acceso a funciones de creación, edición y eliminación de publicaciones debe estar restringido a usuarios autenticados, y las funciones de moderación exclusivamente al rol administrador.| Seguridad/Autorización|
|RNF05| El backend debe estar desplegado y accesible de forma continua durante el periodo de evaluación del proyecto.| Disponibilidad|
|RNF06| La aplicación móvil debe funcionar correctamente en dispositivos Android (mínimo versión definida por el equipo).| Compatibilidad|
|RNF07| La arquitectura del backend (Quarkus + PostgreSQL) debe permitir agregar nuevas funcionalidades sin afectar los módulos existentes.| Escalabilidad|
|RNF08|El código debe seguir una arquitectura organizada (capas de controlador, servicio y repositorio) y estar documentado con comentarios claros.| Mantenibilidad|
|RNF09| El backend debe poder ejecutarse en un contenedor Docker para facilitar su despliegue en distintos entornos.| Portabilidad|
