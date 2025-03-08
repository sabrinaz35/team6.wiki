# Week 3
## Oriënteren en Begrijpen
Dit is een deel conceptontwikkeling, maar ook ideegeneratie die wij op het begin hebben gedaan. Bij de ideegeneratie heb ik pen en papier erbij gepakt en alle mogelijke ideeën van iedereen opgeschreven. Waarom? Zodat we punten konden wegstrepen en sommige dingen nog specifieker konden maken. Zo gaf een lijst van alle ideeën en impulsen mij een fijn overzicht van wat wij allemaal konden realiseren en wat wel of niet bij het concept past. Dit was niet alleen een lijst met ideeën, maar ook met punten waar wij rekening mee moeten houden, de doelgroep en hun belangen. Ik denk dat we zo tot een creatief concept zijn gekomen, doordat we juist kleine dingen hebben meegenomen die op papier stonden. Maar ook stonden er dingen tussen zoals "API Spotify gebruiken". Doordat we al kort onderzoek hadden gedaan, was het ook makkelijker om een completer concept te bedenken.

## Verbeelden en Visualiseren
Ik heb de LoFi schetsen gemaakt o.b.v. ons concept. Hierin heb ik gekeken naar al bestaande wireframes voor de inlogpagina, om deze deels over te nemen en te implementeren in het ontwerp. Dit heb ik gedaan door een Figma Plugin te gebruiken en zo te kijken naar voorbeelden. Hierin heb ik ook al gekeken naar hoe interacties dan moeten plaats vinden, drag, drop of click bijvoorbeeld. Om de belangen van de gebruikers te verwerken ben ik begonnen met in 3 vragen te stellen in de eerste wireframes voor de gebruiker. Zo kunnen we op een gemakkelijke, natuurlijke manier al artiesten filteren.

# Week 4
## Oriënteren en Begrijpen
Om te begrijpen welke vragen we kunnen stellen aan de gebruiker heb ik gekeken naar of er al apps waren die Spotify's API gebruikten. Zo kwam ik op de app [Moodtape](https://mohithsubbarao.medium.com/moodtape-using-spotify-api-to-create-mood-generated-playlists-6e1244c70892) en heb ik gekeken hoe zijn code werkt. Redelijk complex, aangezien hij Python gebruikt, maar misschien wel iets waar we wat mee kunnen. Daarom heb ik gekeken naar andere oplossingen en kwam tot een eigenlijk veel makkelijkere optie om de mood van de gebruiker te meten en te koppelen. Zo leek het me handig om een slider te gebruiken en dan de volgende JS code toe toepassen:
``<body>``
``<h1>Hoe gelukkig ben je vandaag? 🌈</h1>``

``<div class="moodbar-container">``
  ``<div class="emoji" id="emoji">😐</div>``
  ``<input type="range" min="0" max="100" value="50" id="moodbar">``
  ``<div class="score">Happiness Score: <span id="score">50</span>/100</div>``
``</div>``

``<script>``
  ``const slider = document.getElementById("moodbar");``
  ``const score = document.getElementById("score");``
  ``const emoji = document.getElementById("emoji");``

  ``slider.addEventListener("input", function () {``
    ``let value = slider.value;``
    ``score.textContent = value;``

    ``// Emoji positie laten bewegen``
    ``let percentage = value / 100;``
    ``emoji.style.left = `calc(${percentage * 100}% - 20px)`;``

    ``// Emoji veranderen bij score``
    ``if (value < 30) {``
      ``emoji.textContent = "☹️";``
    ``} else if (value < 70) {``
      ``emoji.textContent = "😐";``
    ``} else {``
      ``emoji.textContent = "😊";``
    ``}``
  ``});``
``</script>``
``</body>``
``</html>``

Ook heb ik tijdens het ontwerpen van de HiFi wireframes gekeken naar hoe andere websites die "embeded playlists" van Spotify hebben verwerkt in hun code. Dit blijkt dus blijkbaar erg makkelijk te zijn, aangezien Spotify een _embed_ functie in hun app heeft. zie screenshot.

***
<img width="500" alt="Screenshot 2025-03-07 at 12 16 49" src="https://github.com/user-attachments/assets/d9c7cfdb-25fb-4cce-b447-fcf28cbf4a4c" />

***


Deze playlists kunnen we gebruiken bij de homepagina, maar ook bij pagina's van artiesten. Zo kunnen mensen rechtstreeks vanaf de website luisteren naar muziek van hun nieuw, ontdekte artiesten. 

Ook heb ik naar andere websites 

## Verbeelden en Visualiseren
Ik focus me deze week op het maken van de HiFi schermen. Tijdens het ontwerpen van het startscherm hadden we eerst wat discussie over hoe de startpagina eruit zou moeten zien. Ik heb toen eerst naar andere websites gekeken en kwam tot de conclusie dat het startscherm niet meteen het scherm zou zijn waarmee je zou moeten zoeken. Als je op een kledingwebshop bent, heb je ook altijd een algemene index pagina. Dit idee heb ik aangedragen bij mijn teamgenoten en ze zijn ermee in akkoord gegaan. 

Er waren al twee logo's gemaakt voor onze website, maar aangezien er tekst in stond en ik het te gedetailleerd/klein vond heb ik een extra logo gemaakt (die we nu ook gaan gebruiken).
We begonnen met:



