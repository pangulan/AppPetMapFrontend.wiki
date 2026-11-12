# Sprint Review 2

**Fecha:** 28/10/2026
**Modalidad:** Virtual, revisión con el profesor
**Asistentes:** Erika Quitiano / Paula Angulo / Asesor

## Objetivo del sprint
Desarrollar el frontend de las historias del Sprint 1 y avanzar en la gestión de publicaciones: reportar, editar, marcar como resuelta y moderar (aprobar o rechazar).

## Historias trabajadas

| HU | Descripción | Responsable | Estado al 28/10 |
|---|---|---|---|
| HU001 | (DT) Registro | Erika Quitiano | Terminada: pantalla de registro en Flutter con validación, conectada a `POST /api/usuarios/registro` (maneja errores 400 y 409) |
| HU002 | Iniciar sesión | Erika Quitiano | Terminada: pantalla de inicio de sesión conectada al backend |
| HU006 | (DT) Reportar mascota encontrada | Erika Quitiano | Terminada: foto desde galería o cámara, ubicación por GPS, fecha y validaciones; conectada a `POST /api/publicaciones/encontrada` |
| HU008 | (DT) Eliminar publicación | Erika Quitiano | Terminada: pantalla "Mis publicaciones" y eliminación con motivo obligatorio (`GET /mias`, `POST /{id}/eliminar`) |
| HU010 | Consultar publicaciones pendientes | Erika Quitiano | Terminada: listado de pendientes para el moderador. Además, como adelanto, marcar una publicación como cerrada |
| HU005 | (DT) Reportar mascota perdida | Paula Angulo | Terminada (backend y frontend) |
| HU007 | (DT) Editar publicación | Paula Angulo | Terminada (backend y frontend) |
| HU009 | (DT) Marcar mascota como encontrada | Paula Angulo | Terminada (backend y frontend) |
| HU011 | Aprobar publicación | Paula Angulo | Terminada; incluye el rechazo con motivo obligatorio (HU012, adelantada) |

## Demostración
Se mostró el flujo de moderación: un usuario publica y la publicación queda en estado PENDIENTE; un usuario moderador la ve en "Moderar publicaciones", la aprueba (pasa a estar visible para el usuario final y desaparece de la lista de pendientes) o la rechaza indicando un motivo (por ejemplo, "falta foto").

## Retroalimentación del profesor
- Se debe comenzar ya con el ajuste visual y el ajuste funcional de la aplicación.
- En la presentación final es importante diferenciar visualmente cuándo se ingresa con un usuario y cuándo con otro: el usuario que publica y el que aprueba.
- Al rechazar una publicación, el usuario que la publicó debe recibir una notificación con el motivo.

## Pendiente tras el review
- Despliegue del backend en la nube (no estaba desplegado al momento de la revisión).
- Distinción de roles (HU004): hasta ahora cualquier usuario existente podía moderar.
- Ajustes visuales y notificación del rechazo.