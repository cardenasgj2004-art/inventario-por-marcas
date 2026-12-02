# Inventario por marcas

Página aparte (no es parte de la app de inventario de La Guapa) para **recopilar información**: se registra cada **marca** y sus **líneas de producto**, con una descripción opcional, y la página las muestra ordenadas.

- **Registrar:** 1) la marca (elegir una o crear una nueva) y 2) la línea de producto con su descripción opcional. Una línea no se repite dentro de la misma marca.
- **Inventario ordenado:** todas las marcas; al tocar una, sus líneas. Botones Atrás / Adelante, buscador y «Editar» para cambiar o borrar.

## Dónde funciona

La página está publicada como artifact de Claude: https://claude.ai/artifact/FR5FcZbNS5CQVrdGAU9dZS

Los datos se guardan en la base de datos de ese artifact (`claude.use('db')`, colecciones `marcas` y `productos`). Para registrar hay que entrar con una cuenta de Claude que tenga permiso de editor en el artifact.

Abierto fuera de Claude (por ejemplo, con GitHub Pages o haciendo doble clic en `index.html`), la página se ve pero **no guarda nada**: dice «Para ver y registrar el inventario, abre esta página con tu cuenta de Claude». Para usarla en otro lado habría que conectarla a otra base de datos.

## Archivos

- `index.html`: toda la página (HTML, estilos y código en un solo archivo, sin librerías).
