# Modelo Conceptual

## Descripción
El modelo conceptual representa las entidades principales de PetMap, sus atributos y cómo se relacionan. Describe el dominio del problema (usuarios que reportan mascotas perdidas o encontradas y administradores que las moderan), sin entrar en detalles de implementación.

## Diagrama

<img width="6627" height="1142" alt="modelo conceptual-2026-11-12-203901" src="https://github.com/user-attachments/assets/731be296-0027-45dc-8e71-bb3bdf007798" />



## Entidades

| Entidad | Descripción | Atributos principales |
|---|---|---|
| Usuario | Persona registrada en la aplicación. Puede ser publicador o administrador. | nombre, correo, contraseña, teléfono, rol |
| Publicación | Reporte de una mascota perdida o encontrada. | tipo, especie, descripción, foto, latitud, longitud, fecha, estado, motivo de rechazo |
| Comentario | Mensaje que un usuario deja en una publicación aprobada. | texto, fecha |
| Aviso | Notificación dentro de la app sobre una publicación (cambio de estado o mascota cercana). | mensaje, fecha, leído |

## Relaciones
- Un **usuario** puede crear muchas **publicaciones**; cada publicación pertenece a un solo usuario (su autor).
- Un **administrador** modera (aprueba, rechaza o retira) muchas publicaciones.
- Una **publicación** puede tener muchos **comentarios**; cada comentario pertenece a un usuario y a una publicación.
- Un **usuario** recibe muchos **avisos**, generados por cambios de estado de sus publicaciones o por mascotas aprobadas cercanas.

## Enumeraciones
- **Rol:** PUBLICADOR, ADMINISTRADOR.
- **Tipo de publicación:** PERDIDA, ENCONTRADA.
- **Estado de la publicación:** PENDIENTE, APROBADA, RECHAZADA, RESUELTA, CERRADA.

## Reglas de negocio principales
- Toda publicación nueva queda en estado PENDIENTE hasta que un administrador la apruebe o la rechace.
- El rechazo exige un motivo, que se muestra a quien publicó.
- Solo se pueden editar publicaciones en estado PENDIENTE o APROBADA.
- Solo el autor puede marcar su publicación perdida como resuelta o su publicación encontrada como cerrada.
- Solo los administradores pueden aprobar, rechazar y retirar publicaciones.
- El contacto del autor (teléfono y correo) solo se muestra a usuarios con sesión iniciada y en publicaciones aprobadas.
- La eliminación de una publicación es lógica y guarda el motivo.