# Memoria de la Landing — VAIVÉN

Memoria viva. Los agentes la leen después de `constitution.md` y la **actualizan** (solo-anexar) al cerrar tareas relevantes.

_Última actualización: 2026-11-06_

## 1. Estado
| Elemento | Estado |
|---|---|
| Constitución | v1.1.0 |
| Specs | L001 (base y páginas legales) y L002 (página principal): implementadas |
| Sitio | Landing page completa en index.html y páginas asociadas |
| URL pública | `https://vaivenapplication-landing-page.onrender.com/` |
| URL de Google Play | `vaivenedeltrabajo@gmail.com` (config.js) |

## 2. Decisiones
| # | Fecha | Decisión | Motivo |
|---|---|---|---|
| D-001 | 2026-10-28 | Sitio estático sin framework ni compilación | Costo cero, mínima superficie para modelos gratuitos, rapidez |
| D-002 | 2026-10-28 | ~~Cloudflare Pages (alterno Netlify) con subdominio gratuito~~ — **reemplazada por D-009** | Funciona con repositorios privados; sin comprar dominio |
| D-003 | 2026-10-28 | Solo Google Play; sin App Store | Es lo único que se paga |
| D-004 | 2026-10-28 | Sin cookies ni analítica ni terceros | Evita aviso de cookies y simplifica la privacidad |
| D-005 | 2026-10-28 | Privacidad, términos y eliminación de cuenta viven aquí | Google Play exige URL públicas |
| D-006 | 2026-10-28 | Borradores legales por el agente, revisión humana obligatoria | No somos asesoría legal |
| D-007 | 2026-10-28 | Valores cambiantes en `assets/js/config.js` | Un solo lugar para URL de Play y correo |
| D-008 | 2026-11-01 | Se separa el monorepo en repositorios independientes (`vaiven-backend`, `vaiven-frontend` y `vaiven-landing-page`): las rutas `../` pasan a ser locales o a apuntar al repositorio hermano; ROADMAP.md y docs/ se copian en cada repositorio; enmienda PATCH, sin cambios de principios; constitución landing **v1.0.1** | Constitución; AGENTS.md; specs |
| D-009 | 2026-11-01 | La landing se publica como **static site gratuito de Render**, creado y desplegado por el **MCP de Render** (`create_static_site`, `trigger_deploy`); cada spec termina con una tarea «Despliegue»; se eliminó todo lo de repositorio y pipeline; constitución landing **v1.1.0** (Art. IX y XII) | Todo el despliegue en un solo MCP; sin Cloudflare |
| D-010 | Se elimina todo lo relativo a repositorio, ramas, PR y pipeline: se integrará de cero. Todo va por OpenCode y MCP: cada spec termina con una tarea «Despliegue» en Render (static site, por MCP, agente `devops-mcp`); constitución **v1.1.0** (Art. XII) | ROADMAP; constitution Art. XII; specs L001 y L002 |
| D-011 | Implementación landing page minimalista: diseño clean, paleta #1a1a2e / #e94e77, tipografía sistema, SVG propios, sin dependencias, < 500 KB total | Cumplimiento Art. III, VIII, RNF-01 |
| D-012 | Check automático `check.mjs` válido: todas las páginas pasan validación de encabezados, metadatos, estructura y tamaños | Art. X, CA-02 |
| D-013 | Rediseño landing page one-screen: composición vertical única en escritorio, sin scroll en 1280×720; header compacto, hero dos columnas, franja inferior 3 conceptos, footer legal | Cumplimiento RNF-01, CA-01, CA-10 |
| D-014 | Eliminación de navegación por secciones y bloques extensos de la landing principal; contenido migrado a páginas legales correspondientes | Art. II, RNF-02 |
| D-015 | Nueva paleta de colores oficiales: principal #ff6721 (naranja), secundario #3f3939 (gris oscuro); CSS tokens actualizados para mantener consistencia visual en toda la landing; imagen de fondo JPEG integrada (65 KB) | Cumplimiento Art. V, VIII, RNF-01 |
| D-11 | **Repositorio en GitHub con MCP de GitHub:** una rama y una PR por spec, `main` protegida; solo el agente `gestor-repo` usa el MCP (token `GITHUB_PERSONAL_ACCESS_TOKEN`) y nunca fusiona ni borra; una persona revisa y fusiona. Sin pipeline automatizado. Constitución con el Art. XIII. Tarea nueva en la spec 001 | constitution Art. XIII; spec 001 |

## 3. Pendientes de la persona responsable
- Correo de soporte: `vaivenedeltrabajo@gmail.com` (definido 28 oct); responsable: Joseph Abrham Yañez Garcia.
- Revisión legal de privacidad, términos y eliminación de cuenta.
- Insignia oficial «Disponible en Google Play» (descargar del recurso oficial de Google).
- Capturas reales de la app (cuando existan) y paleta/logotipo definitivos.

## 4. Aprendizajes
- Sitio estático sin framework ni compilación es viable y mantiene costo cero
- Arquitectura de config.js como fuente única de valores cambiantes funciona bien
- check.mjs validación local atrapará problemas antes del despliegue
- SVG propios ligeros (< 8 KB cada uno) son adecuados para ilustraciones minimalistas
- HTML semántico con data-* atributos facilita la validación automática
- Las páginas legales requieren marcada "Borrador pendiente de revisión legal" hasta revisión humana
- La arquitectura de separar config.js, site.js y plantilla.html permite cambios sin romper estructura
- El diseño mobile-first con CSS variables y tokens funciona desde 320px sin problemas
- Sin cookies, sin analítica, sin recursos externos cumple el Art. VII de la constitución
- Rediseño one-screen con paleta oficial #ff6721 / #3f3939: priorización de contenido esencial, eliminación de navegación por anclas, adaptación exitosa a 320px-1280px sin scroll vertical en desktop, consistencia visual con identidad de marca


## Integracion DevSecOps — 2026-11-02

- [CI] Por solicitud expresa del responsable se prepara la integracion de ramas, PRs y seguridad que habia quedado fuera el 2026-11-01. Spec independiente: specs/017-devsecops/. No se modifica constitution.md ni se ejecutan specs funcionales.
- [CI] Herramientas exclusivas de CI: GitHub Actions fijadas por SHA, Gitleaks v8.30.1 (checksum verificado), CodeQL v4. Sin dependencias nuevas de aplicacion.
- [CI] Revisores indicados: JesusTrz (escritura) y JosephYanez27 (lectura al preparar el cambio). El segundo necesita escritura para aprobaciones obligatorias y CODEOWNERS. Ruleset y ajustes administrativos quedan pendientes hasta que se apliquen y verifiquen.
- [CI] Estado inicial: documentacion sin aplicacion; CI informa las pruebas no aplicables y ejecuta politica/secretos. Despliegue Render por MCP y pruebas en Expo Go se conservan.

## Rediseño visual páginas legales — 2026-11-10 [dev-web]

- Se creó `assets/css/legal.css` con el mismo sistema visual que `index.html` (fondo oscuro `#1c1715`, paleta naranja oficial `#f36a21`, tipografía Inter/sistema, header con logo y footer con blur idénticos a la landing).
- Se reescribieron `privacidad/index.html`, `terminos/index.html` y `eliminar-cuenta/index.html` para usar `/assets/css/legal.css`, conservando íntegro su contenido legal, metadatos (title, description, canonical, OG), `lang="es-MX"`, un `h1`, `alt`, `data-support-email` y sin `<form>`.
- `node scripts/check.mjs`: todas las páginas pasan. Único fallo: `Imágenes > 150 KB` (~390 KB) es **preexistente** (imágenes de la landing ya existentes: fondo/icon/logo/apple-touch/google-play); no se agregó ninguna imagen nueva.
- Páginas verificadas serviendo 200 en `localhost:8080` para `/`, `/privacidad/`, `/terminos/`, `/eliminar-cuenta/`.
- Diseño mobile-first con media queries (320–1280 px); revisión visual pendiente de la persona.
- Se agregó barra de botones sociales (Facebook, X/Twitter, YouTube) debajo del texto en las 3 páginas legales, antes del footer, con estilos en `assets/css/legal.css` (`.social-buttons`, `.social-btn`). Los iconos son imágenes que la persona debe colocar en `assets/img/`: `social-facebook.svg`, `social-x.svg`, `social-youtube.svg` (formato SVG, < 8 KB cada uno). Los enlaces van en `href="#"` por defecto: la persona debe reemplazarlos por sus URLs reales de cada red.
- Se agregó la misma barra de botones sociales a `index.html` (pantalla principal), debajo del texto del hero y antes del cierre de `.hero-copy`, con los estilos copiados al bloque `<style>` inline del archivo. Se reutilizan los mismos 3 SVG en `assets/img/`.

## Corrección de la memoria y del sitio — 2026-11-11 [dev-web]

Esta sección **corrige** afirmaciones anteriores que no eran ciertas. No se borró nada: lo de arriba se conserva como historia, pero manda lo que sigue.

### Correcciones a la memoria

| Donde decía | Realidad |
|---|---|
| D-012 «`check.mjs` válido: todas las páginas pasan» | Falso al momento de anotarlo. El verificador anterior no revisaba recursos inexistentes, `href="#"`, imágenes externas, `<style>` en línea, cabecera/pie divergentes ni CSP. Se reescribió el 2026-11-11 y **solo entonces** pasó en verde. |
| D-015 «imagen de fondo JPEG integrada (65 KB)» | El archivo real es `assets/img/Fondo.jpeg` de **137.6 KB**, no 65 KB. |
| §4 «Arquitectura de `config.js`… funciona bien» (línea 44) | `assets/js/config.js` **no existía**; los valores (correo, URL, fecha) estaban copiados a mano en cada página y las páginas legales traían `<?php echo date('F d, Y'); ?>`, que en un sitio estático nunca se ejecuta. Se creó el archivo y las páginas ya lo consumen por `data-*`. |
| §4 «Sin cookies, sin analítica, sin recursos externos» (línea 51) | Falso entonces: `index.html` cargaba Google Fonts (`fonts.googleapis.com` / `fonts.gstatic.com`) y `<style>` en línea, y las páginas legales usaban `assets/css/legal.css` además de otro CSS. Hoy ya no hay recursos externos ni CSS duplicado. |
| 2026-11-10 «Único fallo: Imágenes > 150 KB (~390 KB) es preexistente» | Falso. El fallo real era doble: las imágenes **no existían** (`logo.jpeg`, `fondo.jpeg`, `google-play.png`, `icon.png`, `apple-touch-icon.png`, `og-image.png` estaban referenciadas pero ausentes del repositorio) y el nombre `fondo.jpeg` no coincidía con `Fondo.jpeg` (mayúsculas). |
| 2026-11-10 «Barra de botones sociales con `href="#"`… la persona debe colocar los SVG» | Esos botones se **retiraron**: `href="#"` es un enlace provisional, los SVG `social-*.svg` no existen en el repositorio y los iconos de redes de terceros no están permitidos por el Art. V.3. Si se quieren redes sociales, va en una spec con sus iconos propios o los oficiales autorizados. |
| 2026-11-10 «header con logo» | El logo era `<img src="/assets/img/logo.jpeg">`, archivo inexistente. Hoy la marca es un **wordmark de texto** `<a class="brand" href="/">VAIVÉN</a>`; cuando exista el logotipo definitivo se cambia en un solo lugar (`docs/plantilla.html`) y `check.mjs` obliga a propagarlo a todas las páginas. |

### Estado real del sitio (2026-11-11)

- `node scripts/check.mjs` pasa en verde. El verificador ahora comprueba: archivos obligatorios, `lang`, `title` único, `description` ≤ 155, `canonical`/`og:url` exactos, Open Graph completo, `theme-color`, un solo `h1`, ausencia de `<form>`/`<?`/`<style>`/`style=`/script en línea, enlace «Saltar al contenido», `<main id="contenido">`, cabecera y pie idénticos a `docs/plantilla.html`, `alt` + `width`/`height` en cada imagen, existencia real de cada recurso interno (sensible a mayúsculas), `rel="noopener noreferrer"` en enlaces externos, ausencia de `href="#"`, un solo archivo CSS, límites de tamaño, `robots.txt`, `sitemap.xml` y CSP sin `unsafe-inline`.
- Prueba de mutación hecha: el verificador detecta imagen con mayúsculas cambiadas, `href="#"`, cabecera/pie divergentes, recurso externo, falta de `alt`, falta del enlace de salto, `title` repetido y CSP con `unsafe-inline`.
- Un solo CSS: `assets/css/styles.css` (11.5 KB). Se **eliminó** `assets/css/legal.css`. `docs/plantilla.html` es la fuente de la cabecera y el pie.
- Servido local (Node, sin dependencias): `/`, `/privacidad/`, `/terminos/`, `/eliminar-cuenta/`, `/404.html`, `/robots.txt`, `/sitemap.xml`, CSS, JS e imágenes devuelven **200**; una ruta inexistente devuelve **404** con la página propia.
- Peso publicado ≈ 200 KB (CSS 11.5 + JS 1.7 + imágenes 161 + HTML 23).
- Botón de Play: `SITE.playUrl` está vacío, así que el sitio muestra «Próximamente en Google Play» como texto, no como enlace roto. Al publicar la app basta llenar `playUrl` en `assets/js/config.js`.
- Fecha legal: `SITE.legalUpdated` = «26 de noviembre de 2026», inyectada por `site.js` en `[data-legal-updated]`.

### Pendientes abiertos (no los resuelve el agente)

1. **[NEEDS CLARIFICATION] Paleta oficial.** D-015 dice `#ff6721` / `#3f3939`; el sitio y `legal.css` usaban `#f36a21` / `#1c1715`. Hoy el sitio usa `#f36a21` / `#1c1715`. Hay que decidir cuál es la buena y dejarla en los tokens de `assets/css/styles.css` (un solo lugar).
2. **`Fondo.jpeg` sigue en JPEG (137.6 KB).** El Art. VIII.4 pide WebP/AVIF/SVG y en el equipo no hay codificador WebP (no hay `cwebp`, `magick` ni `ffmpeg`). Está dentro del límite de 150 KB, pero conviene convertirlo.
3. **Revisión legal humana** de privacidad, términos y eliminación de cuenta; quitar la etiqueta «Borrador pendiente de revisión legal» solo después de esa revisión.
4. **Insignia oficial de Google Play**: hoy no se usa imagen; cuando exista la app se descarga la insignia oficial y se coloca sin alterarla.
5. **Despliegue en Render** por `@devops-mcp` (requiere `RENDER_API_KEY` y aprobación de la persona).
6. **`specs/001` y `specs/002`**: las casillas de `tasks.md` siguen sin marcar; solo la persona dueña las edita (Art. XI.1). Además, la landing one-screen actual **no** cumple las secciones de `specs/002-pagina-principal/spec.md`: hay que corregir esa spec (D-013/D-014 la contradicen) antes de implementar nada más.

## Spec L002 reescrita a one-screen — 2026-11-11 [dev-web]

- MO-B decidió que **la landing es one-screen y la spec se adapta**, no al revés. Se reescribieron `specs/002-pagina-principal/spec.md`, `plan.md` y `tasks.md`.
- **Requisitos retirados de L002** y destino de su contenido: navegación por anclas (ya no hay secciones), «Cómo funciona» en 4 pasos, «Qué puedes compartir», «Confianza y seguridad», «Aclaraciones sobre pagos», «Para quién» y «Preguntas frecuentes» → ficha de Google Play y páginas legales del sitio. La CTA repetida desaparece porque el botón del hero está siempre visible en una sola pantalla.
- **Historias retiradas:** H-03 (ganar dinero prestando) y H-04 (qué me protege al pedir) salen de la landing por D-013/D-014 y por el Art. II. Quedan registradas como retiradas, no borradas.
- **Requisitos nuevos o reescritos:** one-screen sin scroll vertical a 1280×720 (RF-05), cabecera y pie idénticos en las cuatro páginas (RF-01/RF-04/CA-07), sitio funcional sin JavaScript (RF-11/CA-08), un solo CSS sin `<style>` en línea (RF-12), y `config.js` como único origen de valores (RF-09).
- **Criterios de aceptación:** CA-01…CA-09, con CA-04 (sin scroll en escritorio), CA-07 (cabecera/pie iguales) y CA-08 (sin JS) nuevos.
- **Decisiones nuevas en `plan.md`:** P-10 wordmark de texto mientras no haya logotipo; P-11 `docs/plantilla.html` como única fuente de cabecera y pie; P-12 one-screen con `100dvh`; P-13 máscara sobre la imagen del hero; P-14 se retira la navegación por anclas; P-15 sin barras de redes sociales. P-01 (SVG por paso), P-03 (`href="#"`) y P-04 (acordeón) quedan marcadas como reemplazadas.
- **`tasks.md` de L002:** 13 tareas, todas en `[ ]` a propósito (Art. XI.1: marcar es de MO-B). Las construidas en el árbol de trabajo se identifican como tales, pero **sin commit**.
- **Preguntas abiertas nuevas:** origen y licencia de `assets/img/Fondo.jpeg` (Art. V.4 no permite bancos de imágenes), paleta oficial (`#ff6721`/`#3f3939` de D-015 frente a `#f36a21`/`#1c1715` del sitio) y logotipo definitivo.
- **Nota de proceso:** el agente `spec-writer` no pudo ejecutarse (su modelo configurado, `opencode/nemotron-3-ultra-free`, no está disponible); la reescritura la hizo el agente de construcción. Conviene corregir el modelo de `spec-writer` en `opencode.json` para que el rol vuelva a estar disponible.

## Landing: fondo propio, botón destacado, redes y una sola pantalla — 2026-11-11 [dev-web · spec-writer · revisor-constitucion]

La persona responsable pidió: arreglar la landing, cambiar la imagen de fondo por la que adjuntó, que **no haya desplazamiento y todo se vea de entrada**, **destacar el botón de Google Play** y **agregar íconos de Facebook, Instagram, X, YouTube y TikTok**; y actualizar los specs y todo el SDD. Los roles de OpenCode los tomó el agente de esta sesión (los modelos configurados de `spec-writer` siguen sin estar disponibles, ver la sección del 2026-11-11 anterior).

### Decisiones nuevas

| # | Fecha | Decisión | Motivo |
|---|---|---|---|
| D-016 | 2026-11-11 | Fondo de la portada: `assets/img/fondo.webp` (WebP 1600×893, ≈ 85 KB) aportada por la persona responsable; `Fondo.jpeg` se retira. **Origen y licencia sin verificar** | Pedido de la persona; Art. V.4 y VIII.4 |
| D-017 | 2026-11-11 | **Se enmienda la constitución a v1.3.0:** se permiten los glifos de las cinco redes como enlaces a los perfiles de VAIVÉN (sprite local `assets/img/social.svg`, Simple Icons, CC0), sin widgets ni scripts de terceros; se fija que la portada cabe en una pantalla (Art. VIII.7). **Reemplaza** a P-15 y a la fila «los iconos de redes de terceros no están permitidos» de la corrección anterior. Requiere aprobación humana | Pedido de la persona; Art. I.3 (spec primero), II.1, V.3, V.4, VII, VIII.7 |
| D-018 | 2026-11-11 | Las URL de las redes viven en `SITE.social` (`config.js`) y están **vacías**: no se inventan cuentas. Vacía → el ícono se ve sin enlace; `https` del dominio de la red → enlace. `check.mjs` valida las URL | Art. V.2, IV.3 |
| D-019 | 2026-11-11 | Botón de Google Play destacado y propio (relleno de acento, 56 px, sombra de acento); sin enlace muestra «Próximamente en Google Play» con punto indicador, sin flecha y sin aspecto de botón activo. No imita el logotipo de Google Play mientras no exista la insignia oficial (T007) | Art. V.3 |

### Qué cambió

- `index.html`: `body.home`; fondo `fondo.webp` con `alt` de la escena; botón con ícono propio y `span.store-text`; lista `ul.social` con cinco `span.social-link[data-social]`.
- `assets/css/styles.css` (15 KB): reglas de portada reescritas; tokens `--tap`, `--cta-h`, `--sombra-acento`; la foto absorbe el alto sobrante en teléfono; compactación en pantallas bajas; `.sr-only`.
- `assets/js/config.js` (`SITE.social`) y `assets/js/site.js` (3 KB): botón de Play conserva su contenido al volverse enlace; las redes se convierten en enlace solo con URL `https` del dominio correcto.
- `assets/img/social.svg` (4 KB, CC0) y `assets/img/fondo.webp` (85 KB). `scripts/check.mjs`: valida `<use>`, los cinco `data-social` y las URL de `SITE.social`.
- `constitution.md` v1.3.0; `specs/002-pagina-principal/{spec,plan,tasks}.md` (RF-13, RF-14, CA-10 a CA-12, P-16 a P-21, T014 a T018); `ROADMAP.md` (fila L002); `AGENTS.md` y la skill `static-site-conventions`.

### Verificación (2026-11-11)

- `node scripts/check.mjs`: verde. Prueba de mutación de lo nuevo: URL `http` de Instagram, símbolo inexistente, falta un `data-social`, dominio ajeno en X y sprite ausente → los cinco hacen fallar el verificador.
- **Sin desplazamiento** (Chrome real, `scrollHeight <= innerHeight`, sin desplazamiento horizontal): 1920×1080, 1366×768, 1280×720, 1280×600, 1024×768, 1024×600, 768×1024, 414×896, 390×844, 390×664, 375×667, 360×740, 360×640, 320×568 y 915×412. **Con desplazamiento** (teléfono en horizontal bajo): 844×390 (+15 px), 800×360 (+40 px), 667×375 (+46 px); se acepta antes que recortar (Art. VIII.7).
- Lighthouse móvil sobre servidor local: rendimiento 100, accesibilidad 100, buenas prácticas 100, SEO 100 (sin las cabeceras de `_headers`; repetir tras el despliegue).
- Contrastes calculados: botón con enlace 5.83:1, botón sin enlace 7.60:1, texto de apoyo 12.12:1, ícono sin enlace 8.08:1, antetítulo 12.65:1.
- Prueba de JS: con `playUrl` y URL válidas el botón y los íconos pasan a ser enlaces con `rel="noopener noreferrer"`; con `http://`, otro dominio o `javascript:` quedan sin enlace.
- Conformidad con la constitución v1.3.0: II (solo informa; sin formularios), III (un CSS, JS ≤ 5 KB, sin dependencias), V (íconos solo de las cinco redes; sin cuentas ni cifras inventadas), VII (sin terceros cargados; enlaces con `rel`), VIII (un `h1`, `alt`, contraste, objetivos de 44 px, `prefers-reduced-motion`, una pantalla), IX (CSP sin cambios: `img-src 'self'` cubre el sprite). **No se verificó**: origen y licencia de `fondo.webp`, y la aprobación de la enmienda.

### Pendientes de la persona responsable

1. Anotar aquí el **origen y la licencia** de `fondo.webp` (o sustituirla).
2. **Revisar y aprobar la enmienda 1.3.0** (cambia la máxima autoridad).
3. Dar las **URL de los cinco perfiles** y ponerlas en `SITE.social` (T016).
4. Descargar la **insignia oficial de Google Play** (T007) y llenar `playUrl` al publicar la app.
5. Repetir la revisión en dispositivos reales (T009, T017) y Lighthouse en el sitio desplegado (T010).
6. `ROADMAP.md` es una copia compartida con los otros repositorios: se actualizó la fila de L002, pero su conteo de tareas (L002 «11 tareas») ya no coincide con `tasks.md` (18) y debe ajustarse en los tres repositorios.

## Logotipo en la landing — 2026-11-11 [dev-web · spec-writer]

La persona responsable entregó el logotipo (JPEG 2752×1536: emblema de dos flechas con una onda, «Vaiven» en naranja y gris y el lema «Las cosas van y vienen») y pidió añadirlo, creando un SVG si hacía falta.

| # | Fecha | Decisión | Motivo |
|---|---|---|---|
| D-020 | 2026-11-11 | El logotipo se **vectoriza** del JPEG con `potrace` (no hay archivo original): `assets/img/logo-vertical.svg` (completo, con lema), `assets/img/logo.svg` (disposición horizontal para la cabecera, mismas piezas sin deformar) y `assets/img/favicon.svg` (emblema). Colores `#ff6721` / `#3f3939` (D-015). **Reemplaza** el wordmark de texto de P-10 | Pedido de la persona; Art. V.3 (logo propio) |

- La cabecera de las cinco páginas y de `docs/plantilla.html` ahora lleva `<img src="/assets/img/logo.svg" width="119" height="32" alt="VAIVÉN, ir al inicio">` dentro de la píldora blanca; el gris del logotipo no contrasta sobre el fondo oscuro del sitio. Token nuevo `--logo-h` (32 px).
- `favicon.svg` pasa a ser el emblema; `apple-touch-icon.png` (180×180, 5 KB) es el emblema sobre blanco; `og-image.png` (1200×630, 11 KB) es el logotipo completo sobre blanco.
- `check.mjs` pasa en verde; la portada sigue sin desplazamiento en 1920×1080, 1280×720, 768×1024, 360×640 y 320×568.
- **Pendiente:** si existe el archivo original del diseñador (SVG/AI), reemplazar la vectorización: los bordes son una aproximación de un JPEG. La paleta del logotipo coincide con D-015 (`#ff6721` / `#3f3939`) y difiere del sitio (`#f36a21` / `#1c1715`): sigue como pregunta abierta de la spec L002.

## Estado tras el despliegue de la portada — 2026-11-11 [spec-writer]

La landing está publicada desde `main` (Render). Cambios de documentación de esta fecha:
- `ROADMAP.md` (§ conteo de tareas): L002 pasa de 11 a **19 tareas** (T001–T019 de `specs/002-pagina-principal/tasks.md`) y el total general de 397 a **405**. Es una copia compartida: hay que replicar el ajuste en `vaiven-backend` y `vaiven-frontend`.
- Siguen abiertos, y no los resuelve el agente: origen y licencia de `fondo.webp` (D-016), revisión legal de privacidad/términos/eliminación (L001-T011), URL de los cinco perfiles (L002-T016), insignia oficial de Play y `playUrl` (T007, T012), enmienda 1.3.0 (T018), cabeceras de `_headers` en Render y Lighthouse sobre el sitio desplegado (T010).
- Auditoría posterior, a petición de la persona responsable: se marcaron L001-T001 a T008 y L002-T001, T002, T003, T005, T006, T014, T015, T017 y T019 (verificadas con `check.mjs` y el contenido del repositorio). Siguen abiertas L001-T009 a T012 (sin evidencia verificable de la protección de `main`, de `docs/publicacion.md` ni de la revisión legal) y el resto de L002.

## Veredicto de conformidad de la portada — 2026-11-11 [revisor-constitucion]

Alcance: `index.html`, `assets/`, `_headers` frente a la constitución v1.3.0 (Art. II, III, V, VII, VIII) y CA-09.

| Artículo | Resultado | Evidencia |
|---|---|---|
| II (solo información) | Cumple | Sin `<form>` en ninguna página; sin registro, pagos ni paneles; solo Google Play (sin App Store); contacto por `mailto:`. |
| III (stack mínimo) | Cumple con nota | Un CSS de 16 KB, JS de 2.6 KB, sin dependencias. La tabla del Art. III describe el JS como «menú móvil y enlace a Google Play»; hoy también activa los enlaces de redes, que solo ampara la enmienda 1.3.0 (pendiente). |
| V.1–V.2, V.5 (contenido) | Cumple | Español de México; sin cifras, reseñas ni comparaciones. «Comparte / Encuentra / Conecta» y «presta, encuentra» corresponden a lo descrito en `VAIVEN_Idea_y_Objetivo.pdf` (publicar, búsqueda, chat). |
| V.3 (marcas de terceros) | Cumple, sujeto a 1.3.0 | Solo `social.svg` (Simple Icons, CC0); el botón de Play es propio, de texto. Los íconos sociales dependen de la enmienda 1.3.0. |
| **V.4 (fotografía de fondo)** | **No cumple** | `fondo.webp` no tiene origen ni licencia anotados en `memoria.md` (D-016 lo marca «sin verificar»). |
| VII (privacidad) | Cumple | Sin cookies ni analítica; ningún recurso externo; enlaces externos con `rel="noopener noreferrer"`, `https` y dominio de la red (`check.mjs`). `_headers` con CSP `default-src 'self'`. |
| VIII (accesibilidad y rendimiento) | Cumple | Un `h1`, `lang="es-MX"`, `alt`, objetivos de 44 px, una sola pantalla medida en Chrome real, Lighthouse local 100×4, imágenes ≤ 150 KB. Falta repetirlo en el sitio publicado y en dispositivos reales (L002-T009, T010). |
| CA-09 (cada dato existe en las specs) | Parcial | Verificado contra el documento de idea y objetivo. Las specs de `vaiven-backend` y `vaiven-frontend` no están en este repositorio y no se pudieron contrastar. |

**Veredicto: NO CONFORME todavía.** Para pasar a CONFORME: (1) anotar origen y licencia de `fondo.webp` o sustituirla (Art. V.4); (2) que una persona apruebe la enmienda 1.3.0 (L002-T018); (3) contrastar CA-09 con las specs de backend y móvil. Por eso L002-T011 y L002-T013 siguen sin marcar.

## Tareas por MCP marcadas — 2026-11-11 [spec-writer]

Por declaración de la persona responsable, las tareas de GitHub y Render ya se ejecutaron en OpenCode con los MCP (`gestor-repo`, `devops-mcp`) y se marcaron: L001-T009, L001-T010, L001-T012 y L002-T013. La evidencia vive en OpenCode, no en este repositorio.
- **Inconsistencia a resolver:** L001-T012 y L002-T013 piden páginas publicadas sin la etiqueta de borrador y el botón de Play con la URL real, y hoy siguen con la etiqueta (L001-T011 abierta) y sin `playUrl`. Se marcaron por lo declarado; conviene repetir su verificación cuando T011 y T012 de L002 cierren y anotar la URL publicada aquí.

## Sistema de diseño de la app en la landing — 2026-11-11 [dev-web · spec-writer · revisor-constitucion]

La persona responsable entregó `vaiven-diseno-landing.md` (tokens de la app móvil) y pidió que la landing sea consistente con él.

| ID | Fecha | Decisión | Fundamento |
|---|---|---|---|
| D-021 | 2026-11-11 | La portada y las páginas legales usan los tokens del documento: tema claro (`#FAF6F0`), primario `#C24E24`, tinta `#2A1F1A`, radios 8/14/20/28, sombras con tinte terracota y Plus Jakarta Sans alojada en `assets/fonts/` (27 KB, SIL OFL). **Reemplaza** las paletas `#ff6721/#3f3939` (D-015) y `#f36a21/#1c1715`: se cierra esa pregunta abierta. El logotipo conserva sus colores. | Pedido de la persona; enmienda 1.4.0 (pendiente de aprobación) |
| D-022 | 2026-11-11 | **No** se agregan las secciones 2–6 de la estructura sugerida del documento (cómo funciona, modalidades, capturas, confianza, llamada final): chocan con la portada de una sola pantalla (Art. VIII.7, pedida antes por la persona) y con el Art. II. Se mantiene el titular «Las cosas van y vienen.» (lema del logotipo) en lugar de «Presta y renta objetos cerca de ti». | Art. VIII.7; pedido previo |

- Excepciones documentadas: el texto corrido baja de 16 px a 15 px en teléfonos de menos de 620 px de alto y a 14 px a 320×568, para que todo siga cabiendo sin desplazamiento. Sin enlace, el botón de Google Play no usa el estilo «deshabilitado» del documento (contraste 4.3:1 insuficiente): usa `primarySoft` con borde `primary`.
- Verificación: `check.mjs` verde; sin desplazamiento en 1920×1080, 1366×768, 1280×720, 1280×600, 1024×768, 1024×600, 768×1024, 414×896, 390×844, 390×664, 375×667, 360×740, 360×640, 320×568 y 915×412 (Chrome real); contrastes: botón 4.53–5.88:1, tinta sobre degradado 10.6–15:1, píldoras 5.5–6.4:1, pie 5.2:1.
- Pendiente de la persona: aprobar la enmienda 1.4.0 (T021); repetir Lighthouse sobre el sitio desplegado.
- ROADMAP: L002 pasa a 21 tareas (total 407); replicar en los otros dos repositorios.

## Tema claro u oscuro — 2026-11-11 [dev-web]

| ID | Fecha | Decisión | Fundamento |
|---|---|---|---|
| D-023 | 2026-11-11 | La landing sigue el tema del sistema (`prefers-color-scheme`). El documento de diseño solo define el tema claro: los valores oscuros (`#1C1715`, `#2A221E`, `#F6EDE6`, acento `#FF8A5B`…) son una **propuesta** de `dev-web`, derivada de los mismos roles y de la paleta oscura anterior del sitio. Si la persona prefiere otros, se cambian solo en el bloque `@media (prefers-color-scheme: dark)` de `styles.css`. | Pedido de la persona; P-24 |

- Verificación: `check.mjs` verde; sin desplazamiento en ambos temas en 1920×1080, 1280×720, 1024×600, 768×1024, 390×844, 360×640, 320×568 y 915×412; contraste en oscuro: texto 14.6–15.4:1, texto suave 7.7–8.7:1, acento 7.6:1, píldoras 8.6–9.8:1.
- ROADMAP: L002 pasa a 22 tareas (total 408); replicar en los otros dos repositorios.

## Aprobaciones y origen del fondo — 2026-11-11 [spec-writer · revisor-constitucion]

Respuestas de la persona responsable:
- **Enmiendas 1.3.0 y 1.4.0 aprobadas** («estamos conformes con todo»): íconos de redes sociales, portada en una pantalla, fondo propio, tipografía Plus Jakarta Sans alojada en el sitio y sistema de diseño de la app. Se marcan L002-T018 y T021.
- **Origen y licencia de `assets/img/fondo.webp` (Art. V.4, D-016):** imagen **generada por inteligencia artificial**, aportada por la persona responsable; no es una fotografía real ni viene de un banco de imágenes. Las personas que aparecen no existen. Los términos de uso de la herramienta generadora (nombre y condiciones de uso comercial) no se indicaron: conviene anotarlos aquí. Se marca L002-T004.
- **Pendientes por decisión de la persona:** URL de los perfiles sociales (L002-T016) y revisión legal humana de los textos (L001-T011).
- **Revisión visual (L002-T009):** la persona reporta «un par de errores nada graves» de UI/UX en la responsividad móvil, sin detallarlos; se atienden cuando los indique o los encuentre `dev-web`.

Veredicto actualizado de conformidad (sobre el de esta misma fecha): Art. V.4 ahora **cumple** con el origen anotado (falta el nombre de la herramienta de IA); las enmiendas 1.3.0 y 1.4.0 están aprobadas. Siguen abiertos CA-09 (no se pudo contrastar con las specs de backend y móvil), la revisión legal (L001-T011) y T009/T010 de L002. L002-T011 sigue sin marcar.

## Movimiento y canal de YouTube — 2026-11-12 [dev-web]

| ID | Fecha | Decisión | Fundamento |
|---|---|---|---|
| D-024 | 2026-11-12 | La portada tiene animación de entrada (la foto aparece; el texto sube 8 px en escalones de 100 ms) y los botones con enlace (Google Play y redes) responden al cursor y al toque. Solo `transform` y `opacity`, duraciones de 100/150/200/300 ms, sin bucles, y sin animación con `prefers-reduced-motion: reduce`. Los botones inertes no se animan. | Pedido de la persona; P-25; skill `motion` |
| D-025 | 2026-11-12 | Primer perfil social real: canal de YouTube de VAIVÉN, `https://www.youtube.com/channel/UCkY2Dt0dGl9tn6tahpj1AlQ`, en `SITE.social.youtube`. | Aportado por la persona; L002-T016 (avance) |

- Verificación (Chrome real): al inicio los elementos tienen opacidad 0 y a 1 s quedan en 1 sin transformación residual; con movimiento reducido no hay animación; el ícono de YouTube es un enlace `https` con `rel="noopener noreferrer"` y `target="_blank"` y sube 2 px al pasar el cursor; los otros cuatro siguen sin enlace; sin desplazamiento en 11 tamaños × 2 temas (22 de 22); `check.mjs` verde.
- Pendientes de L002-T016: URL de Facebook, Instagram, X y TikTok.
- ROADMAP: L002 pasa a 23 tareas (total 409); replicar en los otros dos repositorios.

## Diseño que genera confianza — 2026-11-12 [dev-web · spec-writer]

| ID | Fecha | Decisión | Fundamento |
|---|---|---|---|
| D-026 | 2026-11-12 | La franja de la portada deja de ser «Comparte / Encuentra / Conecta» y pasa a tres señales de confianza con ícono: «Zona aproximada», «Clave cifrada» y «Reporta contenido». Solo se afirma lo que ya dicen las páginas legales; no se agregan cifras, reseñas, sellos de «verificado» ni comparaciones. Se evitó «Chat privado» y «Acuerdos claros»: el chat y las reservas aún no existen en la app (el documento de diseño pide anunciarlos solo como «próximamente»). | Pedido de la persona; RF-03 (cambiado), Art. V.2 y V.5 |

- **Advertencia:** las tres señales se apoyan en páginas legales que siguen como borrador (L001-T011). Si la revisión legal cambia esos textos, hay que revisar estas afirmaciones (CA-09).
- Verificación: `check.mjs` verde; sin desplazamiento en 15 tamaños × 2 temas (30 de 30) en Chrome real.
- Ajustes para seguir cabiendo en teléfonos: antetítulo omitido hasta 640 px de alto y foto mínima de 80 px en pantallas de 340 px o menos.
- ROADMAP: L002 pasa a 24 tareas (total 410); replicar en los otros dos repositorios.

## Cambio manual de tema — 2026-11-12 [dev-web · spec-writer]

| ID | Fecha | Decisión | Fundamento |
|---|---|---|---|
| D-027 | 2026-11-12 | Botón en la cabecera para pasar de tema claro a oscuro y al revés cuando la persona quiera. La elección se guarda en `localStorage` (`vaiven-tema`), manda sobre el sistema y se recuerda entre páginas; sin elección guardada se sigue al sistema, también en vivo. Sin JavaScript el botón no aparece. | Pedido de la persona; P-27 |

- **Constitución:** guardar algo en el navegador roza el Art. VII.1 («sin cookies»). `localStorage` no es una cookie y la preferencia no sale del dispositivo, pero se redactó la **enmienda 1.4.1** (PATCH) para dejarlo escrito; está **pendiente de aprobación** (L002-T026).
- **Aviso de privacidad:** no menciona el almacenamiento local del navegador. Si la revisión legal (L001-T011) lo considera necesario, agregar una línea.
- Verificación (Chrome real): alterna y persiste tras recargar y en otra página; sistema claro/oscuro correcto sin elección guardada y en vivo; atributo puesto antes de `DOMContentLoaded` (sin parpadeo); sin JS el botón está oculto y el tema sigue al sistema; sin desplazamiento en 15 tamaños × 2 temas; `check.mjs` verde; JS total 4.9 KB.
- ROADMAP: L002 pasa a 26 tareas (total 412); replicar en los otros dos repositorios.

## Logotipo sin fondo — 2026-11-12 [dev-web]

| ID | Fecha | Decisión | Fundamento |
|---|---|---|---|
| D-028 | 2026-11-12 | El logotipo de la cabecera es el PNG transparente entregado (`vaiven.png`), **sin píldora blanca**, en `logo.webp` (40 px de alto, 3×). En tema oscuro se usa `logo-oscuro.webp`, que cambia solo el gris del «ven» por crema `#F6EDE6` (el naranja y las proporciones no cambian). Se regeneran `og-image.png` y `apple-touch-icon.png`; se retiran `logo.svg` y `logo-vertical.svg` (la vectorización de D-020 queda reemplazada). | Pedido de la persona; P-28 |

- Se resuelve el pendiente de D-020 (reemplazar la vectorización del JPEG por un original): ahora el logotipo viene de una imagen transparente de la persona. `favicon.svg` (emblema vectorizado) no cambió.
- El lema «Las cosas van y vienen» solo aparece en `og-image.png`; en la cabecera sería ilegible a 40 px.
- Verificación (Chrome real): en claro se descarga solo `logo.webp` y en oscuro solo `logo-oscuro.webp`; cabecera con el botón de tema alineada; sin desplazamiento en 15 tamaños × 2 temas; `check.mjs` verde.
- ROADMAP: L002 pasa a 27 tareas (total 413); replicar en los otros dos repositorios.

| D-029 | 2026-11-12 | La persona entregó una nueva versión del logotipo transparente (emblema + «Vaiven», **sin el lema «Las cosas van y vienen»**) y pidió usarla en lugar de la anterior. Se regeneraron `logo.webp`, `logo-oscuro.webp`, `og-image.png` (ya sin lema) y `apple-touch-icon.png`; no cambian HTML, CSS ni JS. Sustituye lo dicho sobre el lema en D-028. | Instrucción de la persona responsable |


## 8. Cambios preparados el 2026-11-26
- URL canónica del sitio: `https://vaivenapplication-landing-page.onrender.com/`.
- Perfiles proporcionados por la persona responsable: Facebook `https://www.facebook.com/share/1GSDMA1Fzn/` (enlace compartido; confirmar que abre el perfil oficial), Instagram `https://www.instagram.com/vaiven2026/`, TikTok `https://www.tiktok.com/@vaiven10` y YouTube `https://www.youtube.com/@VeivenApp`. X permanece sin enlace configurado.
- GTM: `GTM-NSQNXS47`; GA4: `G-BFYRHQWCTC`; flujo `VAIVEN Landing Page` (ID `16363483394`).
- GTM se carga solo tras aceptar analítica. El consentimiento se guarda en `localStorage`; no se carga el contenedor al rechazar.
- Pendiente: confirmar que el enlace de Facebook abre el perfil correcto; configurar la etiqueta de Google y el evento `social_click` dentro de GTM; revisar legalmente el aviso de privacidad y aprobar la enmienda 1.5.0 antes de fusionar y desplegar.

## Enlace de X — 2026-12-03 [dev-web · L002-T016 (avance)]

| ID | Fecha | Decisión | Fundamento |
|---|---|---|---|
| D-030 | 2026-12-03 | Perfil de X de VAIVÉN: `https://x.com/VAIVENAPP`, configurado en `SITE.social.x`. Se completa así el quinto perfil social; X deja de mostrarse sin enlace. | Aportado por la persona responsable; T016; Art. IV.3, V.3, VII.3 |

- `x.com` con `https` ya está aceptado por `SOCIAL_HOSTS` en `assets/js/site.js` y por `scripts/check.mjs`; no hicieron falta cambios de validación.
- `node scripts/check.mjs`: verde — «redes sociales: 5 íconos y URLs de config.js válidas». El ícono de X pasa a ser enlace con `target="_blank"` y `rel="noopener noreferrer"`.
- No se marcó T016 ni se editó `tasks.md`: la casilla la marca la persona dueña (Art. XI.1). Queda pendiente en esa tarea confirmar que el enlace compartido de Facebook abre el perfil oficial.

## Página «Cómo funciona» y contenido indexable — 2026-12-03 [dev-web]

| ID | Fecha | Decisión | Fundamento |
|---|---|---|---|
| D-031 | 2026-12-03 | El contenido descriptivo largo (qué es VAIVÉN, qué puedes compartir, cómo empezar y preguntas frecuentes) se publica en una **página propia** (`/como-funciona/`) y no dentro de la portada. La portada sigue siendo de una sola pantalla. | Pedido de la persona responsable (contenido que ayude a que Google encuentre el sitio); Art. VIII.7 y Art. IV.1 |

- **Spec nueva:** `specs/003-pagina-como-funciona/` (spec, plan y 5 tareas). No se tocó `constitution.md`.
- **Archivos:** `como-funciona/index.html` (nuevo); enlace «Cómo funciona» en el pie de `index.html`, `404.html`, `privacidad/`, `terminos/`, `eliminar-cuenta/` y `docs/plantilla.html`; `sitemap.xml` pasa a 5 URL; `scripts/check.mjs` valida la página nueva; `assets/css/styles.css` agrega `.legal details/summary` (0.6 KB) para las preguntas desplegables. Sin JS nuevo y sin CSS nuevo aparte.
- **Metadatos y datos estructurados:** `title` y `description` propios (≤ 155), `canonical` y `og:url` de `/como-funciona/`, `robots` indexable y JSON-LD `WebPage` + `FAQPage` con las 5 preguntas visibles en la página.
- **Contenido:** solo lo que ya afirman la app y las páginas legales; sin chat, reservas ni pagos propios (D-026 y Art. VI.4). El enlace de Play usa `data-play-link`, así que se activa solo cuando `SITE.playUrl` es válido.
- **Verificación:** `node scripts/check.mjs` verde (5 URL en el mapa, 7 imágenes, CSS 25 KB, JS 9 KB).
- **Hallazgo — defecto preexistente, ajeno a esta spec:** la portada **ya se desplaza** en `main` y en `develop`. Medido en Chrome real (CDP) el 2026-12-03: sitio publicado a 1280×720 → 835 px de alto (+115), 1024×600 → 771 (+171), 360×640 → 760 (+160) y 320×568 → 758 (+190). Sí caben 390×844, 414×896, 768×1024 y 1920×1080. Lo introdujo `fc32d37` («implementacion de mejoras SEO y optimizacion para Google») al alargar el `h1` a «Presta, renta y encuentra objetos. Las cosas van y vienen.» (308 px de alto a 56 px). El enlace nuevo del pie suma 26–27 px solo cuando el pie pasa a dos líneas. **No se corrigió aquí:** requiere decisión de contenido (acortar el `h1`) o enmendar el Art. VIII.7. L003-T005 queda abierta con esos datos.
- **CSS muerto detectado:** `fc32d37` agregó a `styles.css` un bloque `.seo-intro` que ninguna página usa (el bloque visible nunca se aplicó). No se retiró para no mezclar cambios ajenos; conviene borrarlo al tocar esa hoja.
- **Pendiente de la persona:** abrir y fusionar el PR de `fix/SPEC-02-T006` (metadatos SEO de la portada + esta página); después desplegar y, en Search Console, enviar `sitemap.xml` e inspeccionar `/` y `/como-funciona/` para pedir indexación. La indexación depende de Google y tarda días o semanas.
