# Proyecto: Gly Monitor Landing

Repositorio estático de la landing page de Glymo (www.glymo.es).

## Requisitos
- Node.js y npm instalados.

## Desarrollo
Para trabajar en modo desarrollo:

```bash
npm run start
```

Genera `src/output.css` con Tailwind en modo watch y sirve `src/` en http://localhost:3000.

## Despliegue
Netlify se despliega automáticamente al hacer `git push` a la rama `main`.

La configuración está en `netlify.toml`: Netlify ejecuta `npm run build` (CSS minificado) y publica la carpeta `src/`. Por eso **no hace falta compilar antes de subir**, y `src/output.css` no se versiona (está en `.gitignore`).

Si quieres comprobar en local el CSS de producción:

```bash
npm run build
```

## Iconos
Los iconos son SVG de [Material Symbols Rounded](https://fonts.google.com/icons) reunidos en un sprite: `src/assets/icons.svg`.

Para usar uno:

```html
<svg class="icon text-2xl text-primary" aria-hidden="true">
  <use href="/assets/icons.svg#photo_camera"></use>
</svg>
```

- El tamaño lo marca el tamaño de texto (`text-xl`, `text-2xl`...; 24px por defecto) y el color, el color de texto (`text-primary`...).
- Para añadir uno nuevo: búscalo en https://fonts.google.com/icons (estilo *Rounded*, relleno activado), copia su SVG y añade al sprite un `<symbol id="nombre_del_icono" viewBox="0 -960 960 960">` con el `<path>` que trae dentro.

## Tipografía
Plus Jakarta Sans (licencia OFL), alojada en `src/assets/fonts/` y declarada en `src/input.css`. Para cambiarla, sustituye el `.woff2` y las variables `--font-sans` y `--font-display` de `input.css`.
