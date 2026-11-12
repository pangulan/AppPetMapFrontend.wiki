# Retrospectiva Sprint 2

**Fecha:** 28/10/2026

## ¿Qué salió bien?
- Se desarrolló el frontend en Flutter de las historias del Sprint 1: registro (HU001), inicio de sesión (HU002), reportar mascota encontrada (HU006) y la pantalla "Mis publicaciones" con eliminación con motivo (HU008).
- Se completaron de punta a punta (backend, frontend y pruebas) HU005, HU007, HU009 y HU011, trabajando una historia a la vez, como pidió el profesor.
- Se implementó el listado de publicaciones pendientes (HU010) y el flujo de moderación: aprobar y rechazar con motivo.
- Se conservaron las ramas de cada historia como evidencia del trabajo.
- Los errores de integración con Git se detectaron y corrigieron a tiempo.

## ¿Qué salió mal?
- Algunos Pull Requests se crearon hacia `main` en lugar de `develop`, y hubo que sincronizar las ramas (PR #12).
- Hubo trabajo duplicado entre el backend de Erika y el de Paula (listar publicaciones y pendientes).
- No se desplegó el backend en la nube antes del Review, aunque el profesor lo había pedido.
- Con la versión mostrada casi no se distinguía a qué usuario correspondía cada pantalla (publicador y moderador).
- Las historias que arrancaron solo con backend quedaron como deuda técnica (DT) durante parte del sprint.

## ¿Qué mejorar?
- Revisar la rama base antes de crear cada Pull Request: siempre `develop`.
- Confirmar entre las dos qué endpoint o pantalla se va a hacer antes de empezar, para no duplicar.
- Hacer el Daily el día en que se trabaja, aunque sea corto.
- Desplegar el backend en la nube y probar la app desde un celular antes del próximo Review.
- Diferenciar visualmente los roles (publicador y moderador) y agregar la notificación del rechazo.
- Cerrar cada historia completa (backend y frontend) antes de pasar a la siguiente, para evitar DT.

## Retroalimentación del profesor
- Comenzar ya con el ajuste visual y funcional de la aplicación.
- Diferenciar visualmente al usuario que publica del que aprueba, para la presentación final.
- Notificar al usuario cuando su publicación sea rechazada, con el motivo.

## Acciones para el Sprint 3
| Acción | Responsable |
|---|---|
| Desplegar el backend en la nube con base de datos Postgres | Erika Quitiano |
| Implementar distinción de roles (HU004) | Erika Quitiano |
| Mejorar el aspecto visual y diferenciar los roles | Erika Quitiano / Paula Angulo |
| Probar la app en celular con APK | Paula Angulo |
| Documentar Dailys, Backlog y Review del Sprint 3 | Erika Quitiano / Paula Angulo |