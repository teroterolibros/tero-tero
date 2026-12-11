
---
title: "Abuelita"
---

<div class="book-carousel" id="abuelita-carousel">
  <button class="carousel-arrow prev" onclick="moveBookSlide('abuelita', -1)" aria-label="Imagen anterior">‹</button>

  <div class="book-carousel-viewport">
    <div class="book-carousel-track" id="abuelita-track">
      <img src="/libros/abuelita/mockup-1.jpg" alt="Abuelita - Mockup 1">
      <img src="/libros/abuelita/mockup-2.jpg" alt="Abuelita - Mockup 2">
      <img src="/libros/abuelita/mockup-3.jpg" alt="Abuelita - Mockup 3">
    </div>
  </div>

  <button class="carousel-arrow next" onclick="moveBookSlide('abuelita', 1)" aria-label="Imagen siguiente">›</button>
</div>

<script>
(function () {
  let currentSlide = 0;
  const track = document.getElementById('abuelita-track');
  const totalSlides = track.children.length;

  window.moveBookSlide = function (book, direction) {
    if (book !== 'abuelita') return;
    currentSlide = (currentSlide + direction + totalSlides) % totalSlides;
    track.style.transform = `translateX(-${currentSlide * 100}%)`;
  };
})();
</script>


## Sinopsis

*Abuelita*, escrito por Patricia Ryan y Anna Margrethe Kjærgaard. Esta edición llena de ternura y humor nos invita a conocer a una abuelita que vive en su casa con un jardín lleno de flores junto a su gato Nulle. Con el paso de los años, la Abuelita comienza a notar que el mundo a su alrededor parece transformarse: su ropa le queda demasiado grande, sus ojos ven menos, sus orejas parecen crecer y ya no oye tan bien como antes. Lejos de entristecerse, ella observa con una sonrisa y una mirada sabia cómo su cuerpo va cambiando tras casi cien años de historias, disfrutando de la visita de sus nietos y de contemplar cada atardecer en el jardín. Una historia luminosa y poética sobre el paso del tiempo, la vejez y la serenidad de aceptar el ciclo de la vida con alegría.

**Edad recomendada:** a partir de los 6 o 7 años (ideal para lectura compartida en familia).

## Autoría e ilustración

**Autora:** Patricia Ryan.

**Ilustradora:** Anna Margrethe Kjærgaard.

**Traductora:** Camila Bunster.

## ISBN y datos editoriales

**Número de páginas:** 30.

**ISBN:** 9789560849632.

## Dónde conseguirlo

[Comprar Abuelita en Buscalibre](https://www.buscalibre.cl/libro-abuelita/9789560849632/p/69610511)


<div class="back-to-books">
  <a href="/libros/">← volver</a>
</div>
