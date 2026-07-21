# Activa Doc

Aplicación web estática y progresiva para crear, organizar, editar e imprimir actividades docentes. Los datos se guardan en el navegador mediante `localStorage`.

## Cómo usar el ZIP

1. Descomprimí `Activa-doc-github.zip`.
2. Abrí la carpeta `Activa Doc`.
3. Para probarla en tu computadora, abrí `index.html` con el navegador. Algunas funciones PWA, como el modo sin conexión, se activan al publicarla en un sitio HTTPS como GitHub Pages.

## Publicar en GitHub Pages

1. Creá un repositorio nuevo en GitHub.
2. Subí **todo el contenido** de la carpeta `Activa Doc`.
3. Verificá que `index.html` quede en la raíz principal del repositorio, no dentro de otra subcarpeta.
4. Entrá en **Settings → Pages**.
5. En **Build and deployment**, elegí **Deploy from a branch**.
6. Seleccioná la rama **main** y la carpeta **/(root)**.
7. Guardá los cambios y abrí el enlace que GitHub genere.

## Agregar a la pantalla de inicio

### iPhone o iPad

1. Abrí el enlace publicado con Safari.
2. Tocá el botón Compartir.
3. Elegí **Agregar a pantalla de inicio**.
4. Confirmá el nombre `Activa Doc`.

### Android

1. Abrí el enlace publicado con Chrome.
2. Abrí el menú del navegador.
3. Elegí **Instalar aplicación** o **Agregar a pantalla principal**.

## Archivos principales

- `index.html`: estructura de la aplicación.
- `styles.css`: diseño responsive y mobile-first.
- `app.js`: navegación, formularios, historial, filtros, resúmenes y almacenamiento local.
- `manifest.webmanifest`: configuración de instalación PWA.
- `service-worker.js`: caché básico para uso con conexión inestable.
- `icons/`: íconos locales de la aplicación.

## Privacidad

Activa Doc no utiliza cuentas, servidores ni servicios externos. La información queda guardada únicamente en el navegador y dispositivo utilizado.
