# Configuración SEO y Google Search Console — VAIVÉN

## Cambios incluidos
- Metadatos de título, descripción, indexación y tarjetas sociales en la página principal.
- Datos estructurados Schema.org de tipo `Organization` y `WebSite`.
- Texto descriptivo visible sobre el propósito y las funciones de VAIVÉN.
- Sitemap con fecha de actualización y robots.txt que permite el rastreo público.
- Se conservaron las rutas canonical y las páginas legales existentes.

## Verificar el sitio en Google Search Console

La información compartida en la solicitud muestra los métodos disponibles, pero no incluye el código de verificación ni el archivo HTML que Google genera para esta propiedad. Por seguridad, no se inventó un token: la verificación no quedaría completada con un valor ficticio.

### Método recomendado: archivo HTML
1. En Search Console, descarga el archivo HTML que aparece en el método «Archivo HTML».
2. Copia ese archivo **sin cambiarle el nombre ni su contenido** a la raíz pública del sitio, al mismo nivel que `index.html`.
3. Comprueba que la URL pública del archivo abra directamente en el navegador, por ejemplo:
   `https://vaivenapplication-landing-page.onrender.com/googleXXXXXXXXXXXX.html`
4. Despliega los cambios en Render.
5. Regresa a Search Console y pulsa «Verificar».
6. Conserva el archivo en el repositorio y en el sitio después de verificar.

### Alternativa: etiqueta meta
Search Console también puede mostrar una etiqueta similar a:
`<meta name="google-site-verification" content="TOKEN_REAL_DE_GOOGLE">`

Si eliges este método, copia la etiqueta exacta que te proporciona Google y colócala dentro de `<head>` en `index.html`. No uses el ejemplo anterior como token: es solo una representación del formato.

## Después de desplegar
1. Abre `https://vaivenapplication-landing-page.onrender.com/robots.txt`.
2. Abre `https://vaivenapplication-landing-page.onrender.com/sitemap.xml`.
3. En Search Console, verifica la propiedad.
4. En el apartado «Sitemaps», envía `sitemap.xml`.
5. Usa «Inspección de URLs» para revisar la página principal y solicita la indexación.
6. Revisa los informes de indexación durante los siguientes días o semanas.

## Importante sobre posicionamiento
La indexación no garantiza una posición concreta ni que Google recomiende el sitio para cualquier búsqueda. El posicionamiento depende de la utilidad y originalidad del contenido, la experiencia móvil, el rendimiento, la reputación y la competencia de las búsquedas. Evita repetir palabras clave artificialmente.

## Datos que faltan para completar la verificación
Para integrar la verificación en este repositorio hace falta el archivo HTML descargado de Search Console o la etiqueta meta completa que Google muestra en tu cuenta.
