# ST Machine Barber Studio — Demo Homepage

> Barbería premium en Oak Cliff, Dallas TX · Homepage de una sola página

---

## 🇪🇸 Español

### ¿Qué es este proyecto?

Homepage completa para **ST Machine Barber Studio**, la barbería de Christopher Reyes en el barrio Oak Cliff de Dallas, Texas. Es una landing page de una sola página construida sin frameworks ni herramientas de build — todo vive en un único archivo `index.html`.

### Tecnologías usadas

| Tecnología | Rol |
|---|---|
| React 18 | UI y estado de componentes |
| Babel Standalone | Compilación de JSX en el navegador |
| Google Fonts | Tipografías: Bebas Neue, Playfair Display, Inter |
| Unsplash | Fotografías reales de barbería |

No tiene `package.json`, ni `node_modules`, ni proceso de build. Se abre directamente en el navegador.

### Cómo correrlo

```bash
# Opción 1 — abrir directo
open index.html

# Opción 2 — servidor local (recomendado para evitar errores CORS con imágenes)
npx serve .
# luego abrir http://localhost:3000
```

### Estructura del archivo `index.html`

El archivo está organizado en dos bloques principales:

**1. `<style>` — Sistema de diseño global**
- Variables CSS (`--bg`, `--gold`, `--ink`, etc.) para modo oscuro y claro
- Clases de utilidad: `.btn`, `.eyebrow`, `.section`, `.container`, `.reveal`
- Animaciones: loader de arranque, pulse del dot live, scroll reveal

**2. `<script type="text/babel">` — Toda la app React**

El script está dividido en secciones comentadas en este orden:

| Sección | Descripción |
|---|---|
| `DATA` | Toda la info del negocio: servicios, galería, reseñas, horarios |
| `ICONS` | Componente `Icon` con SVGs inline (sin librería externa) |
| `NAV` | Navbar sticky, scroll suave, toggle dark/light, menú mobile |
| `HERO` | Sección fullscreen con foto de fondo, stats y CTAs |
| `ABOUT` | Historia de Christopher, especialidades y certificaciones |
| `SERVICES` | Lista de servicios con precios USD — click abre el booking |
| `BOOKING` | Flujo de reserva en 4 pasos: servicio → fecha → hora → datos |
| `GALLERY` | Grid de fotos con filtros y **upload de fotos propias** |
| `REVIEWS` | 5 reseñas de clientes + CTA a Google |
| `LOCATION` | Horarios, mapa SVG simulado, contacto rápido |
| `FOOTER` | Columnas informativas + botón flotante de WhatsApp |
| `APP` | Componente raíz: tema, loader, scroll reveal con IntersectionObserver |

### Funcionalidades interactivas

- **Toggle dark/light** — botón en la navbar cambia el tema en tiempo real
- **Reserva multi-step** — 4 pasos con validación, calendario navegable, slots con ocupación simulada y pantalla de confirmación
- **Galería con upload** — el usuario puede subir sus propias fotos (JPG/PNG) y aparecen en el grid sin recargar
- **Lightbox** — click en cualquier foto de la galería la abre en pantalla completa
- **Scroll reveal** — las secciones aparecen con animación al hacer scroll (IntersectionObserver)
- **Navegación suave** — todos los links de la navbar y el footer hacen scroll animado a la sección correspondiente
- **WhatsApp flotante** — botón siempre visible en la esquina inferior derecha

### Cómo personalizar

**Cambiar los datos del negocio** → editar el objeto `BUSINESS` y `BARBER` en la sección `DATA`.

**Cambiar los servicios y precios** → editar el array `SERVICES` en la sección `DATA`.

**Subir fotos reales** → reemplazar las URLs de Unsplash en el array `GALLERY` y en `BARBER.photo`. También puedes usar el botón "Subí tu corte" en la galería para agregar fotos sin tocar el código.

**Cambiar colores** → modificar las variables CSS en `:root` y `[data-theme="light"]` dentro del `<style>`.

---

## 🇺🇸 English

### What is this project?

A complete homepage for **ST Machine Barber Studio**, Christopher Reyes' barbershop in the Oak Cliff neighborhood of Dallas, Texas. It's a single-page landing page built without any framework or build tools — everything lives in a single `index.html` file.

### Technologies used

| Technology | Role |
|---|---|
| React 18 | UI and component state |
| Babel Standalone | In-browser JSX compilation |
| Google Fonts | Typefaces: Bebas Neue, Playfair Display, Inter |
| Unsplash | Real barber photography |

No `package.json`, no `node_modules`, no build process. Open it directly in the browser.

### How to run it

```bash
# Option 1 — open directly
open index.html

# Option 2 — local server (recommended to avoid CORS issues with images)
npx serve .
# then open http://localhost:3000
```

### Structure of `index.html`

The file is organized in two main blocks:

**1. `<style>` — Global design system**
- CSS variables (`--bg`, `--gold`, `--ink`, etc.) for dark and light mode
- Utility classes: `.btn`, `.eyebrow`, `.section`, `.container`, `.reveal`
- Animations: boot loader, live dot pulse, scroll reveal

**2. `<script type="text/babel">` — The entire React app**

The script is divided into commented sections in this order:

| Section | Description |
|---|---|
| `DATA` | All business info: services, gallery, reviews, hours |
| `ICONS` | `Icon` component with inline SVGs (no external library) |
| `NAV` | Sticky navbar, smooth scroll, dark/light toggle, mobile menu |
| `HERO` | Fullscreen section with background photo, stats and CTAs |
| `ABOUT` | Christopher's story, specialties and certifications |
| `SERVICES` | Services list with USD prices — click opens the booking flow |
| `BOOKING` | 4-step booking flow: service → date → time → contact info |
| `GALLERY` | Photo grid with filters and **user photo upload** |
| `REVIEWS` | 5 client reviews + Google CTA |
| `LOCATION` | Hours, simulated SVG map, quick contact links |
| `FOOTER` | Info columns + floating WhatsApp button |
| `APP` | Root component: theme, loader, scroll reveal with IntersectionObserver |

### Interactive features

- **Dark/light toggle** — button in the navbar switches the theme in real time
- **Multi-step booking** — 4 steps with validation, navigable calendar, realistically occupied slots and a confirmation screen
- **Gallery with upload** — users can upload their own photos (JPG/PNG) and they appear in the grid without reloading
- **Lightbox** — clicking any gallery photo opens it fullscreen
- **Scroll reveal** — sections animate in as you scroll (IntersectionObserver)
- **Smooth navigation** — all navbar and footer links scroll smoothly to the corresponding section
- **Floating WhatsApp** — always-visible button in the bottom right corner

### How to customize

**Change business info** → edit the `BUSINESS` and `BARBER` objects in the `DATA` section.

**Change services and prices** → edit the `SERVICES` array in the `DATA` section.

**Add real photos** → replace the Unsplash URLs in the `GALLERY` array and in `BARBER.photo`. You can also use the "Subí tu corte" upload button in the gallery to add photos without touching the code.

**Change colors** → modify the CSS variables inside `:root` and `[data-theme="light"]` in the `<style>` block.

---

## License

Demo project — free to use and adapt.
