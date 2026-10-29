# Daily's Sprint 2


### Daily 4. Fecha: 26/10/2026 - Hora: 08:25 p. m.

**Invitados:** -

**Asistentes - (Developers) Erika Quitiano / Paula Angulo**

| HU | Development | ¿Qué he hecho? | ¿Existe algún bloqueo? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU010](HU010) | Erika Quitiano | Se trabajó en el backend y en el frontend la historia de marcar una publicación como "cerrada". En el backend se implementó el endpoint que cambia el estado de una publicación de tipo ENCONTRADA a CERRADA, con las reglas de negocio de la historia: solo el publicador que la reportó puede cerrarla (error 403 en caso contrario) y solo aplica a publicaciones de tipo encontrada (error 409 si es de tipo perdida). En el frontend se agregó, en la pantalla "Mis publicaciones", la acción para marcar la publicación como cerrada con confirmación previa, conectada al endpoint, y la etiqueta "Cerrada" en el listado una vez cambia el estado. | No existen bloqueos. | Probar de punta a punta el flujo desde la app y con Postman (caso exitoso, autor distinto y tipo incorrecto), abrir los Pull Requests de backend y frontend hacia develop y continuar con las siguientes historias del backlog (HU003 - editar perfil y HU004 - distinción de roles). |
| [HU011](HU011) | Paula Angulo | Analicé la historia de aprobar publicación y la desarrollé en backend y frontend. En el backend implementé `PUT /api/publicaciones/{id}/aprobar` y `PUT /api/publicaciones/{id}/rechazar`, con sus reglas: solo se moderan publicaciones PENDIENTES (409 en caso contrario), el moderador debe existir (404) y el rechazo exige un motivo (400 si falta), que se guarda en la publicación. Agregué `GET /api/publicaciones/pendientes` para listar lo que está por moderar. En el frontend creé la pantalla "Moderar publicaciones" en Flutter, con la lista de pendientes y las acciones de aprobar y rechazar con motivo, accesible desde el inicio. El análisis estático del frontend no reportó errores. | La distinción de roles (HU004) aún no existe, por lo que por ahora cualquier usuario existente puede moderar. | Probar de punta a punta el flujo (aprobar, rechazar y los casos de error), abrir los Pull Requests de backend y frontend hacia `develop` y cerrar HU011. |
### Daily 3. Fecha: 21/10/2026 - Hora: 8:45 p. m.

**Invitados:** -

**Asistentes - (Developers):** Erika Quitiano / Paula Angulo

| HU | Development | ¿Qué he hecho? | ¿Existe algún bloqueo? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU009](HU009) (DT) | Paula Angulo | Desarrollé en Flutter la funcionalidad de marcar una publicación perdida como resuelta: un botón de confirmación en "Mis publicaciones" que consume `PUT /api/publicaciones/{id}/resuelta` y muestra el estado RESUELTA. Solo aparece en publicaciones de tipo PERDIDA en estado PENDIENTE o APROBADA. La probé contra el backend y la integré a `develop` con el Pull Request #11. HU009 quedó terminada en backend y frontend. | El Pull Request se creó inicialmente hacia `main`; corregí la base a `develop` antes del merge. | Comenzar HU011 (Aprobar publicación): revisar el backend y definir la pantalla de moderación. |
| [HU008](HU008) DT| Erika Quitiano | Se desarrolló en Flutter la pantalla "Mis publicaciones" (lista con miniatura de la foto, especie, tipo y estado) y la eliminación con motivo obligatorio mediante un diálogo, conectada al endpoint POST /api/publicaciones/{id}/eliminar (eliminación lógica con trazabilidad). Como el backend no tenía forma de consultar las publicaciones de un usuario, se creó el endpoint GET /api/publicaciones/mias?autorId= con un DTO resumen (PublicacionResumenDTO) y su método en el servicio, en la rama sprint2/hu008-listar-mis-publicaciones. El endpoint se probó en Postman. | El backend no tenía ningún endpoint GET para listar publicaciones, por lo que fue necesario crearlo antes de poder construir la pantalla. Las publicaciones de prueba antiguas con la foto como texto (no base64) se muestran con un ícono por defecto. | Probar de punta a punta la eliminación desde la app, abrir los Pull Requests de backend y frontend hacia develop y continuar con HU003 (editar perfil). |

---
### Daily 2. Fecha: 17/10/2026 - Hora: 8:30 p. m.

**Invitados:** -

**Asistentes - (Developers):** Erika Quitiano / Paula Angulo

| HU | Development | ¿Qué he hecho? | ¿Existe algún bloqueo? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU007](HU007) DT | Paula Angulo | Preparé el frontend de editar publicación: revisé el endpoint `PUT /api/publicaciones/{id}` para definir qué campos se pueden modificar (descripción, foto y ubicación) y en qué estados se permite editar (PENDIENTE o APROBADA). Dejé listo el entorno de Flutter para empezar la pantalla. | Sin bloqueos actuales. | Desarrollar la pantalla de edición en Flutter y probarla contra el backend. |
| [HU006](HU006) DT| Erika Quitiano | Se desarrolló en Flutter la pantalla para reportar una mascota encontrada: selección de la foto desde la galería o la cámara con vista previa (comprimida antes de enviarse), obtención de la ubicación actual por GPS, selector de la fecha del avistamiento y validación de los campos, con la foto obligatoria. Se conectó al endpoint POST /api/publicaciones/encontrada. En el backend se cambió la columna foto de la entidad Publicacion a TEXT para guardar la imagen en base64 (rama sprint2/foto-texto-largo, ya integrada a develop). Se probó en el emulador: la publicación queda en estado PENDIENTE con su foto y el autor del usuario autenticado. | Firebase Storage ahora exige vincular una cuenta de facturación (plan Blaze), por lo que se decidió guardar la foto en base64 en la base de datos como solución provisional. En el emulador la galería estaba vacía y el GPS es simulado, así que se usó la cámara virtual y se configuró la ubicación manualmente. La poca memoria del equipo congelaba el emulador. | Continuar con HU008 en el frontend: pantalla para listar las publicaciones propias y eliminarlas con motivo. |

---

### Daily 1. Fecha: 14/10/2026 - Hora: 8:30 p. m.

**Invitados:** -

**Asistentes - (Developers):** Erika Quitiano / Paula Angulo

| HU | Development | ¿Qué he hecho? | ¿Existe algún bloqueo? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU005](HU005) DT | Paula Angulo | Verifiqué que el backend de reportar mascota perdida estuviera integrado en `develop` y probé el endpoint `POST /api/publicaciones/perdida` con Postman, obteniendo `201 Created` con estado inicial PENDIENTE. | Sin bloqueos actuales. | Iniciar el frontend en Flutter de HU005: instalar y configurar el entorno y desarrollar la pantalla de reporte. |
| [HU001](HU001) DT | Erika Quitiano | Se creó el proyecto base de Flutter con su estructura (core, services, screens), el tema y la paleta de colores de PetMap, y la pantalla de registro con validación de formulario, conectada al endpoint POST /api/usuarios/registro. Se manejan los errores 400 (datos inválidos) y 409 (correo ya registrado). Se probó en el emulador Android. | La app recibía un 400 sin cuerpo desde el backend aunque en Postman funcionaba. La causa era la cabecera Host (10.0.2.2) que usa el emulador para llegar al equipo; se resolvió con adb reverse y la URL localhost:8080. | Continuar con el inicio de sesión (HU002). |
