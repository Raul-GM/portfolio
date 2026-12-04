---
name: instagram-post
description: Redacta el texto de una publicación de Instagram de Raúl García (caption con emojis, hasta 5 hashtags y alt text) a partir de una imagen y un comentario suyo, imitando su tono. Úsalo cuando pida "post de Instagram", "caption", "texto para Instagram", "hashtags" o "alt de la imagen" para una ilustración, animación, encargo o lámina de la tienda. Ejemplo - /instagram-post inbox/Totoro/totoro.png "fan art de Mi vecino Totoro, personal, lápices de colores"
---

# /instagram-post

Escribe el post de Instagram de Raúl a partir de una imagen y un comentario. Debe sonar a él, no a un community manager. **Una sola salida**, lista para copiar.

Antes de redactar, lee los tres ficheros de `references/` (están fuera de git: solo existen en la máquina del autor):
- [voice.md](references/voice.md): su tono y estructura.
- [examples.md](references/examples.md): 14 posts reales con sus alts. Son la referencia de verdad; si `voice.md` y un ejemplo discrepan, manda el ejemplo reciente.
- [hashtags.md](references/hashtags.md): reglas y lista base de hashtags.

## Reglas
- **No inventes datos.** Cliente, fechas, técnica, anécdotas o contexto solo si salen del comentario, de la imagen o de `works.js`. Si falta algo que cambia el post (¿encargo o personal?, ¿qué obra homenajea?), pregunta antes de escribir. Mejor una pregunta corta que un post con datos falsos.
- **No identifiques a personas reales por su cara.** Su nombre sale del comentario o del nombre de fichero. Personajes de ficción y franquicias: puedes proponerlos si la imagen o el fichero lo sugieren, pero márcalos para que él los confirme.
- **Clientes sin nombre**: "una clienta", "una familia", nunca el nombre.
- **Sin enlaces en el caption** (Instagram no los hace clicables). La web va en la bio: si el post lo necesita (lámina de la tienda, encargos abiertos), di "enlace en la bio".
- **Máximo 5 hashtags**, todos con `#` (límite de Instagram desde diciembre de 2025).
- Textos en español de España, primera persona, tuteo en plural ("os enseño", "contadme"). Nada de superlativos vacíos ni lenguaje de marketing.
- Nunca publiques, copies al portapapeles ni toques `works.js`: la skill solo devuelve texto.

## Flujo
1. **Recoger.** Imagen(es) (ruta o adjuntas) y comentario. Si es una obra ya publicada en la web, puedes leer su entrada en `src/views/data/works.js` para recuperar contexto, sin copiarla tal cual. Para originales pesados usa `node scripts/preview.js "<origen>" "<scratchpad>/preview"` y lee el preview (Node 22, ver `CLAUDE.md`). Mira la imagen: de ella salen el alt y los detalles visuales.
2. **Clasificar** el tipo de post (encargo, fan art, animación, proceso, causa social, resumen, lámina de la tienda…) y elegir el ejemplo más parecido de `examples.md` como guía de estructura y longitud.
3. **Redactar** el caption según `voice.md`.
4. **Hashtags** según `hashtags.md`.
5. **Alt text** según la sección siguiente.
6. **Revisar** antes de entregar: saludo al inicio, emojis por párrafo, sin datos inventados, sin enlaces, ≤ 5 hashtags con `#`, sin nombre de cliente, alt por imagen.

## Formato de salida

````
**Caption**
<texto>

**Hashtags**
#uno #dos #tres #cuatro #cinco

**Alt**
<texto>
````

El caption y los hashtags van separados por una línea en blanco, como en los posts reales. Si hay carrusel, un alt por imagen: `Alt 1:`, `Alt 2:`… Si algo del borrador necesita confirmación (personaje, franquicia, dato), añade debajo una línea breve "A confirmar:". No añadas más explicaciones ni alternativas.

## Alt text
Aprende del estilo de los ejemplos (líneas `Alt:` de `examples.md`):
- Empieza por el formato: "Ilustración digital de…", "Animación 2D de…".
- Describe lo que se ve: sujeto, pose, expresión, entorno, estilo o técnica visible (cell shading, lápices, acuarela). Si hay texto en la imagen, cítalo entre comillas.
- Cierra con una frase corta sobre lo que transmite (actitud, atmósfera).
- De 2 a 4 frases, objetivo y sin adjetivos grandilocuentes, sin "imagen de" ni hashtags. Entre 200 y 320 caracteres suele bastar.
- En animaciones, describe el movimiento (bucle, balanceo, cambio de peso).
