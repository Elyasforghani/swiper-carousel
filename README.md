# 🚀 Tailwind CSS & Swiper.js Local Carousel Showcase

A sleek, responsive, and completely **offline-ready** project showcase featuring **Swiper.js** and **Tailwind CSS** bundled locally, built with a **guaranteed bottom footer (sticky layout)**.

---

## 🌟 Highlights

- **100% Local Dependencies**: Zero external CDNs required. Works completely offline.
- **Local Swiper.js Bundle**: Includes full 3D Coverflow effect, dynamic pagination bullets, next/prev navigation buttons, keyboard navigation (`←` / `→`), and autoplay controls.
- **Local Tailwind CSS CLI**: Pre-configured Tailwind compilation with responsive design, glassmorphism, dark theme gradients, and card hover glow effects.
- **Guaranteed Bottom Footer**: Built with a flexbox sticky footer (`min-h-screen flex flex-col` + `flex-1` main content + `mt-auto` footer) so the footer is always anchored to the bottom of the viewport even on screens with minimal content, and flows naturally below scrolled content.
- **Interactive Modals & Filters**: Category filtering (All, Web, Mobile, Tools) and click-to-view details modal.

---

## 📂 Project Structure

```
tailwind-swiper-carousel/
├── index.html                   # Main responsive HTML page
├── package.json                 # Build scripts & dev dependencies
├── src/
│   └── input.css                # Tailwind directives & custom theme rules
├── dist/
│   └── output.css               # Compiled local minified Tailwind CSS
├── vendor/
│   └── swiper/
│       ├── swiper-bundle.min.js # Local Swiper.js script
│       └── swiper-bundle.min.css# Local Swiper.js stylesheet
├── js/
│   └── main.js                  # Swiper initializations, filtering & modals
└── README.md                    # Project documentation
```

---

## 🛠️ Quick Start

### 1. View Directly
You can open `index.html` directly in any web browser without needing any server:
```bash
# Windows
start index.html
```

Or serve with any static server (e.g. `npx.cmd serve .` or VS Code Live Server).

### 2. Recompile Tailwind CSS
If you edit `index.html`, `js/main.js`, or `src/input.css`, recompile the CSS locally using:

```bash
# One-time build
npm run build:css

# Or watch mode for live rebuilds
npm run watch:css
```

---

## 📐 Sticky Footer Architecture

The footer positioning uses modern CSS flexbox rules:

```html
<body class="min-h-screen flex flex-col ...">
  <header>...</header>

  <!-- flex-1 expands to take up all remaining vertical space -->
  <main class="flex-1 ...">
    ...
  </main>

  <!-- mt-auto ensures footer always rests at the bottom -->
  <footer class="mt-auto ...">
    ...
  </footer>
</body>
```
