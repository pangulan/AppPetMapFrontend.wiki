# Sprint Review 3


**Asistentes:** Erika Quitiano / Paula Angulo / Asesor

## Objetivo del sprint
Afinar la aplicación: desplegar el backend en la nube con base de datos Postgres, distinguir los roles de usuario, mejorar el aspecto visual y completar las historias pendientes del Backlog.

## Historias trabajadas

| HU | Descripción | Responsable | Estado |
|---|---|---|---|
| HU003 | Editar perfil | Paula Angulo | Terminada: edición de nombre y teléfono desde Perfil |
| HU004 | Gestión de roles | Erika Quitiano | Terminada: la moderación exige token JWT de ADMINISTRADOR (401 sin token, 403 con usuario normal) |
| HU011 | Aprobar publicación (afinamiento) | Paula Angulo | Terminada: pantalla de moderación con foto grande, etiquetas y botones con texto |
| HU012 | Rechazar publicación | Erika Quitiano | Terminada: rechazo con motivo obligatorio, visible para quien publicó |
| HU013 | Retirar publicación | Paula Angulo | Terminada: el administrador retira publicaciones activas con motivo |
| HU014 | Visualizar publicaciones en mapa | Erika Quitiano | Terminada: mapa con publicaciones aprobadas y ficha con foto y datos |
| HU015 | Filtrar publicaciones | Paula Angulo | Terminada: filtros por tipo, texto y cercanía |
| HU016 | Notificación del estado de publicación | Erika Quitiano | Terminada: campana de avisos dentro de la app, con el motivo si se rechaza |
| HU017 | Notificación de mascotas cercanas | Paula Angulo | Terminada: aviso de mascotas aprobadas a menos de 5 km |
| HU018 | Comentar en una publicación | Erika Quitiano | Terminada: comentarios en la ficha |
| HU019 | Contactar al autor | Paula Angulo | Terminada: teléfono y correo de quien publicó, solo con sesión y en publicaciones aprobadas |

## Demostración
- **Despliegue:** backend en Render con base de datos Postgres en Neon; la app se instala por APK en celulares Android y se probó en un celular real.
- **Usuario normal:** registro, inicio de sesión, reportar mascota (perdida o encontrada), mis publicaciones con estado y motivo de rechazo, mapa con filtros, comentarios, contacto, avisos y perfil.
- **Administrador:** ve solo su panel (contadores, moderar, publicaciones activas con retirar), distinto de la vista del usuario normal.

## Retroalimentación del Sprint 2 atendida
- Los roles se distinguen visualmente: el administrador tiene su propio panel.
- Se aplicó el ajuste visual (rediseño de la app) y el ajuste funcional (roles con token, mapa y avisos).
- El usuario recibe un aviso con el motivo cuando su publicación es rechazada.

## Mejoras futuras
- Notificaciones push del sistema (requieren Firebase y un teléfono real).
- Pantalla para gestionar los roles desde la app.
- Aviso a quien publica cuando un administrador retira su publicación.

## Retroalimentación del profesor
