# Centro de Estética — Sitio institucional

Sitio web para un centro de estética facial y corporal de Córdoba: presenta los tratamientos, la profesional a cargo y un formulario de contacto que deriva las consultas por mail. Proyecto hecho para un cliente real.

**Demo:** [completar con la URL del sitio publicado]

![Captura del inicio](public/captura-inicio.png)
<!-- Sacá una captura del sitio, guardala en public/ y actualizá la ruta de arriba. -->

## Qué incluye

- **Hero** con la presentación del centro y llamada a la acción.
- **Servicios** agrupados en tres ejes — armonización facial, regeneración y cuidado, y contorno corporal — con sus tratamientos: toxina botulínica, rellenos, bioestimuladores, plasma rico en plaquetas, mesoterapia facial y corporal, adiposidad localizada.
- **Sobre mí**, con la presentación profesional y las credenciales.
- **Contacto** por formulario, con alternativas directas por mail y WhatsApp.
- **Diseño responsive** con animaciones, carrusel de servicios y contadores.
- **SEO básico**: metadata de título y descripción orientada a búsquedas locales.

## Stack

| Capa | Tecnología |
| --- | --- |
| Framework | Next.js 16 (App Router) + React 19 + TypeScript |
| Estilos | Tailwind CSS 4 + shadcn/ui + Radix UI |
| Animaciones | Framer Motion · Embla Carousel · Swiper · react-countup |
| Formulario y mail | Formspree + Resend |
| Iconos | lucide-react · Heroicons · react-icons |

## Estructura

| Carpeta | Qué contiene |
| --- | --- |
| `app/` | Layout, metadata y la página principal que compone las secciones |
| `components/` | Una sección por archivo: `Hero`, `Services`, `AboutMe`, `Contact`, `Navbar`, `Footer` |
| `components/ui/` | Componentes base de shadcn/ui (button, card, carousel, tabs, sheet, avatar) |
| `public/` | Imágenes de los servicios, logo y credenciales |

## Cómo correrlo

Hace falta Node 18 o superior.

```bash
git clone https://github.com/JuanReyna06/Web-Site-aesthetic-center.git
cd Web-Site-aesthetic-center
npm install
npm run dev
```

El sitio queda en `http://localhost:3000`.

## Scripts

```bash
npm run dev     # desarrollo
npm run build   # build de producción
npm run start   # sirve el build
```
