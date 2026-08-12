||Requerimientos Funcionales RF||
|--------|------------|----------|
|### Código| ### Descripción | ### Prioridad |
|RF01|	El sistema debe permitir registrar un usuario nuevo con nombre, correo y contraseña.| Alta |
|RF02|	El sistema debe permitir a un usuario iniciar sesión con correo y contraseña.| Alta |
|RF03|El sistema debe permitir a un usuario registrado publicar un reporte de mascota perdida, incluyendo foto, especie, descripción y última ubicación vista.| Alta |
|RF04|El sistema debe permitir a un usuario registrado publicar un reporte de mascota encontrada, incluyendo foto, especie, descripción y ubicación actual.| Alta |
|RF05|	El sistema debe mostrar los reportes publicados en un mapa según su ubicación geográfica.| Alta |
|RF06|	El sistema debe permitir filtrar los reportes por especie, tipo (perdido/encontrado) y zona geográfica.| Media |
|RF07|	El sistema debe permitir consultar el detalle de un reporte, incluyendo los datos de contacto del usuario que lo publicó.| Alta |
|RF08|	El sistema debe permitir al usuario que publicó un reporte marcarlo como resuelto una vez la mascota es recuperada.| Media |
|RF09|	El sistema debe permitir editar o eliminar un reporte propio mientras esté activo.| Media |
|RF10|	El sistema debe permitir cerrar sesión desde la aplicación.| Alta |
|--------|--------|--------|



||## Requerimientos No Funcionales RNF||
|--------|------------|----------|
|### Código| ### Descripción | ### Categoria |
|RNF1| La aplicación debe responder a las consultas de búsqueda/filtro en un tiempo menor a 3 segundos.| Rendimiento |
|RNF2| La aplicación debe responder a las consultas de búsqueda/filtro en un tiempo menor a 3 segundos.| Seguridad |
|RNF3|	La comunicación entre la app y el backend debe realizarse mediante HTTPS.| Seguridad |
|RNF04|La aplicación debe ser compatible con dispositivos Android 8.0 en adelante.| Compatibilidad|
|RNF05|El backend debe exponer una API REST documentada| Mantenibilidad |
|RNF06| La interfaz debe ser intuitiva, permitiendo publicar un reporte en máximo 3 pasos.| Usabilidad |
|RNF07|El sistema debe soportar al menos 50 usuarios concurrentes en pruebas de carga.| Escalabilidad |
|RNF08|El código debe seguir el flujo de trabajo Git Flow y estar documentado en GitHub.| Mantenibilidad|
|RNF09| Las imágenes subidas por los usuarios deben comprimirse antes de almacenarse, para optimizar el uso de almacenamiento.| Rendimiento|
