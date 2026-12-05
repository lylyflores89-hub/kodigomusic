# Kodigo Music 🎧

SPA de música digital hecha con React + Vite + react-router-dom.

## Cómo correrla
```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # genera la carpeta dist/
```

## Qué incluye
- **Rutas** (react-router-dom): `/` Inicio, `/biblioteca`, `/agregar` y página 404.
- **Componentes reutilizables**: Navbar, SongCard, SongForm, Player, Vinyl, EmptyState.
- **Estado**: `useState` (canciones, canción actual, reproducción, filtros, formulario) y `useEffect` (guardar en localStorage y avanzar el reproductor).
- **Formulario con validaciones**: no permite enviar campos vacíos; valida mínimo de caracteres y formato de duración `m:ss`.
- **Responsive**: se adapta a celular y computadora.

## Publicar
**Netlify:** sube el repo a GitHub → Add new site → Import from Git → Build command `npm run build`, Publish directory `dist`.
**Vercel:** Import project desde GitHub → detecta Vite automáticamente → Deploy.
(Los archivos `public/_redirects` y `vercel.json` ya hacen que las rutas funcionen al recargar.)
