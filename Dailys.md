# Daily's Sprint 1

### Daily 4. Fecha: 28/09/2026 - Hora: 8:10 p. m.

**Invitados:** -

**Asistentes - (Developers):** Erika Quitiano / Paula Angulo

| HU | Development | ¿Qué he hecho? | ¿Existe algún bloqueo? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU005](HU005) | Paula Angulo | Detecté que el Pull Request de HU005 no se había integrado a `develop`, a pesar de tener el código funcionando y probado. Resolví los conflictos de merge ocasionados por cambios simultáneos en los archivos Service y Resource, e integré correctamente la historia. | Sin bloqueos actuales; el merge quedó resuelto. | Comenzar el desarrollo del frontend en Flutter para esta historia. |

---

### Daily 3. Fecha: 26/09/2026 - Hora: 8:30 p. m.

**Invitados:** -

**Asistentes - (Developers):** Erika Quitiano / Paula Angulo

| HU | Development | ¿Qué he hecho? | ¿Existe algún bloqueo? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU007](HU007) | Paula Angulo | Finalicé el desarrollo del backend para editar una publicación propia. Implementé el endpoint PUT para modificar la descripción, la foto y la ubicación únicamente cuando la publicación está en estado PENDIENTE o APROBADA. Probé la funcionalidad exitosamente con Postman. | Persistían conflictos de integración con `develop`, que debían resolverse para finalizar el Pull Request. | Finalizar la integración de HU007 a `develop` mediante Pull Request. |

---

### Daily 2. Fecha: 23/09/2026 - Hora: 9:55 p. m.

**Invitados:** -

**Asistentes - (Developers):** Erika Quitiano / Paula Angulo

| HU | Development | ¿Qué he hecho? | ¿Existe algún bloqueo? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU006](HU006) | Erika Quitiano | Implementé el endpoint `POST /api/publicaciones/encontrada`. Configuré las entidades `Usuario`, `Publicacion`, `TipoPublicacion` y `EstadoPublicacion`, junto con un DTO que valida la obligatoriedad de la fotografía. Configuré la persistencia en PostgreSQL mediante Neon y probé el endpoint con Postman, obteniendo `201 Created` y verificando el estado inicial PENDIENTE. | No existen bloqueos actuales. | Continuar con el desarrollo del backend para el registro de usuarios correspondiente a HU001. |

---

### Daily 1. Fecha: 21/09/2026 - Hora: 8:30 p. m.

**Invitados:** -

**Asistentes - (Developers):** Erika Quitiano / Paula Angulo

| HU | Development | ¿Qué he hecho? | ¿Existe algún bloqueo? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU005](HU005) | Paula Angulo | Inicié la construcción de la estructura del backend y frontend para reportar una mascota perdida. Comencé el desarrollo de la funcionalidad en ambas capas y participé en los ajustes de los mockups. | Se presentó un bloqueo en la conexión entre el frontend y el backend. | Continuar con el desarrollo de la funcionalidad de reporte de mascota perdida y realizar pruebas en el backend. |