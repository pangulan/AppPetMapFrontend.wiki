# Daily's Sprint 3

> Sprint de afinamiento. 


### Daily 4. Fecha: 11/11/2026 - Hora: 08:35 p. m.

**Invitados:** -

**Asistentes - (Developers):** Erika Quitiano / Paula Angulo

| HU | Responsable | ¿Qué he hecho? | ¿Existe algún bloqueo? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU014](HU014) Visualizar publicaciones en mapa | Erika Quitiano | Se implementó el mapa con la lista de publicaciones aprobadas y la ficha con foto y datos. Rediseño de la app (login, registro, inicio con barra de navegación). | Las llaves JWT y la contraseña de Neon quedaron en el historial del repositorio y hay que cambiarlas. | Comentarios, contacto, perfil y avisos dentro de la app. |
| [HU015](HU015) Filtrar publicaciones | Paula Angulo | En proceso: filtros por tipo, texto y cercanía ("cerca de mí") sobre el mapa y la lista. | No existen bloqueos. | Terminar los filtros y probarlos en la app. |


| HU | Responsable | ¿Qué he hecho? | ¿Existe algún bloqueo? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU016](HU016) Notificación del estado de publicación | Erika Quitiano | Se implementó la campana de avisos dentro de la app con los cambios de estado de las publicaciones, incluido el motivo cuando se rechazan. | Las notificaciones push del sistema requieren Firebase y un teléfono real; se dejaron dentro de la app. | Cerrar la entrega. |
| [HU017](HU017) Notificación de mascotas cercanas | Paula Angulo | Se implementó el aviso en la campana de las mascotas aprobadas a menos de 5 km del usuario. | Igual que HU016: las notificaciones push del sistema quedan como mejora futura. | Cerrar la entrega. |

| HU | Responsable | ¿Qué he hecho? | ¿Existe algún bloqueo? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU018](HU018) Comentar en una publicación | Erika Quitiano | Se implementaron los comentarios en la ficha de la publicación (`/api/comentarios`), tomando el usuario del token. | No existen bloqueos. | Cerrar la entrega. |
| [HU019](HU019) Contactar al autor | Paula Angulo | Se implementó el botón de la ficha para ver el teléfono y el correo de quien publicó (`/{id}/contacto`), solo con sesión y solo en publicaciones aprobadas. | No existen bloqueos. | Cerrar la entrega. |

| HU | Responsable | ¿Qué he hecho? | ¿Existe algún bloqueo? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| Seguridad y generación del APK (tarea técnica) | Erika Quitiano | Se cambiaron las llaves JWT y la contraseña de Neon, y se generó el APK de la app. | No existen bloqueos. | Dejar el último commit en `develop`. |
| [HU003](HU003) Editar perfil | Paula Angulo | Se implementó la pantalla de Perfil para editar nombre y teléfono (`/api/perfil`), tomando el usuario del token. | No existen bloqueos. | Cerrar la entrega. |

| HU | Responsable | ¿Qué he hecho? | ¿Existe algún bloqueo? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| Preparación de la entrega (tarea técnica) | Erika Quitiano | Se probó el APK en un celular y se dejó la entrega lista. | No existen bloqueos. | Presentar el Sprint Review 3. |
| Pruebas de la app (APK) | Paula Angulo | Descargué el APK generado e instalé la app en mi celular Android. La probé conectada al backend en Render (la primera conexión tardó cerca de un minuto) y funcionó. | Ninguno. | Presentar el Sprint Review 3. |



---
### Daily 3. Fecha: 09/11/2026 - Hora: 08:40 p. m.

**Invitados:** -

**Asistentes - (Developers):** Erika Quitiano / Paula Angulo

| HU | Responsable | ¿Qué he hecho? | ¿Existe algún bloqueo? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU004](HU004) Gestión de roles | Erika Quitiano | Se terminó la gestión de roles: aprobar, rechazar y listar pendientes exigen el token de un ADMINISTRADOR (401 sin token, 403 con usuario normal). El backend quedó desplegado en Render (8/11). | No existen bloqueos. | Avanzar con el mapa de publicaciones (HU014). |
| [HU013](HU013) Retirar publicación | Paula Angulo | Se terminó el panel del administrador: contadores y publicaciones activas con la opción de retirar con motivo. | No existen bloqueos. | Integrar la app en el celular y avanzar con los filtros (HU015). |

---
### Daily 2. Fecha: 04/11/2026 - Hora: 08:45 p. m.

**Invitados:** -

**Asistentes - (Developers):** Erika Quitiano / Paula Angulo

| HU | Responsable | ¿Qué he hecho? | ¿Existe algún bloqueo? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| Despliegue (tarea técnica) | Erika Quitiano | Se trabajó en el despliegue del backend en la nube. | El proceso tiene muchos pasos de configuración. | Terminar el despliegue y la gestión de roles (HU004). |
| [HU012](HU012) Rechazar publicación | Paula Angulo | El rechazo con motivo obligatorio, que desarrollé junto con HU011, quedó disponible en `develop` con la integración del 01/11. Queda pendiente protegerlo con el rol de administrador, que se hace con HU004. | Depende de la gestión de roles (HU004). | Verificar el rechazo cuando los roles estén integrados. |

---
### Daily 1. Fecha: 02/11/2026 - Hora: 08:30 p. m.

**Invitados:** -

**Asistentes - (Developers):** Erika Quitiano / Paula Angulo

| HU | Responsable | ¿Qué he hecho? | ¿Existe algún bloqueo? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU004](HU004) Gestión de roles | Erika Quitiano | Se subieron los cambios a `develop` y se avanzó en la gestión de roles y en la pantalla del administrador. | No existen bloqueos. | Terminar el panel del administrador y desplegar en la nube. |
| [HU011](HU011) Aprobar publicación | Paula Angulo | Tras el Sprint Review 2, anoté la retroalimentación del profesor para el afinamiento (diferenciar los roles con un ícono o color propio y limitar el listado a mascotas perdidas o encontradas). El 01/11 integré a `develop` la HU011 en backend y frontend, a solicitud de Erika, para integrar los roles y el panel del administrador. | No existen bloqueos. | Esperar la gestión de roles (HU004) para verificar la aprobación con un administrador. |