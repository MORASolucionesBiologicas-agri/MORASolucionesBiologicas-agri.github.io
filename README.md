# Starter: Sitio simple para GitHub Pages

Este paquete contiene un **sitio web estático** listo para publicar gratis con **GitHub Pages**.
Solo debes **editar el texto entre `{{LLAVES}}`** y subir los archivos al repositorio `tuusuario.github.io`.

## Archivos
- `index.html` — la página principal
- `styles.css` — estilos del sitio
- (Opcional) `CNAME` — agrega este archivo *solo si* vas a usar dominio propio. Dentro escribe tu dominio, por ejemplo: `midominio.com`

## Cómo usarlo (desde navegador, sin instalar nada)
1. Crea tu cuenta en GitHub: https://github.com/
2. Crea un repositorio llamado **`tuusuario.github.io`** (reemplaza `tuusuario` por tu usuario real de GitHub). Ponlo **Public**.
3. Descarga este paquete (`website-starter.zip`) y **descomprímelo** en tu computadora.
4. Abre `index.html` con un editor de texto (puede ser el Bloc de notas o VS Code) y cambia los textos ENTRE `{{LLAVES}}` por tu información.
5. En GitHub, entra a tu repositorio → **Add file → Upload files** → arrastra los **archivos sueltos** (no la carpeta) y haz **Commit**.
6. Ve a **Settings → Pages** → en “Branch” elige `main` y carpeta `/ (root)` → **Save**.
7. Espera 2–5 minutos y visita: `https://tuusuario.github.io`

## Editar contenido
- Cambia: `{{TU_NOMBRE}}`, `{{TITULO_DEL_SITIO}}`, `{{TAGLINE}}`, `{{SUBTITULO}}`, `{{TU_EMAIL}}`, secciones de proyectos y texto de Sobre mí.
- Si no tienes proyectos aún, borra esas tarjetas `<article class="card">…</article>` desde el HTML.

## Dominio propio (opcional, después)
1. Compra tu dominio donde prefieras.
2. En tu repositorio, crea un archivo llamado **CNAME** (sin extensión) con tu dominio dentro (ej.: `midominio.com`).
3. En el panel de tu dominio, crea un **CNAME** que apunte a `tuusuario.github.io`.
4. Espera la propagación de DNS (puede tardar varias horas).

¡Éxitos publicando tu sitio! ✨
