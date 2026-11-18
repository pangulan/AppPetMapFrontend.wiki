# Retrospectiva Sprint 3



## ¿Qué salió bien?
- El backend quedó desplegado en la nube (Render) con Postgres (Neon), y la app se probó con APK en celulares Android reales.
- Se completaron todas las historias del Backlog, incluidas las notificaciones dentro de la app, los comentarios, el contacto, los filtros y el perfil.
- Se atendió la retroalimentación del profesor: roles diferenciados visualmente, rediseño de la app y aviso del motivo de rechazo.
- Se corrigió la seguridad: se sacaron los secretos del repositorio y se cambiaron la contraseña de la base de datos y las llaves JWT.


## ¿Qué salió mal?
- Las llaves JWT y la contraseña de la base de datos quedaron en el historial del repositorio público y hubo que cambiarlas.
- Los Dailys se registraron al final y no los días en que se trabajó.
- Las notificaciones push del sistema no se implementaron (requieren Firebase y un teléfono real); se resolvieron dentro de la app.

## ¿Qué mejorar?
- No subir secretos al repositorio: usar un archivo `.env` ignorado por Git desde el inicio.
- Planificar el despliegue y las pruebas en celular desde la mitad del sprint.

## Lecciones aprendidas
- Cada historia debe cerrarse completa (backend y frontend) antes de iniciar la siguiente.
- Los Pull Requests siempre van hacia `develop`, y las ramas se conservan como evidencia.
- Desplegar temprano en la nube evita problemas de configuración al final.