# Roy Riff — SEO Audit v3 (post Sprint 1 + fix imágenes)

**Fecha:** 2026-04-27 · **Versión:** 3 · **Build live:** `index-W_BQiO_f.js` + `index-BA_xcv6e.css` (commit `5c4e94a`)

> Compará con [`FULL-AUDIT-REPORT.md`](../seo-audit-2026-04-26/FULL-AUDIT-REPORT.md) (v1, 35) y [`FULL-AUDIT-REPORT-v2.md`](../seo-audit-2026-04-26/FULL-AUDIT-REPORT-v2.md) (v2, 37).

---

## 🎯 SEO Health Score: **63 / 100** (era 37, **+26**)

Sprint 1 + fix de imágenes movieron la aguja en serio. Los 4 specialists reportan mejoras en sus dominios excepto Schema (sigue 8/100, pendiente de Sprint 2). Quedan **3 issues Critical** nuevos a resolver: `<title>` duplicado, cero JSON-LD, y la invisibilidad del SPA para bots de IA.

---

## ✅ Verificación post-deploys (2026-04-26 + 2026-04-27)

### Build live correcto
```
index-W_BQiO_f.js    ✅  (commit 5c4e94a, post fix imágenes)
index-BA_xcv6e.css   ✅
```

### Status codes — 14 SPA routes 200 OK
```
200  /
200  /local                           ← antes 301 al home
200  /galeria                         ← antes 301 al home
200  /bicicletas-electricas/lola-cruiser
200  /bicicletas-electricas/xxxx-expedition
200  /test-ride-tucuman
200  /financiacion
200  /envios
200  /faq
200  /contacto
200  /politica-de-privacidad
200  /terminos-y-condiciones
200  /cambios-y-devoluciones
200  /boton-de-arrepentimiento
```

### Archivos root
```
200  /sitemap.xml      (21 URLs, sin namespace image, GSC validando)
200  /robots.txt       (whitelist 19 AI bots)
200  /llms.txt         (resumen estructurado de marca)
200  /og-image.webp    (preview de links)
```

### Imágenes — 0 faltantes
```
82 imágenes referenciadas en bundle live → 82 OK (200)
0 faltantes
```

### AI Bots — desbloqueados ✅
```
200  GPTBot/1.0
200  ClaudeBot/1.0
200  PerplexityBot/1.0
200  OAI-SearchBot/1.0
200  ChatGPT-User/1.0
```
SiteGround procesó el unblock o el WAF reaccionó a la confirmación. Verificación crítica vs v2 donde GPTBot+ClaudeBot recibían `connection reset`.

### Metadata dinámica por ruta — funcionando
- `/local/`: title, description, og:* específicos del local
- `/galeria/`: title, description, og:* específicos de galería
- Igual para todas las 14 rutas

---

## 📊 Scoring por categoría — v3

| Categoría | Peso | v1 | v2 | **v3** | Δ |
|---|---|---|---|---|---|
| Technical SEO | 25% | 42 | 42 | **72** | +30 |
| Content Quality | 25% | 62 | 65 | **72** | +7 |
| On-Page SEO | 20% | 25 | 25 | **70** | +45 |
| Schema / Structured Data | 10% | 8 | 8 | **8** | 0 |
| Performance (CWV est.) | 10% | 35 | 35 | **65** | +30 |
| Images | 5% | 60 | 65 | **75** | +10 |
| AI Search Readiness (GEO) | 5% | 22 | 22 | **38** | +16 |
| **TOTAL ponderado** | | **35** | **37** | **63** | **+26** |

---

## 🚨 Top 3 Critical (nuevos issues + persistentes)

### C1 — `<title>` duplicado en 14/14 rutas SPA · NUEVO

Confirmado en /local, /galeria, /, /lola-cruiser, /faq:
```
<title>Roy Riff | Bicicletas Eléctricas Premium en Argentina</title>   ← del index.html del build (estático)
<title>Local Roy Riff en Yerba Buena, Tucumán | Test Ride</title>      ← inyectado por plugin (dinámico)
```

**Impacto:** Google y bots SEO leen **el primero**. Toda la metadata dinámica que Sprint 1 creó está siendo ignorada. CTR de SERPs no se beneficia del title específico por ruta.

**Fix:** eliminar el `<title>` estático de `frontend/index.html` y dejar que el plugin PHP sea fuente única. 5 min de trabajo, gana ~10 puntos de score.

### C2 — Cero JSON-LD en producción · PERSISTENTE

Verificado en 6 rutas: `grep "application/ld+json"` = 0 en todas. Bloquea:
- Google Rich Results (Product cards, BreadcrumbList, FAQ)
- Google AI Overviews (filtra candidatos sin schema)
- Citaciones en ChatGPT/Claude/Perplexity (que usan schema como fuente de verdad estructurada)

**Fix:** crear `royriff-app-temp/includes/schema.php` con generadores Organization, LocalBusiness, Product, BreadcrumbList, FAQPage, WebSite. Inyectar desde el `wp_head` action ya existente. Snippets listos en ACTION-PLAN-v3.md.

### C3 — SPA sin SSR/prerender · PERSISTENTE

El HTML servido a GPTBot/ClaudeBot/PerplexityBot tiene `<body>` con literalmente **10 caracteres de texto** ("Escribinos"). Todo el contenido (3,400+ palabras de copy de calidad en home, 1,840 en /local, 870 en privacidad, etc.) vive en JSX y se monta con React a runtime — invisible para crawlers que no renderizan JS.

**Mitigación parcial actual:** `/llms.txt` tiene 3.5 KB de resumen estructurado. Sirve para ChatGPT y Claude que sí leen llms.txt como fuente curada. **Pero no sirve para Perplexity, Google AIO ni Bing Copilot**, que dependen de HTML renderizado.

**Fix definitivo:** prerender estático de las 14 rutas con Vite SSG, react-snap o Puppeteer en build. 1-2 días de trabajo. Sin esto, el techo del score GEO/AI es ~40.

---

## ⚠️ High (Sprint 2)

### H1 — 4 tutoriales placeholder duplicados
`/tutoriales/armado/`, `/bateria-y-carga/`, `/mantenimiento-basico/`, `/seguridad-antirrobo/` tienen ~30 palabras idénticas ("Estamos preparando nuestros tutoriales..."). Es **near-duplicate content** que dispara el filtro Helpful Content de Google.

### H2 — Sin Content-Security-Policy ni HSTS preload
Server emite HSTS sin `preload`. Falta CSP para defensa ante XSS / scripts maliciosos. E-commerce con FB Pixel lo requiere.

### H3 — Hero "Haz clic aquí" persiste desde v1
HeroSection.jsx:52 sigue con CTA no descriptivo. Persiste 3 audits.

### H4 — `/llms-full.txt` no existe (fallback al SPA)
Cualquier ruta inexistente cae al fallback de WordPress (HTML del SPA). Eso rompe la promesa de llms-full.txt para AI.

---

## 📈 Mejoras confirmadas vs v2

### Technical SEO 42→72 (+30)
- 14 rutas SPA respondiendo 200 (antes /local y /galeria 301 al home)
- robots.txt extendido con whitelist de 19 AI bots
- Sitemap.xml limpio con 21 URLs reales
- llms.txt en root
- Vite base path corregido — imágenes cargando correctamente
- AI bots desbloqueados (GPTBot, ClaudeBot)
- Canonicals dinámicos por ruta
- HSTS activo

### On-Page SEO 25→70 (+45)
- Title específico por ruta inyectado (con bug C1, pero funciona el 50%)
- Meta description única por ruta
- OG tags + Twitter cards completos
- og:image servido desde root (preview en redes funcional)
- Canonical correcto por ruta

### Content Quality 65→72 (+7)
- PoliticaPrivacidad reescrita: 5 → 870 palabras, 12 secciones legales sólidas
- /local con 1,840 palabras de copy distribuido en 7 secciones
- /galeria con H1, H2, párrafo descriptivo y 60 fotos curadas
- E-E-A-T Trust subió de ~50 a 78 (todas las legales completas)

### Performance 35→65 (+30, estimado)
- Imágenes en webp (vs jpg/png antes en WP uploads)
- Resize a max 1600px lado mayor
- Lazy loading en componentes de galería
- CDN de SiteGround cacheando en edge

### Images 65→75 (+10)
- 100% en webp
- Resize aplicado a las 82 imágenes activas
- Workflow definido para futuras fotos (`npm run photos`)

### GEO/AI 22→38 (+16)
- Bots desbloqueados (era el bloqueo más crítico)
- llms.txt vivo y bien estructurado
- robots.txt whitelist explícita
- Mitigación parcial de la invisibilidad SPA

### Schema 8→8 (sin cambio)
- Pendiente Sprint 2

---

## 🔍 Per-platform AI Search readiness

| Plataforma | v2 | **v3** | Notas |
|---|---|---|---|
| ChatGPT Search | 0 | **60** | Lee llms.txt, accede al sitio (200 OK), puede citar marca + modelos |
| Claude (claude.ai) | 0 | **55** | Igual que ChatGPT, depende de llms.txt |
| Perplexity | 10 | **25** | Accede pero ve `<body>` con 10 chars; sin SSR no puede generar citas inline |
| Google AI Overviews | 5 | **15** | Sin JSON-LD ni HTML renderizado, no entra al pool de candidatos |
| Bing Copilot | 5 | **20** | Bingbot indexa pero sin schema, menciones superficiales |

---

## 📂 Archivos generados en este audit

```
docs/seo-audit-2026-04-27/
├── FULL-AUDIT-REPORT-v3.md   (este archivo)
└── ACTION-PLAN-v3.md         (plan priorizado para Sprint 2)
```

## 🎯 Camino al 80+

Sprint 2 estimado: 5-7 horas total.

1. **C1 fix `<title>` duplicado** (5 min) → +10 puntos → score 73
2. **C2 fix JSON-LD** (4-6 horas) → +10 puntos → score 83
3. **H1 escribir 4 tutoriales reales** (4-5 horas) → +5 puntos → score 88
4. **H3 hero CTA descriptivo** (5 min) → +1 punto → score 89

Sprint 3 (1-2 días): SSR/prerender → +8 puntos GEO/AI → score 92.
