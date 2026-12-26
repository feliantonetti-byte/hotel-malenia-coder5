# Hotel Malenia

Sitio web del Hotel Malenia en Pinamar, desarrollado con HTML, CSS y Bootstrap 5.

## Sitio publicado

[Ver Hotel Malenia en GitHub Pages](https://feliantonetti-byte.github.io/hotel-malenia-coder5/)

## Páginas

- Inicio (`index.html`)
- Habitaciones (`pages/Habitaciones.html`)
- Experiencias (`pages/Experiencias.html`)
- Servicios (`pages/Servicios.html`)
- Contacto (`pages/Contactos.html`)

## Estilos con SCSS

`scss/main.scss` es el único punto de entrada y organiza los partials con `@use`. El archivo `style/style.css` se genera desde Sass y es el que cargan las páginas.

Para compilar desde la raíz del proyecto

```bash
sass scss/main.scss style/style.css --style=expanded --no-source-map
```

## Publicación

Para publicar el sitio, elegí GitHub Pages con la rama `main` y la carpeta raíz (`/(root)`).

Repositorio: [feliantonetti-byte/hotel-malenia-coder5](https://github.com/feliantonetti-byte/hotel-malenia-coder5)

