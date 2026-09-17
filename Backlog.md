# Backlog

## Product Backlog Priorizado

| Código | HU | PHU* | Sprint 1 | Sprint 2 | Sprint 3 | Responsable |
|---|---|---|---|---|---|---|
| [HU003](HU003) | Crear publicación de mascota | 8 | X | | | Erika Quitiano |
| [HU004](HU004) | Editar/eliminar publicación propia | 3 | X | | | Paula Angulo |
| [HU015](HU015) | Registro e inicio de sesión | 5 | X | | | Erika Quitiano / Paula Angulo |
| [HU001](HU001) | Editar perfil | 3 | | X | | Erika Quitiano |
| [HU002](HU002) | Distinción de roles | 5 | | X | | Paula Angulo |
| [HU005](HU005) | Marcar publicación como resuelta | 3 | | X | | Erika Quitiano |
| [HU006](HU006) | Listado de publicaciones pendientes | 5 | | X | | Paula Angulo |
| [HU007](HU007) | Aprobar publicación | 3 | | X | | Erika Quitiano |
| [HU008](HU008) | Rechazar publicación | 3 | | X | | Paula Angulo |
| [HU009](HU009) | Eliminar publicación ya publicada | 3 | | X | | Erika Quitiano |
| [HU010](HU010) | Visualización en mapa | 8 | | | X | Paula Angulo |
| [HU011](HU011) | Filtrar publicaciones | 5 | | | X | Erika Quitiano |
| [HU012](HU012) | Notificación de estado de publicación | 5 | | | X | Paula Angulo |
| [HU013](HU013) | Notificación de publicaciones cercanas | 5 | | | X | Erika Quitiano |
| [HU014](HU014) | Comentar y contactar al autor | 5 | | | X | Paula Angulo |

## Sprint Backlog (1)

| Código | HU | PHU* | Responsable |
|---|---|---|---|
| [HU003](HU003) | Crear publicación de mascota | 8 | Erika Quitiano |
| [HU004](HU004) | Editar/eliminar publicación propia | 3 | Paula Angulo |
| [HU015](HU015) | Registro e inicio de sesión | 5 | Erika Quitiano / Paula Angulo |

**PHU\*** (Puntos de Historia de Usuario - Story Point)

## Justificación del orden de sprints

**Sprint 1** contiene las historias base de las que dependen todas las demás: sin `Publicacion` creada (HU003) no hay nada que editar, resolver, aprobar, mostrar en mapa ni comentar. HU004 se agrupa aquí porque completa el CRUD básico junto con HU003. HU015 (autenticación) se incluye porque roles y permisos (HU002, HU006-HU009) dependen de saber quién es el usuario.

**Sprint 2** cubre el flujo de moderación completo: perfil, roles, y todo el ciclo de vida de una publicación (resolver, listar pendientes, aprobar, rechazar, eliminar).

**Sprint 3** cubre las funcionalidades de descubrimiento y engagement, que dependen de tener publicaciones ya aprobadas circulando: mapa, filtros, notificaciones y comentarios.