# Daily's Sprint 2


### Daily 3. Fecha: 21/10/2026 - Hora: 8:45 p. m.

**Invitados:** -

**Asistentes - (Developers):** Erika Quitiano / Paula Angulo

| HU | Development | ¿Qué he hecho? | ¿Existe algún bloqueo? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU009](HU009) (DT) | Paula Angulo | Desarrollé en Flutter la funcionalidad de marcar una publicación perdida como resuelta: un botón de confirmación en "Mis publicaciones" que consume `PUT /api/publicaciones/{id}/resuelta` y muestra el estado RESUELTA. Solo aparece en publicaciones de tipo PERDIDA en estado PENDIENTE o APROBADA. La probé contra el backend y la integré a `develop` con el Pull Request #11. HU009 quedó terminada en backend y frontend. | El Pull Request se creó inicialmente hacia `main`; corregí la base a `develop` antes del merge. | Comenzar HU011 (Aprobar publicación): revisar el backend y definir la pantalla de moderación. |
| [HUXXX](HUXXX) | Erika Quitiano | | | |

---
### Daily 2. Fecha: 17/10/2026 - Hora: 8:30 p. m.

**Invitados:** -

**Asistentes - (Developers):** Erika Quitiano / Paula Angulo

| HU | Development | ¿Qué he hecho? | ¿Existe algún bloqueo? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU007](HU007) DT | Paula Angulo | Preparé el frontend de editar publicación: revisé el endpoint `PUT /api/publicaciones/{id}` para definir qué campos se pueden modificar (descripción, foto y ubicación) y en qué estados se permite editar (PENDIENTE o APROBADA). Dejé listo el entorno de Flutter para empezar la pantalla. | Sin bloqueos actuales. | Desarrollar la pantalla de edición en Flutter y probarla contra el backend. |
| [HUXXX](HUXXX) | Erika Quitiano | | | |

---

### Daily 1. Fecha: 14/10/2026 - Hora: 8:30 p. m.

**Invitados:** -

**Asistentes - (Developers):** Erika Quitiano / Paula Angulo

| HU | Development | ¿Qué he hecho? | ¿Existe algún bloqueo? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU005](HU005) DT | Paula Angulo | Verifiqué que el backend de reportar mascota perdida estuviera integrado en `develop` y probé el endpoint `POST /api/publicaciones/perdida` con Postman, obteniendo `201 Created` con estado inicial PENDIENTE. | Sin bloqueos actuales. | Iniciar el frontend en Flutter de HU005: instalar y configurar el entorno y desarrollar la pantalla de reporte. |
| [HUXXX](HUXXX) | Erika Quitiano | | | |