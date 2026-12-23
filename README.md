🌐 **Español** · [English](./README.en.md)

# Caza Genios — Sitio Web Oficial

Landing y catálogo web del **Club & Academia de Ajedrez Caza Genios** (La Paz, Bolivia).

🔗 **Sitio web en producción:** [https://cazagenios.com](https://cazagenios.com)

> **Nota:** El código fuente y los recursos internos del proyecto se mantienen en un repositorio privado. Este repositorio público documenta la arquitectura y las tecnologías empleadas en el desarrollo del sitio.

---

## Tecnologías utilizadas

| Categoría | Tecnología | Uso en el proyecto |
| --- | --- | --- |
| **Framework** | **Astro 5** | Generación 100 % estática (`output: 'static'`), arquitectura por componentes y optimización automática de imágenes (`<Image />` en formatos WebP/AVIF con `srcset` responsive). |
| **Estilos** | **Tailwind CSS 4** (`@tailwindcss/vite`) | Sistema de diseño propio basado en tokens (`@theme`), sin librerías externas de componentes. |
| **Lenguaje** | **TypeScript** (`strict`) | Tipado estricto y separación entre la capa de datos y la presentación. |
| **Tipografía** | **Inter Variable** (`@fontsource-variable/inter`) | Fuente web variable autoalojada para evitar dependencias de terceros y mejorar el rendimiento. |
| **Interactividad** | **JavaScript mínimo (mejora progresiva)** | Menú de navegación móvil accesible, carrusel con CSS `scroll-snap` y fachada diferida para vídeo, manteniendo funcionamiento sin JS. |
| **Gráficos** | **SVG propios** | Iconografía e ilustraciones vectoriales de piezas Staunton hechas a medida. |
| **QA y pruebas** | **Playwright (Chromium)** | Scripts automatizados para validar jerarquía semántica, accesibilidad, navegación por teclado, responsive (`375px` / `1280px`) y capturas visuales. |

---

## Características técnicas destacadas

- **100 % estático y ligero:** HTML, CSS y JS mínimo listos para servir desde cualquier hosting estático o subdirectorio configurable.
- **Accesibilidad WCAG 2.1 AA:** Contraste verificado por pares texto/fondo, foco visible consistente (`:focus-visible`), `skip-link`, jerarquía de encabezados semántica y soporte para `prefers-reduced-motion`.
- **Rendimiento optimizado:** Imágenes responsivas optimizadas en build, carga diferida (`loading="lazy"`) y carga bajo demanda para embeds de vídeo.
- **Diseño responsive:** Probado desde `320px` hasta escritorio y con ampliación de texto al `200%` sin desbordamientos horizontales.
- **Arquitectura modular:** Configuración centralizada y datos desacoplados de los componentes de interfaz.

---

## Enlaces

- **Web oficial:** [cazagenios.com](https://cazagenios.com)
- **Tienda:** [cazagenios.com/tienda/](https://cazagenios.com/tienda/)
