# Requisitos funcionales 

## HU001. Registrar Usuario
### Descripción: 
Como nuevo usuario, quiero poder registrarme en el sitio para crear una cuenta y acceder a funcionalidades personalizadas.
### Criterios de Aceptación:
* El formulario de registro debe incluir campos para el nombre de usuario, correo electrónico y contraseña.
* Al enviar el formulario, los datos deben ser validados en el frontend (formato del correo electrónico, longitud de la contraseña, etc.).
* Si la validación es exitosa, se debe mostrar un mensaje de confirmación y redirigir al usuario a la página de inicio de sesión.
* Si la validación falla, se deben mostrar mensajes de error apropiados.

## HU002. Iniciar Sesión
### Descripción: 
Como usuario registrado, quiero poder iniciar sesión en el sitio para acceder a mi cuenta y ver mis pedidos.
### Criterios de Aceptación:
* El formulario de inicio de sesión debe incluir campos para el correo electrónico y la contraseña.
* Al enviar el formulario, los datos deben ser validados en el frontend.
* Si la validación es exitosa, el usuario debe ser redirigido a la página de perfil o inicio.
* Si la validación falla, se debe mostrar un mensaje de error.

## HU003. Visualizar Productos
### Descripción: 
Como usuario, quiero poder ver los productos en el sitio para explorar las opciones disponibles.
Criterios de Aceptación:
* La página de productos debe mostrar una lista de productos con imágenes, nombres y precios.
* Los productos deben poder ser filtrados y clasificados según diferentes criterios (precio, categoría, etc.).
* Debe haber enlaces o botones para ver más detalles de cada producto.

## HU004. Buscar Productos
### Descripción: 
Como usuario, quiero poder buscar productos usando una barra de búsqueda para encontrar rápidamente lo que estoy buscando.
### Criterios de Aceptación:
* Debe haber una barra de búsqueda en la página de productos.
* Al ingresar un término de búsqueda, se deben mostrar los resultados correspondientes.
* Los resultados deben actualizarse dinámicamente a medida que se ingresa el texto.

## HU005. Ver Detalles del Producto
### Descripción:
Como usuario, quiero poder ver los detalles de un producto para obtener información más específica antes de realizar una compra.
### Criterios de Aceptación:
* La página de detalles del producto debe mostrar una imagen grande, una descripción completa, el precio y las opciones de talla.
* Debe haber un botón para agregar el producto al carrito.
* La página debe permitir seleccionar la talla y mostrar el precio actualizado según la selección.

## HU006. Agregar al Carrito
### Descripción: 
Como usuario, quiero poder agregar productos a mi carrito de compras para poder comprarlos en el futuro.
### Criterios de Aceptación:
* Debe haber un botón "Agregar al carrito" en la página de detalles del producto y en la página de listado de productos.
* Al hacer clic en el botón, el producto debe ser agregado al carrito (almacenado en localStorage o sessionStorage).
* Debe mostrarse una confirmación visual (como un mensaje emergente o un cambio en el ícono del carrito).

## HU007. Ver Carrito de Compras
### Descripción: 
Como usuario, quiero poder ver los productos que he agregado a mi carrito para revisar mi selección antes de pagar.
###Criterios de Aceptación:
* La página del carrito debe mostrar todos los productos agregados con imágenes, nombres, precios y cantidades.
* Debe mostrarse el total de la compra.
* Debe haber opciones para eliminar productos del carrito o modificar la cantidad.
