# Mis XV Años — Invitación Digital

Invitación web para quinceañera: portada tipo "abrir invitación" con
guirnaldas florales y mariposas, marco ovalado con foto, cuenta regresiva,
itinerario, código de vestimenta, mapa, galería, video, mensaje
personalizado, RSVP y música de fondo. Sin frameworks ni build tools —
HTML, CSS y JS puro, lista para publicar en GitHub Pages, Netlify o Vercel.

## Estructura

```
quince-invitacion/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
└── assets/
    ├── gallery/       ← tus fotos (foto1.jpg ... foto6.jpg)
    └── music/          ← tu canción (cancion.mp3)
```

## Cómo personalizar

1. **Nombre y fecha** — en `index.html`, sección `.hero` (`<h1 class="hero__name">`)
   y `.hero__date`.

2. **Carta / mensaje personalizado** — sección `#carta`, edita el texto de
   `<p class="carta__texto">`.

3. **Cuenta regresiva** — en `index.html` cambia el atributo
   `data-date="2026-11-15T18:00:00"` del `<div id="countdown">` por la
   fecha y hora reales de tu evento (formato `AAAA-MM-DDTHH:MM:SS`).

4. **Mapas (Google Maps)** — en la sección `#detalles` reemplaza el texto
   dentro de `src="https://www.google.com/maps?q=..."` por el nombre exacto
   o la dirección de tu iglesia/salón. No necesita API key. Si prefieres un
   pin exacto, obtén el link de "Compartir → Insertar un mapa" desde Google
   Maps y pega ese `src` completo.

5. **Galería de fotos** — reemplaza los archivos en `assets/gallery/`
   (`foto1.jpg` … `foto6.jpg`) por tus propias fotos, manteniendo los mismos
   nombres, o edita las rutas en `index.html` (sección `#galeria`). Puedes
   agregar más miniaturas copiando el bloque `<button class="galeria__item">`.

6. **Video** — en la sección `#video`, reemplaza `VIDEO_ID` en la URL de
   YouTube (`https://www.youtube.com/embed/VIDEO_ID`) por el ID de tu video.

7. **Música de fondo** — coloca tu archivo en `assets/music/cancion.mp3`
   (o cambia el nombre en el `<source>` dentro de `index.html`). Por
   políticas de los navegadores, la música no se reproduce sola: el botón
   flotante inferior izquierdo la activa/pausa.

8. **RSVP** — el formulario guarda las respuestas en `localStorage` del
   navegador como demostración. Para recibir confirmaciones de verdad,
   conecta un backend gratuito. En `js/script.js`, dentro del listener
   `rsvpForm.addEventListener('submit', ...)`, hay un ejemplo comentado
   listo para usar con [Formspree](https://formspree.io/) — solo
   descomenta el `fetch` y coloca tu endpoint. También funciona con
   EmailJS o un Google Apps Script conectado a una hoja de cálculo.

## Publicar el sitio (gratis)

**GitHub Pages**
```bash
git init
git add .
git commit -m "Invitación XV años"
git branch -M main
git remote add origin <URL_DE_TU_REPO>
git push -u origin main
```
Luego en GitHub → *Settings → Pages* → selecciona la rama `main` y carpeta `/root`.

**Netlify / Vercel**: arrastra la carpeta del proyecto al panel, o conecta el
repo de GitHub — no requiere configuración de build.

## Notas técnicas

- El elemento decorativo (la enredadera dorada) crece según el progreso de
  scroll usando `stroke-dashoffset` sobre un `<path>` SVG.
- Las animaciones respetan `prefers-reduced-motion`.
- El mapa usa el *embed* público de Google Maps (sin API key). Si más
  adelante quieres marcadores personalizados o rutas, se puede migrar a la
  API de JavaScript de Google Maps (requiere API key con facturación
  habilitada).
