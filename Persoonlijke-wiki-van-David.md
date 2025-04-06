# Week 3
## Oriënteren en Begrijpen
Dit is een deel conceptontwikkeling, maar ook ideegeneratie die wij op het begin hebben gedaan. Bij de ideegeneratie heb ik pen en papier erbij gepakt en alle mogelijke ideeën van iedereen opgeschreven. Waarom? Zodat we punten konden wegstrepen en sommige dingen nog specifieker konden maken. Zie screenshot:
<img width="600" alt="Screenshot 2025-04-06 at 21 16 37" src="https://github.com/user-attachments/assets/96bce6ff-ad0c-4487-9e96-cc6c2127be4f" />

Zo gaf een lijst van alle ideeën en impulsen mij een fijn overzicht van wat wij allemaal konden realiseren en wat wel of niet bij ons als groep past. Toen wij uiteindelijk de keuze hadden gemaakt tot het matchen van gebruikers aan kleine artiesten. 
Zo heb ik daarna weer pen en papier erbij gepakt om hoe wij dit dan voor ons zagen, conceptontwikkeling. Dit was niet alleen een lijst met ideeën, maar ook met punten waar wij rekening mee moeten houden, de doelgroep en hun belangen. Zie onderstaand screenshot:

<img width="600" alt="Screenshot 2025-04-06 at 21 24 53" src="https://github.com/user-attachments/assets/696698cb-3665-424e-b5db-25b263bcedf2" />

Ik denk dat we zo tot een creatief concept zijn gekomen, doordat we juist kleine dingen hebben meegenomen die op papier stonden. Maar ook stonden er dingen tussen zoals "API Spotify gebruiken". Doordat we al onderzoek hadden gedaan, was het ook makkelijker om een completer concept te bedenken. Zo waren het niet alleen ideeën die uit ons hoofd kwamen, maar ook daadwerkelijk al technische ideeën. 

## Verbeelden en Visualiseren
Ik heb de LoFi schetsen gemaakt o.b.v. ons concept (zie onderstaand screenshot). Hierin heb ik gekeken naar al bestaande wireframes voor de inlogpagina, om deze deels over te nemen en te implementeren in het ontwerp. Dit heb ik gedaan door een Figma Plugin te gebruiken en zo te kijken naar voorbeelden. Hierin heb ik ook al gekeken naar hoe interacties dan moeten plaats vinden, drag, drop of click bijvoorbeeld. Om de belangen van de gebruikers te verwerken ben ik begonnen met in 3 vragen te stellen in de eerste wireframes voor de gebruiker. Zo kunnen we op een gemakkelijke, natuurlijke manier al artiesten filteren. Op basis van die drie vragen word de matching kant van de website gemaakt. 

<img width="600" alt="Screenshot 2025-04-06 at 21 27 56" src="https://github.com/user-attachments/assets/377a774b-99bf-4d4d-a196-5dcb047b45a4" />



# Week 4
## Oriënteren en Begrijpen
Om te begrijpen welke vragen we kunnen stellen aan de gebruiker heb ik gekeken naar of er al apps waren die Spotify's API gebruikten. Zo kwam ik op de app [Moodtape](https://mohithsubbarao.medium.com/moodtape-using-spotify-api-to-create-mood-generated-playlists-6e1244c70892) en heb ik gekeken hoe zijn code werkt. Redelijk complex, aangezien hij Python gebruikt, maar misschien wel iets waar we wat mee kunnen. Daarom heb ik gekeken naar andere oplossingen en kwam tot een eigenlijk veel makkelijkere optie om de mood van de gebruiker te meten en te koppelen. Zo leek het me handig om een slider te gebruiken en dan de volgende JS code toe toepassen:

  `slider.addEventListener("input", function () {`
    `let value = slider.value;`
    `score.textContent = value;`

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
  `});`

Ook heb ik tijdens het ontwerpen van de HiFi wireframes gekeken naar hoe andere websites die "embedded playlists" van Spotify hebben verwerkt in hun code. Zoals bijvoorbeeld Club Ekko heeft gedaan, zie onderstaand screenshot als voorbeeld.

<img width="500" alt="Screenshot 2025-04-06 at 20 37 53" src="https://github.com/user-attachments/assets/ee05a726-3d18-4e73-a0ce-21ca2244059d" />

Dit blijkt dus blijkbaar erg makkelijk te zijn, aangezien Spotify een _embed_ functie in hun app heeft. Zie screenshot voor voorbeeld.
***
<img width="500" alt="Screenshot 2025-03-07 at 12 16 49" src="https://github.com/user-attachments/assets/d9c7cfdb-25fb-4cce-b447-fcf28cbf4a4c" />

***


Deze playlists kunnen we gebruiken bij de homepagina, maar ook bij pagina's van artiesten. Zo kunnen mensen rechtstreeks vanaf de website luisteren naar muziek van hun nieuw, ontdekte artiesten. Een idee dat wij later ook echt hebben gebruikt in onze website. 



## Verbeelden en Visualiseren
Ik focus me deze week op het ontwerpen van de HiFi schermen. Tijdens het ontwerpen van het startscherm hadden we eerst wat discussie over hoe de startpagina eruit zou moeten zien. Ik heb toen eerst naar andere websites gekeken en kwam tot de conclusie dat het startscherm niet meteen het scherm zou zijn waarmee je zou moeten zoeken. Als je op een kledingwebshop bent, heb je ook altijd een algemene index pagina. Dit idee heb ik aangedragen bij mijn teamgenoten en ze zijn ermee in akkoord gegaan. Zo ben ik uiteindelijk op de twee onderstaande schermen gekomen die de basis vormen tot de vormgeving van onze website. 

<img width="648" alt="Screenshot 2025-04-06 at 21 37 08" src="https://github.com/user-attachments/assets/48054db5-9edf-4e29-88a2-f0d61c7191c1" />

We hebben niet elke pagina uitgewerkt, aangezien we vonden dat de twee schermen die ik had ontworpen en de _Tinder/Matching pagina_ die Maks had ontworpen een duidelijke stijl hadden gegeven. De rest zouden we dan wel tijdens het coderen ontwerpen. 

Er waren al twee logo's gemaakt voor onze website, maar aangezien er tekst in stond en ik het te gedetailleerd/klein vond heb ik een extra logo gemaakt (die we nu ook gaan gebruiken). Het is namelijk ons plan om het logo in de navigatiebar van de website te gebruiken.
We begonnen van links naar rechts, de laatste twee logo's heb ik ontworpen.
<img width="1000" alt="Screenshot 2025-04-06 at 20 31 09" src="https://github.com/user-attachments/assets/f64c4b6d-50be-4823-bbe4-5e8620116d9d" />

## Prototype en uitwerken
In week 4/5 heb ik de startpagina gecodeerd, de hero section was redelijk snel klaar. Aangezien het van belang is dat je een primaire functie hebt, heb ik ervoor gekozen om inloggen een net wat donkere kleur te geven dan aanmelden. Ervan uitgaande dat de meeste mensen al een account hebben. Het onderstaand screenshot is niet helemaal accuraat, zo hadden wij eerst een _radial gradient_ als achtergrond. Uiteindelijk vonden wij die te druk en hebben we gekozen om een een effen achtergrond te nemen. 
De Hero section:

<img width="1000" alt="Screenshot 2025-04-06 at 21 01 27" src="https://github.com/user-attachments/assets/b834e091-9a06-4335-95c8-f9a9ec9edbb5" />

Aangezien we nog niet in Figma de rest van de startpagina hadden ontworpen, ben ik niet helemaal tevreden hoe de rest van de startpagina eruit ziet (Opmerking van mij van de laatste week). Aangezien daar redelijk veel tijd van de backend in zat om de gelikete artiesten op de homepagina te koppelen aan de opgeslagen artiesten vond ik het zonde om deze te verwijderen en de startpagina alleen de hero section te laten zijn. 
# Week 5
## Verbeelden en Conceptualiseren
Tijdens het ontwerpen van de profielpagina ging ik kijken naar welke informatie wij allemaal verzamelden bij de aanmeldpagina en hoe ik deze kon verwerken in een profielpagina. Ik ben toen begonnen met LoFi schetsen op papier om zo tot verschillende layouts te komen. Uiteindelijk heb ik gekozen voor een makkelijke layout, waarin alles in het midden is gecentreerd. Dit scheelt ook tijd tijdens het maken van het responsive maken van de website. Zo was de grid die ik heb toegevoegd voor de opgeslagen artiesten ook responsive. 

## Prototype en uitwerken. 
Bij het responsive maken van de profielpagina’s heb ik gekozen om een responsive grid te gebruiken en alle persoonsinformatie te centreren in het midden. Ook font-sizes natuurlijk allemaal met em om zo werk te voorkomen in de toekomst. 

Bij de opgeslagen artiesten pagina heeft Sabrina ervoor gezorgd dat opgeslagen artiesten op deze pagina belanden. De vormgeving hiervan is mijn taak. Net zoals bij de profielpagina kon ik de grid en styling hiervan gemakkelijk hergebruiken. Wel heb ik kleine aanpassingen toegebracht, denk aan padding, font-weight, border-radius en grootte van foto. Wat bij deze pagina anders is dan bij de profielpagina is dat het idee was dat je hier kan filteren, sorteren en zoeken. Zo gebruikte ik hiervoor List.js en om te oefenen de voorbeelden hiervan op dlo/codepen.io. De sorteer en zoekopties werkten op het begin nog niet, dus daarvoor heb ik nog verder onderzoek naar moeten doen waarom dit dan nog niet was. 

Punten waar ik mij nu (21-03-2025) op wil focussen is het nog verder responsive maken van de website, door het toevoegen van een hamburgermenu, mediaqueries toe te voegen, en list.js nog verder toe te voegen. Ik denk namelijk zelf niet dat er dingen, zoals carousels, niet echt een optie zijn voor de pagina’s waar ik de vormgeving van doe.


# Week 7:
## Prototype en uitwerken.
Ik heb, na heel wat uren, list.js toegevoegd. Ondanks dat ik namen en inputbars de correcte classes en id's gaf, werkte het niet. Ook had ik eerst de link van list.js in de head toegevoegd en in de helmet in de server.js, maar dit werkte allemaal niet. Zo heb ik ontzettend vaak de oefeningen uit DLO overgenomen, met natuurlijke de nodige aanpassingen om het bij onze website te laten werken, maar dit lukte ook niet. Vele ChatGPT pogingen later lukte het nog steeds niet. Uiteindelijk heb ik de list.js link onderaan in de body toegevoegd, JavaScript herschreven (zie code hieronder) en deed de zoek- en sorteerfunctie het eindelijk.

<img width="1000" alt="Screenshot 2025-04-06 at 17 35 02" src="https://github.com/user-attachments/assets/70491ee9-7fc3-406c-b7bf-e5b96db9e1bc" />

Ik ben wel erg blij dat dit nu is gelukt, vooral aangezien het niet zonder moeilijkheden ging. De gebruikelijke stappen nam ik, maar dat bleek niet genoeg. Dus het was een hele puzzel, veel geanalyseerd, maar dus ook blij dat dit onderdeel voorbij is. 

Ik heb ook een Hamburgermenu toegevoegd, aangezien ik heb gewerkt aan de responsiveness van de website. Ter voorbereiding van het maken had ik al wat video's bekeken die mij konden helpen bij het maken van een hamburgermenu, zodat ik er al met wat voorkennis in ging. Zo vond ik [deze video](https://youtu.be/flItyHiDm7E?si=xobbYD-zZJNUx2EG) erg fijn ter begeleiding. Ik heb voor het hamburgermenu een animatie toegevoegd, aangezien ik daar ook meer mee wil doen. Voor het tonen van het hamburgermenu heb ik ook JavaScript gebruikt, aangezien ik dat nog niet erg veel had gebruikt. Door gebruik te maken van een 'click' event kon ik i.c.m. CSS deze tonen en afsluiten. 

<img width="1000" alt="Screenshot 2025-04-06 at 19 17 44" src="https://github.com/user-attachments/assets/8cfc49d4-8a43-42a2-a448-22984743a65c" />
<img width="1000" alt="Screenshot 2025-04-06 at 19 06 23" src="https://github.com/user-attachments/assets/7108999b-08c0-451d-b4af-a4e32048beb6" />

Het hamburgermenu was 1 onderdeel van het maken van een responsive website. Zo heb ik tijdens het coderen bijna alleen maar gekozen voor relatieve waarden om grootte te bepalen. Dit betekende dat ik niet heel veel ingrijpende media queries hoefde toe te voegen, maar dit vooral kleine aanpassingen waren. Zo stond het logo op een bepaalde hoogte in pixels, ingesteld door Maks, en had ik uiteindelijk

Veel van mijn werk bestand uit correcties en verbeteringen maken van de eerdere code, maar ook de kleinere taken op me nemen, zoals het maken van de profiel- en aanmeldpagina. Dit duurde niet heel lang, aangezien de styling hiervoor grotendeels hetzelfde was. Zo kon ik op het einde nog kleine animaties toevoegen op deze pagina's, aangezien dit juist van die kleine verbeteringen zijn. Of een inset-shadow toevoegen op een button bij een hover:modus, zodat het duidelijk is dat er geklikt kan worden. Zo bestond het responsive maken van de website ook uit veel kleine aanpassingen, media queries toevoegen en kijken naar de indeling op mobiel scherm. Pagina's die langer duurde waren de profiel- en opgeslagen artiesten pagina, aangezien ik hier List.js voor gebruikte. Maar dat ging dus minder makkelijk dan gehoopt. Anders had ik mijn tijd ook nog kunnen besteden aan bijv. nog meer libraries toevoegen, zoals een 'Wachtwoord vergeten' functie. 

