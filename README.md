# Sitio del restaurante

Sitio estático para GitHub Pages (Jekyll) con Sveltia CMS para editarlo sin tocar código.

## Puesta en marcha

1. Crea un repositorio en GitHub y sube todo el contenido de esta carpeta a la rama `main`.
2. En `admin/config.yml`, cambia `USUARIO/REPOSITORIO` por el repositorio real.
3. En el repositorio: **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)`**. GitHub compila el sitio con Jekyll, no hace falta configurar nada más.
4. Si la dirección del sitio es `usuario.github.io/nombre-del-repo`, pon `baseurl: "/nombre-del-repo"` en `_config.yml`. Con dominio propio, déjalo vacío.

## Entrar al CMS

1. Abre `tu-sitio/admin/`.
2. Pulsa **Sign In with Token** y sigue el enlace a GitHub. Crea un token con permiso de **Contents: Read and write** sobre este repositorio y pégalo.
3. Edita, guarda y en uno o dos minutos GitHub Pages publica el cambio.

## Qué se puede editar

- **Página principal:** la portada y la lista de secciones. Las secciones se añaden, borran y reordenan. Tipos: texto con imagen, bloque de color con puntos, galería de fotos, video, audio y texto libre.
- **Ajustes generales:** nombre, nombre grande de la portada, tipografía, colores y menú.

## Fotos, galerías, video y audio

- **Fotos y galerías:** sube desde la biblioteca de medios o arrastra varias a la vez.
- **Video:** pega un enlace de YouTube o Vimeo (lo mejor para videos largos), o sube un archivo. GitHub no acepta archivos de más de 100 MB.
- **Audio:** sube un archivo mp3 o m4a, o pega la URL de un audio alojado en otro sitio.

## Pedidos

Los botones aceptan cualquier enlace, incluidos los enlaces de pago de Stripe. Pega el enlace en el campo "Enlace del botón".
