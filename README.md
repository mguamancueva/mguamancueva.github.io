# Portfolio web

Sitio estático sin dependencias ni paso de build: `index.html`, `project.html` (plantilla) y `style.css`.

## Publicarlo en GitHub Pages
1. Crea un repositorio público llamado `mguamancueva.github.io` y sube estos archivos a la raíz.
2. En Settings → Pages, elige la rama `main` y la carpeta `/ (root)`.
3. La web quedará en `https://mguamancueva.github.io`.
4. Añade tu CV como `cv.pdf` en la raíz (el enlace de la portada ya apunta a él).

## Añadir un proyecto
1. Copia `project.html` a `nombre-del-proyecto.html` en la raíz y rellena cada sección.
2. En `index.html`, envuelve el título del proyecto con `<a href="nombre-del-proyecto.html">` y cambia el estado a "In progress" o "Complete".
3. Pon las figuras en una carpeta `img/` y quita el atributo `hidden` de la etiqueta `<img>`.
