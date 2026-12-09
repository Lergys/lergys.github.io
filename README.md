# comprasegura · ¿lo puedo comer?

App web para alérgicos: escaneas el **código de barras** de un producto del supermercado (Mercadona, Carrefour, Lidl, Dia… cualquiera) y te dice al momento si lo puedes comer según tus alergias, **y por qué**, trazas incluidas.

Es una app **independiente**: tiene su propia carpeta y no comparte archivos, cuentas ni base de datos con ninguna otra.

## Cómo funciona

1. **Perfil (una vez):** marcas tus alérgenos (los 14 oficiales), si toleras trazas y, si quieres, otras cosas que evitas (kiwi, melocotón…). Se guarda **solo en el móvil** (`localStorage`): no hay cuentas ni servidor propio.
2. **Escanear:** la cámara lee códigos EAN-13, EAN-8, UPC-A y UPC-E. Usa el lector nativo del navegador cuando existe (Chrome en Android) y, si no (iPhone), el lector [ZXing](https://github.com/zxing-js/library), que se descarga solo la primera vez. El código tiene que leerse igual dos veces y tener bien el dígito de control, para evitar lecturas falsas. Si la cámara no lee, se pueden escribir los números.
3. **Consulta:** busca el producto en [Open Food Facts](https://es.openfoodfacts.org), una base de datos abierta y colaborativa con muchísimos productos españoles (Hacendado, etc.). **Solo se envía el número del código de barras**, nunca las alergias.
4. **Veredicto:**
   - **Puedes comerlo** — no lleva nada de lo tuyo, ni en ingredientes ni en trazas.
   - **Con cuidado** — solo puede tener trazas, y tu perfil dice que las toleras.
   - **No lo comas** — lleva algo tuyo, o tiene trazas y tú no las toleras.
   - **No lo sabemos** — el producto no tiene ingredientes registrados (o están en un idioma que no sabe leer). Nunca se da por bueno un producto sin datos.

   Siempre dice el motivo («Lleva gluten — en los ingredientes: trigo, cebada»; «Puede tener trazas de leche — la etiqueta dice “Puede contener trazas de…”»), enseña los ingredientes con tus alérgenos resaltados y guarda un historial de lo escaneado.

## Cómo decide

Cruza dos fuentes, y basta con que una avise:

- Las **etiquetas de alérgenos y trazas** de Open Food Facts (`allergens_tags`, `traces_tags`).
- Una **búsqueda de palabras en el texto de ingredientes** (trigo, cebada, leche, nata, caseinato, almendra, gamba, sulfito, E-220…), separando la frase de «puede contener / trazas» del resto. Evita falsos positivos típicos: «sin gluten», «nuez moscada», «leche de coco/almendra/avena», «manteca de cacao», «crema de cacahuete».

El diccionario de palabras está en la lista `ALG` al principio del `<script>` de [index.html](index.html).

## Probarlo

La cámara solo funciona en `https://` o en `localhost`. Desde esta carpeta:

```
python -m http.server 8770
```

y abre <http://localhost:8770/>. Para el móvil, publícalo (p. ej. GitHub Pages) y ábrelo con `https://`. Se puede instalar como app desde el navegador (tiene manifest e iconos).

Códigos de Mercadona para probar escribiéndolos: `8480000823281` (pan de molde, gluten), `8480000140135` (tortitas de arroz, trazas de leche), `8402001016400` (chocolate negro 85 %, trazas de frutos secos y leche), `8480000038524` (guacamole).

## Aviso

Es una ayuda, no una garantía: los datos los aportan consumidores y pueden estar incompletos o ser de una receta antigua. La app lo dice en cada resultado y pide aceptar al empezar que se leerá siempre la etiqueta del envase.
