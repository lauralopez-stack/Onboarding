# Whop — Guías internas (onboarding)

Sitio estático con las guías internas de onboarding para el equipo de Whop. No necesita servidor ni build — son archivos HTML planos.

## Estructura

- `index.html` — hub principal con todas las guías
- `onboarding.html` — guía de onboarding organizada por situación, con buscador integrado
- `upsell.html`, `sop-whop-ghl.html`, `financiamiento.html` — agrégalos a esta misma carpeta si ya los tienes (ya están enlazados desde `index.html` y `onboarding.html`)

## Cómo actualizar el contenido

1. Abre el archivo `.html` que quieras editar directamente en GitHub (ícono de lápiz ✏️ arriba a la derecha del archivo).
2. Haz tus cambios.
3. Haz clic en "Commit changes".
4. El sitio publicado se actualiza solo, en menos de un minuto.

No hace falta instalar nada ni usar git desde la terminal — todo se puede editar desde el navegador.

## Publicación (GitHub Pages)

Este repo está pensado para publicarse con GitHub Pages:

Settings → Pages → Source: "Deploy from a branch" → Branch: `main` / `(root)` → Save

La URL quedará como `https://<tu-usuario>.github.io/<nombre-del-repo>/`

## Nota

El repo debe ser público para usar GitHub Pages gratis, así que cualquiera con el link puede ver el sitio (no aparece en buscadores, pero tampoco tiene login). Si el contenido necesita quedar restringido a tu equipo, considera alojarlo en un lugar con control de acceso en vez de GitHub Pages.
