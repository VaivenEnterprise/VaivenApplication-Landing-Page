# Plan L003 — Página «Cómo funciona»

- **Spec:** `spec.md` · **Dueño:** MO-B · **Constitución:** v1.5.0

## 1. Archivos

```
como-funciona/index.html          (página nueva; reutiliza .legal de styles.css)
docs/plantilla.html               (pie: enlace «Cómo funciona»; aria-label del nav)
index.html · 404.html · privacidad/index.html · terminos/index.html · eliminar-cuenta/index.html
                                  (mismo pie que la plantilla)
sitemap.xml                       (agrega /como-funciona/)
scripts/check.mjs                 (agrega la página a PAGES)
memoria.md                        (solo anexar: decisión y verificación)
specs/003-pagina-como-funciona/   (esta spec, plan y tareas)
```

No se toca `assets/css/styles.css` ni `assets/js/`: la página usa la clase `.legal`, que ya existe y se desplaza. Tampoco se toca la portada más allá del pie.

## 2. Estructura de la página

1. `a.skip-link` → «Saltar al contenido».
2. `header.site-header` → igual que la plantilla.
3. `main#contenido` → `article.legal`:
   - `h1` «Cómo funciona VAIVÉN».
   - `p` de entrada.
   - Secciones `.legal section`: qué es, qué puedes compartir, cómo empezar, privacidad y enlace a Google Play.
   - `.faq` con `details`/`summary` para las preguntas frecuentes.
4. `footer.site-footer` → igual que la plantilla (con «Cómo funciona»).

## 3. Decisiones

| # | Decisión | Motivo / Art. |
|---|---|---|
| P-01 | Página aparte y no bloque en la portada | Art. VIII.7; la portada mide una pantalla y se verificó en 15 tamaños |
| P-02 | URL `/como-funciona/` con `index.html` | URL limpia, igual que las legales (Art. IV.1) |
| P-03 | Reutilizar `.legal` y `.faq` de `styles.css` | Un solo CSS (Art. III); cero CSS nuevo si alcanza |
| P-04 | El pie agrega «Cómo funciona» en las seis páginas y la plantilla | `check.mjs` exige pie idéntico; es el único lugar de navegación |
| P-05 | Texto sin chat, reservas ni pagos propios | La app aún no tiene chat ni reservas (D-026) y VAIVÉN no procesa pagos (Art. VI.4) |
| P-06 | JSON-LD `WebPage` + `FAQPage` con las mismas preguntas visibles | Evita datos estructurados que no correspondan a la página |
| P-07 | Sin cambios de JS ni de `config.js` | La página es estática; el enlace de Play usa `data-play-link` |

## 4. Verificación

- `node scripts/check.mjs` en verde.
- Servir el sitio y medir con Chrome real que la portada sigue sin desplazamiento y que `/como-funciona/` responde 200 y se desplaza.
- Revisar que el `sitemap.xml` y el pie se actualizaron en todas las páginas.
