🌐 [Español](./README.md) · **English**

# Caza Genios — Official Website

Landing page and product catalog for **Caza Genios Chess Club & Academy** (La Paz, Bolivia).

🔗 **Live website:** [https://cazagenios.com](https://cazagenios.com)

> **Note:** The source code and internal project assets are kept in a private repository. This public repository documents the architecture and technologies used to build the site.

---

## Tech Stack

| Category | Technology | Role in the project |
| --- | --- | --- |
| **Framework** | **Astro 5** | 100% static site generation (`output: 'static'`), component-based architecture, and build-time image optimization (`<Image />` outputting WebP/AVIF with responsive `srcset`). |
| **Styling** | **Tailwind CSS 4** (`@tailwindcss/vite`) | Custom token-based design system (`@theme`) built from scratch without external UI component libraries. |
| **Language** | **TypeScript** (`strict`) | Strict typing with a clean separation between data modules and presentation components. |
| **Typography** | **Inter Variable** (`@fontsource-variable/inter`) | Self-hosted variable web font to eliminate third-party CDN dependencies and improve load performance. |
| **Interactivity** | **Minimal JavaScript (progressive enhancement)** | Accessible mobile navigation menu, CSS `scroll-snap` gallery carousel, and lazy-loaded video facade with full no-JS fallback. |
| **Graphics** | **Custom SVGs** | Hand-crafted icons and vector Staunton chess piece illustrations. |
| **QA & Testing** | **Playwright (Chromium)** | Automated verification scripts covering semantic heading hierarchy, accessibility, keyboard navigation, responsive checks (`375px` / `1280px`), and visual screenshots. |

---

## Key Engineering Highlights

- **100% static & lightweight:** Minimal HTML, CSS, and JS ready to deploy on any static host or configurable subdirectory.
- **WCAG 2.1 AA Accessibility:** Verified color-contrast pairs across the entire palette, consistent `:focus-visible` outlines, skip link, semantic heading structure, and `prefers-reduced-motion` support.
- **Optimized performance:** Build-time responsive image generation, `loading="lazy"` below the fold, and click-to-load video embeds.
- **Responsive layout:** Verified from `320px` up to desktop viewports and at `200%` text scaling with zero horizontal overflow.
- **Modular architecture:** Centralized configuration and decoupled data layers for maintainability and future expansion.

---

## Links

- **Official website:** [cazagenios.com](https://cazagenios.com)
- **Store:** [cazagenios.com/tienda/](https://cazagenios.com/tienda/)
