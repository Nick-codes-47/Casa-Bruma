# Casa Bruma · tienda de café

Tienda de café de especialidad para la práctica final de AWS. La experiencia completa está en `index.html`, por lo que se puede publicar como un sitio estático en Amazon S3 sin instalar dependencias ni compilar el proyecto.

## Qué incluye

- Catálogo consultable con cuatro cafés de prueba y sus precios.
- Formulario para crear un pedido con nombre, correo, producto y cantidad.
- Generación y presentación de un ID para cada pedido.
- Consulta por ID y actualización del estado del pedido.
- Diseño adaptable a móvil y escritorio.

## Probar en local

Abre `index.html` en un navegador moderno. También puedes servir la carpeta con cualquier servidor estático. No se requiere `npm install`.

Los pedidos se guardan en `localStorage` del navegador. Se conservan al recargar esa página en el mismo navegador, pero no se sincronizan entre dispositivos ni usuarios. El cambio de estado es una simulación sin autenticación. No hay backend, base de datos ni procesamiento de pagos; usa datos de prueba.

## Publicar en Amazon S3

1. Crea un bucket S3 en la región que vayas a utilizar y elige un nombre globalmente único.
2. En las propiedades del bucket, activa el alojamiento de sitio web estático y define `index.html` como documento de índice.
3. Sube `index.html` a la raíz del bucket. Es el único archivo que necesita el sitio.
4. Configura el acceso de lectura que requiera el método de publicación elegido y copia la URL del endpoint de sitio web estático.
5. Abre esa URL y prueba añadir productos, crear un pedido, consultarlo y cambiar su estado.

El alojamiento web estático directo de S3 sirve contenido público. Para limitar el acceso o usar HTTPS con un dominio propio, se puede distribuir el bucket mediante CloudFront y mantener el bucket privado. Revisa los permisos antes de publicar y no guardes secretos en el HTML.

## Evidencia para la entrega

Prepara capturas o una grabación que muestre:

1. La tienda abierta desde su URL pública de AWS y el catálogo de productos.
2. Un pedido creado y su número.
3. La consulta del pedido y un cambio de estado.
4. El objeto `index.html` dentro del bucket S3 y la configuración de alojamiento utilizada.
5. El repositorio de GitHub con el código.

Indica en la demo que los pedidos son locales y simulados. Si se pidiera persistencia compartida real, haría falta ampliar el proyecto con una API y almacenamiento de servidor.
