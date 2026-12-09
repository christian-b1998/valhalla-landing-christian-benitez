# Valhalla · Landing Page

Prueba Técnica Frontend · Coder Junior

**Nombre:** Christian Camilo Benitez Gomez
**Clan:** Tesla
**Cohorte:** 8

## Enlaces

- **Repositorio:** https://github.com/christian-b1998/valhalla-landing-christian-benitez
- **Sitio publicado (GitHub Pages):** https://christian-b1998.github.io/valhalla-landing-christian-benitez/

## Descripción

Landing page de una sola página para Valhalla, una startup de Medellín que audita la calidad y la seguridad del software de pymes latinoamericanas. Está construida solo con HTML y CSS, sin JavaScript propio, y es responsive desde 320 px hasta pantallas grandes.

## Capturas

### Móvil (375 px)
![Vista móvil](assets/img/screenshots/movil-375.png)

### Escritorio (1440 px)
![Vista de escritorio](assets/img/screenshots/escritorio-1440.png)

### Validador W3C
![Validación W3C sin errores](assets/img/screenshots/validador-w3c.png)

## Decisiones técnicas

**1. Etiquetas semánticas en lugar de `<div>`.**
Usé cada etiqueta según el significado del contenido. Las preguntas frecuentes van en `<details>` y `<summary>`, porque ya traen el comportamiento de abrir y cerrar y funcionan con teclado sin JavaScript. Cada testimonio es un `<article>` con `<figure>`, `<figcaption>` y `<blockquote>`, porque es un contenido independiente con una cita y su autor. Las dos zonas de enlaces son `<nav>` con su `aria-label`, y los campos de correo tienen un `<label>` (oculto visualmente) para los lectores de pantalla.

**2. Grid para las secciones y Flexbox para los componentes pequeños.**
En "Nosotros", "Cómo funciona" y "Preguntas" uso Grid: en móvil es una columna y en escritorio pasa a dos columnas iguales, lo cual es una maquetación en dos dimensiones. Uso Flexbox donde solo hay una fila o columna de elementos: el encabezado, el formulario de correo, la lista de enlaces del pie y la fila de testimonios.

**3. Menú móvil y carrusel sin JavaScript.**
- **Menú:** un `<input type="checkbox">` oculto junto a un `<label>` que funciona como botón "Menú". Con el selector `:checked ~ .nav-list` el CSS muestra u oculta la lista de enlaces. Se puede usar con teclado y el foco se ve. La limitación es que el menú no se cierra solo al tocar un enlace, porque eso requeriría JavaScript.
- **Carrusel:** los testimonios van en un contenedor con `overflow-x: auto` y `scroll-snap-type`. Los 3 indicadores circulares son enlaces a `#testimonial-1`, `#testimonial-2` y `#testimonial-3`, y con `:target` se resalta la tarjeta seleccionada. El contenedor también se puede deslizar con el dedo o con el teclado.

## Plus realizados

### Plus A · Tailwind CSS v3 (sección "Precios")
Construí la sección de precios (`#pricing`) solo con clases de Tailwind v3, cargado por CDN con versión fija (3.4.17). Configuré los colores y la tipografía del sistema de diseño en `theme.extend` y desactivé `preflight` para que el reset de Tailwind no dañara mi CSS vanilla. La sección es responsive y tiene estados `hover:` y `focus-visible:`.

**¿Por qué Tailwind y no Bootstrap?** Por razones técnicas, porque su configuración me permitía meter los tokens del diseño y desactivar el reset, y porque no necesitaba ninguna parte de Bootstrap que dependiera de JavaScript. Y también (siendo honestos) porque a mi Team Leader le gusta más Tailwind, así que elegir Bootstrap era arriesgarme a una defensa muy incómoda. 😄

### Plus B · IA
Documenté el uso de IA en [`PROMPTS.md`](PROMPTS.md).

## Declaración de uso de IA

**Sí** usé IA, como asistente puntual:
- Para obtener en buena calidad las imágenes del diseño de referencia.
- Para apoyarme con buena parte del CSS, que es mi punto más débil.
- Para revisar el HTML y el CSS contra el enunciado y detectar errores.

Todo el uso está documentado, con los prompts, en [`PROMPTS.md`](PROMPTS.md).

## Retos encontrados y cómo los resolví

- **El CSS fue el mayor reto.** Es la parte en la que me siento menos fuerte, y ahí fue donde más me apoyé en la IA. Para no dejar código que no entendiera, revisé el resultado sección por sección, lo probé en el navegador y me aseguré de poder explicar cada regla, sobre todo las del menú, el carrusel y el estado de error del correo.
- **Conectar el HTML con el CSS.** Tuve que ponerle a cada elemento una clase en inglés que describiera su función (`hero-title`, `service-item`, `testimonial-card`, `carousel-dot`...) y comprobar que cada clase del HTML tuviera su regla en el CSS y viceversa. Hubo clases que existían en el CSS pero no se usaban en el HTML, como la de la imagen de "Nosotros", que corregí.
- **Menú y carrusel sin JavaScript.** Resolví el menú con el checkbox y el carrusel con `scroll-snap` y enlaces `:target`, como explico arriba. Además tuve que ajustar el resaltado de la tarjeta activa para que la primera se viera destacada al cargar la página.
- **Que Tailwind no rompiera el resto de la página.** Lo resolví desactivando `preflight` y usando Tailwind solo dentro de la sección de precios.
- **Errores de HTML detectados en las revisiones.** Una etiqueta `<h2>` cerrada con `</h3>`, enlaces del menú mal apuntados y textos en inglés. Los corregí contrastando todo contra el enunciado.