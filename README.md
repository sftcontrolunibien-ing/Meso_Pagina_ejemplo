# Universidad Mesoamericana · San Juan del Río

## Publicar en Render

El archivo `render.yaml` ya contiene la configuración del sitio estático.

1. En [Render](https://dashboard.render.com), selecciona **New → Blueprint**.
2. Conecta este repositorio y confirma con **Deploy Blueprint**.

Cada cambio en la rama `main` se publica automáticamente. Si prefieres crearlo a mano con **New → Static Site**, usa:

- **Build Command:** `mkdir -p dist && cp -r index.html materias.js assets planes formatos dist/`
- **Publish Directory:** `dist`

## Publicar en GitHub Pages

1. Descomprime el ZIP y sube su contenido a la raíz de la rama `main` de tu repositorio. Conserva las carpetas junto a `index.html`.
2. Abre **Settings → Pages**. En **Build and deployment**, selecciona **Deploy from a branch**.
3. Selecciona **main** y **/(root)**. Guarda los cambios y abre la dirección que mostrará GitHub Pages cuando termine la publicación.
