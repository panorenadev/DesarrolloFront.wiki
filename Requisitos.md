# Requisitos funcionales 

## HU001. Registrar Usuario
### Descripción: Como nuevo usuario, quiero poder registrarme en el sitio para crear una cuenta y acceder a funcionalidades personalizadas.
### Criterios de Aceptación:
* El formulario de registro debe incluir campos para el nombre de usuario, correo electrónico y contraseña.
* Al enviar el formulario, los datos deben ser validados en el frontend (formato del correo electrónico, longitud de la contraseña, etc.).
* Si la validación es exitosa, se debe mostrar un mensaje de confirmación y redirigir al usuario a la página de inicio de sesión.
* Si la validación falla, se deben mostrar mensajes de error apropiados.

## HU002. Iniciar de Sesión
Nombre: Inicio de Sesión
Descripción: Como usuario registrado, quiero poder iniciar sesión en el sitio para acceder a mi cuenta y ver mis pedidos.
Criterios de Aceptación:
El formulario de inicio de sesión debe incluir campos para el correo electrónico y la contraseña.
Al enviar el formulario, los datos deben ser validados en el frontend.
Si la validación es exitosa, el usuario debe ser redirigido a la página de perfil o inicio.
Si la validación falla, se debe mostrar un mensaje de error.

## 2. Navegación de Productos
o	Interfaz de usuario: Diseñar y desarrollar páginas de listado de productos.
o	Filtrado y clasificación: Implementar filtros y opciones de clasificación en el frontend.
3.	Detalles del Producto
o	Interfaz de usuario: Crear la página de detalles del producto con imágenes, descripciones y reseñas.
4.	Carrito de Compras
o	Interfaz de usuario: Implementar la UI del carrito de compras.
o	Almacenamiento temporal: Usar localStorage o sessionStorage para almacenar temporalmente los artículos del carrito.
5.	Proceso de Compra
o	Interfaz de usuario: Diseñar formularios para la información de pago y envío.
o	Validación de datos: Validar los datos de los formularios antes de enviarlos al backend.
6.	Gestión de Pedidos
o	Interfaz de usuario: Crear páginas para que los usuarios vean el estado de sus pedidos.
7.	Búsqueda de Productos
o	Interfaz de usuario: Implementar la barra de búsqueda y mostrar los resultados.
o	Filtrado en el frontend: Realizar búsquedas simples si los datos están disponibles en el frontend.
8.	Reseñas y Calificaciones de Productos
o	Interfaz de usuario: Formularios para que los usuarios dejen reseñas y calificaciones.
o	Visualización: Mostrar las reseñas y calificaciones en la página de detalles del producto.
9.	Perfil de Usuario
o	Interfaz de usuario: Diseñar la página de perfil del usuario.
o	Edición de datos: Formularios para editar la información del usuario.
