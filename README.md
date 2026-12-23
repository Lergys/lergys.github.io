# Lergys · mira qué lleva

App web para alérgicos: escaneas el **código de barras** de un producto del supermercado (Mercadona, Carrefour, Lidl, Dia… cualquiera) y te dice al momento si aparece algo a lo que eres alérgico, **y dónde**, trazas incluidas. También puedes buscarlo por su nombre o hacer una foto a la etiqueta.

Es una app **independiente**: tiene su propia carpeta y no comparte archivos, cuentas ni base de datos con ninguna otra.

## Cómo funciona

1. **Perfil (una vez):** marcas tus alérgenos (los 14 oficiales), si toleras trazas y, si quieres, otras cosas que evitas (kiwi, melocotón…). Se guarda en el móvil (`localStorage`). Si quieres, puedes **iniciar sesión** (correo y contraseña o Google) y entonces alergias, historial y foto se guardan también en tu cuenta para recuperarlos en otro móvil. Las cuentas van con Firebase (proyecto `applergys`): Authentication para el acceso y Firestore para los datos, en el documento `users/{uid}`, que según las reglas solo puede leer y escribir su dueño. Sin iniciar sesión todo sigue solo en el móvil.
2. **Escanear:** la cámara lee códigos EAN-13, EAN-8, UPC-A y UPC-E. Usa el lector nativo del navegador cuando existe (Chrome en Android) y, si no (iPhone), el lector [ZXing](https://github.com/zxing-js/library), que se descarga solo la primera vez. El código tiene que leerse igual dos veces y tener bien el dígito de control, para evitar lecturas falsas. Si la cámara en directo no lo pilla, se puede **leer el código de una foto** (prueba la foto girada en las cuatro posiciones) o escribir los números.
3. **Consulta:** busca el producto en [Open Food Facts](https://es.openfoodfacts.org), una base de datos abierta y colaborativa con muchísimos productos españoles (Hacendado, etc.). **Solo se envía el código de barras o el nombre que buscas**, nunca las alergias.
4. **Veredicto:**
   - **No encontramos tus alérgenos** (verde): no aparecen ni en ingredientes ni en trazas.
   - **Puede tener trazas** (amarillo): solo hay aviso de trazas y tu perfil dice que las toleras. Si no las toleras, sale en rojo.
   - **Lleva…** (rojo): lleva algo tuyo.
   - **No los vemos, pero compáralo** (amarillo): los datos salen de leer una foto o de una ficha que elegiste a mano.
   - **Faltan datos** (gris): no hay ingredientes ni foto legible. Nunca se da por bueno un producto sin datos.

   Siempre dice el motivo («Lleva gluten — en los ingredientes: trigo, cebada»; «Puede tener trazas de leche — la etiqueta dice “Puede contener trazas de…”»), enseña los ingredientes con tus alérgenos resaltados y guarda un historial de lo escaneado.

## Para cubrir el máximo de productos

- **Buscador por nombre y marca:** usa el índice de búsqueda de Open Food Facts y tolera erratas y tildes.
- **Código que no está:** los códigos de un mismo fabricante empiezan igual, así que la app deduce la marca y propone productos suyos. El que elijas se recuerda para ese código.
- **Ficha vacía:** propone productos parecidos que sí tienen ingredientes.
- **Ingredientes en cualquier idioma:** Open Food Facts traduce cada ingrediente a un nombre estándar (`en:wheat-flour`, `en:butter`…). La app lo usa, así que entiende productos etiquetados en francés, portugués, italiano…
- **Foto de la etiqueta:** muchos productos tienen subida la foto de los ingredientes pero nadie la ha pasado a texto. La app la lee sola con OCR ([Tesseract.js](https://github.com/naptha/tesseract.js), se descarga la primera vez), probándola girada si hace falta.
- **Tu propia foto:** si el producto no está en la base de datos o su foto no se lee, puedes hacer una foto de la lista de ingredientes. Queda guardada en el historial del móvil.

## Cómo decide

Cruza estas fuentes, y basta con que una avise:

- Las **etiquetas de alérgenos y trazas** de Open Food Facts (`allergens_tags`, `traces_tags`).
- La **lista estándar de ingredientes** de Open Food Facts (cualquier idioma).
- Una **búsqueda de palabras en el texto de ingredientes** (o en lo leído de la foto) (trigo, cebada, leche, nata, caseinato, almendra, gamba, sulfito, E-220…), separando la frase de «puede contener / trazas» del resto. Evita falsos positivos típicos: «sin gluten», «nuez moscada», «leche de coco/almendra/avena», «manteca de cacao», «crema de cacahuete», «cocoa butter», «coconut milk».

El diccionario de palabras está en la lista `ALG` al principio del `<script>` de [index.html](index.html).

## Probarlo

La cámara solo funciona en `https://` o en `localhost`. Desde esta carpeta:

```
python -m http.server 8770
```

y abre <http://localhost:8770/>. Para el móvil, publícalo (p. ej. GitHub Pages) y ábrelo con `https://`. Se puede instalar como app desde el navegador (tiene manifest e iconos).

Códigos de Mercadona para probar escribiéndolos: `8480000823281` (pan de molde, gluten), `8480000140135` (tortitas de arroz, trazas de leche), `8402001016400` (chocolate negro 85 %, trazas de frutos secos y leche), `8480000038524` (guacamole). Sin ingredientes en texto, leídos de la foto: `8480000213631` (yogur de coco, leche), `8480000180711` (atún, foto subida al revés).

## Aviso

Es una ayuda, no una garantía: los datos los aportan consumidores y pueden estar incompletos o ser de una receta antigua. La app lo dice en cada resultado y pide aceptar al empezar que se leerá siempre la etiqueta del envase.
