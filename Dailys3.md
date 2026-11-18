# Daily's Sprint 3

> Sprint de afinamiento. Los Dailys se registraron a partir del avance real de cada fecha.

### Daily 4. Fecha: 16/11/2026 - Hora: 08:30 p. m.

**Invitados:** -

**Asistentes - (Developers):** Erika Quitiano / Paula Angulo

| HU | Development | ¿Qué he hecho? | ¿Existe algún bloqueo? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU014](HU014) / [HU015](HU015) / [HU016](HU016) / [HU017](HU017) / [HU018](HU018) / [HU019](HU019) / [HU003](HU003) | Erika Quitiano | Se cerraron las historias del sprint: mapa con ficha (HU014), filtros por tipo, texto y cercanía (HU015), avisos dentro de la app sobre el estado de las publicaciones y mascotas cercanas (HU016 y HU017), comentarios (HU018), contacto del autor (HU019) y editar perfil (HU003). Se cambiaron las llaves JWT y la contraseña de Neon, y se generó el APK. | Las notificaciones push del sistema requieren Firebase y un teléfono real; se dejaron dentro de la app. | Dejar el último commit en `develop` y preparar la entrega. |
| Pruebas de la app (APK) | Paula Angulo | Descargué el APK generado e instalé la app en mi celular Android. La probé conectada al backend en Render (la primera conexión tardó cerca de un minuto) y funcionó. | Ninguno. | Presentar el Sprint Review 3. |

---
### Daily 3. Fecha: 09/11/2026 - Hora: 08:40 p. m.

**Invitados:** -

**Asistentes - (Developers):** Erika Quitiano / Paula Angulo

| HU | Development | ¿Qué he hecho? | ¿Existe algún bloqueo? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU013](HU013) | Erika Quitiano | Se terminó el panel del administrador: contadores y publicaciones activas con la opción de retirar con motivo. El backend quedó desplegado en Render (8/11). | No existen bloqueos. | Integrar la app en el celular de Paula y avanzar con el mapa de publicaciones (HU014). |
| [HU010](HU010) | Paula Angulo | El listado de publicaciones pendientes, que desarrollé junto con la moderación y quedó en `develop`, es la fuente de la pantalla "Moderar publicaciones". Con la gestión de roles de Erika, ahora exige el token de un administrador. | No existen bloqueos. | Probar la moderación con el backend en la nube. |

---
### Daily 2. Fecha: 04/11/2026 - Hora: 08:45 p. m.

**Invitados:** -

**Asistentes - (Developers):** Erika Quitiano / Paula Angulo

| HU | Development | ¿Qué he hecho? | ¿Existe algún bloqueo? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| Despliegue (tarea técnica) | Erika Quitiano | Se trabajó en el despliegue del backend en la nube. | El proceso tiene muchos pasos de configuración. | Terminar el despliegue y el panel del administrador (HU013). |
| [HU012](HU012) | Paula Angulo | El rechazo de publicaciones con motivo obligatorio, que desarrollé junto con HU011, quedó disponible en `develop` con la integración del 01/11. Queda pendiente protegerlo con el rol de administrador, que lo hace Erika con HU004. | Depende de la gestión de roles (HU004) de Erika. | Verificar el rechazo cuando los roles estén integrados. |

---
### Daily 1. Fecha: 02/11/2026 - Hora: 08:30 p. m.

**Invitados:** -

**Asistentes - (Developers):** Erika Quitiano / Paula Angulo

| HU | Development | ¿Qué he hecho? | ¿Existe algún bloqueo? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU004](HU004) | Erika Quitiano | Subió sus cambios a `develop` y avanzó en la gestión de roles y en la pantalla del administrador. | No existen bloqueos. | Terminar el panel del administrador y desplegar en la nube. |
| [HU011](HU011) | Paula Angulo | Tras el Sprint Review 2, anoté con Erika la retroalimentación del profesor para el afinamiento (diferenciar los roles con un ícono o color propio y limitar el listado a mascotas perdidas o encontradas). El 01/11 integré a `develop` la HU011 (aprobar publicaciones) en backend y frontend, a solicitud de Erika, que necesitaba la rama actualizada para integrar los roles y el panel del administrador. | No existen bloqueos. | Esperar la gestión de roles (HU004) para verificar la aprobación con un administrador. |