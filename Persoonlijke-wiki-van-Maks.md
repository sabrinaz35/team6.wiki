# Week 3
## Oriënteren en Begrijpen
Begi van die project was ik heel zoekende van he hoe werkt dit nu eigenlijk allemaal, want het is even wennen wat je nu allemaal extra kunt dan alleen maar html en CSS. Je kunt nu ook met API werken etc. Aangezien ik een week heb gemist door prive omstandigheden betekent het niet dat ik mijn niet kan orienteren. Ik ben de huiswerk opdrachten ingedoken om het vak beter te willen begrijpen. Ook hebben we de ideengenratie gemaakt, David heeft er pen en papier bij gepakt en we zijn toen ideeen gaan opschrijven wat ons eventueel concept of eindeproduct gaat worden. Dit gaf erf veel rust en hierdoor hadden we een goed overzicht. We hebben besproken wat voor API we willen gebruiken en welke taakverdeling iedereen opzich neemt!
## Verbeelden en Visualiseren
Ik heb de LoFi schetsen gemaakt o.b.v. ons concept. Hierin heb ik gekeken naar al bestaande wireframes voor de inlogpagina, om deze deels over te nemen en te implementeren in het ontwerp. Dit heb ik gedaan door een Figma Plugin te gebruiken en zo te kijken naar voorbeelden. Hierin heb ik ook al gekeken naar hoe interacties dan moeten plaats vinden, drag, drop of click bijvoorbeeld. Om de belangen van de gebruikers te verwerken ben ik begonnen met in 3 vragen te stellen in de eerste wireframes voor de gebruiker. Zo kunnen we op een gemakkelijke, natuurlijke manier al artiesten filteren.

# Week 4
## Oriënteren en Begrijpen
Om te begrijpen welke vragen we kunnen stellen aan de gebruiker heb ik gekeken naar of er al apps waren die Spotify's API gebruikten. Zo kwam ik op de app [Moodtape](https://mohithsubbarao.medium.com/moodtape-using-spotify-api-to-create-mood-generated-playlists-6e1244c70892) en heb ik gekeken hoe zijn code werkt. Redelijk complex, aangezien hij Python gebruikt, maar misschien wel iets waar we wat mee kunnen. Daarom heb ik gekeken naar andere oplossingen en kwam tot een eigenlijk veel makkelijkere optie om de mood van de gebruiker te meten en te koppelen. Zo leek het me handig om een slider te gebruiken en dan de volgende JS code toe toepassen:

slider.addEventListener("input", function () { let value = slider.value; score.textContent = value;

`// Emoji positie laten bewegen`
`let percentage = value / 100;`
`emoji.style.left = `calc(${percentage * 100}% - 20px)`;`

`// Emoji veranderen bij score`
`if (value < 30) {`
  `emoji.textContent = "☹️";`
`} else if (value < 70) {`
  `emoji.textContent = "😐";`
`} else {`
  `emoji.textContent = "😊";`
`}`
}); </script> </body> </html> Ook heb ik tijdens het ontwerpen van de HiFi wireframes gekeken naar hoe andere websites die "embeded playlists" van Spotify hebben verwerkt in hun code. Dit blijkt dus blijkbaar erg makkelijk te zijn, aangezien Spotify een embed functie in hun app heeft. zie screenshot.

Screenshot 2025-03-07 at 12 16 49
Deze playlists kunnen we gebruiken bij de homepagina, maar ook bij pagina's van artiesten. Zo kunnen mensen rechtstreeks vanaf de website luisteren naar muziek van hun nieuw, ontdekte artiesten.

Ook heb ik naar andere websites

## # Verbeelden en Visualiseren
Ik focus me deze week op het maken van de HiFi schermen. Tijdens het ontwerpen van het startscherm hadden we eerst wat discussie over hoe de startpagina eruit zou moeten zien. Ik heb toen eerst naar andere websites gekeken en kwam tot de conclusie dat het startscherm niet meteen het scherm zou zijn waarmee je zou moeten zoeken. Als je op een kledingwebshop bent, heb je ook altijd een algemene index pagina. Dit idee heb ik aangedragen bij mijn teamgenoten en ze zijn ermee in akkoord gegaan.

Er waren al twee logo's gemaakt voor onze website, maar aangezien er tekst in stond en ik het te gedetailleerd/klein vond heb ik een extra logo gemaakt (die we nu ook gaan gebruiken). We begonnen met: