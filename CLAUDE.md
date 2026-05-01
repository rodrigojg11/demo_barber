# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Proyecto

Homepage para **ST Machine Barber Studio** — barbería de Christopher Reyes en Oak Cliff, Dallas TX. Parte de la serie `DEMOS_homepages`.

## Stack

Archivo único `index.html` — React 18 + JSX compilado en browser con Babel standalone. Sin build tool, sin dependencias npm. Abrir directamente en navegador o servir con cualquier servidor estático.

```bash
# Servir localmente
npx serve .
# o simplemente abrir index.html en el navegador
```

## Arquitectura

Todo el código vive en un solo `<script type="text/babel">` dentro de `index.html`, dividido en secciones marcadas con comentarios:

- **DATA** — `BUSINESS`, `BARBER`, `SERVICES`, `GALLERY`, `REVIEWS`, `HOURS`
- **ICONS** — componente `Icon` con SVGs inline
- **NAV** — navegación sticky con toggle dark/light y menú mobile
- **HERO** — sección fullscreen con foto de fondo, stats, CTAs
- **ABOUT** — bio de Christopher con foto y especialidades
- **SERVICES** — tabla de servicios con precios USD; click → pre-llena reserva
- **BOOKING** — flujo multi-step (servicio → fecha → hora → datos → confirmación)
- **GALLERY** — grid con filtros por tag + upload de fotos del usuario (FileReader)
- **REVIEWS** — 5 reseñas + CTA a Google
- **LOCATION** — horarios + mapa SVG simulado de Bishop Arts + contacto
- **FOOTER** — columnas + botón flotante WhatsApp
- **APP** — root component: maneja theme dark/light, loader de arranque, scroll reveal con IntersectionObserver

## Variables CSS clave

`--bg`, `--bg-2`, `--bg-3` — fondos oscuros/claros  
`--gold`, `--gold-2` — acento dorado  
`--ink`, `--ink-2`, `--ink-3` — texto  
`[data-theme="light"]` en `<body>` activa el tema claro.

## Para reemplazar fotos reales

Cambiar las URLs en los arrays `GALLERY` y `BARBER.photo` en la sección DATA. El upload de fotos del usuario ya funciona sin cambios.
