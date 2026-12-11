
---
title: "El alcofante en la habitación"
draft: false
showDate: false
showReadingTime: false
---

<div class="book-carousel" id="alcofante-carousel">
  <button class="carousel-arrow prev" onclick="moveBookSlide('alcofante', -1)" aria-label="Imagen anterior">‹</button>

  <div class="book-carousel-viewport">
    <div class="book-carousel-track" id="alcofante-track">
      <img src="/libros/alcofante/mockup-1.jpg" alt="El alcofante en la habitación - Mockup 1">
      <img src="/libros/alcofante/mockup-2.jpg" alt="El alcofante en la habitación - Mockup 2">
      <img src="/libros/alcofante/mockup-3.jpg" alt="El alcofante en la habitación - Mockup 3">
    </div>
  </div>

  <button class="carousel-arrow next" onclick="moveBookSlide('alcofante', 1)" aria-label="Imagen siguiente">›</button>
</div>

<script>
(function () {
  let currentSlide = 0;
  const track = document.getElementById('alcofante-track');
  const totalSlides = track.children.length;

  window.moveBookSlide = function (book, direction) {
    if (book !== 'alcofante') return;
    currentSlide = (currentSlide + direction + totalSlides) % totalSlides;
    track.style.transform = `translateX(-${currentSlide * 100}%)`;
  };
})();
</script>


## Sinopsis

*El alcofante en la habitación*, escrito por Ditte Steensballe y Kirsten Gjerding. Esta edición llena de sensibilidad nos invita a conocer a Peter, un niño de diez años que vive junto a su hermanita Vera y sus padres en un departamento donde habita un invitado invisible y silencioso: un “alcofante”. Entre botellas vacías, pasos que pierden el equilibrio y el silencio de mamá, los hermanos encuentran refugio en un cohete imaginario con el que viajan a toda velocidad hacia el espacio para escapar del ruido del mundo adulto. Tras una dolorosa confrontación, la familia emprenderá un camino incierto hacia la recuperación, marcado por nuevos hábitos y una misteriosa misión espacial para llevar a su enorme compañero hasta la Luna.

**Edad recomendada:** a partir de los 7 u 8 años (ideal para lectura acompañada).

## Autoría e ilustración

**Autora:** Ditte Steensballe.

**Ilustradora:** Kirsten Gjerding.

**Traductora:** Camila Bunster.

## ISBN y datos editoriales

**Número de páginas:** 32.

**ISBN:** 9789560849625.

## Dónde conseguirlo

[Comprar El alcofante en la habitación en Buscalibre](https://www.buscalibre.cl/libro-el-alcofante-en-la-habitacion/9789560849625/p/69610510)


<div class="back-to-books">
  <a href="/libros/">← volver</a>
</div>
