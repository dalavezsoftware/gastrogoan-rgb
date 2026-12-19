# Formatos premiados para las secciones interiores de GastroGoan (Trayectoria, Mentalidad, Libro, Asesoría, App, Catering)

> Nota de método (importante para quien redacte el informe): en esta sesión **WebFetch no podía abrir awwwards.com ni twohalves.co** (el dominio no estaba permitido en la red de la sesión). Todo lo de abajo sale de fragmentos de búsqueda web (WebSearch), no de haber abierto cada ficha. Las fechas y premios citados aparecen en esos fragmentos; las descripciones visuales detalladas de cada web **no** se han podido comprobar en directo. Si se quiere profundizar, hay que permitir www.awwwards.com, thefwa.com, cssdesignawards.com y twohalves.co en la red de la sesión.

## 1. Trayectoria — formatos de biografía/línea temporal

### Takeaway
No apareció ninguna biografía de chef con Site of the Day verificable en 2024-2026; las referencias premiadas más cercanas son líneas temporales de contenido (Art Timeline, HM 2024) y webs de restaurante de autor con "storytelling" (Mugaritz, HM 2025). El formato más defendible para GastroGoan es una línea temporal vertical por capítulos/años, con foto + año en mono, que funciona bien en móvil.

### Cited Findings
- **Art Timeline** (Micka Touillaud) — Awwwards Honorable Mention, 27 ago 2024. Línea temporal que "simplifica la comprensión de los movimientos artísticos" con secuencia clara, artistas clave y obras icónicas (formato: secuencia cronológica + hitos + imagen por hito) — [Awwwards: Art Timeline](https://www.awwwards.com/sites/art-timeline)
- Awwwards mantiene una colección de nominados etiquetados "timeline" (incluye "History in Motion" de nh-digital y "200 Years" de ovos; sin fecha/premio confirmados en los fragmentos) — [Awwwards: timeline](https://www.awwwards.com/inspiration_search/timeline/)
- **Hg 25th Anniversary** (MadebyMason) — Honorable Mention, 22 oct 2025 (web de aniversario; el formato concreto no se pudo verificar) — [Awwwards Honorable (listado)](https://www.awwwards.com/websites/honorable/?mobile=1&page=76)
- **Mugaritz** (restaurante de Andoni Luis Aduriz, Errenteria) — Awwwards Honorable Mention, 8 abr 2025, estudio **KNOM DESIGN**; etiquetas: Experimental, Storytelling, Gestures/Interaction — [Awwwards: Mugaritz](https://www.awwwards.com/sites/mugaritz)
- Caso de estudio de la web del **chef Antoine Lours** (estudio DD.NYC): el estudio afirma nominación a Site of the Day y Honorable Mention en Awwwards; sin fecha visible en el fragmento, no se ha podido confirmar el año — [DD.NYC: chef antoine lours](https://dd.nyc/work/chef-antoine-lours/)
- Codrops documenta el patrón técnico "sección fijada (pinned) mientras el layout cambia con el scroll" con GSAP ScrollTrigger + Flip, base habitual de los capítulos con scroll — [Codrops: Scroll-Based Layout Animations (2023)](https://tympanus.net/codrops/2023/07/20/scroll-based-layout-animations/)

### Inferences
- Para Trayectoria: lista vertical de capítulos `AÑO (Plex Mono) — LUGAR/ROL (Schibsted grande) — 2 líneas + 1 foto`, separados por líneas finas de 1px; en escritorio la foto puede quedar fija a la izquierda (sticky) mientras corren los años a la derecha. Es la versión sobria del patrón "pinned + scroll" de Codrops y evita los scroll horizontales secuestrados, que en móvil son incómodos.
- Un bloque final "Hoy" (qué hace ahora: asesoría, app, libro, catering) enlaza la biografía con los servicios: sirve de puente comercial sin inventar cifras.
- Mugaritz demuestra que en alta gastronomía premiada el storytelling pesa más que el efecto; conviene fotografía real del chef en cocina, a sangre, sobre el fondo tinta.

### Gaps
- No se pudo abrir ninguna ficha de Awwwards para describir con exactitud la interacción de Art Timeline, Mugaritz o Hg 25th; tampoco confirmar el año del sitio de Antoine Lours.
- No se encontró ninguna biografía de chef con SOTD en 2024-2026.

## 2. Mentalidad — formatos de manifiesto/filosofía

### Takeaway
Las referencias premiadas de 2025 con tipografía cinética (Mat Voyce SOTD, Ponpon Mania SOTM) son demasiado expresivas para la marca; lo aplicable es el principio de contención: tipografía grande que entra línea a línea, principios numerados y respeto a `prefers-reduced-motion`.

### Cited Findings
- **Mat Voyce** (portfolio) — Awwwards Site of the Day, 30 ene 2025 (Uncommon Design Group); citado como ejemplo de tipografía cinética con Next.js + GSAP — [Awwwards: typography nominees](https://www.awwwards.com/inspiration_search/winner_category_typography/); [hontran.dev (blog, fuente secundaria)](https://www.hontran.dev/blog/best-award-winning-websites-2026)
- **Ponpon Mania** — Awwwards Site of the Month octubre 2025 + Developer Award; tipografía a tamaño display, fuentes variables animadas entre peso y anchura, texto que se parte y recompone con GSAP SplitText (fuente secundaria) — [coroboros/research (GitHub)](https://github.com/coroboros/research/blob/main/articles/award-winning-websites-2025-2030/award-winning-websites-2025-2030.md)
- Principios repetidos para tipografía cinética: animar solo `transform` y `opacity`, respetar `prefers-reduced-motion` y "menos es casi siempre más" — [studiomeyer.io: Kinetic Typography 2026](https://studiomeyer.io/en/blog/kinetische-typografie)
- **Groteskly Yours** — nominado a Typography Honors en Awwwards (junio 2025); su tipografía Resist Mono fue destacada por Fresh Fonts — [Groteskly: Awards](https://groteskly.xyz/awards)

### Inferences
- Formato recomendado: lista numerada de principios a pantalla completa sobre tinta: `01` en Plex Mono oliva + frase corta en Schibsted 56–96px crema; cada principio entra con un desvelado de línea (máscara + translateY, una vez, sin bucles). Nada de giros, brillos ni texto que sigue al ratón (prohibido por el dueño).
- Bajo cada principio, una línea en mono con "Cómo se aplica en tu restaurante:" + ejemplo concreto: convierte el manifiesto en argumento de venta para la Asesoría.
- Evitar el eslogan de tres partes (prohibido): mejor frases sueltas y numeradas de longitud desigual.

### Gaps
- No se encontró un "manifiesto con principios numerados" concreto y premiado (SOTD/HM) verificable en 2024-2026; las afirmaciones sobre Ponpon Mania y Mat Voyce vienen de blogs/GitHub, no de la ficha de Awwwards abierta.

## 3. El libro — "Las crónicas de un chef marciano" (lanzamiento/preventa)

### Takeaway
La referencia premiada más ajustada es **Sol** en Awwwards (modelo 3D del producto con hotspots + lista de espera para preventa), aunque sin año confirmado. Para GastroGoan, un libro en 3D con CSS (giro leve al hacer scroll, no al pasar el ratón) + extracto legible + formulario/WhatsApp de reserva es lo más realista.

### Cited Findings
- **Sol** — ficha de Awwwards descrita como "traducción interactiva de un impreso" con marcadores de sección clicables, modelo 3D del producto con hotspots y preventa por lista de espera personalizada (fecha no confirmada) — [Awwwards: Sol](https://www.awwwards.com/sites/sol)
- **Aardvark Book Club** — ficha Awwwards: reconstrucción digital con 3D propio e interacciones que hacen que "cada página parezca un unboxing" — [Awwwards: Aardvark Book Club](https://www.awwwards.com/sites/aardvark-book-club)
- **Obys design books** — cada libro vive en su propia página "de papel"; todas las páginas visibles a la vez — [Awwwards: Obys design books](https://www.awwwards.com/obys-design-books.html)
- Codrops: **3D Book Showcase** (libro con CSS 3D que gira 35° en Y y abre la portada para mostrar páginas de muestra) — [Codrops 2013](https://tympanus.net/codrops/2013/01/08/3d-book-showcase/); **"Look Inside" con BookBlock** (el libro se abre y pasa páginas en 3D con flechas) — [Codrops 2014](https://tympanus.net/codrops/2014/01/14/look-inside-book-preview-with-bookblock/); **Animated Books with CSS 3D Transforms** — [Codrops 2013](https://tympanus.net/codrops/2013/07/11/animated-books-with-css-3d-transforms/). Son demos antiguas (2013-2014): revisar compatibilidad antes de reutilizar.

### Inferences
- Estructura recomendada: (a) héroe: libro 3D en CSS (portada + lomo con grosor), rotación ligera ligada al scroll, sin inclinación al pasar el ratón (las "tarjetas que se inclinan" están prohibidas); (b) "Lee el primer capítulo": extracto a una columna, 60–70 caracteres por línea, en tarjeta blanca de esquinas 3px; (c) ficha técnica en mono (páginas, formato, fecha); (d) CTA "Reservar ejemplar" → WhatsApp con mensaje precargado o formulario corto.
- El pase de página 3D completo (BookBlock) es opcional y caro en móvil; un "desvelado del extracto" (texto que aparece al hacer scroll) da el 80% del efecto.
- No publicar cifras de preventa ni reseñas inventadas.

### Gaps
- Sin fechas confirmadas para Sol, Aardvark ni Obys; no se encontró una web de libro de chef premiada en 2024-2026.

## 4 y 5. Asesoría "Plan 360º" y La app (SaaS) — servicios, precios, proceso y CTA

### Takeaway
No apareció en la búsqueda ninguna sección de precios concreta y premiada verificable; twohalves.co existe (estudio de diseño y desarrollo en El Cairo, motion/3D/storytelling) pero no se pudo abrir para verificar la metáfora del ticket. El patrón de "recibo/ticket" está muy extendido como componente (Framer), y encaja con la hostelería (comanda/ticket de caja). El CTA de WhatsApp con texto precargado tiene formato oficial `wa.me/<número>?text=<texto codificado>`.

### Cited Findings
- **Two Halves** (twohalves.co): estudio de diseño y desarrollo en El Cairo; webs centradas en motion, 3D y storytelling; cofundadores Aly Thabet y Ahmed El Shihy; Aly Thabet aparece en el directorio de Awwwards con twohalves.co. No se encontró registro de premio Awwwards del estudio — [Two Halves](https://twohalves.co/); [Awwwards Directory](https://www.awwwards.com/directory/web-design/?isoCode=Unknown&page=32)
- Ojo, hay homónimos: Two Halves (twohalves.one, agencia de freelancers en EE. UU.) y un "Two Halves" en twohalves.studio con mención en Website Design Awards; no está claro que sea el mismo estudio — [EIN Presswire](https://www.einnews.com/pr_news/543816574/two-halves-creates-a-new-kind-of-agency-building-strategic-connections-between-brands-and-freelancers); [Website Design Awards: Honorable Mentions](https://websitedesignawards.com/honorable-mentions)
- El patrón "ticket/recibo de servicio" existe como componente comercial: "Service Receipt Card", "Receipt Reveal Pricing Card", "AnimatedTicket" y la plantilla "Kvitto" en Framer Marketplace — [Framer: Service Receipt Card](https://www.framer.com/marketplace/components/service-receipt-card/); [Framer: Receipt Reveal Pricing Card](https://www.framer.com/community/marketplace/components/6lLiCVAJnRmfjfj7G2IF/); [Framer: Kvitto](https://www.framer.com/marketplace/templates/kvitto/)
- Criterios de Awwwards para SOTD: jurado de al menos 18 miembros; diseño 40%, usabilidad 30%, creatividad 20%, contenido 10%; envío estándar 65 € — [wheretosubmit.org](https://wheretosubmit.org/sites/awwwards-com); hay críticos que lo llaman "pay-to-win" (opinión) — [ohhmydesign](https://www.ohhmydesign.com/blog/awwwards-is-a-pay-to-win-scam-and-your-site-of-the-day-means-nothing)
- **WhatsApp oficial**: formato `https://wa.me/<número>?text=<texto-url-codificado>`; número sin "+", ni guiones, ni paréntesis; el texto precargado aparece en el campo de escritura y el usuario puede editarlo antes de enviar; sin número, `wa.me/?text=` abre un selector de contacto — [WhatsApp FAQ: click to chat](https://faq.whatsapp.com/5913398998672934/); [WhatsApp: How to use click to chat](https://whatsapp.com/faq/en/general/26000030)
- Los enlaces cortos/QR de la WhatsApp Business Platform admiten mensaje precargado editable de hasta 140 caracteres — [Meta for Developers: QR codes](https://developers.facebook.com/documentation/business-messaging/whatsapp/qr-codes)

### Inferences
- **Asesoría Plan 360º** — formato "ticket de comanda" (encaja de verdad con la hostelería, a diferencia de un recibo genérico): tarjeta blanca estrecha, esquinas 3px, borde superior/inferior en dientes de sierra o línea discontinua; cabecera mono `PLAN 360º · ASESORÍA`; líneas tipo artículo `2 × DÍA PRESENCIAL`, `4 × SEMANA DE SEGUIMIENTO`; luego las **seis áreas de negocio como filas numeradas** (`01 — …` a `06 — …`) con un renglón explicativo cada una; total `950 € + IVA` alineado a la derecha en Schibsted grande; pie `CONSULTAR DISPONIBILIDAD →` (WhatsApp). Sin animación de "impresión" en bucle; como mucho, un desvelado único de arriba abajo al entrar en pantalla.
- Antes del ticket, un **proceso en pasos** (Día 1 diagnóstico · Día 2 plan · Semanas 1-4 seguimiento) en fila numerada horizontal en escritorio, vertical en móvil.
- **La app** — mismo lenguaje de ticket para coherencia (`APP GASTROGOAN · AÑO 1 · 300 € + IVA`), acompañado de capturas reales de la app dentro de un marco de móvil plano (sin sombras fuertes) y una lista de funciones en mono. Si en el futuro hay más planes, entonces tabla comparativa; con un solo precio, una comparación es innecesaria.
- Opcional y honesto: un ticket conjunto "Asesoría + App" solo si existe esa oferta real; no inventar descuentos.
- **CTA**: botón principal WhatsApp por sección con texto precargado específico, p. ej. `https://wa.me/34XXXXXXXXX?text=Hola%2C%20quiero%20informaci%C3%B3n%20sobre%20el%20Plan%20360%C2%BA` (número a rellenar). En móvil, barra fija inferior discreta con "Escribir por WhatsApp"; nada de botones que laten (prohibido).
- No mostrar cifras de resultados de clientes salvo que sean reales y autorizadas (el dueño lo prohíbe).

### Gaps
- No se pudo abrir twohalves.co para describir exactamente cómo usa los tickets/recibos.
- No se encontró ninguna sección de precios de consultoría o SaaS premiada (SOTD/HM) con fecha verificable; los resultados de búsqueda sobre precios premiados fueron genéricos.

## 6. Catering "Le Petit Comité" — presentación de menús/eventos

### Takeaway
No se encontró ninguna web de catering premiada en FWA/CSSDA/Awwwards 2024-2025; sí hay restaurantes con mención en Awwwards (Mugaritz HM 2025, Restaurant GEM. HM 2025) y una referencia histórica de menú (Voellerei, SOTD 2017). Lo aplicable es presentar el menú como una carta tipográfica impresa (lista con puntos de relleno y precio en mono) y un formulario/WhatsApp de solicitud de evento.

### Cited Findings
- **Restaurant GEM.** — Awwwards Honorable Mention, 18 oct 2025 (estudio no confirmado en los fragmentos) — [Awwwards listado](https://www.awwwards.com/websites/%23FFEDB3/?page=4)
- **Mugaritz** — HM 8 abr 2025, KNOM DESIGN (ver sección 1) — [Awwwards: Mugaritz](https://www.awwwards.com/sites/mugaritz)
- **Voellerei – Restaurant & Bar** — Site of the Day, 10 dic 2017 (antiguo, pero es una referencia de menú en Awwwards) — [Awwwards: Vollerei](https://www.awwwards.com/sites/vollerei-restaurant-bar); [Awwwards inspiration: Voellerei menu](https://www.awwwards.com/inspiration/voellerei-menu)
- Otras fichas de restaurante en Awwwards aparecidas en la búsqueda (sin fecha/premio confirmados): Akaneya, Restaurant Zimmerl, Da Maria, TMG Mexican Restaurant, Fosbury & Sons — [Akaneya](https://www.awwwards.com/sites/akaneya); [Restaurant Zimmerl](https://www.awwwards.com/sites/restaurant-zimmerl); [Da Maria](https://www.awwwards.com/sites/da-maria); [Fosbury & Sons](https://www.awwwards.com/inspiration/restaurant-fosbury-sons-amsterdam)
- La búsqueda de webs de catering premiadas en FWA/CSSDA solo devolvió listados de diseño (Colorlib, Starter Story), no premios; CSSDA Website of the Year 2024/2025 no incluye webs de catering — [CSSDA 2024 WOTY](https://www.cssdesignawards.com/blog/2024-website-of-the-year-winners/414/); [CSSDA WOTY 2025](https://www.cssdesignawards.com/woty2025); [Colorlib: catering examples](https://colorlib.com/wp/catering-website-examples/)

### Inferences
- Formato recomendado: "carta de evento" en tarjeta blanca sobre tinta; cabecera mono `LE PETIT COMITÉ · MENÚ 01`; platos en Schibsted 20–24px con descripción en 14px; una línea de puntos de relleno hasta el precio por persona en Plex Mono (solo si hay precios reales). Varias cartas como pestañas o en una fila horizontal deslizable en móvil (scroll nativo con snap, no secuestrado).
- Bloque "Cómo funciona": `01 Nos escribes · 02 Proponemos menú · 03 Cocinamos en tu casa/espacio`, y un formulario corto (fecha, nº de comensales, lugar) que compone el texto del WhatsApp precargado.
- Fotografía real de mesa/emplatado a sangre entre cartas; nada de iconos flotantes decorativos.

### Gaps
- No se halló ninguna web de catering/eventos con premio de diseño 2024-2026 verificable; no se pudieron abrir las fichas para describir cómo presentan sus menús Restaurant GEM. o Mugaritz.

## 7. Maquetas editoriales tipográficas con grotesca + mono (sin serifa)

### Takeaway
Hay SOTD de 2025 que usan grotescas como protagonistas (Phive Clubs con Acid Grotesk, Crazy Creative con Bricolage Grotesque, el sitio del tipo Exat), y webs tipográficas con monoespaciadas nominadas (Groteskly Yours / Resist Mono), pero ninguna confirmada con exactamente el par grotesca + mono en un layout editorial. El par Schibsted Grotesk + IBM Plex Mono es coherente con esa tendencia.

### Cited Findings
- **Exat typeface** (Studio Size) — Awwwards SOTD, 3 abr 2025; **Mat Voyce** — SOTD, 30 ene 2025 — [Awwwards: typography nominees](https://www.awwwards.com/inspiration_search/winner_category_typography/)
- **Crazy Creative** — SOTD, 21 feb 2025, usa Bricolage Grotesque — [Awwwards: Bricolage Grotesque](https://www.awwwards.com/websites/Bricolage%20Grotesque/)
- **Phive Clubs** — SOTD, 5 ago 2025, usa Acid Grotesk — [Awwwards: Acid Grotesk](https://www.awwwards.com/websites/Acid%20Grotesk/)
- **Groteskly Yours** — nominado a Typography Honors en Awwwards (jun. y jul. 2025), tipografía Resist Mono — [Groteskly: Awards](https://groteskly.xyz/awards)

### Inferences
- Sistema recomendado para las 6 secciones: título enorme en Schibsted (ya existe en la pantalla tinta), etiquetas mono MAYÚSCULAS con interletrado +0.08em como "metadatos" (año, número de principio, línea de ticket), retícula de 12 columnas con filas separadas por líneas de 1px; un solo acento oliva para números/estados. Esa repetición (mono = dato, grotesca = voz) unifica Trayectoria, Mentalidad, Libro, Asesoría, App y Catering.

### Gaps
- No se pudo verificar ninguna web premiada 2024-2026 que use exactamente grotesca + monoespaciada en un layout editorial; las fichas de Awwwards no se pudieron abrir.
