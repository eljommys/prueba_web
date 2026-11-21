# Racks Labs — Landing

Web estática (HTML + CSS + JS, sin build) de Racks Labs, lista para GitHub Pages.

## Estructura
- `index.html` — contenido de la página.
- `assets/css/styles.css` — estilos (colores en `:root`).
- `assets/js/main.js` — menú móvil y animaciones.

## Editar casos
En `index.html`, sección `<!-- CASOS / PORTFOLIO -->`: sustituye los 3 casos de ejemplo por casos reales y quita la etiqueta "Caso de ejemplo".

## Publicar en GitHub Pages
1. Repo → **Settings → Pages**.
2. *Source*: **Deploy from a branch**.
3. Rama: `main` (o la rama donde esté la web) · carpeta `/ (root)` → **Save**.
4. En 1-2 minutos estará en `https://eljommys.github.io/prueba_web/`.

## Ver en local
```bash
python3 -m http.server 8000
```
