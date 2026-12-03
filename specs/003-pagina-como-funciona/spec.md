# Spec L003 — Página «Cómo funciona» (contenido informativo indexable)

- **Dueño:** MO-B · **Prioridad:** P2 · **Depende de:** L001 y L002
- **Constitución:** landing v1.5.0 · **Estado:** aprobada por la persona responsable el 2026-12-03 (pidió contenido que ayude a que Google encuentre el sitio).
- **Creada el 2026-12-03.** La persona responsable propuso un bloque largo de contenido SEO dentro de `index.html`. Ese bloque rompe el Art. VIII.7 (la portada cabe en una pantalla), así que el contenido se publica en una página propia que sí puede desplazarse, como las legales.

## 1. Objetivo y por qué

Dar a Google contenido rastreable y útil con URL propia (`/como-funciona/`) para búsquedas descriptivas («compartir objetos», «rentar herramientas», «cómo funciona VAIVÉN»), sin tocar la portada de una sola pantalla ni inventar funciones.

La página **no sustituye** la indexación: lo que hace aparecer el sitio en Google es tener `main` desplegado, la propiedad verificada en Search Console, el `sitemap.xml` enviado y tiempo. Esta página solo suma contenido y enlaces internos.

## 2. Historias

| # | Prio. | Historia |
|---|---|---|
| H-01 | P1 | Como visitante que llegó desde una búsqueda, quiero entender en una página qué es VAIVÉN y cómo funciona, para decidir si descargo la app. |
| H-02 | P1 | Como visitante, quiero resolver dudas frecuentes (costo, pagos, privacidad, cuenta) sin escribir a soporte. |
| H-03 | P2 | Como buscador, quiero encontrar contenido original y enlazado desde la portada y el pie, para rastrearlo e indexarlo. |

## 3. Requisitos

| ID | Requisito |
|---|---|
| RF-01 | Página nueva en `como-funciona/index.html`, con la cabecera y el pie idénticos a `docs/plantilla.html` (Art. IV.2), un solo `h1`, `lang="es-MX"`, enlace «Saltar al contenido» y `<main id="contenido">`. Se desplaza: no aplica la regla de una pantalla (Art. VIII.7), que es solo para la portada. |
| RF-02 | Contenido: qué es VAIVÉN, qué se puede compartir, cómo se usa, preguntas frecuentes y enlace a Google Play y a las páginas legales. Todo en es-MX y solo con afirmaciones que existen en la app o en las páginas legales (Art. V.2). Sin cifras, reseñas ni promesas de seguridad. |
| RF-03 | Metadatos propios: `title` único, `description` ≤ 155, `canonical` y `og:url` = `https://vaivenapplication-landing-page.onrender.com/como-funciona/`, Open Graph completo, `theme-color` y `robots` indexable. |
| RF-04 | Datos estructurados JSON-LD `WebPage` y `FAQPage`; cada pregunta del `FAQPage` debe existir visible en la página. Sin `aggregateRating`. |
| RF-05 | Enlaces internos: el pie de **todas** las páginas y de `docs/plantilla.html` agrega «Cómo funciona»; la página enlaza a Google Play (`SITE.playUrl` por `data-play-link`) y a `/privacidad/`, `/terminos/` y `/eliminar-cuenta/`. |
| RF-06 | `sitemap.xml` incluye `/como-funciona/` y `scripts/check.mjs` la valida (metadatos, estructura, enlaces, `alt`, tamaños). |
| RF-07 | Sin recursos externos, sin `<form>`, sin `<style>` ni `style=` en línea, sin JS nuevo. Reutiliza `assets/css/styles.css` (clase `.legal`). |
| RF-08 | La portada sigue sin desplazamiento en las medidas de L002-RF-05 aun con el enlace nuevo en el pie (Art. VIII.7). |
| RNF-01 | Legible desde 320 px, contraste AA, objetivos táctiles ≥ 44 px, navegable con teclado. |

## 4. Criterios de aceptación

| ID | Dado / Cuando / Entonces |
|---|---|
| CA-01 | Dado `node scripts/check.mjs`, entonces pasa sin errores con la página nueva. |
| CA-02 | Dada la portada a 320×568, 360×640, 390×844, 768×1024 y 1280×720, entonces sigue sin desplazamiento vertical ni horizontal. |
| CA-03 | Dado el pie de cualquier página, entonces muestra «Cómo funciona» y enlaza a `/como-funciona/` (200). |
| CA-04 | Dado el `sitemap.xml` publicado, entonces incluye `/como-funciona/`. |
| CA-05 | Dado el contenido, entonces no afirma funciones que la app no tiene (chat, reservas o pagos propios) ni cifras inventadas. |

## 5. Fuera de alcance

- Mover la portada a varias secciones o agregarle el bloque SEO: lo prohíbe el Art. VIII.7.
- Añadir páginas por categoría de objeto, blog, formularios o cuentas.
- Garantizar posiciones en Google: la indexación y el posicionamiento dependen de Google (ver `SEO-SEARCH-CONSOLE.md`).
