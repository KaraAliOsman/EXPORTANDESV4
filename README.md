# Exportandes — Sitio Web Corporativo

Sitio web de conversión para Exportandes, trader de metales reciclados en Chile. Diseño cinematográfico, SEO local avanzado, optimizado para conversión de vendedores de chatarra.

## Stack Tecnológico

| Tecnología | Versión |
|---|---|
| **Astro** | 5.x (Static Output) |
| **Tailwind CSS** | 4.x |
| **TypeScript** | 5.x |
| **Animaciones** | AOS (Animate on Scroll) |
| **Deploy** | GitHub Actions → Cloudflare Pages |

## Inicio Rápido

```bash
# Instalar dependencias
npm install

# Servidor de desarrollo
npm run dev

# Build de producción
npm run build

# Preview del build
npm run preview
```

## Estructura del Proyecto

```
├── .github/workflows/deploy.yml    # CI/CD Cloudflare Pages
├── data/
│   └── prices.json                 # Precios de materiales (editar aquí)
├── public/
│   ├── _headers                    # Headers de seguridad Cloudflare
│   ├── _redirects                  # Redirects Cloudflare
│   ├── robots.txt                  # Robots SEO
│   └── favicon.svg                 # Favicon
├── src/
│   ├── components/
│   │   ├── Breadcrumb.astro        # Breadcrumb con Schema
│   │   ├── Footer.astro            # Footer global
│   │   ├── Navbar.astro            # Navbar glass + mobile menu
│   │   ├── PageLayout.astro        # Wrapper con navbar + footer
│   │   ├── PriceTable.astro        # Tabla de precios dinámica
│   │   └── SectionHero.astro       # Hero reutilizable
│   ├── layouts/
│   │   └── BaseLayout.astro        # Layout base HTML + SEO + Schema
│   ├── pages/
│   │   ├── index.astro             # Home
│   │   ├── vender.astro            # Vender Ahora (transaccional)
│   │   ├── tarifas.astro           # Tarifas & Materiales
│   │   ├── como-funciona.astro     # Cómo Funciona
│   │   ├── nosotros.astro          # Nosotros
│   │   ├── contacto.astro          # Contacto
│   │   ├── zonas.astro             # Zonas de Cobertura
│   │   ├── blog/                   # Blog (12 posts)
│   │   ├── materiales/             # Subpáginas por material
│   │   └── zonas/                  # Landings locales (6 ciudades)
│   └── styles/
│       └── global.css              # Tailwind + utilidades custom
├── astro.config.mjs
├── package.json
└── tsconfig.json
```

## Páginas (30 total)

### Principales
- `/` — Home con hero cinematográfico, precios, proceso, trust bar
- `/vender` — Formulario transaccional → WhatsApp
- `/tarifas` — Tabla de precios completa + enlaces a materiales
- `/como-funciona` — Proceso detallado en 4 pasos
- `/nosotros` — Historia corporativa
- `/contacto` — Información de contacto
- `/zonas` — Mapa de cobertura regional
- `/blog` — Índice de artículos

### Materiales (4)
- `/materiales/perfil-aluminio`
- `/materiales/cobre`
- `/materiales/laton`
- `/materiales/acero`

### Landings Locales (6)
- `/zonas/vender-chatarra-concepcion`
- `/zonas/vender-chatarra-talcahuano`
- `/zonas/vender-chatarra-chillan`
- `/zonas/vender-chatarra-los-angeles`
- `/zonas/vender-chatarra-coronel`
- `/zonas/vender-chatarra-san-pedro-de-la-paz`

### Blog (12 posts)
- `/blog/como-preparar-aluminio-para-vender`
- `/blog/precio-del-cobre-en-chile`
- `/blog/como-aumentar-valor-chatarra`
- `/blog/diferencias-cobre-limpio-contaminado`
- `/blog/normativa-exportacion-metales-chile`
- `/blog/tipos-de-aluminio-reciclable`
- `/blog/ventajas-reciclar-cobre`
- `/blog/como-identificar-metales-chatarra`
- `/blog/mercado-metales-reciclados-2026`
- `/blog/que-hacer-con-cables-electricos-viejos`
- `/blog/laton-vs-bronce-diferencias`
- `/blog/guia-vender-chatarra-primera-vez`

## Cómo Actualizar Precios

Editar `data/prices.json`:

```json
[
  {
    "id": "cobre-cable",
    "name": "Cobre (cable limpio)",
    "price": 7200,
    "unit": "CLP/kg",
    "icon": "copper",
    "slug": "cobre"
  }
]
```

Hacer push y el deploy se ejecuta automáticamente.

## Cómo Agregar Posts

Crear un nuevo archivo `.astro` en `src/pages/blog/`:

```astro
---
import PageLayout from '@/components/PageLayout.astro';
import Breadcrumb from '@/components/Breadcrumb.astro';

const schema = {
  '@context': 'https://schema.org',
  '@type': 'BlogPosting',
  headline: 'Título del Post',
  datePublished: '2026-03-01',
  author: { '@type': 'Organization', name: 'Exportandes' },
};
---

<PageLayout
  title="Título del Post — Blog Exportandes"
  description="Meta description del post"
  schema={[schema]}
>
  <!-- Contenido aquí -->
</PageLayout>
```

Actualizar el array de posts en `src/pages/blog/index.astro`.

## Deploy — Cloudflare Pages

### Variables requeridas en GitHub Secrets:

| Secret | Descripción |
|---|---|
| `CLOUDFLARE_API_TOKEN` | Token de API Cloudflare con permisos Pages |
| `CLOUDFLARE_ACCOUNT_ID` | ID de la cuenta Cloudflare |

### Configuración Cloudflare:
1. Crear proyecto Pages llamado `exportandes`
2. Configurar dominio custom `exportandes.cl`
3. Los headers de seguridad se aplican vía `public/_headers`

### Deploy manual:
```bash
npm run build
npx wrangler pages deploy dist --project-name=exportandes
```

## SEO Implementado

- Schema.org: WebSite, LocalBusiness, FAQPage, BreadcrumbList, Product+Offer, BlogPosting, Person
- Sitemap XML automático (`/sitemap-index.xml`)
- robots.txt
- Open Graph + Twitter Cards en todas las páginas
- Breadcrumbs con schema en cada página
- Meta descriptions únicas
- Canonical URLs

## Analytics (GA4)

Eventos configurados:
- `click_vender` — Click en CTAs de venta
- `lead_submitted` — Envío de formulario WhatsApp
- `price_table_view` — Vista de tabla de precios
- `phone_click` — Click en número de teléfono

Para activar: descomentar y agregar el ID de GA4 en `src/layouts/BaseLayout.astro`.

## Seguridad

- HTTPS forzado (Cloudflare)
- HSTS con preload
- Content Security Policy
- X-Frame-Options: DENY
- Referrer-Policy: strict-origin-when-cross-origin

## Diseño

- **Filosofía**: Image-First, 70% imágenes cinematográficas + 30% glassmorphism
- **Paleta**: Brand `#0b5cff`, Accent `#2da77a`, texto blanco sobre fondos oscuros
- **Tipografía**: Inter (Google Fonts)
- **Animaciones**: AOS (Animate on Scroll) con easing cubic
- **Mobile**: Floating WhatsApp CTA, menú hamburguesa glass

## Licencia

Privado — Exportandes © 2026
