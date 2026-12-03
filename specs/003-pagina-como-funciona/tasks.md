# Tareas L003 — Página «Cómo funciona»

- **Dueño:** MO-B · `[P]` = paralelizable · Creadas el 2026-12-03.
- La casilla la marca la persona dueña (Art. XI.1). Las tareas marcadas se verificaron en esta fecha.

- [x] **T001** Contenido y estructura de `/como-funciona/`
  - Archivos: `como-funciona/index.html`
  - Agente: `dev-web` · Depende de: L002-T001
  - Aceptación: `main#contenido` → `article.legal` con un `h1`, secciones y preguntas frecuentes con `details`; cabecera y pie iguales a la plantilla; es-MX; sin funciones inventadas.
  - Refs: RF-01, RF-02, CA-05

- [x] **T002** Metadatos y datos estructurados de la página
  - Archivos: `como-funciona/index.html`
  - Agente: `dev-web` · Depende de: T001
  - Aceptación: `title` único, `description` ≤ 155, `canonical`/`og:url` de `/como-funciona/`, Open Graph completo, `theme-color`, `robots`; JSON-LD `WebPage` y `FAQPage` con las preguntas visibles; JSON válido.
  - Refs: RF-03, RF-04

- [x] **T003** Enlace en el pie de todas las páginas
  - Archivos: `docs/plantilla.html`, `index.html`, `404.html`, `privacidad/index.html`, `terminos/index.html`, `eliminar-cuenta/index.html`
  - Agente: `dev-web` · Depende de: T001
  - Aceptación: el pie muestra «Cómo funciona» → `/como-funciona/`, con `aria-label` que describa el conjunto; idéntico en las seis páginas; `check.mjs` lo confirma.
  - Refs: RF-05, CA-03

- [x] **T004** Mapa del sitio y verificador
  - Archivos: `sitemap.xml`, `scripts/check.mjs`
  - Agente: `dev-web` · Depende de: T001
  - Aceptación: `sitemap.xml` incluye `/como-funciona/`; `check.mjs` valida la página nueva (metadatos, enlaces, estructura, `alt`, tamaños) y sigue en verde.
  - Refs: RF-06, CA-01, CA-04

- [ ] **T005** Portada sigue en una pantalla
  - Archivos: `memoria.md` (solo anexar)
  - Agente: `dev-web` · Depende de: T003
  - Aceptación: medido en Chrome real a 320×568, 360×640, 390×844, 768×1024 y 1280×720, sin desplazamiento vertical ni horizontal; resultado anotado.
  - Refs: RF-08, CA-02
  - **No se cumple y no lo causa esta spec.** Medido en Chrome real el 2026-12-03: la portada **ya se desplaza en `main`** (sitio publicado y `develop`) a 1280×720 (835 px), 1024×600 (771), 360×640 (760) y 320×568 (758). Lo introdujo `fc32d37` al alargar el `h1`. El enlace nuevo del pie suma 26–27 px cuando el pie pasa a dos líneas. Queda abierto hasta que se decida acortar el `h1` o enmendar el Art. VIII.7.

| Total | 5 tareas |
|---|---|
