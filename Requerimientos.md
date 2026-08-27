
## Requerimientos Funcionales (RF)

| Código | Descripción | Rol / Usuario | Prioridad |
|---|---|---|---|
| RF01 | El sistema debe permitir a los usuarios registrarse e iniciar sesión mediante autenticación JWT, asignando por defecto el rol de "publicador". | Usuario no autenticado | Alta |
| RF02 | El sistema debe permitir a los usuarios editar su perfil (nombre, foto, teléfono de contacto). | Publicador | Alta |
| RF03 | El sistema debe distinguir entre dos roles: publicador (usuario común) y administrador, restringiendo las funciones de moderación exclusivamente al rol administrador. | Sistema | Alta |
| RF04a | El sistema debe permitir a un publicador crear una publicación de mascota perdida, indicando especie, descripción física, foto (si dispone de una, no necesariamente reciente), última ubicación conocida y fecha en que se perdió. Queda en estado "pendiente de revisión". | Publicador (buscador) | Alta |
| RF04b | El sistema debe permitir a un publicador crear una publicación de mascota encontrada, indicando especie, descripción, foto tomada al momento del hallazgo, ubicación donde fue vista y fecha del avistamiento. Queda en estado "pendiente de revisión". | Publicador (encontrador) | Alta |
| RF05a | El sistema debe permitir al publicador editar los siguientes campos de su propia publicación, mientras esté en estado "pendiente de revisión" o "aprobada": foto, descripción y ubicación. No se permite editar la especie ni el tipo de publicación (perdido/encontrado) una vez creada. | Publicador | Alta |
| RF05b | El sistema debe permitir al publicador eliminar su propia publicación, solicitando obligatoriamente un motivo (ej. "ya no aplica", "encontrada por otro medio", "error al publicar", "otro"). El motivo debe quedar registrado para trazabilidad. | Publicador | Alta |
| RF06a | El sistema debe permitir marcar una publicación de tipo "perdida" como "resuelta" únicamente al publicador que reportó la mascota como perdida, confirmando que fue recuperada. | Publicador (buscador) | Media |
| RF06b | El sistema debe permitir marcar una publicación de tipo "encontrada" como "cerrada" únicamente al publicador que la reportó, indicando que la mascota ya fue reclamada por su dueño o entregada a un tercero (refugio, etc.). | Publicador (encontrador) | Media |
| RF07 | El sistema debe permitir al administrador visualizar el listado de publicaciones pendientes de revisión. | Administrador | Alta |
| RF08 | El sistema debe permitir al administrador aprobar una publicación, haciéndola visible públicamente. | Administrador | Media |
| RF09 | El sistema debe permitir al administrador rechazar una publicación, indicando un motivo. | Administrador | Media |
| RF10 | El sistema debe permitir al administrador eliminar o dar de baja una publicación ya publicada. | Administrador | Alta |
| RF11 | El sistema debe mostrar en un mapa únicamente las publicaciones aprobadas, según la ubicación del usuario. | Publicador / Usuario general | Alta |
| RF12 | El sistema debe permitir filtrar publicaciones por especie, fecha, zona geográfica y tipo (perdida/encontrada). | Publicador / Usuario general | Alta |
| RF13 | El sistema debe notificar al publicador cuando su publicación sea aprobada o rechazada. | Sistema → Publicador | Alta |
| RF14 | El sistema debe notificar a los usuarios cercanos cuando se apruebe una nueva publicación en su zona. | Sistema → Publicador / Usuario general | Alta |
| RF15 | El sistema debe permitir comentar en una publicación y contactar directamente al autor (teléfono/WhatsApp). | Publicador / Usuario general | Alta |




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
