# HYROX Plan: app para el iPhone

Esta carpeta es la app completa. Sube la carpeta entera, tal cual, con `index.html` arriba del todo y la carpeta `icons` dentro.

Tus datos se guardan solo en el móvil donde la instales. Exporta una copia de vez en cuando desde Ajustes → Copia de seguridad.

## Opción A: Cloudflare Pages (la más rápida)

1. Entra en dash.cloudflare.com → **Workers & Pages** → **Create** → pestaña **Pages** → **Upload assets** (subida directa).
2. Ponle un nombre al proyecto, por ejemplo `hyrox-adrian`.
3. Arrastra esta carpeta (o el zip) y pulsa **Deploy**.
4. Tu app queda en `https://hyrox-adrian.pages.dev`.

Para actualizarla: en el proyecto, **Create deployment** y vuelve a subir la carpeta.

## Opción B: GitHub Pages

1. Crea un repositorio nuevo, por ejemplo `hyrox`. Tiene que ser público si tu cuenta es gratuita; tus datos no van en él, solo el código.
2. **Add file → Upload files** y arrastra el contenido de esta carpeta, manteniendo la carpeta `icons`.
3. **Settings → Pages → Build and deployment**: Source «Deploy from a branch», rama `main`, carpeta `/ (root)` → **Save**.
4. En un par de minutos queda en `https://TU-USUARIO.github.io/hyrox/`.

## Instalarla en el iPhone

1. Abre la dirección en **Safari**.
2. Botón compartir → **Añadir a pantalla de inicio**.
3. Deja activado **Abrir como app web** y pulsa **Añadir**.

Se abre a pantalla completa, con el icono de la H y también sin conexión.

## Cuando subas una versión nueva

Cambia `hyrox-v1` por `hyrox-v2` (y así sucesivamente) en la primera línea de código de `sw.js`. Tus datos no se tocan: siguen en el móvil.
