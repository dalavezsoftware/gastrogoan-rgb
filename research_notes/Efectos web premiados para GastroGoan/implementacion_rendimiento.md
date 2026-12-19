# Implementación, rendimiento y accesibilidad de efectos web premium para GastroGoan (estado a diciembre 2026)

> Contexto: web de una sola página/HTML (~930 KB con WebP y fuentes inline), vanilla JS + Web Animations API, GSAP opcional en copia local, alojada en Cloudflare Pages.
> Nota de método: en esta sesión solo funcionó el buscador; las páginas de caniuse.com, web.dev e infoq.com no se pudieron abrir (dominios bloqueados por la red de la sesión). Los datos vienen de los fragmentos/resúmenes de búsqueda de fuentes primarias (MDN, webkit.org, developer.chrome.com, W3C, Cloudflare docs). Los ratios de contraste se han calculado localmente con la fórmula de luminancia relativa de WCAG.

## 1. View Transitions API (mismo documento y entre documentos)

### Takeaway
A diciembre de 2026 ambas variantes son utilizables en los tres motores: same-document es Baseline desde Firefox 144 (oct. 2025) y cross-document pasó a estar en todos los navegadores con Firefox 162 (8 dic. 2026). Para una web de un solo HTML, lo relevante es `document.startViewTransition()` + `view-transition-name` para la transición "objeto → sección", con fallback trivial (cambiar el DOM sin animar).

### Cited Findings
- Firefox 144 publicó las view transitions de mismo documento, haciéndolas "Baseline Newly available"; la implementación inicial de Firefox **no incluye view transition types**. — [web.dev: Same-document view transitions are now Baseline](https://web.dev/blog/same-document-view-transitions-are-now-baseline-newly-available)
- Safari 18.2 añadió las cross-document View Transitions con `@view-transition`, además de `view-transition-name: auto`, View Transition Classes y Types, y los eventos `pageswap` y `pagereveal`. — [WebKit Features in Safari 18.2](https://webkit.org/blog/16301/webkit-features-in-safari-18-2/)
- Chrome/Edge soportan cross-document desde la 126; ambas páginas deben declarar `@view-transition { navigation: auto; }` y solo funciona en navegaciones del mismo origen; se dispara en back/forward y push/replace no iniciadas desde la UI del navegador (barra de direcciones, marcadores y recarga quedan excluidos según las versiones localizadas de la guía). — [Chrome for Developers: Cross-document view transitions](https://developer.chrome.com/docs/web-platform/view-transitions/cross-document)
- Firefox 161 activó cross-document en Nightly; **Firefox 162 (publicado el 8 de diciembre de 2026)** las soporta en estable vía `@view-transition`, con descriptor `types` y eventos `pageswap`/`pagereveal`. — [MDN: Firefox 162 release notes](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/162); [MDN: Firefox 161](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/161)
- Web Standards resume que con Firefox 162 las cross-document view transitions están "available in all browsers" (Baseline). — [web-standards.dev: Firefox 162](https://web-standards.dev/news/2026/12/firefox-162/)
- Conflicto/obsolescencia: caniuse (snapshot antiguo) marcaba Firefox 144–150 como "parcial" para cross-document, y un blog de octubre 2026 decía que Firefox aún no lo había lanzado; ambos son anteriores a Firefox 162. — [caniuse: cross-document view transitions](https://caniuse.com/cross-document-view-transitions); [blog.teliaz.com (oct. 2026)](https://blog.teliaz.com/2026/10/21/view-transitions-in-2026-same-document-cross-document-and-the-firefox-threshold/)

### Inferences
- Patrón recomendado "objeto → sección" (shared element) en una sola página:
  ```js
  function abrirSeccion(objetoEl, seccionEl) {
    const go = () => { /* mostrar sección, ocultar home, actualizar URL */ };
    if (!document.startViewTransition ||
        matchMedia('(prefers-reduced-motion: reduce)').matches) { go(); return; }
    objetoEl.style.viewTransitionName = 'hero-obj';      // origen
    const vt = document.startViewTransition(() => {
      objetoEl.style.viewTransitionName = '';
      seccionEl.querySelector('.sec-img').style.viewTransitionName = 'hero-obj'; // destino
      go();
    });
    vt.finished.finally(() => {
      seccionEl.querySelector('.sec-img').style.viewTransitionName = '';
    });
  }
  ```
  El `view-transition-name` debe ser único en cada instante; por eso se asigna justo antes y se limpia después. Personalizar con `::view-transition-group(hero-obj) { animation-duration: .5s; animation-timing-function: cubic-bezier(.2,.8,.2,1); }`.
- Evitar depender de *view transition types* (`startViewTransition({update, types})`) si se quiere comportamiento idéntico en Firefox ≥144 sin verificar: Firefox inicialmente no los implementaba (no confirmado si 162 ya los soporta en same-document; la nota de 162 menciona `types` para cross-document).
- Como la web es un único HTML, cross-document no es necesario salvo que en el futuro se generen páginas reales `/asesoria/index.html`; en ese caso bastan 2 líneas CSS (`@view-transition { navigation: auto; }`) en todas las páginas.
- Fallback: el `if (!document.startViewTransition)` cubre navegadores antiguos; el contenido cambia igual, sin animación (mejora progresiva).

### Gaps
- No se pudo abrir caniuse para dar % de uso global ni confirmar si Firefox 162 implementa `types`/`view-transition-class` en same-document.
- Samsung Internet: sin dato verificado (se presume que sigue a Chromium, no confirmado).

## 2. Animaciones dirigidas por scroll en CSS (`animation-timeline: scroll()/view()`)

### Takeaway
Chrome/Edge (desde 115, dato de memoria no verificado aquí) y Safari 26 las soportan; Firefox las habría activado por defecto en la 159 (oct. 2026), pero ese dato procede de una única fuente que no se pudo abrir. Usarlas como mejora progresiva dentro de `@supports (animation-timeline: view())` con fallback IntersectionObserver/WAAPI o estado estático.

### Cited Findings
- WebKit publicó una guía de scroll-driven animations solo con CSS; las notas de Safari 26.0 listan `animation-timeline`, `animation-range`, `animation-range-start/end` (incluido para `::marker`); los datos de compatibilidad MDN dan soporte de Safari desde la 26 (septiembre 2025). — [WebKit: A guide to Scroll-driven Animations with just CSS](https://www.webkit.org/blog/17101/a-guide-to-scroll-driven-animations-with-just-css/); [WebKit Features in Safari 26.0](https://webkit.org/?p=17333); [BCD scroll-timeline](https://chromium.googlesource.com/external/github.com/mdn/browser-compat-data/+/HEAD/css/properties/scroll-timeline.json)
- Firefox: tras años detrás del flag `layout.css.scroll-driven-animations.enabled` (desde la 111), Firefox 159 (27 oct. 2026) las activaría por defecto. **Fuente única (InfoQ), no verificada contra notas de Mozilla.** — [InfoQ: Firefox 159 scroll animations](https://infoq.com/news/2026/12/firefox-159-scroll-animations)
- Un snapshot de caniuse marcaba Firefox 152–155 como no soportado (coherente con lo anterior). — [caniuse: Scroll-driven animations](https://caniuse.com/wf-scroll-driven-animations)
- Peculiaridad: Firefox necesita un `animation-duration` distinto de cero para aplicar la animación sobre un scroll timeline, aunque el valor no tenga efecto. — (citado en el resumen de búsqueda sobre [web-features explorer](https://web-platform-dx.github.io/web-features-explorer/features/scroll-driven-animations); no verificado en página primaria)

### Inferences
- Patrón seguro:
  ```css
  .reveal { opacity: 1; transform: none; }               /* estado por defecto visible */
  @supports (animation-timeline: view()) {
    @media (prefers-reduced-motion: no-preference) {
      .reveal { animation: aparecer 1ms linear both;    /* duración ≠ 0 para Firefox */
                animation-timeline: view(); animation-range: entry 0% cover 30%; }
    }
  }
  @keyframes aparecer { from { opacity: 0; transform: translateY(24px); } }
  ```
- Ventaja de rendimiento: si solo animan `transform`/`opacity`, corren fuera del hilo principal en Chromium, a diferencia de listeners de `scroll` en JS (ver punto 4).
- Fallback JS (para navegadores sin soporte): IntersectionObserver + `el.animate()` (WAAPI) una sola vez por elemento.

### Gaps
- Confirmar Firefox 159 en las notas oficiales de MDN antes de prescindir del fallback.
- Versión exacta de Chrome no verificada en esta sesión.

## 3. GSAP en 2026 (licencia, plugins, tamaño) y alternativas (Motion, Lenis)

### Takeaway
GSAP es gratuito para todos (incluido uso comercial) con todos los antiguos plugins Club (ScrollTrigger, Flip, SplitText, MorphSVG...) desde la adquisición por Webflow (licencia "No Charge" efectiva 30-abr-2025), pero **no es open source**. Para GastroGoan basta WAAPI nativa + CSS para casi todo; GSAP solo compensa si se usan Flip/SplitText/ScrollTrigger. Smooth-scroll tipo Lenis: evitar o hacerlo opcional.

### Cited Findings
- Webflow: todo GSAP, incluidos los plugins antes de pago, es gratis para todos, sean o no clientes de Webflow. — [Webflow blog: GSAP becomes free](https://webflow.com/blog/gsap-becomes-free)
- GSAP 3.13: todos los plugins bonus se añadieron al repo de GitHub y al paquete npm principal; SplitText reescrito, utilizable fuera de Webflow, y en modo standalone puede funcionar sin el core. — [gsap.com blog 3.13](https://gsap.com/blog/3-13/); [Webflow: SplitText rewrite](https://webflow.com/blog/gsap-splittext-rewrite)
- Licencia estándar "No Charge" (efectiva 30-abr-2025): uso comercial gratis incluido SplitText y MorphSVG; no transfiere propiedad; Webflow puede revocarla si se incumplen términos; licencias anteriores restringían su uso en herramientas no-code competidoras de Webflow. — [Standard "No Charge" GSAP License](https://open.windriver.com/info/uni-license-list/licenses/gsap-standard-no-charge-2025.html); [gsap.com standard license](https://gsap.com/community/standard-license/)
- Tamaño: Motion (motion.dev) lista un bundle mínimo de 3,12 kB frente a 27,29 kB de GSAP (cifras del propio Motion, parte interesada); otra versión de su tabla da ~2,6 kB vs ~23,5 kB core GSAP; un post independiente midió GSAP 3.12.5 core en 11,2 KB gzip. Las cifras dependen de minificado vs gzip y de plugins. — [motion.dev feature comparison](https://motion.dev/docs/feature-comparison); [motion.dev GSAP vs Motion](https://motion.dev/docs/gsap-vs-motion); [DEV Community](https://dev.to/johalputt/we-ditched-framer-motion-11-for-gsap-312-cut-animation-bundle-size-by-40-afb)
- Lenis: Thoughtworks Radar advierte de problemas de accesibilidad con interacciones de scroll vertical/horizontal que pueden confundir a usuarios con discapacidad; requiere implementación cuidadosa. — [Thoughtworks Radar: Lenis](https://thoughtworks.com/radar/languages-and-frameworks/lenis)
- Bug reportado (abr. 2023) en Lenis: durante su animación se bloqueaba el scroll con barra o teclado (puede estar corregido). — [GitHub issue #107](https://www.github.com/darkroomengineering/lenis/issues/107)
- Lenis afirma envolver el scroll nativo, de modo que `position: sticky`, anclas y accesibilidad siguen funcionando; ofrece `data-lenis-prevent` para contenedores con scroll propio (afirmación del proveedor). — [Lenis README](https://raw.githubusercontent.com/darkroomengineering/lenis/main/README.md)
- Usuarios se quejan de sitios con smooth scrolling sin opción de desactivarlo (opinión). — [dev.to comentario](https://dev.to/fluffy/comment/8mnj)

### Inferences
- Recomendación GastroGoan: no añadir Lenis. Si se añade, desactivarlo con `prefers-reduced-motion: reduce`, en táctil y respetar teclado.
- Si se usa GSAP, cargar solo core + el plugin necesario (p. ej. Flip para objeto→sección si no se usa View Transitions) en copia local con `defer`, y conservar el aviso de licencia.
- WAAPI nativa (`el.animate()`) cubre reveals, hovers magnéticos, parallax ligero y secuencias con `animation.finished`, con 0 KB añadidos.

### Gaps
- Tamaño exacto actual (gzip/brotli) de gsap.min.js 3.14 + ScrollTrigger no verificado en esta sesión.

## 4. Rendimiento: Core Web Vitals, imágenes, fuentes, 60 fps

### Takeaway
Objetivos (p75, iguales en móvil y escritorio): LCP ≤ 2,5 s, INP ≤ 200 ms, CLS ≤ 0,1. El HTML de ~930 KB con imágenes base64 es el principal riesgo de LCP: base64 añade ~33 % sin comprimir, no se cachea por separado, bloquea el parseo del HTML y fuerza la decodificación. Lo recomendable es sacar las imágenes a archivos (AVIF/WebP con `srcset`) servidos por Cloudflare con caché larga, dejando inline solo placeholders diminutos.

### Cited Findings
- Umbrales CWV: "bueno" LCP ≤ 2500 ms, INP ≤ 200 ms, CLS ≤ 0,1; "pobre" > 4000 ms, > 500 ms, > 0,25; medidos en el percentil 75; mismos umbrales para móvil y escritorio. — [web.dev: Defining Core Web Vitals thresholds](https://web.dev/articles/defining-core-web-vitals-thresholds)
- Base64 es ~33 % más grande que el binario (un caso medido: 37 % sin gzip, 3 % con gzip); el navegador debe decodificarlo; no se cachea independientemente del archivo que lo contiene; se recomienda solo para imágenes pequeñas (un umbral citado: > ~10 KB ya no compensa); HTTP/2/3 eliminan la ventaja de ahorrar peticiones. — [bunny.net](https://bunny.net/blog/why-optimizing-your-images-with-base64-is-almost-always-a-bad-idea); [CSS Wizardry: base64 encoding and performance](https://raw.githubusercontent.com/csswizardry/csswizardry.github.com/refs/heads/master/_posts/2017-02-12-base64-encoding-and-performance.md); [PerfPlanet: The dangers of data URIs](https://calendar.perfplanet.com/2020/the-dangers-of-data-uris/)
- DebugBear muestra un ejemplo de HTML > 1 MB por data URLs frente al tamaño típico < 100 KB. — [DebugBear: base64 data URLs](https://www.debugbear.com/blog/base64-data-urls-html-css)
- Afirmación de que data URIs renderizan hasta 6× más lento en móvil: fuente secundaria, tratar con cautela. — [LogicMonitor/Catchpoint: data URI](https://www.catchpoint.com/blog/data-uri)
- AVIF: Safari soporte completo desde 16.4 (parcial 16.1–16.3), Edge desde 121 (ene. 2024); Baseline "newly available" desde 26-ene-2024. — [web-features: AVIF](https://web-platform-dx.github.io/web-features-explorer/features/avif); [Wikipedia: AVIF](https://en.wikipedia.org/wiki/AVIF); [caniuse AVIF](https://caniuse.com/avif)
- Fuentes: WOFF2 es el formato con mejor soporte y compresión (~30 % menor que WOFF); `preload` con `crossorigin` (obligatorio incluso autoalojadas) pero sin abusar; subsetting reduce mucho el tamaño; `font-display: swap` muestra el fallback inmediatamente; `optional` evita layout shift pero puede no mostrar la fuente en primera visita lenta; `preload` ignora `unicode-range`. — [web.dev: Optimize web fonts](https://web.dev/learn/performance/optimize-web-fonts); [web.dev: Font best practices](https://web.dev/articles/font-best-practices)
- Limitar animaciones a `opacity` y `transform` permite que el navegador optimice (JS o CSS); cada capa compuesta consume memoria y en dispositivos con poca memoria el coste puede superar el beneficio. — [web.dev: Animations and performance](https://web.dev/articles/animations-and-performance); [web.dev: Stick to compositor-only properties](https://web.dev/stick-to-compositor-only-properties-and-manage-layer-count/)
- `will-change`: abusar provoca uso excesivo de memoria y peor rendimiento; es un "último recurso"; no aplicarlo a elementos grandes como `<body>`; añadirlo antes de la animación, no dentro de `@keyframes`; web.dev sugiere aplicarlo si la animación puede dispararse en los próximos ~200 ms. — [MDN: will-change](https://developer.mozilla.org/en-US/docs/Web/CSS/will-change)

### Inferences
- Plan concreto para GastroGoan:
  1. Extraer las WebP inline a `/img/*.avif` + `/img/*.webp` con `<picture>`/`srcset` (p. ej. 480w, 960w, 1600w) y `width`/`height` explícitos (CLS).
  2. La imagen hero/LCP: `fetchpriority="high"`, sin `loading="lazy"`; el resto `loading="lazy" decoding="async"`.
  3. Recortes de objetos (cut-outs con transparencia): AVIF y WebP soportan alfa; servir AVIF con fallback WebP.
  4. Placeholders base64 < 1–2 KB (LQIP borroso) sí pueden quedarse inline.
  5. Fuentes: sacarlas del HTML a WOFF2 subset latín, `preload` solo la de titulares, `font-display: swap` + `size-adjust`/métricas para el fallback.
  6. Cabeceras Cloudflare (`_headers`): `Cache-Control: public, max-age=31536000, immutable` para `/img/*` y `/fonts/*` con nombres con hash.
- Presupuesto orientativo (inferido, no de fuente): HTML < 100 KB comprimido, JS propio < 50 KB, LCP image < 150 KB en móvil.
- 60 fps en Android de gama baja: animar solo `transform`/`opacity`, evitar `filter: blur()` animado y `box-shadow` animado sobre áreas grandes, usar `will-change` solo durante la interacción y retirarlo después, y no colgar lógica pesada de `scroll`/`pointermove` (usar `requestAnimationFrame`, `passive: true`).
- INP: mantener manejadores de clic cortos; diferir trabajo con `requestAnimationFrame`/`setTimeout` tras el feedback visual.

### Gaps
- No se obtuvieron cifras de cuota de Android de gama baja ni benchmarks reales de decodificación base64 en 2026.

## 5. Accesibilidad: movimiento, WCAG 2.2, foco, teclado, objetivos táctiles, contraste

### Takeaway
Respetar `prefers-reduced-motion` en todo efecto no esencial (WCAG 2.3.3, AAA) y dar pausa/stop a cualquier movimiento automático > 5 s (2.2.2, A). Objetivos táctiles ≥ 24×24 px (2.5.8, AA), idealmente 44×44 (2.5.5, AAA). Usar `<dialog>` + `showModal()` para modales. Contraste: oliva #4A5D4E sobre crema #FAF8F4 = 6,67:1 (válido AA para texto normal); oliva sobre tinta #1C1A17 = 2,45:1 (**no apto ni para texto ni para iconos/bordes UI**).

### Cited Findings
- 2.2.2 Pause, Stop, Hide (Nivel A): todo contenido que se mueve, parpadea o desplaza que (1) empieza automáticamente, (2) dura más de 5 s y (3) se presenta junto a otro contenido necesita mecanismo para pausar, detener u ocultar. — [W3C Understanding 2.2.2 (WCAG 2.2)](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide)
- 2.3.3 Animation from Interactions (AAA): la animación de movimiento disparada por interacción debe poder desactivarse salvo que sea esencial; 2.2.2 cubre lo automático y 2.3.3 lo provocado por el usuario (incluido scroll). — [W3C Understanding 2.3.3](https://w3c.github.io/wcag/understanding/animation-from-interactions); [W3C Understanding 2.2.2](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide)
- 2.5.8 Target Size (Minimum, AA): objetivos ≥ 24×24 px CSS, con excepción por espaciado (círculo de 24 px centrado que no se cruce con otro objetivo) y excepción inline; 2.5.5 (Enhanced, AAA) exige 44×44. — [W3C Understanding 2.5.8](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum); [Smashing Magazine](https://smashingmagazine.com/2024/07/getting-bottom-minimum-wcag-conformant-interactive-element-size/)
- `<dialog>` con `showModal()`: el navegador vuelve inerte el resto de la página, mueve el foco al primer elemento enfocable, Esc cierra, y al cerrar el foco vuelve al elemento que lo abrió; no añadir `role="dialog"`, `aria-modal`, trampa de foco manual ni `inert` a un modal nativo; dar nombre accesible. — [web.dev: dialog](https://web.dev/learn/html/dialog); [Chrome modern web guidance: dialog](https://developer.chrome.com/docs/modern-web-guidance/guides/ui-components/dialog); [MDN: dialog](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dialog); [WAI-ARIA APG Dialog](https://www.w3.org/WAI/ARIA/apg/patterns/dialogmodal/)
- Umbrales de contraste WCAG (1.4.3 AA: 4,5:1 texto normal, 3:1 texto grande; 1.4.6 AAA: 7:1 / 4,5:1; 1.4.11: 3:1 componentes UI). — [W3C Understanding 1.4.3](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum) (referencia estándar; no consultada en esta sesión)
- Ratios calculados localmente (fórmula de luminancia relativa WCAG):
  - Oliva #4A5D4E sobre crema #FAF8F4: **6,67:1** → AA texto normal ✔, AAA texto grande ✔, AAA texto normal ✘ (requiere 7:1).
  - Oliva #4A5D4E sobre tinta #1C1A17: **2,45:1** → falla AA incluso texto grande (3:1) y falla 1.4.11 (3:1) para iconos/bordes.
  - Tinta #1C1A17 sobre crema #FAF8F4: **16,37:1** → AAA ✔.

### Inferences
- Patrón global:
  ```css
  @media (prefers-reduced-motion: reduce) {
    *, *::before, *::after { animation-duration: .01ms !important; animation-iteration-count: 1 !important;
      transition-duration: .01ms !important; scroll-behavior: auto !important; }
    ::view-transition-group(*), ::view-transition-old(*), ::view-transition-new(*) { animation: none !important; }
  }
  ```
  En JS: `const reduce = matchMedia('(prefers-reduced-motion: reduce)')` y escuchar `change`. Con reduced motion, sustituir desplazamientos/zoom por fundidos cortos (permitido) en lugar de eliminar todo feedback.
- Marquesinas, carruseles automáticos o fondos animados en bucle: botón visible "Pausar animación" (2.2.2).
- Canvas arrastrable (drag de objetos): ofrecer alternativa de teclado (flechas mueven el objeto/foco, Enter abre sección) y botones de un solo puntero — WCAG 2.5.7 Dragging Movements (AA) exige alternativa sin arrastre (criterio conocido de WCAG 2.2, no verificado en esta búsqueda).
- Secciones tipo "página" en la SPA: al navegar, mover el foco al `<h1>`/`<h2>` de la sección (`tabindex="-1"` + `focus()`), actualizar `document.title` y anunciar el cambio.
- Oliva sobre fondo tinta: usar solo como color decorativo/de fondo grande; para texto o iconos sobre tinta, aclarar el oliva (p. ej. un tono más claro que dé ≥ 4,5:1) o usar crema.

### Gaps
- No se verificó en esta sesión el texto normativo de 2.5.7 ni de 1.4.11.

## 6. Deep-linking de secciones (/asesoria, etc.) en Cloudflare Pages + SEO/Open Graph

### Takeaway
Cloudflare Pages trata un proyecto sin `404.html` en la raíz como SPA y sirve la raíz para rutas desconocidas, así que `/asesoria` puede cargar `index.html` y el JS abre la sección leyendo `location.pathname`; con History API (`pushState` + `popstate`) se mantiene la URL. Pero las etiquetas Open Graph/título deben estar en el HTML servido: los crawlers sociales no ejecutan JS, así que para previews por sección hace falta un HTML estático por ruta (copias de index con meta distintas) o un Pages Function/Worker que reescriba `<head>`.

### Cited Findings
- Si el proyecto no incluye un `404.html` en la raíz, Pages asume una SPA y sirve la página raíz para rutas no encontradas; añadir `404.html` desactiva ese comportamiento. — [Cloudflare Pages: Serving pages](https://developers.cloudflare.com/pages/configuration/serving-pages/)
- En `_redirects` solo se aplica la primera regla que coincide; si se usan Functions, hay que migrar comportamientos de `_redirects` a Functions o excluir la ruta. — [Cloudflare Pages: Redirects](https://developers.cloudflare.com/pages/configuration/redirects/)
- Un desarrollador reporta que una regla `/* /index.html 200` provocó aviso de "infinite loop" en Wrangler y redirecciones 307 en vez de rewrites 200 (experiencia individual). — [CloudFlare Pages SPA Routing Odyssey](https://svg-path-extended.pages.dev/blog/cloudflare-pages-spa-routing-struggle)
- En Workers static assets la opción documentada es `not_found_handling = "single-page-application"`. — [Cloudflare Workers: SPA](https://developers.cloudflare.com/workers/static-assets/routing/single-page-application/)
- Google puede renderizar JS y permite fijar `<title>` y meta description vía JS; recomienda probar con URL Inspection / Rich Results Test. — [Google: JavaScript SEO basics](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics); [Google: Fix Search-related JavaScript problems](https://developers.google.com/search/docs/guides/fix-search-javascript)
- Canonical, robots y hreflang deberían estar en el HTML inicial, no inyectados; páginas con `noindex` en el HTML inicial no se renderizan. — [DYNO Mapper](https://dynomapper.com/blog/search-engine-optimization/javascript-js-and-search-engine-optimization-seo/); [Vercel: How Google handles JavaScript](https://vercel.com/blog/how-google-handles-javascript-throughout-the-indexing-process)
- Los crawlers de redes sociales no acceden a meta Open Graph generadas con JS (fuente de proveedor, Prerender.io). — [Prerender.io](https://prerender.io/?p=2023); [dev.to: How search engines & social crawlers render JS](https://dev.to/rachellcostello/how-search-engines-social-media-crawlers-render-javascript-438e)

### Inferences
- Opción más simple y robusta: en el build, generar `/asesoria/index.html`, `/carta/index.html`, etc. como copias del mismo HTML con `<title>`, `meta description`, `og:*` y `<link rel="canonical">` propios; el JS lee la ruta y abre la sección. Así cada URL funciona directamente, comparte bien en WhatsApp/Instagram y no depende de reglas SPA. (Coste: duplicar el HTML → otra razón para sacar imágenes/fuentes del HTML).
- Si el HTML sigue pesando ~930 KB, duplicarlo por sección multiplica el despliegue pero no el peso por visita; aun así, con imágenes externas cada copia bajaría a decenas de KB.
- Navegación interna: `history.pushState({sec}, '', '/asesoria')` dentro de `startViewTransition`, y `popstate` para atrás/adelante; enlaces reales `<a href="/asesoria">` interceptados con JS (si JS falla, el enlace sigue funcionando).
- No crear `404.html` en la raíz si se confía en el fallback SPA; si se crea, generar las rutas estáticas.

### Gaps
- No se pudo verificar en la doc de Cloudflare si `/* /index.html 200` es soportado oficialmente en Pages en 2026 (informes contradictorios); probar en un preview deployment.

## 7. Diseño sonoro sutil en la web

### Takeaway
El sonido aparece en webs experimentales/de autor, pero no hay buenas prácticas "establecidas"; el consenso es: apagado por defecto, activación explícita con un toggle visible, recordar la preferencia y que la experiencia esté completa sin audio. Los navegadores bloquean el autoplay de audio sin interacción.

### Cited Findings
- Estado por defecto del audio: OFF; toggle visible en pantalla; siempre permitir apagarlo. — [kirupa: Sound UX](https://www.kirupa.com/ux/sound_ux.htm); [Webdesigner Depot: How to add sound without infuriating users](https://www.webdesignerdepot.com/2019/10/how-to-add-sound-to-your-site-without-infuriating-users/)
- Recordar la elección durante la sesión (sessionStorage); con sonido apagado, la experiencia debe ser completa y ninguna información debe transmitirse solo por audio; los navegadores bloquean el autoplay de audio por defecto. — [Sound without autoplay in browser-native experiences](https://ashortjourney-project.pages.dev/notes/sound-without-autoplay/)
- MDN: buenas prácticas de Web Audio API (crear/reanudar el AudioContext tras un gesto del usuario, entre otras). — [MDN: Web Audio API best practices](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API/Best_practices)
- "No hay buenas prácticas extremadamente establecidas" para sonido en web (opinión). — [CSS-Tricks](https://css-tricks.com/?p=257406)
- Readymag repasa historia y casos de uso del sonido en la web. — [Readymag blog: Sound on the web](https://blog.readymag.com/sound-on-the-web/)

### Inferences
- Para GastroGoan: micro-sonidos (< 10 KB cada uno, p. ej. un "clic" de vajilla al abrir sección) cargados de forma diferida solo tras activar el toggle; volumen bajo; respetar `prefers-reduced-motion` como señal de preferir menos estímulos (inferencia, no norma); toggle con `aria-pressed` y ≥ 24×24 px.

### Gaps
- No se encontró dato verificable sobre qué proporción de webs premiadas en Awwwards/FWA usan sonido en 2026.
