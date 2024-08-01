# Requisitos funcionales (RF)

## ÉPICA 1: GESTIÓN USUARIO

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

## ÉPICA 2: CONTROL DE PRODUCTOS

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

## ÉPICA 3: COMPRA DE PRODUCTOS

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
### Criterios de Aceptación:
* La página del carrito debe mostrar todos los productos agregados con imágenes, nombres, precios y cantidades.
* Debe mostrarse el total de la compra.
* Debe haber opciones para eliminar productos del carrito o modificar la cantidad.

# Requisitos no funcionales (RNF)

## ÉPICA 4: ATRIBUTOS DE CALIDAD
## HU008. Responsividad en Móviles y Escritorios
### Descripción: 
Como usuario, quiero que el sitio sea completamente funcional y visualmente atractivo en dispositivos móviles y de escritorio.
### Criterios de Aceptación:
*El diseño debe adaptarse automáticamente a diferentes tamaños de pantalla (móviles, tabletas, escritorios).
*Los elementos de la interfaz deben ser fáciles de usar en pantallas táctiles y con ratón.
*El contenido debe ser legible y accesible sin necesidad de hacer zoom.

## HU009. Accesibilidad para Usuarios con Discapacidades
### Descripción: 
Como usuario con discapacidades, quiero que el sitio sea accesible utilizando tecnologías de asistencia como lectores de pantalla y navegación por teclado.
### Criterios de Aceptación:
* El sitio debe cumplir con las pautas de accesibilidad WCAG 2.1 (por ejemplo, contraste de color, texto alternativo para imágenes).
* Los formularios deben ser navegables con el teclado y las etiquetas deben estar claramente asociadas con los campos de entrada.
* Los elementos interactivos deben ser accesibles y tener descripciones adecuadas para los lectores de pantalla.

HU010. Experiencia de Usuario
### Descripción: 
Como usuario, quiero que la experiencia de navegación sea consistente en todas las páginas del sitio para evitar confusiones y mejorar la usabilidad.

### Criterios de Aceptación:
* La interfaz de usuario debe tener un diseño consistente en todas las páginas (colores, fuentes, estilos de botones).
* Los elementos interactivos deben tener comportamientos y respuestas consistentes.
* Debe haber una navegación intuitiva y clara entre las páginas.

## HU010. Diseño Web Sostenible

### Descripción: 
Como usuario de la tienda en línea, quiero que el sitio web esté diseñado de manera sostenible, para reducir el impacto ambiental del uso del sitio y mejorar la eficiencia energética, lo que contribuirá a una experiencia de compra responsable y consciente.

### Criterios de Aceptación:
* Optimización de Imágenes: Todas las imágenes del sitio están optimizadas para reducir el tamaño de archivo sin sacrificar la calidad visual, lo que disminuye el consumo de ancho de banda.
* Cargar Bajo Demanda: El sitio utiliza técnicas de carga bajo demanda para cargar solo los recursos necesarios en cada momento, reduciendo el uso innecesario de datos.
* Diseño Eficiente: El sitio está diseñado con un enfoque en la eficiencia energética, utilizando prácticas como el uso eficiente de CSS y JavaScript


