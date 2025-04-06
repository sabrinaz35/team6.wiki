1. Oriënteren en begrijpen	3
2. Conceptualiseren en Verbeelden.	6
3. Prototypen	10
Swiper	11
Like/Dislike Button	13
4. Evalueren	14
5. Georganiseerd & Samen ontwerpen	14
Projectplanning:	14
Vastlegging:	14
6. Professioneel ontwerpen:	15
Zelfreflectie:	15
Verantwoordelijkheid nemen:	15
Presenteren:	16
7. Vakkundig ontwerpen	16


Oriënteren en begrijpen
We zijn begonnen met wat we eigenlijk willen maken voor onze website en wat we eventueel nodig hebben, de eerste les met de groep samen hebben we wat pen en papier gepakt en gelijk wat opgeschreven om te gaan brainstormen:

We kwamen er al snel achter dat we de Spotify API willen gebruiken, en dat wij daarvoor waarschijnlijk swipers en eventueel wat listJS voor nodig zouden hebben. 
Terwijl Maja en Sabrina zich gingen storten op de API in de backhand ging ik mij focussen op het ontwerpen van de pagina, de wireframes, welke pagina's willen, wat willen we en welke functionaliteiten hebben we nodig. Ik ben hiervoor terug gegaan naar de tekentafel om het even zo te zeggen en hebben moodboard gemaakt en daarmee ook een style guide. 













David is toen bezig geweest met de lo-fi schermen van de website en dan met name hoe je deze in moet delen. Toen ben ik me gaan focussen om de homepagina met button in te richten samen met David. Daarna ben ik me gaan inlezen voor de Tuneder pagina, de pagina waar we uiteindelijk de Spotify API moeten gaan swipen (liken/ disliken). 

Het is dan ook het idee dat je door middel van de knoppen (de hartjes) kunt liken en disliken. Nu is dat super makkelijk aangezien je er een knop van maakt. Maar mij leek het leuk om het gebroken hartje uit elkaar te laten vallen als je er op klikt! Hiervoor heb ik alleen wel Javascript voor nodig. Hoe heb ik dit gedaan? Ik heb me eerst ingelezen over hoe dat kon. 


Dit is dan de code heel simpel zonder java script de button link ⇒ Radio afbeelding => Button rechts. 





uiteindelijk ben ik me gaan inlezen via DLO Voor keyframes animaties en daar werd ik niet echt wijzer van tot ik bij Animatie AAN kwam 
Daar stond een stukje javascript wat ik nodig zou kunnen hebben want dit ging over dat als je op de button klikt de animatie wordt gestart. Nu leek het mij logisch om van het gebroken hartje 2 aparte afbeeldingen te maken en die tegenover elkaar te zetten en apart van elkaar te laten bewegen. Alleen hoe dan? Ik heb toen even een Chat GPT ingeschakeld. Die kwam met het volgende: 

Dit is de CSS en Javascript wat hij mee levert.  




De translateY zodra er wordt geklikt zorgt ervoor dat hij vanuit de normale vorm in de container wat kleiner wordt gemaakt en een stukje naar achter gaat rollen. De CSS was voor mij heel duidelijk en ik kon ook nog heel makkelijk aanpassen naar mijn eigen wensen. Het stukje java script was ik denk ik niet op gekomen. 

Daarna ben ik me gaan verdiepen in de partials.ejs bijvoorbeeld de header en de footer deze heb ik ook bijna op elke pagina ge implementeert door middel van de include te 

gebruiken, dit was eigenlijk super makkelijk en werkte heel simpel. 


Swiper: Ik wilde iets meer uitdaging, ik moest zeggen dat backhand voor mij nog echt wel heel moeilijk is dus ben ik me vooral gaan focussen op de frontend en daar wilde ik een carrousel toevoegen op de tuneder pagina. Eerst heb ik me ingelezen op de website swiper. Nu was het de vraag of ik een swiper wil met afbeeldingen of met tekst. De keuze was snel gemaakt aangezien we de API genres van Spotify wilden ophalen en dat deze met tekst ga ik ervoor proberen te zorgen dat de API met tekst komt. 
( Getting Started With Swiper. (n.d.). Swiper. https://swiperjs.com/get-started )	








Nadat ik al deze stappen had gevolgd met de hulp van een klasgenootje uit een ander groepje heb ik de swiper kunnen installeren op de website. Alleen werkte het nog niet. Aangezien wij Helmet gebruiken moest ik de swiper daar aan toevoegen omdat het een externe bron voor de carrousel swiper. en NPM Install doen aangezien dat daarom niet werkte. Hier vertel ik zo meer over prototyping. 


 Conceptualiseren en Verbeelden. 

Na wat overleg van de namen en discussies vonden we de naam Tuneder  toch niet helemaal passend, We kwamen toen met het idee om het de Little Artist Machine te noemen en dit sloeg aan en iedereen ging er akkoord mee. Hierdoor konden we wat meer afwijken van het Tinder idee wat we hadden en zo kwamen er wat meer vrije ideeën voor de vormgeving naar boven. Aangezien ik met David samen de frontend deden, zijn we er veel mee bezig geweest.  We besloten uiteindelijk de hoofdpagina vorm te geven met een machine, denk hierbij aan de header en footer en het logo. Maja kwam toen met wat leuke ideetjes, ik heb toen in figma het een en ander geschetst. Waar uiteindelijk het idee kwam dat we de api in de machine wilden laten komen dacht ik, misschien is het wel vet om een soort radio-display te maken en op deze de api af te beelden. Hieronder zie je hoe het is geworden. Zie de afbeelding 
rechts.
































De hoofdpagina: Met de buttons om door te navigeren. Ook heb een een Marquee toegevoegd 


Genre kiezen: Hier heb ik de genre pagina vormgegeven zodat dit er strak uit ziet!











Populariteit swiper: Deze heb ik vormgegeven en in de video hieronder zie je hem ook goed werkend. 

[Kopie van Schermopname 2025-04-06 om 13.19.22.mov](https://drive.google.com/file/d/13MAO4BG2MO0H6xAF6e2QplaHzfDzkXLf/view?usp=drive_link) Voorbeeld hoe de swipe werkt.

Ook ben ik blij met de vormgeving van de slider op de tunederpagina: 





Ik ben over het algemeen best tevreden met het eindresultaat van de vormgeving van de website – en mijn aandeel hierboven ziet er visueel sterk uit en past goed bij de uitstraling die ik voor ogen had. Toch merkte ik tijdens het proces dat ik vrij veel tijd stak in het design gedeelte. Naarmate ik daar langer mee bezig was, begon ik me af te vragen of ik nog wel voldoende tijd zou overhouden voor het coderende gedeelte van het project. Die balans tussen vormgeving en ontwikkeling bleek lastiger dan verwacht, en ik realiseerde me dat het risico bestond dat ik in tijdnood zou komen voor het technische stuk. Achteraf gezien had ik misschien beter een duidelijke tijdsplanning kunnen maken om beide onderdelen evenwichtig aan te pakken.

 Prototypen
Voor het prototype ben ik vooral bezig met de HTML, CSS en Javascript ook de Swiper.
Eerst heb ik de Partials geconnect en verschillende EJS pagina's aangemaakt die we nodig hebben. 





Na de pagina indeling ben ik met David vooral bezig geweest om te kijken welke achtergrond we willen en welke opbouw van de header willen we en daar is het volgende stukje code uit ontstaan. Eigenlijk een super simpel stukje HTML maar ik wilde toch even zeggen dat ik gebruik heb gemaakt  van SVG afbeeldingen in de header buttons omdat dit toch een heel stuk mooier is voor het web dan png. en al helemaal omdat het gaat om hele kleine afbeeldingen (vierkant, driehoek, en rondje.) 

Daarna heb ik alle partials vormgegeven samen met David en deze gekoppeld bij de bijbehorende pagina’s.
Oke om te beginnen met de prototyping van de Little Artist Machine pagina. Waar ik denk ik het meest op heb lopen stoeien. Het begon met een hele simpele HTML code om de indeling een vorm te geven. 
Hieronder zie je een paar HTML< CSS< JavaScript waar ik trots op ben. 

Swiper
HTML: 
 
Hierboven zie je de eenvoudige HTML-code van de Swiper die ik heb toegevoegd aan de website. In eerste instantie werkte de Swiper echter helemaal niet zoals bedoeld. Na wat zoeken en proberen kwam ik er – met hulp van Maja – achter waar het probleem zat. Maja heeft de Swiper uiteindelijk gekoppeld aan de API, waardoor alles goed begon te functioneren. De oorzaak van het probleem bleek te liggen in een fout in een eerdere functie die onterecht in de code stond. Deze functie zorgde ervoor dat de rest van de Swiper-code werd uitgeschakeld, waardoor het geheel niet werkte. Dankzij Maja’s hulp konden we de fout corrigeren, en werkte de Swiper zoals ik het oorspronkelijk had bedoeld.

CSS: 




De CSS was niet het lastigste onderdeel. Ik heb verschillende classes aangemaakt om de onderdelen apart te kunnen stylen en zo overzicht en controle te houden over de vormgeving.
JavaScript: 

















Maja heeft uiteindelijk mij wel heel erg geholpen om deze swiper werkend te maken. Ik heb ook even met de docent gezeten (Sonja) Met waarom de vraag dat de swiper het niet deed, hij moest worden toegevoegd aan de Helmet en ik was vergeten NPM install/ NPM start te doen. Daarna had ik wat divjes erin staan die niet aansloegen op de javascript. Maja heeft me nu uitgelegd hoe het werkt zodat ik de code ook begrijp en dan met name de JavaScript in de JS. 
Like/Dislike Button 

HTML: 

CSS: 





CSS zorgt ervoor dat wanneer de klasse split wordt toegevoegd aan de container, de twee helften uit elkaar bewegen, het hartje kleiner wordt en een lichte transformatie ondergaat.
JavaScript:
Dus het hartje wordt in tweeën gesplitst door samen te werken met HTML, CSS en JavaScript. De HTML-code bouwt de basis door een container te maken met daarin twee afbeeldingen: een voor de linker- en een voor de rechterhelft van het hart.
JavaScript maakt het geheel interactief. De functie split Heart voegt bij een klik de split-klasse toe aan de container, waardoor de animatie begint. Na 1000 milliseconden wordt de klasse weer verwijderd, zodat de animatie opnieuw kan starten bij een volgende klik. Zonder JavaScript zou de klasse niet automatisch worden toegevoegd en zou de animatie niet plaatsvinden.
Evalueren


In de laatste week van het project hebben we gekozen voor een testplan om snel feedback te verzamelen en ons prototype te verbeteren. Tijdens de test kwamen een paar belangrijke punten naar voren. Zo vond hij het onduidelijk dat het hartje gebruikt kon worden om artiesten op te slaan, dit was pas duidelijk toen hij de pagina rustig had bekeken. Aangezien dit een kernfunctie is, zouden we het hartje visueel duidelijker kunnen maken.
Ook gaf hij aan dat het aanbod van genres te beperkt voelde, omdat je telkens moest verversen om nieuwe te zien. Een volledig overzicht zou dit probleem oplossen. Daarnaast liep hij vast op het moment dat er geen artiesten verschenen; er was geen duidelijke instructie voor wat je dan moest doen. Met een simpele melding of knop kunnen we dit beter begeleiden.
Kortom: de test liet zien dat de basis werkt, maar dat er nog winst te behalen is in duidelijkheid en gebruiksvriendelijkheid. Aangezien de tijd te kort is, is dit een mooi verbeterpunt voor in de toekomst!

Georganiseerd & Samen ontwerpen
Projectplanning:
Tijdens het project hebben we ervoor gekozen om met issues en branches te werken binnen GitHub. Elke functionaliteit werd als losse issue aangemaakt en daaruit maakte je dan een eigen branche om aan te werken. Ik moest hier zelf eerst wel echt even inkomen om die structuur aan te houden, aangezien ik vanuit GitHub desktop wel makkelijk gelijk een nieuwe branch aan kan maken. Uiteindelijk was het wel fijn, je kon werk oppakken van andere en iedereen had gelijk een overzicht van waar je mee bezig was. 

Sabrina was uiteindelijk de eindverantwoordelijke voor het merge van pull request zodat 1 iemand dit doet en het niet een rommeltje wordt. Dit ging wat mij betreft gewoon goed. 

Ook hadden we een groepsapp waarin we elkaar op de hoogte hielden en elkaar vertelden wat we moesten doen. 

Vastlegging:
Gedurende het project hebben we als team de documentatie stap voor stap bijgewerkt. In de beginfase bij mij wat minder dan bij de rest heb ik het idee gehad maar op het einde werd dit wel wekelijks bijgewerkt. Voelde voor mij ook wel fijn om dit overzicht te bewaren. 
Professioneel ontwerpen:

Zelfreflectie: 
Eerst even een zelfreflectie op hoe ik dit heb meegemaakt. We hebben gewerkt in een team van 4 wat mij betreft heel even stroef liep op het begin omdat je echt een verschil hebt gezien in backhand en front end en dan met name de eerst paar weken. Ik wist toen echt niet of ik wel voldoende kan leveren tijdens dit project ook ging er veel dingen mis met name in de server zoals mergen dit werd onhandig gedaan dit kwam ook omdat we nog niet echt een duidelijk taakverdeling hierin hadden. 

Eerst wilde ik ook backhand doen en toen werd het toch frontend, met die keuzes ben ik wel blij mee maar ik merkte op het begin dat men het nog lastig vond welke rol hij of zij nou op zich ging nemen.

Ik heb tijdens of wij hebben waarschijnlijk ook zeker gebruikgemaakt van Chat GPT of dit heel professioneel is weet ik niet maar tegenwoordig kun je daar ook niet meer omheen. 

Ik heb er wel een beeld van gekregen want soms denk je lekker makkelijk even chat te gebruiken maar dan valt het vies tegen. De code die hij je geeft is niet altijd de goede code en dat brengt soms meer problemen op dan je had gewild waardoor je opeens heel veel goede code weg moet halen, dat werkt denk ik niet altijd voor mij. Je kunt beter maar vanuit je eigen basis blijven coderen en als je er niet uit komt hulp vragen. 

Verantwoordelijkheid nemen:
Ik heb zeker verantwoordelijkheid genomen door te zeggen deze pagina’s neem ik onderhanden en ik zorg dat het afkomt. Dat doe je dan ook als teamlid.  En in deze wiki zie je bijvoorbeeld dat ik heb gekozen voor een slider omdat dit het beste idee was om toe te passen op de pagina. 





Presenteren: 
Tijdens feedbackrondes heb ik mijn werk laten zien aan de docenten en hierop feedback gekregen, deze feedback heb ik keurig verwerkt waar zo nodig was. Ik heb de volgende feedbackpunten hieronder op een rijtje gezet:

Carrousel toevoegen aan de tuned pagina om zo bezig zijn met de frontend competenties dit kwam naar boven tijdens het feedback gesprek
Ik kreeg de typ om misschien niet alles in de font ( font-family: 'Pixelify Sans', sans-serif;) Dat zou teveel afleiden misschien dus dat was wel een fijn tip van David
Niet alles gelijk van Chat GPT halen. 

Vakkundig ontwerpen


Vakkundig ontwerpen heb ik onbewust denk ik niet veel individueel aan bijgedragen, alleen dat we als team hebben afgesproken om geen ; te gebruiken.