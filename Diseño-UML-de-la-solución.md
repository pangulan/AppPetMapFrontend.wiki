# Diseño UML de la solución

## Descripción
Este apartado presenta el diseño de PetMap mediante diagramas UML: la arquitectura general, las clases del backend, la secuencia de la moderación de una publicación y el ciclo de vida de una publicación.

## 1. Arquitectura de la solución
La aplicación móvil en Flutter consume una API REST en Quarkus, protegida con tokens JWT, desplegada en Render. Los datos se guardan en una base de datos PostgreSQL alojada en Neon.

<img width="1762" height="5070" alt="DiseñoUMLArq-2026-11-12-204017" src="https://github.com/user-attachments/assets/43f997d5-818a-47fb-b0d3-54218b6efde9" />


## 2. Diagrama de clases del backend
El backend se organiza en capas: los recursos REST reciben las peticiones, los servicios aplican las reglas de negocio, los repositorios acceden a la base de datos y las entidades representan los datos.

<img width="8192" height="3605" alt="DiseñoUMLclasesback-2026-11-12-204209" src="https://github.com/user-attachments/assets/8bf89bc7-b011-42ee-b6e0-e0d240a1bea4" />

## 3. Diagrama de secuencia: moderar una publicación
Muestra cómo un administrador consulta las publicaciones pendientes y las aprueba o las rechaza con un motivo. La API valida el rol de administrador, que la publicación esté en estado PENDIENTE y, en el rechazo, que exista el motivo.

<img width="2532" height="2710" alt="DiseñoUMLclasessec-2026-11-12-204815" src="https://github.com/user-attachments/assets/8ce58eaa-d30e-42de-8b1f-d8757f5cea84" />


## 4. Diagrama de estados de la publicación
Describe los estados por los que pasa una publicación: nace como PENDIENTE y un administrador la aprueba o la rechaza. Una publicación aprobada puede marcarse como resuelta (si es perdida) o cerrada (si es encontrada) por su autor, y también puede ser retirada por un administrador.

<img width="6627" height="770" alt="DiseñoUMLArq-2026-11-12-203914" src="https://github.com/user-attachments/assets/349312b7-4a2c-4b95-a616-677a9910c865" />

## Tecnologías
- **Frontend:** Flutter (Dart).
- **Backend:** Quarkus (Java), API REST con autenticación JWT.
- **Base de datos:** PostgreSQL en Neon.
- **Despliegue:** Render.
- **Distribución:** APK para Android.