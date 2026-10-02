# Daily's Sprint 1

### Daily 4. Fecha: 28/09/2026 - Hora: 8:10 p. m.

**Invitados:** -

**Asistentes - (Developers) Erika Quitiano / Paula Angulo**

| HU | Development | ¿Qué he hecho? | ¿Existe algún bloqueo? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU005](HU005) | Paula Angulo | Detecté que el Pull Request de HU005 nunca se había integrado a `develop`, a pesar de tener el código funcionando y probado desde días anteriores. Resolví los conflictos de merge con `develop` (ocasionados por desarrollo en paralelo sobre los mismos archivos de Service y Resource) y logré mergear HU005 correctamente. | Sin bloqueos actuales; el merge ya quedó resuelto. | Comenzar el desarrollo del frontend en Flutter para esta historia. |
| [HU007](HU007) | Paula Angulo | Continué la integración de HU007 a `develop`, reconstruyendo código que se perdía durante el proceso de merge, dejándolo compilando de forma estable. | El Pull Request de HU007 hacia `develop` aún tiene un conflicto de integración en 2 archivos, que estoy resolviendo directamente en GitHub. El código en mi rama local compila y funciona correctamente; el conflicto es de historial de Git, no de lógica. | Finalizar el merge de HU007 e integrarlo a `develop`. |
| [HU009](HU009) | Paula Angulo | Implementé y probé en local la funcionalidad de HU009 (marcar publicación como resuelta), permitiendo al autor de una publicación de mascota perdida marcarla como resuelta una vez la recupera. | Sin bloqueos; pendiente de subir la rama y abrir el Pull Request. | Integrar HU009 a `develop` y comenzar el desarrollo del frontend en Flutter para esta historia. |
| Configuración de entorno (Frontend) | Erika Quitiano | Configuré el entorno de desarrollo Flutter en mi máquina (instalación del SDK de Flutter, Android Studio, SDK de Android y emulador), validado con `flutter doctor` sin errores pendientes. También se definió la paleta de colores y mockups iniciales para el diseño visual de la app. | Sin bloqueos actuales. | Crear el proyecto base en Flutter (`petmap_frontend`) y comenzar la construcción de las pantallas correspondientes a HU001 (registro) y HU002 (inicio de sesión), para luego continuar con HU003 (editar perfil) y HU004 (restricción de roles) tanto en frontend como backend. |

### Daily 3. Fecha: 26/09/2026 - Hora: 8:30 p. m.

**Invitados:** -

**Asistentes - (Developers) Erika Quitiano / Paula Angulo**

| HU | Development | ¿Qué he hecho? | ¿Existe algún bloqueo? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU007](HU007) | Paula Angulo | Finalicé el desarrollo en el backend de HU007 (editar publicación propia), implementando el endpoint PUT que permite modificar descripción, foto y ubicación solo mientras la publicación esté en estado PENDIENTE o APROBADA, probado exitosamente con Postman. | Se presentaron bloqueos al integrar las ramas de HU005 y HU007 con develop (conflictos de merge por cambios simultáneos en los mismos archivos), ya resueltos. | Terminar de integrar HU007 a develop mediante Pull Request. |
| [HU009](HU009) | Paula Angulo | Desarrollé HU009 (marcar publicación como resuelta), que permite al autor de una publicación de mascota perdida marcarla como resuelta una vez la recupera, con validación de que solo el autor original pueda hacerlo. | Sin bloqueos adicionales a los ya mencionados en HU007. | Terminar de integrar HU009 a develop mediante Pull Request, y continuar con el desarrollo de las siguientes historias asignadas del backlog. |
| [HU001](HU001) | Erika Quitiano | Se finalizó el desarrollo en el backend de HU001 (registro), con validaciones de datos y cifrado de contraseñas. | Se presentaron bloqueos menores durante la configuración del entorno (instalación de Java), ya resueltos. | Continuar con el desarrollo de las siguientes historias del backend. |
| [HU002](HU002) | Erika Quitiano | Se finalizó el desarrollo en el backend de HU002 (inicio de sesión) con autenticación JWT. | Se presentaron bloqueos con el formato de llaves para JWT (PKCS1 vs PKCS8), ya resueltos. | Continuar con el desarrollo de las siguientes historias del backend. |
| [HU008](HU008) | Erika Quitiano | Se desarrolló y probó en el backend HU008 (eliminar publicación propia), implementando eliminación lógica (soft delete) con motivo obligatorio y trazabilidad. | No hay bloqueos actuales. | Continuar con el desarrollo de HU003 (editar perfil) y HU004 (restricción de roles), y apoyar la integración con el frontend. |

### Daily 2. Fecha: 23/09/2026 - Hora: 9:55 p. m.

**Invitados:** -

**Asistentes - (Developers) Erika Quitiano / Paula Angulo**

| HU | Development | ¿Qué he hecho? | ¿Existe algún bloqueo? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU005](HU005) | Paula Angulo | Retomé el desarrollo del backend de HU005 (reportar mascota perdida), reutilizando la arquitectura que ya había construido Erika para HU006 (Entity, Repository, Service, Resource). Tuve varios errores de compilación por rutas de paquete inconsistentes entre los DTOs; los resolví reorganizando ambas clases bajo el mismo paquete y reconstruyendo el proyecto. El backend ya compila y corre correctamente en modo desarrollo (quarkus:dev). | Aún no he verificado si existe un usuario de prueba en la base de datos para poder asociarlo como autor de la publicación (dependencia del módulo de login/registro, que se hace más adelante). Si no existe, voy a necesitar insertar uno manualmente en Neon para poder seguir probando. | Terminar de probar el endpoint POST /api/publicaciones/perdida con Postman, validar que la publicación quede en estado PENDIENTE, y subir la rama con el avance a GitHub para abrir el Pull Request hacia develop. |
| [HU006](HU006) | Erika Quitiano | Se implementó el endpoint `POST /api/publicaciones/encontrada`. Se crearon y configuraron las entidades `Usuario`, `Publicacion`, `TipoPublicacion` y `EstadoPublicacion`. Se implementó el DTO con sus respectivas validaciones, incluyendo la validación de que la foto sea obligatoria para una publicación de mascota encontrada. Se configuró la persistencia y conexión con la base de datos Neon (PostgreSQL). Se realizaron pruebas del endpoint utilizando Postman, verificando una respuesta `201 Created` y que la publicación quede inicialmente con estado `PENDIENTE`. | No existe ningún bloqueo. | Continuar con el desarrollo del Backend para la funcionalidad de Registro de usuario (HU001). |
| [HU001](HU001) | Erika Quitiano | Pendiente de iniciar. | No existe ningún bloqueo. | Implementar la funcionalidad de registro de usuario, configurando las validaciones necesarias para el registro. |
| [HU002](HU002) | Erika Quitiano | Pendiente de iniciar. | No existe ningún bloqueo. | Implementar la funcionalidad de inicio de sesión, preparando la generación y validación de JWT. |

### Daily 1. Fecha: 21/09/2026 - Hora: 8:30 p. m.

**Invitados:** -

**Asistentes - (Developers) Erika Quitiano / Paula Angulo**

| HU | Development | ¿Qué he hecho? | ¿Existe algún bloqueo? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU005](HU005) | Paula Angulo | Se inició la construcción de la estructura del Backend y Frontend. Se comenzó el desarrollo de la funcionalidad para reportar una mascota perdida en el front y back, también se están ajustando los mockups de las HU. | Se presentó un bloqueo con la conexión del front con el back. | Continuar con el desarrollo de la funcionalidad de reportar mascota perdida y realizar pruebas en el back. |
| [HU006](HU006) | Erika Quitiano | Se inició la construcción de la estructura del Backend y Frontend. Se comenzó el desarrollo de la funcionalidad para reportar una mascota encontrada en el front. | Se presentó un bloqueo al momento de descargar Flutter por la versión, ya que no fue compatible. | Continuar con la descarga de la versión para el desarrollo de la funcionalidad de reportar mascota encontrada y realizar pruebas en el back. |