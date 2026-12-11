
---
title: "El jardín de Herman"
draft: false
showDate: false
showReadingTime: false
---

<div class="book-carousel" id="jardin-carousel">
  <button class="carousel-arrow prev" onclick="moveBookSlide('jardin', -1)" aria-label="Imagen anterior">‹</button>

  <div class="book-carousel-viewport">
    <div class="book-carousel-track" id="jardin-track">
      <img src="/libros/jardin/mockup-1.jpg" alt="El jardín de Hermán - Mockup 1">
      <img src="/libros/jardin/mockup-2.jpg" alt="El jardín de Hermán - Mockup 2">
      <img src="/libros/jardin/mockup-3.jpg" alt="El jardín de Hermán - Mockup 3">
    </div>
  </div>

  <button class="carousel-arrow next" onclick="moveBookSlide('jardin', 1)" aria-label="Imagen siguiente">›</button>
</div>

<script>
(function () {
  let currentSlide = 0;
  const track = document.getElementById('jardin-track');
  const totalSlides = track.children.length;

  window.moveBookSlide = function (book, direction) {
    if (book !== 'jardin') return;
    currentSlide = (currentSlide + direction + totalSlides) % totalSlides;
    track.style.transform = `translateX(-${currentSlide * 100}%)`;
  };
})();
</script>


## Sinopsis

*El jardín de Herman*, escrito por Christine Lund Jakobsen e ilustrado por Zarah Juul. Qué mejor manera de iniciar nuestra colección infantil que con una obra proveniente de las frías pero fructíferas tierras danesas, cuna de grandes clásicos de la literatura infantil.

Esta edición llena de color y en formato tapa dura nos cuenta la historia de Herman, quien vive feliz y tranquilo en su precioso jardín, rodeado de altos muros para que nadie lo moleste. Pero cuando rechaza ayudar a unos peculiares vecinos en apuros, el mundo literalmente se rompe en pedazos. Ahora, flotando en el espacio, deberá derribar sus propias cercas y unir fuerzas con ellos para volver a juntar la Tierra.

Una entrañable historia sobre la empatía, la solidaridad y el poder de compartir.

## Autoría e ilustración

**Autora:** Christine Lund Jakobsen.

**Ilustradora:** Zarah Juul.

**Traductora:** Camila Bunster.

## ISBN y datos editoriales

**Número de páginas:** 44.

**ISBN:** 9789560849601.

## Dónde conseguirlo

[Comprar El jardín de Herman en Buscalibre](https://www.buscalibre.cl/libro-el-jardin-de-herman/9789560849601/p/69610397)

<div class="back-to-books">
  <a href="/libros/">← volver</a>
</div>
