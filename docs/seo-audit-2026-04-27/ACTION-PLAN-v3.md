# Roy Riff — Action Plan v3 (post audit 2026-04-27)

**Score actual:** 63/100 · **Score objetivo Sprint 2:** 88-92/100

---

## 🚨 Sprint 2 — Critical (1 semana)

### 1. Fix `<title>` duplicado · 5 min · +10 puntos

**Problema:** todas las rutas SPA emiten 2 tags `<title>`. El primero (estático del index.html) gana. La metadata dinámica del Sprint 1 está siendo ignorada por Google.

**Fix:** eliminar el `<title>` estático del HTML del build.

`frontend/index.html` — eliminar la línea:
```html
<title>Roy Riff | Bicicletas Eléctricas Premium en Argentina</title>
```

El plugin PHP (`royriff-app.php` función `royriff_app_get_route_metadata()`) ya inyecta el title correcto en `wp_head`. Después del rebuild, cada ruta tendrá un único `<title>` dinámico.

**Verificación post-deploy:**
```bash
for url in "/" "/local/" "/galeria/" "/bicicletas-electricas/lola-cruiser/" "/faq/"; do
  count=$(curl -sL "https://royriff.com.ar${url}" | grep -c "<title>")
  echo "${url}: ${count} (debe ser 1)"
done
```

---

### 2. Implementar JSON-LD por ruta · 4-6 horas · +10 puntos

**Problema:** cero JSON-LD en producción. Bloquea Rich Results, Google AIO, citaciones AI.

**Plan de implementación:**

#### 2.1 Crear `royriff-app-temp/includes/schema.php`

Generadores por tipo:
- `royriff_app_get_org_schema()` — Organization (Zohan Venture SAS, CUIT 33-71884288-9, dirección)
- `royriff_app_get_website_schema()` — WebSite + SearchAction
- `royriff_app_get_localbusiness_schema()` — BicycleStore con openingHoursSpecification
- `royriff_app_get_product_schema($slug)` — Product LOLA y XXXX con offer + price + brand
- `royriff_app_get_breadcrumb_schema($path)` — BreadcrumbList por path
- `royriff_app_get_faq_schema()` — FAQPage con preguntas del decreto 196/2025

#### 2.2 Snippet Organization (en `/`)

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "@id": "https://royriff.com.ar/#organization",
  "name": "Roy Riff",
  "legalName": "Zohan Venture SAS",
  "taxID": "33-71884288-9",
  "url": "https://royriff.com.ar",
  "logo": "https://royriff.com.ar/og-image.webp",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "Avenida Aconquija 1727",
    "addressLocality": "Yerba Buena",
    "addressRegion": "Tucumán",
    "addressCountry": "AR"
  },
  "contactPoint": {
    "@type": "ContactPoint",
    "telephone": "+54-9-381-200-6514",
    "contactType": "customer service",
    "email": "postventa@royriff.com.ar",
    "availableLanguage": ["Spanish"]
  },
  "sameAs": [
    "https://www.instagram.com/royriff",
    "https://www.youtube.com/@royriff"
  ]
}
```

#### 2.3 Snippet LocalBusiness (en `/local/`)

```json
{
  "@context": "https://schema.org",
  "@type": "BicycleStore",
  "@id": "https://royriff.com.ar/local/#store",
  "name": "Showroom Roy Riff Tucumán",
  "parentOrganization": { "@id": "https://royriff.com.ar/#organization" },
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "Avenida Aconquija 1727",
    "addressLocality": "Yerba Buena",
    "addressRegion": "Tucumán",
    "postalCode": "T4107",
    "addressCountry": "AR"
  },
  "geo": { "@type": "GeoCoordinates", "latitude": -26.8195, "longitude": -65.3199 },
  "telephone": "+54-9-381-200-6514",
  "email": "postventa@royriff.com.ar",
  "openingHoursSpecification": [
    { "@type": "OpeningHoursSpecification", "dayOfWeek": ["Monday","Tuesday","Wednesday","Thursday","Friday"], "opens": "09:00", "closes": "13:00" },
    { "@type": "OpeningHoursSpecification", "dayOfWeek": ["Monday","Tuesday","Wednesday","Thursday","Friday"], "opens": "17:00", "closes": "21:00" },
    { "@type": "OpeningHoursSpecification", "dayOfWeek": "Saturday", "opens": "09:00", "closes": "13:00" }
  ],
  "image": "https://royriff.com.ar/og-image.webp",
  "priceRange": "$$"
}
```

#### 2.4 Snippet Product LOLA (en `/bicicletas-electricas/lola-cruiser/`)

```json
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "LOLA Urban Cruiser E-Bike",
  "brand": { "@type": "Brand", "name": "Roy Riff" },
  "manufacturer": { "@id": "https://royriff.com.ar/#organization" },
  "image": "https://royriff.com.ar/wp-content/plugins/royriff-app/dist/assets/lola-01-...webp",
  "description": "Bicicleta eléctrica urbana estilo cruiser. Motor 500W (65 N.m), batería 48V 10.4Ah extraíble, autonomía 40-65 km, frenos hidráulicos. Cumple Decreto 196/2025 (EPAC).",
  "sku": "RR-LOLA-001",
  "category": "E-Bike",
  "offers": {
    "@type": "Offer",
    "url": "https://royriff.com.ar/bicicletas-electricas/lola-cruiser/",
    "priceCurrency": "ARS",
    "price": "2000000",
    "priceValidUntil": "2026-12-31",
    "availability": "https://schema.org/InStock",
    "seller": { "@id": "https://royriff.com.ar/#organization" },
    "shippingDetails": {
      "@type": "OfferShippingDetails",
      "shippingRate": { "@type": "MonetaryAmount", "value": "0", "currency": "ARS" },
      "shippingDestination": { "@type": "DefinedRegion", "addressCountry": "AR" }
    },
    "hasMerchantReturnPolicy": {
      "@type": "MerchantReturnPolicy",
      "applicableCountry": "AR",
      "returnPolicyCategory": "https://schema.org/MerchantReturnFiniteReturnWindow",
      "merchantReturnDays": 10,
      "returnMethod": "https://schema.org/ReturnByMail"
    }
  }
}
```

XXXX usa la misma estructura con `price: "2700000"`, `sku: "RR-XXXX-001"`, autonomía 70-90 km, batería 48V 20Ah.

**⚠️ NUNCA incluir `aggregateRating` sin reviews reales** — Google penaliza ratings inventados.

#### 2.5 Inyección desde el plugin

En `royriff-app-temp/royriff-app.php`, extender el hook `wp_head` existente (después del bloque OG/Twitter):

```php
// Después de las metas OG/Twitter, recolectar schemas aplicables
$schemas = array();
$schemas[] = royriff_app_get_org_schema();           // siempre
$schemas[] = royriff_app_get_breadcrumb_schema($path); // siempre

if ($path === '') {
    $schemas[] = royriff_app_get_website_schema();
} elseif ($path === 'local') {
    $schemas[] = royriff_app_get_localbusiness_schema();
} elseif (strpos($path, 'bicicletas-electricas/lola-cruiser') === 0) {
    $schemas[] = royriff_app_get_product_schema('lola');
} elseif (strpos($path, 'bicicletas-electricas/xxxx-expedition') === 0) {
    $schemas[] = royriff_app_get_product_schema('xxxx');
} elseif ($path === 'faq') {
    $schemas[] = royriff_app_get_faq_schema();
}

foreach ($schemas as $s) {
    echo '<script type="application/ld+json">' . wp_json_encode($s, JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE) . '</script>' . "\n";
}
```

**Verificación:**
- `validator.schema.org` para cada snippet
- `search.google.com/test/rich-results` para validación de Google
- `curl -sL https://royriff.com.ar/local/ | grep -c "ld+json"` debe ser ≥2 (Org + LocalBusiness + Breadcrumb)

---

### 3. Resolver invisibilidad SPA para AI bots · 1-2 días · +8 puntos GEO

**Problema:** el HTML inicial servido a GPTBot/ClaudeBot/PerplexityBot tiene `<body>` con 10 caracteres. Todo el contenido vive en JSX. Score GEO está clavado en 38 hasta resolver esto.

**Opción A — Prerender estático (recomendada):**
- Instalar `vite-plugin-prerender` o `react-snap`
- Configurar build para generar HTML estático de las 14 rutas
- En build: por cada ruta, lanzar Puppeteer headless, esperar render, snapshot del HTML
- Output: `dist/local/index.html`, `dist/galeria/index.html`, etc.
- El plugin PHP detecta el path y sirve el HTML pre-renderizado correspondiente

**Opción B — `/llms-full.txt` real:**
- Crear archivo estático con expansión markdown del llms.txt
- Incluir descripción completa de LOLA y XXXX (200-300 palabras cada uno)
- FAQ del decreto 196/2025 en bloques de 50-100 palabras citables
- Garantía, envíos, financiación
- Server rule en `.htaccess` para servir el archivo antes del fallback SPA

**Opción C — SSR completo con Vite SSR:**
- Más invasivo pero la solución correcta a largo plazo
- Refactor del entry point + servidor Node

**Recomendación:** B primero (3 horas, gana ChatGPT/Claude/Perplexity 60+), después A si justifica el tiempo (gana Google AIO + Bing).

---

## ⚠️ Sprint 3 — High (2 semanas)

### 4. Escribir los 4 tutoriales reales · 4-5 horas · +5 puntos

`frontend/src/pages/Tutoriales/`:
- TutorialArmado.jsx → ~800-1,200 palabras con steps + fotos + video embed
- TutorialBateria.jsx → carga, vida útil, cuidados, qué hacer si no carga
- TutorialMantenimiento.jsx → checklist semanal/mensual, lubricación
- TutorialSeguridad.jsx → mejores antirrobo, dónde anclar, registro de cuadro

Desbloquea ranking long-tail: "como cargar bateria bicicleta electrica", "armar e-bike tucuman", etc.

### 5. Hero CTA descriptivo · 5 min · +1 punto

`frontend/src/pages/Home/sections/HeroSection.jsx:52`:
- Antes: `"Haz clic aquí"`
- Después: `"Comparar LOLA vs XXXX"` o `"Ver bicicletas eléctricas"`

### 6. CSP + HSTS preload · 1 hora · +2 puntos

Plugin PHP, después de las metas:
```php
header("Content-Security-Policy: upgrade-insecure-requests; frame-ancestors 'self';");
header("Strict-Transport-Security: max-age=31536000; includeSubDomains; preload");
```

Después de 30 días con preload, submit en `hstspreload.org`.

### 7. Copy adicional en /galeria · 30 min · +2 puntos

Agregar 250-300 palabras de copy descriptivo:
- Quiénes son los riders en las fotos
- Por qué documentamos la marca
- Eventos del local + producciones de la comunidad

---

## 📋 Sprint 4 — Medium (1 mes)

### 8. Reviews schema con reviews reales
Recolectar reviews de los 6 testimonios del home con plataforma neutra (Google Reviews, Trustpilot). Después agregar `aggregateRating` al schema Product.

### 9. Brand mention foundation
- Página Wikipedia "Roy Riff" (citar fuentes: decreto 196/2025, prensa Tucumán)
- Perfil LinkedIn de empresa
- Posts en r/argentina y r/cba sobre test ride
- Video YouTube con specs (correlación 0.737 con citas AI)

### 10. HTTP/3 / Alt-Svc
SiteGround soporta HTTP/3 — habilitar en panel. Mejora LCP en 3G/4G.

### 11. Code splitting del bundle
Bundle JS pesa 730 KB. Vite warning sugiere `manualChunks`. Splitear vendor + páginas para mejorar FCP.

---

## 🎯 Score esperado por sprint

| Sprint | Tareas | Score |
|---|---|---|
| Actual (post 2026-04-27) | — | **63** |
| Sprint 2 (1 semana) | C1 + C2 + parte de C3 (llms-full) | **80-83** |
| Sprint 3 (2 semanas) | Tutoriales + CTA + CSP + galería copy | **88-90** |
| Sprint 4 (1 mes) | Reviews + brand + HTTP/3 + code split | **92-95** |

Sprint 2 es el más alto ROI. Tareas concretas, pequeñas, con impacto medible.
