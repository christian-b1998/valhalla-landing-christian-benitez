# PROMPTS.md · Uso de IA durante la prueba

## Declaración de uso

Sí usé IA durante la prueba, como asistente puntual y no para entregar la prueba completa. La usé en cuatro momentos:

1. Para obtener en buena calidad las imágenes del diseño de referencia.
2. Para apoyarme con el CSS, porque es mi punto más débil.
3. Para una primera revisión general del HTML y el CSS contra el enunciado.
4. Para una segunda revisión después de aplicar las correcciones.

La estructura HTML, los textos y las decisiones de diseño las tomé yo, y reviso y entiendo el código que quedó en el repositorio.

---

## Prompt 1 · Imagen de la sección "Nosotros"

**Objetivo:** obtener en buena calidad la foto de la persona programando del diseño de referencia, sin los bordes del recorte original.

**Prompt exacto:**

```text
Me puedes pasar esta imagen bien en formato jpeg sin los bordes (porque la corté de otro lado) para una página que tenemos que hacer para una prueba con esa foto
```

(Adjunté la imagen recortada del diseño.)

**Técnica aplicada:** contexto (para qué se usa la imagen), tarea concreta (limpiar los bordes) y formato de salida (JPEG).

**Qué respondió la IA:** devolvió únicamente la imagen, sin explicaciones.

**Qué conservé o cambié y por qué:** usé la imagen tal como la entregó, guardada como `assets/img/about.jpeg`, porque era justo la foto que necesitaba para la sección "Nosotros" y ya venía sin bordes.

---

## Prompt 2 · Fotos de perfil de los testimonios

**Objetivo:** obtener en buena calidad las 3 fotos de perfil de los testimonios del diseño de referencia.

**Prompt exacto:**

```text
Dame las 3 imagenes de perfil como fotos con buena calidad en formato .jpeg
```

**Técnica aplicada:** tarea concreta (extraer las 3 fotos) y formato de salida (.jpeg). No di mucho contexto.

**Qué respondió la IA:** devolvió únicamente las 3 fotos, sin explicaciones.

**Qué conservé o cambié y por qué:** usé las imágenes tal como la entregó, guardadas como `assets/img/Amelia-Ortiz.jpeg`, `assets/img/Jacobo-Restrepo.jpeg`, `assets/img/Mariana-Quintero.jpeg`, porque eran las fotos que necesitaba para la sección "Testimonios".

---

## Prompt 3 · Primera revisión general contra el enunciado

**Objetivo:** que la IA comparara mi HTML y CSS con el PDF de la prueba para detectar errores y requisitos que me faltaban.

**Prompt exacto:**

```text
Qué tiene de malo o qué falta a mi html y css según las siguientes instrucciones? (no cuentes los otros archivos, los haré en breve)
```

Adjunté las instrucciones de la prueba y mis archivos `index.html` y `styles.css`.

**Técnica aplicada:** contexto (instrucciones y archivos adjuntos), tarea concreta (qué está mal o falta).

**Qué respondió la IA:** encontró errores reales y los agrupó por prioridad:
- Una etiqueta `<h2>` cerrada con `</h3>`, que falla en el validador W3C.
- Falta de la imagen de la sección "Nosotros".
- Menú en inglés, con un enlace mal apuntado y dos enlaces faltantes.
- `action="faq"` en el formulario del boletín, que debía ser `#faq`.
- Configuración de Tailwind con solo 4 de los 8 tokens del sistema de diseño.

También señaló mejoras opcionales (skip link, `alt` de avatares, etc.).

**Qué conservé o cambié y por qué:**
- Apliqué los errores obligatorios porque incumplían el enunciado (contenido oficial, validez W3C, tokens completos).
- No apliqué las mejoras opcionales que el PDF no exige, para no hacer más de lo pedido.

---

## Prompt 4 · Segunda revisión tras las correcciones

**Objetivo:** confirmar que las correcciones quedaron bien y que no faltaba nada obligatorio.

**Prompt exacto:**

```text
Te voy a enviar de nuevo el html y css. Quiero que revises qué está mal para arreglarlo. Quiero que no revises ni más (a menos que sea necesario) ni menos de lo que pide la rúbrica que ya te envié. Si ya crees que todo está bien, avísame, sino lo arreglamos y luego continuamos. No te preocupes por las rutas porque estos son archivos copia, los originales tienen bien las rutas.
```

**Técnica aplicada:** restricciones explícitas de alcance ("ni más ni menos de lo que pide la rúbrica"), criterio de salida ("si todo está bien, avísame") y contexto de la conversación anterior.

**Qué respondió la IA:** comparó la versión nueva con la anterior, confirmó que los errores estaban corregidos y que el CSS no necesitaba cambios. Sugirió un único ajuste: acortar el placeholder del correo para que no se cortara en pantallas de 320 px.

**Qué conservé o cambié y por qué:** Apliqué el cambio de placeholder ya que no es obligatorio que diga "tucorreo@ejemplo.com" y se podía cambiar por uno más corto, "tu@correo.com", para evitar que se cortara en pantallas pequeñas. Además le pregunté si era obligatorio mostrar un mensaje de error en el correo inválido. Me respondió que la rúbrica solo exige el color `--color-error` en el campo, no un mensaje, y lo dejé así.

---

## Reflexión final

**¿En qué momento la IA te dio algo incorrecto y cómo lo detectaste?**

La primera versión de mi código, que armé con apoyo de IA, tenía errores que yo no había notado. Cuando pedí una revisión general contra el enunciado aparecieron varios: una etiqueta `<h2>` cerrada con `</h3>` (que habría fallado en el validador W3C), un enlace del menú que apuntaba a la sección equivocada, textos del menú en inglés en lugar del contenido oficial, un formulario cuyo `action` no llevaba a ninguna sección de la página y la imagen de "Nosotros" que faltaba en el HTML.

Los detecté al contrastar cada punto con el PDF de la prueba, y los corregí revisando el código directamente. Entendí que no puedo dar por correcto lo que entrega una IA, ni lo que escribo yo mismo, sin compararlo con el enunciado y probarlo en el navegador.

**Aprendizaje:** la IA sirve para acelerar y para revisar, pero hay que verificar lo que entrega y entender cada línea antes de dejarla en el repositorio.