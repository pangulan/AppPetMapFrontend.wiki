PetMap es una aplicación móvil que tiene como objetivo facilitar la búsqueda y el reencuentro de mascotas perdidas mediante un sistema de reportes geolocalizados. La aplicación permitirá a los usuarios registrar publicaciones de mascotas perdidas o encontradas, visualizarlas en un mapa según su ubicación, y establecer contacto entre quienes buscan a su mascota y quienes la han encontrado. Para garantizar la calidad del contenido publicado, el sistema contará con un flujo de moderación en el que un administrador revisa y aprueba las publicaciones antes de que sean visibles para la comunidad.

El proyecto se desarrollará utilizando Flutter para el frontend móvil y Quarkus para el backend, aplicando la metodología Scrum para la gestión del trabajo en equipo y Git Flow como estrategia de control de versiones, distribuidos en dos repositorios independientes (frontend y backend).

## **Roles del sistema**

* Publicador (usuario común): se registra, crea publicaciones de mascotas perdidas o encontradas, y las gestiona.
* Administrador: revisa las publicaciones enviadas por los publicadores y decide si se aprueban o se rechazan antes de que sean visibles públicamente.
* La aplicación tendrá las siguientes funcionalidades:

### **1. Gestión de usuarios y roles**

* Registro e inicio de sesión con autenticación (JWT)
* Edición de perfil (nombre, foto, teléfono de contacto)
* Distinción entre rol publicador y rol administrador

### **2. Publicaciones de mascotas**

* Crear publicación de mascota perdida o encontrada (foto, descripción, especie, ubicación, fecha), quedando en estado "pendiente de revisión"
* Editar o eliminar publicaciones propias
* Marcar una publicación como "resuelta" cuando la mascota es recuperada

### **3. Moderación de contenido**

* El administrador visualiza las publicaciones pendientes de revisión
* El administrador aprueba una publicación, haciéndola visible públicamente
* El administrador rechaza una publicación indicando un motivo
* El administrador puede eliminar o dar de baja una publicación ya publicada

### **4. Búsqueda y geolocalización**

* Visualización en mapa de las publicaciones aprobadas, según cercanía al usuario
* Filtros de búsqueda por especie, fecha y zona geográfica

### **5. Notificaciones**

* Notificación al publicador cuando su publicación es aprobada o rechazada
* Notificación a usuarios cercanos cuando se aprueba una nueva publicación en su zona

### **6. Interacción entre usuarios**

* Comentarios en las publicaciones para aportar información
* Contacto directo con el autor de una publicación (teléfono/WhatsApp o medio similar)
* Lo que el proyecto NO incluirá (fuera de alcance)
* Pagos dentro de la aplicación
* Chat en tiempo real avanzado
* Reconocimiento automático de mascotas mediante inteligencia artificial
* Verificación de identidad avanzada de usuarios

### **Lo que el proyecto NO incluirá (fuera de alcance)**

* Pagos dentro de la aplicación
* Chat en tiempo real avanzado
* Reconocimiento automático de mascotas mediante inteligencia artificial
* Verificación de identidad avanzada de usuarios