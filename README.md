# MultiPlay — Tablas de Multiplicar (PWA Offline)

Todo lo que necesitas para subir **MultiPlay** a GitHub Pages e instalarla en el celular de tu prima sin anuncios y funcionando 100% sin internet.

## Archivos incluidos
- `index.html`: La aplicación completa (pantalla inicial de telón, 3 temas desbloqueables, tienda, avatares, teclado táctil, sonido, repetición espaciada y 3 modos de juego).
- `manifest.json`: Le dice a Android que es una app instalable a pantalla completa.
- `sw.js`: Service Worker para guardar la app en el teléfono y que funcione offline.
- `icon.svg`: Ícono de la aplicación.

## Pasos para subir a GitHub Pages (2 minutos)
1. Crea un repositorio nuevo y público en GitHub (por ejemplo: `multiplay`).
2. Descomprime este `.zip` y sube los 4 archivos (`index.html`, `manifest.json`, `sw.js`, `icon.svg`) a la raíz del repositorio.
3. Ve a **Settings → Pages**.
4. En **Build and deployment → Source**, deja `Deploy from a branch`.
5. En **Branch**, elige `main` y carpeta `/ (root)` y dale a **Save**.
6. Espera 1 minuto y abre el link que te da GitHub (`https://tu-usuario.github.io/multiplay/`).

## Cómo instalarla en el celular de tu prima
1. Abre ese enlace una sola vez en **Google Chrome** en su celular.
2. Toca los **3 puntitos** arriba a la derecha.
3. Selecciona **"Instalar aplicación"** (o **"Agregar a la pantalla de inicio"**).
4. Listo: quedará como una app normal en su escritorio y funcionará incluso en modo avión.
