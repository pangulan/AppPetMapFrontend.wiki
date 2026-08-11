PetMap es una aplicación móvil que tiene como objetivo facilitar la búsqueda y el reencuentro de mascotas perdidas mediante un sistema de reportes geolocalizados. La aplicación permitirá a los usuarios registrar publicaciones de mascotas perdidas o encontradas, visualizarlas en un mapa según su ubicación, y establecer contacto entre quienes buscan a su mascota y quienes la han encontrado.

El proyecto se desarrollará utilizando Flutter para el frontend móvil y Quarkus para el backend, aplicando la metodología Scrum para la gestión del trabajo en equipo y Git Flow como estrategia de control de versiones, distribuidos en dos repositorios independientes (frontend y backend).

La aplicación tendrá las siguientes funcionalidades:

**## 1. Gestión de usuarios**

Registro e inicio de sesión con autenticación (JWT)
Edición de perfil (nombre, foto, teléfono de contacto)

**## 2. Publicaciones de mascotas**

Crear publicación de mascota perdida (foto, descripción, especie, ubicación, fecha)
Crear publicación de mascota encontrada
Editar o eliminar publicaciones propias
Marcar una publicación como "resuelta" cuando la mascota es recuperada

**## 3. Búsqueda y geolocalización**

Visualización de publicaciones en un mapa según cercanía al usuario
Filtros de búsqueda por especie, fecha y zona geográfica

**## 4. Notificaciones**

Alertas cuando se publica una mascota cerca de la ubicación del usuario
Notificación cuando alguien comenta en una publicación propia

**## 5. Interacción entre usuarios**

Comentarios en las publicaciones para aportar información
Contacto directo con el autor de una publicación (teléfono/WhatsApp o medio similar)
Lo que el proyecto NO incluirá (fuera de alcance)
Pagos dentro de la aplicación
Chat en tiempo real avanzado
Reconocimiento automático de mascotas mediante inteligencia artificial
Verificación de identidad avanzada de usuarios