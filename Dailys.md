# Daily's Sprint 1

### Daily 4. Fecha: 28/09/2026 - Hora: 8:10 p. m.

**Invitados:** -

**Asistentes - (Developers):** Erika Quitiano / Paula Angulo

| HU | Development | ¿Qué he hecho? | ¿Existe algún bloqueo? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU005](HU005) | Paula Angulo | Resolví los conflictos de merge del Pull Request de HU005 con `develop`, ocasionados por cambios simultáneos en los archivos Service y Resource. La historia quedó integrada correctamente. | Sin bloqueos actuales. | Comenzar el desarrollo del frontend en Flutter para esta historia. |
| [HU001](HU001) | Erika Quitiano | Configuré el entorno de desarrollo Flutter, incluyendo el SDK, Android Studio, el SDK de Android y el emulador. Validé la instalación con `flutter doctor` y definí la paleta de colores y los mockups iniciales para la aplicación. | Sin bloqueos actuales. | Crear el proyecto base `petmap_frontend` y comenzar la pantalla de registro de usuario. |

---

### Daily 3. Fecha: 26/09/2026 - Hora: 8:30 p. m.

**Invitados:** -

**Asistentes - (Developers):** Erika Quitiano / Paula Angulo

| HU | Development | ¿Qué he hecho? | ¿Existe algún bloqueo? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU007](HU007) | Paula Angulo | Finalicé el desarrollo del backend para editar una publicación propia. Implementé el endpoint PUT para modificar la descripción, la foto y la ubicación únicamente cuando la publicación está en estado PENDIENTE o APROBADA. Probé la funcionalidad con Postman. | Persistían conflictos de integración con `develop` que debían resolverse para finalizar el Pull Request. | Finalizar la integración de HU007 a `develop`. |
| [HU001](HU001) | Erika Quitiano | Finalicé el desarrollo del backend para el registro de usuarios, incluyendo validaciones de datos y cifrado de contraseñas. | Los inconvenientes de configuración relacionados con Java fueron resueltos. | Continuar con la integración del backend y frontend para el registro de usuarios. |

---

### Daily 2. Fecha: 23/09/2026 - Hora: 9:55 p. m.

**Invitados:** -

**Asistentes - (Developers):** Erika Quitiano / Paula Angulo

| HU | Development | ¿Qué he hecho? | ¿Existe algún bloqueo? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU005](HU005) | Paula Angulo | Retomé el desarrollo del backend para reportar una mascota perdida. Reutilicé la arquitectura de entidades, repositorios, servicios y recursos, corregí inconsistencias en los paquetes DTO y verifiqué que el proyecto compilara y ejecutara correctamente con `quarkus:dev`. | Estaba pendiente verificar la existencia de un usuario de prueba en Neon para asociarlo como autor de la publicación. | Probar el endpoint `POST /api/publicaciones/perdida` con Postman y preparar el Pull Request hacia `develop`. |
| [HU006](HU006) | Erika Quitiano | Implementé el endpoint `POST /api/publicaciones/encontrada`, configuré las entidades y validaciones, incluyendo la obligatoriedad de la fotografía, y conecté la persistencia con PostgreSQL en Neon. Probé el endpoint con Postman y obtuve `201 Created`, con estado inicial PENDIENTE. | Sin bloqueos actuales. | Continuar con el desarrollo del registro de usuarios correspondiente a HU001. |

---

### Daily 1. Fecha: 21/09/2026 - Hora: 8:30 p. m.

**Invitados:** -

**Asistentes - (Developers):** Erika Quitiano / Paula Angulo

| HU | Development | ¿Qué he hecho? | ¿Existe algún bloqueo? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU005](HU005) | Paula Angulo | Inicié la construcción de la estructura del backend y frontend para reportar una mascota perdida. Comencé el desarrollo de la funcionalidad en ambas capas y participé en los ajustes de los mockups. | Se presentó un bloqueo en la conexión entre el frontend y el backend. | Continuar con el desarrollo de la funcionalidad de reporte de mascota perdida y realizar pruebas en el backend. |
| [HU006](HU006) | Erika Quitiano | Inicié la construcción de la estructura del backend y frontend para reportar una mascota encontrada. Comencé el desarrollo de la funcionalidad y participé en los ajustes de los mockups. | Se presentó un bloqueo durante la descarga de Flutter debido a incompatibilidades de versión. | Configurar una versión compatible de Flutter y continuar con el desarrollo y las pruebas del reporte de mascota encontrada. |