# iRacing Wrapped 2026 — #YaQueSubimos Endurance Team

Web estática interactiva estilo Spotify Wrapped con el resumen oficial de la temporada 2026 del equipo **#YaQueSubimos Endurance Team** (`Team ID: 179128`).

## Estructura del proyecto

- `index.html`: Presentación interactiva de 8 pantallas con soporte local (`file://`) y carga dinámica de `data.json`.
- `data.json`: Datos oficiales auditados (posiciones de clase en eventos multiclase y posición general en eventos monoclase).
- `assets/yqs-logo.jpg`: Logo principal del equipo (`YQS_logo_large.jpg`).
- `assets/choco-mascot.png`: Mascota del equipo (`emblema_vertical_2.png`).
- `netlify.toml`, `vercel.json`, `.nojekyll`: Configuración lista para despliegue estático sin backend.

## Prueba local

1. Abre directamente `index.html` en tu navegador (funciona sin servidor gracias a los datos embebidos), **o**
2. Ejecuta un servidor HTTP local para cargar `data.json` dinámicamente:
   ```bash
   python3 -m http.server 8000
   ```
   y abre `http://localhost:8000`.

## Despliegue

- **Netlify**: Arrastra el contenido o conecta el repositorio (directorio de publicación: `.`).
- **Vercel**: Ejecuta `vercel --prod` o importa el repositorio sin paso de build.
- **GitHub Pages**: Sube el contenido a la rama `main` y activa **Settings → Pages → Deploy from a branch (`main` / `/root`)**.
