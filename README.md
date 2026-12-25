# Mástil — web

Sitio estático de **Mástil**, libros para guitarristas de rock y metal, de Ramiro Andrés Cruz. Se publica con GitHub Pages desde la rama `main`, sin compilación: `index.html`, `styles.css` y las carpetas `fonts/`, `img/` y `muestra/`.

- `fonts/`: Source Serif 4, Source Sans 3 y Noto Sans Symbols 2 recortadas a WOFF2 (licencia SIL OFL, incluida).
- `img/`: tapa y páginas del libro, y grabados de dominio público (Wikimedia Commons), en gris.
- `muestra/`: el PDF de muestra, `armonia-leccion-v4.pdf` y `armonia-leccion-zurda-v4.pdf` (24 páginas: una lección, siete páginas del libro y el índice), y `leccion-la-menor-v3.gp`, que abre el reproductor con `#leccion`. Las `-v1`, las `-v2`, las `-v3` y las `armonia-muestra-*` son las anteriores, para los enlaces ya compartidos.
- `reproductor/`: reproductor de archivos de Guitar Pro en el navegador, para los compradores que no instalan ningún programa. En los archivos con marcadores «Ej. N» (los ejemplos y la lección), «Repetir» arranca en «El ejercicio», que se repite hasta que se elige otro, en «Ir a» o con un clic; en los demás archivos arranca en «No» y suenan de corrido. El usuario lo cambia cuando quiere. Usa [alphaTab](https://www.alphatab.net/) (MPL-2.0) servido desde acá (`reproductor/alphatab/`: la biblioteca, la fuente Bravura (OFL) y el soundfont SONiVOX (Apache 2.0)); el archivo se lee en el dispositivo, nada se sube.

Las páginas y la muestra se regeneran desde el PDF del libro con las herramientas del proyecto *Lanzar la web y la marca de la serie* (vault del autor).

© 2026 Ramiro Andrés Cruz. El código de la página puede reutilizarse; los textos, las imágenes del libro y la marca, no.
