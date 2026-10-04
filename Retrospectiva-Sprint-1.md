# Retrospectiva Sprint 1

**Fecha:** 28/09/2026
**Asistentes (Developers):** Erika Quitiano / Paula Angulo

---

## 🎯 Objetivo del Sprint
Construir la base del backend (Quarkus + Neon) y comenzar el frontend (Flutter), entregando las primeras historias de CRUD de publicaciones (HU005, HU006, HU007, HU009) y de autenticación (HU001, HU002), además de iniciar HU008.

---

## ✅ ¿Qué salió bien?

- Se logró completar y probar exitosamente en el backend: **HU001** (registro), **HU002** (inicio de sesión con JWT), **HU005** (crear publicación perdida), **HU006** (crear publicación encontrada), **HU007** (editar publicación propia), **HU008** (eliminar publicación propia) y **HU009** (marcar como resuelta).
- La arquitectura base construida para HU006 (Entity, Repository, Service, Resource) se reutilizó eficientemente para las siguientes historias, acelerando el desarrollo del resto del CRUD de publicaciones.
- Se resolvieron de forma autónoma varios problemas técnicos de entorno (instalación de Java, configuración de llaves JWT en formato correcto, conexión a Neon), dejando una base de conocimiento útil para el resto del proyecto.
- Buena comunicación entre el equipo para identificar y resolver bloqueos de integración (conflictos de merge) antes de que afectaran el avance de otras historias.

## ⚠️ ¿Qué no salió bien / dificultades?

- **Pull Requests sin integrar a tiempo:** Los PRs de HU005 y HU007 no se fusionaron a `develop` apenas se completaron, sino varios días después (detectado hasta el Daily 4). Esto generó conflictos de merge adicionales por desarrollo en paralelo sobre los mismos archivos.
- **Errores recurrentes en configuración de ramas y Pull Requests:** Se presentaron casos donde un PR se fusionó hacia `main` en lugar de `develop` por no verificar el campo "base" antes de confirmar, lo que obligó a sincronizar ambas ramas manualmente después.
- **Bloqueos de entorno al inicio del sprint:** La instalación de Flutter y la configuración de Java tomaron más tiempo del esperado por incompatibilidades de versión y problemas de permisos en Mac, retrasando el arranque del frontend.
- **Frontend quedó rezagado respecto al backend:** Para el cierre del sprint, el avance de frontend en Flutter apenas comenzaba (configuración de entorno), mientras que el backend ya tenía 7 historias completas.
- **Desarrollo paralelo de historias de usuario:** Se trabajó el backend de varias HUs (HU005, HU006, HU007, HU008, HU009) de forma simultánea, dejando el frontend completamente rezagado. El profesor indicó que la metodología correcta es completar una historia de usuario por completo (backend + frontend) antes de iniciar la siguiente.
- **Orden de los registros Daily:** Los Dailys se venían registrando del más antiguo al más reciente. El profesor indicó que el registro más reciente debe ir primero (arriba).

## 💡 Lecciones aprendidas

- Verificar siempre que el campo **"base"** de un Pull Request apunte a `develop` (nunca a `main`) antes de confirmar la creación del PR.
- Los Pull Requests deben integrarse a `develop` tan pronto como una historia quede probada y lista, en vez de acumularse, para reducir conflictos de merge por desarrollo paralelo.
- Validar la versión y compatibilidad de las herramientas (Flutter, Java) antes de iniciar el sprint, idealmente en una sesión de preparación de entorno compartida por el equipo.

## 🔧 Acciones de mejora para el próximo sprint

| Acción | Responsable |
|---|---|
| Revisar y fusionar cada Pull Request a `develop` máximo 1 día después de completar y probar la historia. | Erika Quitiano / Paula Angulo |
| Antes de crear un PR, confirmar explícitamente que "base: develop" esté seleccionado. | Erika Quitiano / Paula Angulo |
| Priorizar el avance del frontend en Flutter desde el inicio del Sprint 2, para equilibrar el ritmo con el backend. | Paula Angulo / Erika Quitiano |
| Documentar en un README del repositorio los pasos de instalación del entorno (Java, Flutter, Neon) para evitar reinvertir tiempo si se reinstala o si se suma un nuevo integrante. | Erika Quitiano |
| A partir del Sprint 2, cerrar cada historia de usuario completa (back + front) antes de iniciar la siguiente. | Erika Quitiano / Paula Angulo |

---

## 📊 Resumen de historias completadas en el Sprint 1

| HU | Descripción | Responsable | Estado |
|---|---|---|---|
| HU001 | Registro de usuario | Erika Quitiano | ✅ Completada en el Backend |
| HU002 | Inicio de sesión (JWT) | Erika Quitiano | ✅ Completada en el Backend |
| HU005 | Crear publicación de mascota perdida | Paula Angulo | ✅ Completada en el Backend |
| HU006 | Crear publicación de mascota encontrada | Erika Quitiano | ✅ Completada en el Backend |
| HU007 | Editar publicación propia | Paula Angulo | ✅ Completada en el Backend |
| HU008 | Eliminar publicación propia | Erika Quitiano | ✅ Completada en el Backend |
| HU009 | Marcar publicación como resuelta | Paula Angulo | ✅ Completada en el Backend |
| Frontend (configuración de entorno) | Instalación y configuración de Flutter | Erika Quitiano / Paula Angulo| 🟡 En progreso |