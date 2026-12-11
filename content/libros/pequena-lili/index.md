
---
title: "La pequeña Lilli"
draft: false
showDate: false
showReadingTime: false
---

<div class="book-carousel" id="pequena-lili-carousel">
  <button class="carousel-arrow prev" onclick="moveBookSlide('pequena-lili', -1)" aria-label="Imagen anterior">‹</button>

  <div class="book-carousel-viewport">
    <div class="book-carousel-track" id="pequena-lili-track">
      <img src="/libros/pequena-lili/mockup-1.jpg" alt="La pequeña Lilli - Mockup 1">
      <img src="/libros/pequena-lili/mockup-2.jpg" alt="La pequeña Lilli - Mockup 2">
      <img src="/libros/pequena-lili/mockup-3.jpg" alt="La pequeña Lilli - Mockup 3">
    </div>
  </div>

  <button class="carousel-arrow next" onclick="moveBookSlide('pequena-lili', 1)" aria-label="Imagen siguiente">›</button>
</div>

<script>
(function () {
  let currentSlide = 0;
  const track = document.getElementById('pequena-lili-track');
  const totalSlides = track.children.length;

  window.moveBookSlide = function (book, direction) {
    if (book !== 'pequena-lili') return;
    currentSlide = (currentSlide + direction + totalSlides) % totalSlides;
    track.style.transform = `translateX(-${currentSlide * 100}%)`;
  };
})();
</script>


## Sinopsis

*La pequeña Lilli*, escrito por la autora danesa Christine Lund Jakobsen. Esta edición llena de sensibilidad y en formato tapa dura nos invita a conocer a Lilli, una niña que intenta llamar la atención de su mamá durante todo el día: al vestirse sola, al encontrar un escarabajo o al dar un gran salto. Pero entre las prisas, los pendientes y las pantallas del teléfono, mamá no tiene tiempo para mirarla. Poco a poco, sintiéndose invisible, Lilli comienza a encogerse hasta volverse tan diminuta que cabe en la palma de una mano. Para que recupere su tamaño y su corazón vuelva a estar completo, mamá deberá detener el ritmo del mundo, apagar el teléfono y volver a conectar con ella desde el juego y la presencia real.

Una tierna y poderosa reflexión sobre el tiempo de calidad, la importancia de estar presentes y el valor de mirar con atención a quienes más queremos.

## Autoría e ilustración

**Autora:** Christine Lund Jakobsen.

**Ilustradora:** Zarah Juul.

**Traductora:** Camila Bunster.

## ISBN y datos editoriales

**Número de páginas:** 32.

**ISBN:** 9789560849618.

## Dónde conseguirlo

[Comprar La pequeña Lilli en Buscalibre](https://www.buscalibre.cl/libro-la-pequena-lilli/9789560849618/p/69610509)

<div class="back-to-books">
  <a href="/libros/">← volver</a>
</div>
