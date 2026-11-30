# Sitio del restaurante

Sitio estático para GitHub Pages (Jekyll) con Sveltia CMS para editarlo sin tocar código.

## Puesta en marcha

1. Crea un repositorio en GitHub y sube todo el contenido de esta carpeta a la rama `main`.
2. `admin/config.yml` ya apunta a `rgjanet/elfogondela31`.
3. En el repositorio: **Settings → Pages → Build and deployment → Source: GitHub Actions**. El flujo `.github/workflows/pages.yml` compila el sitio con Jekyll y lo publica en cada cambio a `main`, incluidos los que guarda el CMS. Puedes ver el progreso en la pestaña **Actions**.
4. `_config.yml` ya tiene `baseurl: "/elfogondela31"` para la dirección https://rgjanet.github.io/elfogondela31. Si más adelante usa un dominio propio, deja `baseurl` vacío.

## Entrar al CMS

1. Abre `tu-sitio/admin/`.
2. Pulsa **Sign In with Token** y sigue el enlace a GitHub. Crea un token con permiso de **Contents: Read and write** sobre este repositorio y pégalo.
3. Edita, guarda y en uno o dos minutos GitHub Pages publica el cambio.

## Qué se puede editar

- **Página principal:** la portada y la lista de secciones. Las secciones se añaden, borran y reordenan. Tipos: texto con imagen, bloque de color con puntos, galería de fotos, video, audio y texto libre.
- **Blog:** en el CMS, colección **Blog → Nueva entrada** (título, fecha, imagen de portada, resumen y texto con fotos). Cada entrada se publica en `/blog/` y las más recientes pueden mostrarse en la portada con la sección **Últimas entradas del blog**, que no aparece hasta que exista la primera entrada.
- **Ajustes generales:** nombre, logos, nombre grande de la portada, tipografía, colores, menú, texto del pie de página y **redes sociales** (Instagram, Facebook, WhatsApp, TikTok, YouTube, correo, teléfono u otro enlace). Las redes aparecen en el pie de todas las páginas.

## Fotos, galerías, video y audio

- **Fotos y galerías:** sube desde la biblioteca de medios o arrastra varias a la vez.
- **Video:** pega un enlace de YouTube o Vimeo (lo mejor para videos largos), o sube un archivo. GitHub no acepta archivos de más de 100 MB.
- **Audio:** sube un archivo mp3 o m4a, o pega la URL de un audio alojado en otro sitio.

## Antes de publicar

Las tres redes de `_data/site.yml` son de relleno (`TU_USUARIO`, `TU_PAGINA`, `NUMERO`). Reemplázalas desde el CMS en **Ajustes generales → Redes sociales**.

## Pedidos

Los botones aceptan cualquier enlace, incluidos los enlaces de pago de Stripe. Pega el enlace en el campo "Enlace del botón".
