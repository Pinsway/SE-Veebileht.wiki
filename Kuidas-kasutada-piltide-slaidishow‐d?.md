# Slideshow lisamine
Lisa ome lehele script:
```
<script src="javascript/slideshow.js"></script>
```

Loo oma lehele järgneva struktuuriga elemendid:
```
<div id="slider-container-INDEX" class="slider-container">
	<img src="pilt1.jpg" alt="Image 1" class="slider-image active">
	<img src="pilt2.png" alt="Image 2" class="slider-image">
	<img src="pilt3.webp" alt="Image 3" class="slider-image">
	...
</div>
<div class="button-container">
	<button onclick="prevSlide(INDEX)">⬅</button>
	<button onclick="nextSlide(INDEX)">➡</button>
</div>
```

- Pilt, mida esimesena näidatakse, omab oma klassi nimes sõne `active`
- `INDEX` peab olema unikaalne number või sõna sellele slaidishow-le, selle abil saab samal lehel mitu show-d olla
- Pilte võib olla niipalju kui soovid