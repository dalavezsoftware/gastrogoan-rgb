# Portada de objetos (mesa de objetos / galería de objetos) para GastroGoan: técnicas premiadas y referencias

> **Nota de método (importante para el redactor):** en esta sesión, WebFetch **no pudo abrir** awwwards.com, tympanus.net (Codrops), blkltr.com ni blog.lusion.co (son dominios bloqueados por la red de la sesión: "ENOTFOUND"). Todas las referencias de abajo están verificadas **solo con los resultados del buscador** (título, URL y fragmento), no leyendo la página entera. Por eso casi no hay timings/easings exactos: los fragmentos no los incluían. Para sacar cifras exactas hay que permitir esos dominios y volver a leer los tutoriales de Codrops citados.
>
> Reglas de marca que se aplican en todo el documento: tinta #1C1A17, oliva #4A5D4E (único acento), crema #FAF8F4; Schibsted Grotesk + IBM Plex Mono, sin serifa. Prohibido por el dueño (se marca como **NO COPIAR**): barridos de brillo en botones, botones que laten, iconos que flotan sin propósito, resplandores (glow), tarjetas que se inclinan (tilt), luz que sigue al ratón, eslóganes de tres partes.

## 1. ¿Qué webs premiadas (2023-2026) usan rejillas de objetos/bodegón, "gabinete de curiosidades", composiciones de mesa/escritorio o lienzos para arrastrar y explorar?

### Takeaway
No encontré ninguna web premiada que replique exactamente la "mesa de objetos recortados sobre crema" de chefmasanyc.com; las referencias verificables más útiles son: la parrilla arrastrable de Palmer (recreada en Codrops, sept. 2025), el portafolio de Brandon Yasin (SOTD, "objeto impreso sobre una mesa" con luz que cambia), Oryzo de Lusion (SOTM abril 2026, producto-objeto cotidiano: un posavasos de corcho) y webs de restauración SOTD con vista previa de plato al pasar el ratón (Amici, Restaurant GEM.).

### Cited Findings
- **chefmasanyc.com (referencia del dueño):** no aparece ninguna ficha de Awwwards para ese dominio en la búsqueda. Sí existe un caso de estudio del estudio BLKLTR para Chef Masa Takayama que menciona masanyc.com, kappomasanyc.com y barmasanyc.com (no se pudo abrir la página para ver el detalle ni si chefmasanyc.com es suyo). — [BLKLTR – Chef Masa Takayama](https://blkltr.com/case-studies-list/masa) (solo resultado de búsqueda); [búsqueda en Awwwards sin coincidencia](https://awwwards.com/sites/rekki)
- **Palmer – parrilla de productos arrastrable (draggable grid):** Codrops publicó en septiembre de 2025 (autor Joffrey Spitzer) "Recreating Palmer's Draggable Product Grid with GSAP". Cubre tres piezas: (1) preloader de entrada, (2) navegación arrastrando la parrilla con el plugin Draggable de GSAP, (3) transición a la ficha de producto con el plugin Flip de GSAP. En la entrada, el contenedor y los productos empiezan escalados hacia abajo y transparentes y vuelven a tamaño y opacidad completos **con un stagger aleatorio**, para que las imágenes "aparezcan en momentos ligeramente distintos". Código: repo joffreysp/draggable-grid. — [Codrops – Palmer draggable grid](https://tympanus.net/codrops/2025/09/01/recreating-palmers-draggable-product-grid-with-gsap/); [GitHub joffreysp/draggable-grid](https://github.com/joffreysp/draggable-grid). No pude confirmar si palmer tiene premio en Awwwards (no salió en los resultados).
- **Infinite Parallax Grid (Codrops, 11 junio 2025, Jorge Toloza):** parrilla de imágenes infinita y responsive con parallax según scroll **y arrastre**, tiling sin costuras y animaciones de texto escalonadas con GSAP. — [Codrops – Infinite Parallax Grid](https://tympanus.net/codrops/2025/06/11/building-an-infinite-parallax-grid-with-gsap-and-seamless-tiling/); [Telegram de Codrops](https://t.me/s/codrops/249)
- **Brandon Yasin – portafolio (Awwwards SOTD, artículo Codrops 4 nov 2026):** web editorial con sensación de impreso, hecha con Nuxt, GSAP y Lenis. El diseñador quería que se sintiera "viva, como un objeto impreso sobre una mesa mientras la luz se mueve por la habitación"; arrastrar un reloj en la esquina hace avanzar el día ("dorado al atardecer, oliva de noche"). — [Codrops – Making of Brandon Yasin's Portfolio](https://tympanus.net/codrops/2026/11/04/brandon-yasin-portfolio/). ⚠️ Ojo: un cambio de iluminación ambiental general es distinto de "luz que sigue al ratón" (prohibido), pero conviene no copiar efectos de luz/brillo.
- **Oryzo (Lusion) – Awwwards Site of the Month, abril 2026:** web de producto ficticio/satírico de un posavasos de corcho; la idea nació cuando alguien del equipo cogió un posavasos de corcho de IKEA de su escritorio. Lusion documentó la UX/UI en un "behind the scenes" de 7 partes. Es la mejor referencia de "un objeto cotidiano tratado como protagonista premium". — [Awwwards – perfil de Lusion](https://www.awwwards.com/lusion/); [Lusion blog – Oryzo BTS parte 3 (UX/UI)](https://blog.lusion.co/oryzo-bts-part-3-7-website-ux-ui-and-illustrations); [Lusion blog – parte 1 concepto](https://blog.lusion.co/oryzo-bts-part-1-7-concept-and-creative-direction); [DesignRush – Oryzo](https://www.designrush.com/best-designs/websites/oryzo-website-design); [Codrops – Lusion](https://tympanus.net/codrops/2026/04/13/lusion-where-digital-craft-meets-ambitious-experimentation/). (No encontré un SOTD de Oryzo, solo el SOTM.)
- **Lusion (web propia):** Site of the Month mayo (2023) y aparece en las páginas de Site of the Year 2023 / Developer SOTY 2023. — [Awwwards case study Lusion SOTM](https://awwwards.com/case-study-for-lusion-by-lusion-winner-of-site-of-the-month-may.html); [Awwwards SOTY 2023](https://awwwards.com/annual-awards-2023/site-of-the-year)
- **Amici – Awwwards SOTD:** elemento de listado de restaurante con hover y **efecto de estela (trail) en la home**, más una página 404 con pegatinas. Es pariente directo de la estela de aceitunas de GastroGoan. — [Awwwards – Amici](https://www.awwwards.com/sites/amici)
- **Restaurant GEM. – Awwwards Nominee (oct. 2025):** elemento "On-Hover Dish Preview" (vista previa del plato al pasar el ratón); etiquetas Food & Drink y Photography. — [Awwwards – Restaurant GEM.](https://www.awwwards.com/sites/restaurant-gem)
- **Hungry Tiger – SOTD 9 agosto 2025:** secciones de recetas y "about" guiadas por interacción, modal de carrito. — [Awwwards – Hungry Tiger](https://www.awwwards.com/sites/hungry-tiger)
- **Crav Burgers – SOTD (fecha mostrada 13 junio 2026):** concepto de pedido de hamburguesas con visuales inmersivos y motion dinámico. — [Awwwards – Crav Burgers](https://www.awwwards.com/sites/crav-burgers). El buscador avisó de que algunas fechas de estas fichas parecían incoherentes; verificar.
- **FANCY – SOTD 1 marzo 2025:** objetos animados (cohete, puzzle, caja, cucurucho de helado); paleta rosa/amarilla. No confirmado que tenga físicas de arrastre. — [Awwwards – FANCY](https://www.awwwards.com/sites/fancy)
- **Truus (agencia) – Awwwards SOTD (puntuación 7,31/10):** no pude confirmar desde Awwwards qué interacciones tiene; un clon en GitHub la describe con "pegatinas del footer que reaccionan a pasadas rápidas del cursor y vuelven con muelle (spring)". — [Awwwards – Truus](https://www.awwwards.com/sites/truus); [GitHub – clon Truus.co](https://github.com/Thakuma07/Truus.co-Awwward-Website) (fuente secundaria, no oficial)
- **Colección de Awwwards "Fresh drag interactions in featured projects"** (etiquetas drag, interaction, microinteractions) y elementos como "skeuomorphic drag interaction" y "draggable elements – Platse": existen como páginas de inspiración, pero no pude leer qué sitios incluyen. — [Awwwards – Fresh drag interactions](https://www.awwwards.com/inspiration/fresh-drag-interactions-in-featured-projects); [Skeuomorphic drag interaction](https://www.awwwards.com/inspiration/skeuomorphic-drag-interaction); [Draggable elements – Platse](https://www.awwwards.com/inspiration/draggable-elements-platse)
- **"Desktop object archive"** (página de inspiración de Awwwards "Object & Archive"): existe, sin estado de premio confirmado. — [Awwwards – desktop object archive](https://www.awwwards.com/inspiration/desktop-object-archive)
- **"Cabinet of Wonders Storyteller" (Lukas Pilka) – SOTD 13 feb 2022 + Developer Award:** el más cercano a "gabinete de curiosidades", pero de 2022 (fuera del rango preferido) y no se pudo ver la ficha. — resultado en [Awwwards – inspiration_search (Apercu)](https://www.awwwards.com/inspiration_search/Apercu/) (listado; ficha no abierta)
- **Lando Norris (OFF+BRAND) – SOTD 17 nov 2025 (8,18) y Site of the Year 2025:** citado en un documento de investigación comunitario en GitHub; no verificado qué técnicas usa. — [GitHub coroboros – award-winning websites 2025-2030](https://github.com/coroboros/research/blob/main/articles/award-winning-websites-2025-2030/award-winning-websites-2025-2030.md)

### Inferences
- La combinación más aplicable a GastroGoan es **Palmer (Codrops 2025)**: preloader con aparición aleatoria escalonada + transición Flip objeto→ficha. Encaja con 6 objetos en una sola pantalla sin necesidad de lienzo infinito.
- Un lienzo arrastrable infinito (Toloza) tiene sentido solo si hay muchos objetos; con 6 objetos + teléfono + sobre, el arrastre libre añadiría fricción. Alternativa: arrastre **limitado** (el usuario puede mover un objeto unos centímetros con inercia y vuelve con muelle a su sitio), como guiño táctil, no como navegación.
- La estela de aceitunas tiene precedente premiado (Amici, trail en la home): mantenerla, pero que tenga propósito (p. ej., aparece solo sobre la mesa vacía, no sobre los objetos, para no competir con el hover).
- Oryzo demuestra que un objeto cotidiano puede llevar todo el relato: para GastroGoan, el cuchillo (Asesoría) o la bandeja (Catering) pueden tratarse como "producto héroe" al abrir su sección.

### Gaps
- No se pudo confirmar ningún premio para chefmasanyc.com ni quién la hizo.
- No se pudieron leer las fichas de Awwwards ni los tutoriales de Codrops completos, así que **no hay timings/easings documentados** (duraciones, curvas). Hay que reabrirlos con los dominios permitidos.
- No se encontraron referencias verificadas en FWA, CSS Design Awards, Webby, Godly, SiteInspire, Land-book, Httpster u One Page Love para este patrón concreto (no hubo tiempo/alcance de búsqueda suficiente y no se pudo navegar).

## 2. Mejores microinteracciones de hover para objetos físicos (premium, no "plantilla IA") y cuáles están gastadas en 2025-2026

### Takeaway
Lo que funciona en las referencias es el hover que **revela información real del objeto** (vista previa del plato, detalle, etiqueta) y no el que añade adornos; la tendencia 2026 citada por estudios es la contención: pocos efectos, con propósito, y cursores personalizados/magnéticos se consideran fricción.

### Cited Findings
- Vista previa del plato al pasar el ratón ("On-Hover Dish Preview") en Restaurant GEM. (nominada oct. 2025). — [Awwwards – Restaurant GEM.](https://www.awwwards.com/sites/restaurant-gem)
- Listado de restaurante con hover + estela en Amici (SOTD). — [Awwwards – Amici](https://www.awwwards.com/sites/amici)
- Codrops mantiene colecciones de hovers que "revelan más información" sobre imágenes ("Design Finds: Detail Hovers on Images"), "Lookbook Hover Effects" (oct. 2026), "Some Ideas for Inline Hover Reveals" (nov. 2026), "Show cursor image on hover" (jul. 2025) e "Image Trail Effect" (dic. 2025). — [Codrops – tag hover](https://tympanus.net/codrops/tag/hover/); [Codrops hub – hover](https://tympanus.net/codrops/hub/tag/hover/); [Codrops hub – cursor](https://tympanus.net/codrops/hub/tag/cursor/)
- Patrón clásico de Codrops: elemento de revelado que sigue al ratón con wrapper interior + imagen que se animan juntos (2020, fuera de rango, pero es la base técnica). — [Codrops – Menu Image Animation on Hover](https://tympanus.net/codrops/2020/07/01/creating-a-menu-image-animation-on-hover/)
- Pegatinas que reaccionan al paso rápido del cursor y vuelven con muelle (Truus, según clon). — [GitHub – clon Truus.co](https://github.com/Thakuma07/Truus.co-Awwward-Website)
- **Gastado / desaconsejado:** Phoenix Studio evita deliberadamente cursores personalizados, scroll hijacking, vídeo autoplay en el hero y preloaders en webs que cargan en menos de un segundo; avisa de que un layout que solo se entiende con cursor personalizado "se rompe" en táctil. — [Phoenix Studio – tendencias 2026](https://phoenix.studio/blog/web-design-trends-worth-following-2026)
- MotionKit (informe 2026) cita cursores que crecen sobre enlaces y botones magnéticos como ejemplo vivo de microinteracción (es decir, muy extendidos). — [MotionKit – Web Animation Trends 2026](https://motionkit.io/blog/web-animation-trends-2026)
- "Cuando todo se mueve, nada destaca": las animaciones sobrecargadas como antipatrón; dirección 2026 = contención y respetar prefers-reduced-motion. — [Muzli – Web Design Trends 2026](https://muz.li/blog/web-design-trends-2026/); [MotionKit](https://motionkit.io/blog/web-animation-trends-2026)
- **NO COPIAR** (choca con prohibiciones del dueño): demos de Codrops de "Mouse-Following Square Lens Distortion Effect with RGB Shift" (ago. 2026) y "Dual-Scene Fluid X-Ray Reveal" (2026) — efectos de luz/distorsión que siguen al ratón. — [Codrops hub – cursor](https://tympanus.net/codrops/hub/tag/cursor/)
- La parrilla "3D thumbnail hover" y similares de inclinación — **NO COPIAR (tilt)**. — [ByPeople – 3D Thumbnail CSS Hover](https://www.bypeople.com/3d-thumbnail-css-hover-effects/)

### Inferences
Propuesta concreta para los 6 objetos (respetando las prohibiciones):
- **Elevación de sombra realista**: al hover, el objeto sube 4-8 px y su sombra de contacto se separa, se ensancha y se aclara (dos capas de sombra: contacto + ambiental). Es lo más "físico" y no es tilt ni glow. (Valores orientativos, no documentados en fuentes.)
- **Etiqueta de cursor en IBM Plex Mono** (p. ej. "01 — Trayectoria") anclada junto al objeto, no un cursor personalizado que sustituya al del sistema (evita el problema táctil que señala Phoenix).
- **Cambio a foto "en uso"** (cuchillo cortando, bandeja servida, libro abierto, tablet encendida con la app) — equivalente al "dish preview" de Restaurant GEM. Es la idea con más valor narrativo.
- **Atenuar el resto**: los demás objetos bajan a ~60 % de opacidad o se desaturan levemente; foco claro sin efectos de luz.
- **Gesto propio de cada objeto**, muy sutil y una sola vez: el libro se entreabre unos grados, el sobre levanta la solapa, el teléfono muestra una notificación, la cabeza mecánica gira un engranaje. Eso da propósito y evita el aire de plantilla.
- Sonido: no hay fuentes que lo respalden en estas búsquedas; si se usa, solo opt-in (silenciado por defecto).
- Evitar: botones magnéticos, cursores gigantes, tilt 3D, brillos y "spotlight" que sigue al puntero.

### Gaps
- No encontré fuentes verificadas que listen explícitamente qué hovers están "quemados" en 2025-2026 más allá de cursores personalizados/magnéticos y preloaders innecesarios.
- No hay datos de timings de hover de las webs citadas.

## 3. Mejores coreografías de entrada/carga para una portada tipo bodegón

### Takeaway
La referencia verificada más aplicable es el preloader de Palmer (Codrops 2025): objetos que empiezan pequeños y transparentes y aparecen a tamaño completo con **stagger aleatorio**; pero las fuentes de 2026 advierten que un preloader decorativo en una web rápida es un retraso elegido, así que debe ser corto o integrado en la propia composición.

### Cited Findings
- Palmer/Codrops: contenedor y productos arrancan escalados hacia abajo y transparentes; luego vuelven a tamaño completo y opacidad con stagger aleatorio para que "aparezcan en momentos ligeramente distintos". — [Codrops – Palmer](https://tympanus.net/codrops/2025/09/01/recreating-palmers-draggable-product-grid-with-gsap/); copia espejo que resume la sección: [Good Laptops Blog](https://blog.goodlaptops.com/programming/recreating-palmers-draggable-product-grid-with-gsap/)
- Infinite Parallax Grid: intro con animaciones de texto escalonadas (GSAP). — [Codrops – Toloza](https://tympanus.net/codrops/2025/06/11/building-an-infinite-parallax-grid-with-gsap-and-seamless-tiling/)
- Preloaders: "un loading en una web rápida es un retraso que eligió quien la construyó" (Phoenix Studio); un spinner decorativo es un lastre ante Core Web Vitals (MotionKit 2026); en contra, Crocoblock los recomienda en páginas con muchas imágenes, prefiriendo skeletons. — [Phoenix Studio](https://phoenix.studio/blog/web-design-trends-worth-following-2026); [MotionKit](https://motionkit.io/blog/web-animation-trends-2026); [Crocoblock](https://crocoblock.com/blog/wordpress-website-animation/)
- Contadores (0→100 %): no encontré ninguna fuente que los califique de cliché ni que los recomiende. — (sin fuente; ver Gaps)

### Inferences
Coreografía propuesta "poner la mesa" (≈1,2-1,8 s en total, orientativo):
1. Mantel crema vacío + logo "gastrogoan" escribiéndose; el **punto verde** cae al final como "última pieza" (puede servir de única señal de carga real si las imágenes aún no están).
2. Los objetos se colocan **uno a uno en orden lógico de servicio** (retrato → libro → cabeza → cuchillo → tablet → bandeja), cayendo pocos px con su sombra apareciendo justo antes de "tocar" la mesa (la sombra anticipa el contacto: sensación física sin tilt ni glow). Variante Palmer: stagger aleatorio en vez de ordenado.
3. Teléfono y sobre al final, más discretos.
4. Iconos de fondo y estela de aceitunas se activan **después** (y solo si tienen función, p. ej. indicar que la mesa es interactiva) — evitar "iconos flotando sin propósito" (prohibido).
- Precargar las 6 imágenes (WebP/AVIF recortadas) y no bloquear con un contador artificial; mostrar la coreografía solo en la primera visita de la sesión (sessionStorage) y saltarla con prefers-reduced-motion.

### Gaps
- Sin duraciones/easings documentados de las webs premiadas (páginas no accesibles).
- No encontré referencias premiadas verificadas que usen literalmente la metáfora "poner la mesa".

## 4. Transiciones al hacer clic: del objeto a su sección (FLIP/elemento compartido, View Transitions, zoom, cortina, panel)

### Takeaway
El patrón dominante y documentado es **FLIP con GSAP Flip** (el objeto clicado "viaja" y crece hasta la cabecera de su sección mientras el resto se aparta); la alternativa nativa es la **View Transitions API**, cuyo modo same-document es Baseline desde el 14 oct 2025 (Firefox 144), mientras que el modo entre documentos aún no lo es.

### Cited Findings
- Palmer/Codrops: la transición a la ficha de producto usa GSAP Flip: se registra el estado del elemento, se mueve a la vista de detalle y Flip anima la diferencia. — [Codrops – Palmer](https://tympanus.net/codrops/2025/09/01/recreating-palmers-draggable-product-grid-with-gsap/); [GSAP – Flip docs](https://gsap.com/docs/v3/Plugins/Flip/)
- "Push Animation on Grid Items" (Codrops, 5 jun 2024): los elementos alrededor "salen volando" mientras el clicado se expande a pantalla completa (CSS Grid + Flip). — [Codrops – Push Animation](https://tympanus.net/codrops/2024/06/05/push-animation-on-grid-items/)
- "Building an Infinite GSAP Scroll Gallery with Parallax and Flip Transitions" (Codrops, 30 jul 2026): Flip.from y Flip.fit para llevar una foto de miniatura a vista completa. — [Codrops – Infinite scroll gallery + Flip](https://tympanus.net/codrops/2026/07/30/building-an-infinite-gsap-scroll-gallery-with-parallax-and-flip-transitions/)
- Otras bases: "Grid View Switch Animation" (2023, inspirado en un rediseño de Gentle Monster), "Scroll-Based Layout Animations" (2023), "Ideas for Grid to Slideshow Switch Animations" (2023), repo codrops/GridLayoutAnimation, demo oficial GSAP "Expanding Grid Item Animation". — [Codrops 2023 grid switch](https://tympanus.net/codrops/2023/04/12/grid-view-switch-animation/); [Codrops scroll layout](https://tympanus.net/codrops/2023/07/20/scroll-based-layout-animations/); [Codrops grid→slideshow](https://tympanus.net/codrops/2023/05/04/ideas-for-grid-to-slideshow-switch-animations/); [GitHub codrops/GridLayoutAnimation](https://github.com/codrops/GridLayoutAnimation); [CodePen GSAP expanding grid](https://codepen.io/GreenSock/pen/LYZYPpE)
- View Transitions: misma `view-transition-name` en la miniatura y en el elemento destino para que el navegador lo transforme; nombres duplicados hacen que se salte la transición compartida; same-document Baseline desde 14 oct 2025; cross-document aún no Baseline; "scoped view transitions" en Chrome 140+. — [GitHub coroboros (resumen)](https://github.com/coroboros/research/blob/main/articles/award-winning-websites-2025-2030/award-winning-websites-2025-2030.md); [WICG view-transitions](https://github.com/WICG/view-transitions); [Rebecca Deprey – View Transitions](https://rebeccamdeprey.com/blog/view-transition-api); [cssawwwards – guía 2026](https://cssawwwards.com/blog/view-transitions-api-guide-2026)
- No encontré una web premiada concreta verificada que use View Transitions para este patrón (Lando Norris SOTY 2025 aparece en la misma investigación, pero sin confirmar la técnica). — [GitHub coroboros](https://github.com/coroboros/research/blob/main/articles/award-winning-websites-2025-2030/award-winning-websites-2025-2030.md)

### Inferences
- Para GastroGoan (web estática en Cloudflare, probablemente multipágina): **View Transitions** con `view-transition-name` por objeto (`vt-libro`, `vt-cuchillo`…) da el efecto "el objeto se convierte en la cabecera de la sección" casi sin JS; en navegadores sin soporte, la navegación funciona igual (mejora progresiva). Si las secciones son overlays en la misma página, **GSAP Flip** es más controlable (Palmer).
- Variante "push" (Codrops 2024): al clicar el cuchillo, los otros objetos se deslizan fuera de la mesa (hacia los bordes, como si se apartaran platos) mientras el cuchillo crece — encaja con la metáfora de mesa y no usa efectos prohibidos.
- Volver atrás debe invertir la animación (el objeto regresa a su sitio en la mesa); es lo que hace sentir "espacio físico".
- Cortinas/paneles de color: si se usan, solo crema/tinta/oliva planos, sin brillos.

### Gaps
- Sin duraciones/easings documentados en fuentes accesibles.
- Sin ejemplo premiado verificado "zoom dentro del objeto".

## 5. ¿Cómo manejan estas webs el móvil (sin hover)?

### Takeaway
La práctica estándar documentada es envolver los efectos de hover en `@media (hover: hover)` y diseñar para táctil desde el principio (no detectar "móvil"); no encontré documentación verificada de cómo las webs premiadas citadas resuelven su versión móvil.

### Cited Findings
- `@media (hover: hover) { … }` elimina estados de hover "pegados" en táctil; MDN indica que muchos móviles emulan hover con una pulsación larga. — [MDN – hover](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/%40media/hover); [Stefan Judis](https://www.stefanjudis.com/blog/the-hover-media-query-can-help-to-remove-hover-styles-on-touch); [Smashing – Hover and Pointer Media Queries](https://smashingmagazine.com/2022/03/guide-hover-pointer-media-queries)
- Dispositivos híbridos pueden reportar valores engañosos (portátil táctil que reporta `pointer: fine`); existe `any-hover` con sus propias salvedades; Judis recomienda no detectar táctil y diseñar para todos los inputs (whatinput.js si hace falta). — [CSS-Tricks](https://css-tricks.com/?p=320427); [Stefan Judis](https://www.stefanjudis.com/blog/the-hover-media-query-can-help-to-remove-hover-styles-on-touch)
- Un layout que solo se entiende con cursor personalizado se rompe en táctil. — [Phoenix Studio](https://phoenix.studio/blog/web-design-trends-worth-following-2026)
- Patrón "primer toque = vista previa, segundo = abrir": no encontré fuentes que lo documenten. — (sin fuente)

### Inferences
- Móvil para GastroGoan: mesa en **composición vertical** (2 columnas × 3 filas o mesa más alta que ancha), objetos más grandes, y la **etiqueta (Plex Mono) siempre visible** bajo cada objeto en vez de aparecer al hover.
- Sustituir hover por: (a) un "respiro" de sombra al tocar (`:active`) y apertura directa con la transición; o (b) la foto "en uso" en la propia sección, no en la portada.
- La estela de aceitunas y el arrastre: desactivar en táctil (el dedo tapa el efecto y compite con el scroll); como mucho, una aceituna que aparece donde se toca.
- La coreografía de entrada se mantiene, más corta.
- Respetar `prefers-reduced-motion`: objetos ya colocados, transiciones por fundido.

### Gaps
- No pude abrir las versiones móviles ni fichas "mobile" de Awwwards de Palmer, Amici, Restaurant GEM., Oryzo o Brandon Yasin para describir su solución concreta.
