
# 1. Oriënteren en begrijpen 👀 

Om te kijken hoe we de API kunnen gebruiken in ons project, om op basis van zelf ingestelde voorkeuren een selectie van muzikanten te krijgen, heb ik gekeken naar de Spotify API, en daarvoor een "App" aangemaakt voor ons project. Ik heb de tutorials op de Spotify Web API Guide website gevolgd, en het is mij uiteindelijk gelukt om artistdata op te vragen via de terminal.

<img width="559" alt="Screenshot 2025-03-04 at 12 31 51" src="https://github.com/user-attachments/assets/8635a65c-a438-4abd-86f6-24e26b0adf80" /> 

Dus het is mogelijk om deze data ook in onze server op te vragen en te gebruiken om naar voorkeuren te zoeken. Ik was er heel trots op dat ik dit werkend heb gekregen, omdat de Spotify API met tokens toch moeilijker op te vragen leek dan een API die je gewoon via een link kan opvragen.
Alleen stonden er bij de data die van de artiest werd opgehaald geen moods, alleen populariteit en genres (voor data die we zouden kunnen gebruiken om te filteren). Op de website van de Spotify API stond er ook geen kopje voor moods, dus we besloten deze voor nu te negeren en ons vooral op genres en populariteit te focussen.

Daarnaast heb ik me ook ingelezen in het werkend krijgen van de API in een website, en het ophalen van de token in code en niet via de terminal. Alleen liep ik hier tegen heel veel problemen aan, want de Spotify API heeft een access token nodig, die elk uur opnieuw aangevraagd moet worden. Dus het was niet zo makkelijk als gewoon een fetch function aan te maken.

Op de Spotify for Developers website staan wel stukjes code die je kan gebruiken om de code aan te vragen, maar in deze code zaten fouten, zoals het twee keer aanmaken van een variable en het gebruik van de dependency "request".

Ik heb eerst zelf heel lang geprobeerd om de code aan te passen, zodat hij zou werken, maar ik liep steeds tegen andere dingen aan. Het was ook moeilijke code, dus ook de uitleg die ik online kon vinden, kon ik moeilijk toepassen omdat ik bij sommige stukjes van de code niet precies wist wat ze deden.

Het stukje code van Spotify:


<img width="585" alt="Screenshot 2025-03-31 at 13 27 14" src="https://github.com/user-attachments/assets/793805f5-6a66-47c7-9412-cccfaa4ce0e3" />


Uiteindelijk heb ik toch ChatGPT gevraagd, en daardoor wel een stuk code gekregen die werkte. Het grootste verschil is, dat de functie nu een async functie is. Dit had ik waarschijnlijk zelf nog kunnen weten, maar ik ging er ook vanuit dat de code op de spotify website gewoon zou werken zonder dat ik hem zo zeer zou moeten aanpassen. Maar andere stukjes had ik zelf niet kunnen veranderen. Het werkt nu (tenminste voor het aanvragen van de data van een specifieke kunstenaar) en ik snap de code ongeveer voor de helft, en ik denk niet dat ik binnen de gegeven tijd verder dan dat had kunnen komen.

ChatGPT code:
<img width="1161" alt="Screenshot 2025-03-31 at 13 28 09" src="https://github.com/user-attachments/assets/715d6887-d814-4bc2-b96a-59bc01d9f506" />
<img width="958" alt="Screenshot 2025-03-31 at 13 28 34" src="https://github.com/user-attachments/assets/e4ed7b26-7b6b-4893-b7e9-3d2611b4cb95" />


Daarnaast heb ik me ook ingelezen in de functionaliteiten van Helmet. Helmet werd al geïnstalleerd en in onze code gezet door Sabrina, maar nadat we Helmet hadden geïnstalleerd werkten alle functionaliteiten van onze website niet meer, dus ik dacht dat het waarschijnlijk daar aan zou liggen en begon de documentatie hiervoor te lezen.

Sabrina zei dat ze de code voor helmet had toegevoegd, maar dat het haar niet lukte om verder te gaan met de check of het werkte, omdat je in de terminal een curl command moet gebruiken, maar de server niet wou connecten. Ik wist zelf ook niet hoe ik de curl command moest doen zonder de server te stoppen, die ik ook met de terminal had opgestart. Dus ik heb de server van de website maar met de VS code terminal opgestart en daarna de curl command in de terminal van mijn mac gedaan. Dat werkte wel, en ik kreeg deze info:

<img width="565" alt="Screenshot 2025-03-11 at 14 58 44" src="https://github.com/user-attachments/assets/2c7c7e4f-9541-463e-bc4c-eb69b35b00f2" />

Daarna ging ik met ngrok checken of onze website nou veiliger was. Sabrina had de eerste test gedaan, dus ik weet niet hoe onze website er eerst uitzag, maar in de documentatie zeiden ze wel dat de eerste 4 issues gefixt zouden moeten zijn en dat was wel zo! Alleen ging onze website niet van F naar A maar van F naar C omdat er nog een aantal andere dingen niet kloppen. Alleen deze werden in de documentatie van helmet niet genoemd, dus ik weet niet zo goed hoe ik dat moet oplossen.

<img width="1332" alt="Screenshot 2025-03-11 at 15 01 21" src="https://github.com/user-attachments/assets/6ee89690-19f7-4875-92b7-0b99c6de6c37" />

Ik wilde de helmetcode dus even committen en kijken op we nog steeds dezelfde score kregen bij de main, die op dit punt al 43 commits voorliep.

Helaas bleek de main na de merge hetzelfde probleem te hebben. Maar we hebben gezamenlijk besloten om dit even te laten liggen en later op terug te komen.

De website was dus wel veiliger dan zonder Helmet maar bleek niet meer te werken.
In de documentatie zag ik uiteindelijk dat je alles wat je van buiten je code ophaalt om in je server te gebruiken moet goedkeuren.
Hiervoor zag ik een stukje code voorbeeld waarvoor de script source was goedgekeurd.

<img width="753" alt="Screenshot 2025-03-31 at 13 36 07" src="https://github.com/user-attachments/assets/e5e43435-e7cc-4a25-8a12-39893639ea63" />

Alleen gebruiken wij heel veel code van buiten onze eigen server, dus er waren veel verschillende bronnen die we moesten goedkeuren. 

Uiteindelijk heb ik dit stukje code in onze server gezet om alles werkend te krijgen, met alle bronnen die wij gebruiken goedgekeurd.


<img width="1163" alt="Screenshot 2025-03-31 at 13 39 04" src="https://github.com/user-attachments/assets/907057d9-b7cf-4e53-8ba0-7d2dcb69a8b8" />



# 2. Conceptualiseren & verbeelden✏️

Na enig overleg hebben wij ons concept veranderd van Tuneder naar "Little Artist Machine", waarbij meer ruimte voor creatieve vormgeving bestaat. We besloten samen om onze website in het thema van een "machine" te bouwen, en hiervoor heb ik visueel onderzoek gedaan door nog een moodboard te maken. Op basis daarvan heb ik ook een aantal Me-Fi schermen gemaakt, die de visie van een op een machine lijkende website wat meer in kaart brengen. Deze gaan wij nog verder aanpassen en dingen toevoegen om een leuke gebruikerservaring te creëren.

Moodboard: 

![Moodboard 2 0 machines](https://github.com/user-attachments/assets/91eaeece-3319-4d65-ab64-6b74aed590c6) 

Idee om draaiende tandwielen toe te voegen:

<img width="368" alt="Screenshot 2025-03-06 at 15 59 48" src="https://github.com/user-attachments/assets/9baae76d-7fc8-4fb7-b1a1-c83afa80a9bb" /> 

Idee voor een "game" geinspireerde start pagina

<img width="711" alt="Screenshot 2025-03-06 at 16 00 48" src="https://github.com/user-attachments/assets/d3c9d5da-b87c-41ee-a994-2dcb69bfe434" /> 

Uiteindelijk hebben Maks en David de vormgeving nog heel erg aangepast, maar we hebben wel het pixel lettertype en het game-achtige gevoel terug laten komen in ons prototype. En ik vond het ook heel leuk om me even bezig te houden met de vormgeving van de website en er invloed op te hebben.


# 3. Prototypen🔧


Voor het prototypen heb ik in het begin van het project de eerste opzet van de webserver gemaakt. Vervolgens heb ik met Sabrina samengewerkt aan het accountcreatie- en inlogscherm, waarbij ik vooral bezig was met troubleshooten van connectieproblemen met de routes en de database.

Daarna wou ik kijken hoe ik artiesten van de API kan ophalen die een populariteit van minder dan 10 hebben. Ik probeerde dat te doen door de url te veranderen naar 'https://api.spotify.com/v1/artists/popularity?limit=10' maar dat werkte helaas niet. Na heel lang zoeken op het internet kwam ik erachter dat ik bij het ophalen zelf niet kan filteren, maar pas de opgehaalde data kan filteren op wat ik wil.

Hiervoor heb ik toen de fetch url veranderd naar een voorbeeld url van spotify, en er werden toen steeds. 3 artiesten opgehaald van spotify. Ik heb daarnaast een functie aangemaakt die de opgehaalde artiesten filterd op populariteit. Alleen had ik toen het probleem dat de Spotify functie telkens dezelfde 3 artiesten ophaalt. Ik wou dat meer artiesten, en telkens andere artiesten worden opgehaald.


<img width="1012" alt="Screenshot 2025-03-10 at 13 27 40" src="https://github.com/user-attachments/assets/42ecba58-5b0e-48b3-9003-0c0bd1fb80d9" />

Door te zoeken op het internet ben ik een bron tegengekomen waarmee ik het probleem kon fixen. Spotify zoek steeds op basis van de beginletter van de artiest, maar als deze beginletter steeds random is worden er ook steeds andere artiesten opgehaald.

[Getting random tracks](https://dev.to/perry/getting-random-tracks-using-the-spotify-api-403i)

<img width="1006" alt="Screenshot 2025-03-10 at 14 33 38" src="https://github.com/user-attachments/assets/87c872e7-fd43-44f9-8496-32d0ef7557c6" />

Toen had ik het probleem, dat we wilden filteren op populariteit en genre, die de gebruiker zelf kan kiezen. Alleen kan ik in één keer niet meer dan 50 artiesten ophalen, dus de kans dat er een artiest tussen zit met precies de populariteit en genre die we nodig hebben is vrij laag.
Mijn en Sabrina's idee was nu om een if else functie aan te maken, waarmee zo lang nieuwe artiesten worden opgehaald totdat we een artiest vinden die bij onze criteria past. We zijn alleen bang dat dit heel lang gaat duren.

Maar hiervoor heb ik eerst de code omgezet naar de frontend, omdat de API call eerst wel door de backend werd gedaan. Op de spotify website stond er wel veel documentatie over authentification en veiligheid met de client secret, dus het stukje code voor het ophalen van de access token met de client secret moet door de backend worden gedaan. Ik heb hiervoor cors geïnstalleerd en een http get request vanuit de frontend naar de backend gestuurd voor de access token. De rest gebeurt nu in de backend.


Frontend Code:

<img width="996" alt="Screenshot 2025-03-10 at 16 03 34" src="https://github.com/user-attachments/assets/d655fb60-bc46-4d7d-b4eb-cd1d692736d8" /> 


Het doel hiervan was natuurlijk de API data ook in de frontend te gebruiken, dus ik ben hierna bezig geweest met het uitzoeken van hoe dat kan. Op de startpagina hebben we een soort "artist spotlight" aangemaakt, waar je gewoon een artiest kan zien die alvast wordt aangeraden voordat je begint met zoeken. Dit heb ik geprobeerd om te linken aan de API, zodat er steeds een andere artiest op de homepagina wordt getoond. En dat is ook gelukt! Hierna zouden we erover na kunnen denken om ook steeds een andere playlist te tonen.


<img width="1137" alt="Screenshot 2025-03-11 at 14 05 16" src="https://github.com/user-attachments/assets/77f3bc6d-e02b-4c44-9a77-9891807d662f" />
<img width="1670" alt="Screenshot 2025-03-11 at 14 06 28" src="https://github.com/user-attachments/assets/4c982330-268c-4c6e-a18f-aafa03cb805a" />



Daarna heb ik Sabrina geholpen met een probleem bij het inloggen. Bij het registreren kan je je naam aangeven, maar dat is voor het inloggen niet nodig om opnieuw in te vullen. Maar zonder de naam gaf hij de foutmelding dat de gebruiker niet kon worden gevonden. Hier ging ik dus op zoek naar het probleem.

Ik dacht al dat het probleem zou zijn, dat de gebruiker in de database op basis van de naam gezocht wordt. En dat bleek ook zo te zijn. Dus ik begon met het vervangen van alles waar "naam" stond naar "email", omdat dat ook de naam van het gedeelte in de inlog form was. Maar het werkte nog steeds niet. Ik was veel te lang bezig met zoeken naar het probleem, maar uiteindelijk bleek het, dat de "email" in de database werd opgeslagen onder "emailadress". Met deze verandering kan je nu inloggen zonder je naam aan te geven.


<img width="1195" alt="Screenshot 2025-03-13 at 13 49 57" src="https://github.com/user-attachments/assets/eeb5f550-7e9c-4f0d-a222-427ddee9e948" />



Ook ben ik aan de slag gegaan met het begin van de code te maken waarmee je favorieten zou kunnen opslaan. Alleen liepen Sabrina en ik aan tegen het probleem of we nou "insertOne" of "updateOne" moesten gebruiken, omdat je in het begin nog geen favorieten hebt. Dus ik heb vooral de logica bedacht dat je

1. moet checken of er een gebruiker ingelogd is
2. als de gebruiker ingelogd is moet checken of hij al favorieten heeft
3. als hij nog geen favorieten heeft, favorieten aanmaken en de informatie van de artiest in de favorieten opslaan
4. als hij wel favorieten heeft alleen deze updaten met de nieuwe artiest

Ik had nog niet gekeken hoe je de informatie uit de API ophaalt, dus dat stukje code had ik overgenomen van de inlogcode.
Maar uiteindelijk had ik deze code opzet gemaakt, die net als de API token vanuit de frontend kon worden aangeroepen:


<img width="1010" alt="Screenshot 2025-03-14 at 15 03 19" src="https://github.com/user-attachments/assets/f6b8580c-663a-41df-a8f4-cb1cfa77e397" />

Alleen kwamen wij na feedback te vragen aan Ivo erachter, dat je ook bij het aanmaken van een gebruiker alvast een lege favourieten array kan toevoegen, dus hebben we de code weer veranderd. Sabrina is daarmee verder aan de slag gegaan.

Ons volgend probleem was, dat we nog niet waren begonnen aan de matching functionaliteit. We hadden wel al de pagina waar de artiest die bij je criteria past komt te staan, maar we haddenen nog geen vragenpaginas gemaakt. Terwijl we hiervoor aan het wachten waren op de frontend ben ik alvast aan de slag gegaan met de code, om de artiest te zoeken uit de filter criteria. Het idee was, dat het perfect zou zijn om de artiest te laten zien en een preview van zijn topnummer. Maar na onderzoek hierna bleek dat heel erg ingewikkeld te zijn, dus Sabrina en ik hadden het idee om gewoon een iframe te gebruiken en de source te vervangen met de source voor de artiest die je bij het zoeken vindt.

Ik heb dus code geschreven om de source te vervangen met de goede artiest ID (van een artiest die nog niet is bepaald) en daarna heb ik ook alvast een opzet gemaakt om die artiest met de data uit de form te vinden. (met de values nog leeg gelaten omdat de waardes nog niet bestaan)


<img width="1273" alt="Screenshot 2025-03-20 at 14 43 13" src="https://github.com/user-attachments/assets/0d6ad13d-8a43-4d4f-88aa-f49e15738918" />

Later, toen we de matchingfunctionaliteit wilden bouwen, kwam ik erachter, dat wat ik eerst had gelezen op de spotify website over genres niet meer werkte. Ik dacht dat we makkelijk random genres konden ophalen vanuit de API maar ik zag het woordje "Deprecated" eerst niet. Dus nu moest ik aan de slag om iets nieuws te verzinnen.

<img width="698" alt="Screenshot 2025-03-21 at 14 01 42" src="https://github.com/user-attachments/assets/55f3196d-a5c1-44b8-9cda-5279b03e9dd5" />

Ik ben toen eerst begonnen met het maken van de ejs template waarmee je steeds uit 4 verschillende genres zou kunnen kiezen. Mijn plan was hiervoor om met de API steeds 4 random genres op te halen en de inhoud van de checkboxes met behulp van javascript steeds met een random genre te vervangen.

<img width="426" alt="Screenshot 2025-03-21 at 14 44 57" src="https://github.com/user-attachments/assets/86687670-db56-47b6-b264-028b18a6badb" /> 

<img width="730" alt="Screenshot 2025-03-21 at 14 46 08" src="https://github.com/user-attachments/assets/83d7658b-b67f-4312-8b1d-5adaab67c171" />

<img width="1221" alt="Screenshot 2025-03-21 at 14 45 23" src="https://github.com/user-attachments/assets/f7c675e6-2d3c-42cd-9998-4f574ececdb8" />


De meeste dingen die ik op het internet kon vinden, verwezen allemaal weer terug naar deze verouderde functie. Dus ik dacht, dat het waarschijnlijk het makkelijkste zou zijn om de genres van de toevallig gegenereerde artiesten op te halen en deze te gebruiken voor de genre selectie.

Ik heb lang moeten zoeken om de array zo te loggen hoe ik dat wilde, want ik had eerst alleen “.map” gevonden maar daarmee werden alle genres als hun eigen arrays naar de console gelogd. Maar ik wilde graag een grote array om er makkelijker mee te werken om er random genres uit te halen, dus ik ben .flatMap tegengekomen, die precies deed wat ik wilde. Hoe meer ik over arrays leer, hoe meer ik zie dat er steeds meer te leren is. Ik vind de logica van de arrays soms wel ingewikkeld om mee te werken, welke punt ik nou precies waar moet zetten en wanneer ik dingen "items" kan noemen, hoe je met arrays in arrays moet omgaan, maar ik snap er wel steeds meer van.


<img width="718" alt="Screenshot 2025-03-21 at 14 48 39" src="https://github.com/user-attachments/assets/b778b5d5-0af7-4409-9c22-8084d9a0d9a2" />


Daarna heb ik weer een nieuwe array aangemaakt om 4 random genres uit de vorige array te loggen, die ik voor de website zou kunnen gebruiken. Hiervoor heb ik een while loop aangemaakt, die ook checkt of het genre al in het array staat. Daarna heb ik die data in de input gezet zodat je deze genres kan selecteren.


<img width="756" alt="Screenshot 2025-03-21 at 15 41 25" src="https://github.com/user-attachments/assets/b9a04ffc-c239-4045-a92b-d25fe356dea3" />

<img width="668" alt="Screenshot 2025-03-21 at 15 50 27" src="https://github.com/user-attachments/assets/4a5dd6ea-528d-4ad3-976c-39fecf915b00" />


Ik dacht dat het het beste zou zijn om eerst aan de slag te gaan en uit te zoeken hoe ik de genrefilter alvast kan gebruiken om naar artiesten te zoeken. Ik kwam daarbij uit op een iets andere versie van mijn eerst bedachte code, die rekening houdt met het feit dat van alle genres maar 1 gevonden moet worden die bij de artiest past. Alleen werkte deze versie helaas nog niet. Dus ik dacht dat het probleem waarschijnlijk was dat ik de gegevens op een andere pagina doorgeef. Dus moet er iets gebeuren met session cookies.

<img width="1158" alt="Screenshot 2025-03-23 at 18 09 09" src="https://github.com/user-attachments/assets/ec204011-ceef-4990-9455-8be5496a0429" />


Een dag later ging ik ook weer aan de slag om de slider pagina te fixen. Ik had een slider gemaakt, maar de value wou niet updaten naar de value van de slider. Het probleem zat erin, dat een stukje code van boven een error gaf, dus de hele functie van het linken van de value aan de slider deed het niet. Dus nu was ik blij en klaar om aan de slag te gaan met het ophalen van een random artiest op basis van de opgegeven voorkeuren!

<img width="1616" alt="Screenshot 2025-03-24 at 16 23 25" src="https://github.com/user-attachments/assets/0cddb91b-6f37-4340-b669-8820c13496c8" />

De data van de genres en de slider moest dus opgeslagen worden in de session. Dus ik schreef een stukje backend code, om de data in de backend op te slaan en aan de user te koppelen.

<img width="671" alt="Screenshot 2025-03-24 at 16 24 42" src="https://github.com/user-attachments/assets/3706938b-9c3b-4a83-a6f9-05bcacaaaba3" />

Deze data heb ik daarna door een eigen api fetch in de frontend opgehaald, om deze daar weer te kunnen gebruiken.

<img width="956" alt="Screenshot 2025-03-24 at 16 26 09" src="https://github.com/user-attachments/assets/25c0292e-498e-403f-b550-94db7676a5bb" />

Met deze data ben ik toen verdergegaan aan het stukje code wat ik al eerder had uitgeschreven om de artiesten te filteren. De functie checkt nu of de artiest populariteit kleiner of gelijk aan de slider value is en ook groter dan 10 (om te voorkomen dat artiesten worden geladen die geen nummers hebben geüpload). Uit deze array kies ik een random artiest met behulp van een math functie en vervang het ID gedeelte in de Spotify iframe link met de ID van de artiest die wij hebben gevonden op basis van de voorkeuren.


<img width="1133" alt="Screenshot 2025-03-24 at 16 29 30" src="https://github.com/user-attachments/assets/a22b54a4-d389-49d3-9520-29cab55c52a0" />

Hierna heb ik de functie verder aangepast om ook op genres te filteren. Omdat er steeds maar 50 artiesten worden opgehaald, is de kans best klein dat er iemand tussen zit die bij jouw filters past. Daarom heb ik een for loop toegevoegd die 5 keer probeert te zoeken voordat hij een foutmelding stuurt.

<img width="1205" alt="Screenshot 2025-03-25 at 15 23 45" src="https://github.com/user-attachments/assets/327a98ce-8e47-4d06-a5e0-64294fe721bb" />

Ik had al langer geen while loops meer gebruikt dus ik moest daarvoor weer even wat documentatie lezen, ook omdat ik nog weet dat ik het heel moeilijk begrijpen vond toen ik dit voor het eerst leerde. Maar ik kwam erachter dat ik tot nu toe al zo veel ingewikkeldere dingen had gedaan, dat dit eigenlijk heel makkelijk te doen was! Het moeilijkste om uit te vogelen was nog welke delen van mijn eerder functie ik in mijn while loop moest zetten en welke ik buiten moest laten. Maar het is gelukt!

Daarna dacht ik, dat het leuk zou zijn om nog een animatie toe te voegen voor tijdens het wachten. Dus ik heb een heel makkelijke loading animation aangemaakt in css en deze de class "hide" gegeven, waarmee ik display:none activeer, als de zoek loop niet actief is.


<img width="1205" alt="Screenshot 2025-03-25 at 16 15 46" src="https://github.com/user-attachments/assets/f4ea95a4-cb43-4000-b022-ee83aa5bda05" />

https://github.com/user-attachments/assets/52ce572a-6184-49a7-bd99-e3b67adebbb8

Maks had toen bedacht, dat we op de pagina met de gevonden artiesten de mogelijkheid zouden kunnen geven om de voorkeuren opnieuw aan te passen. Hij had daarvoor een swiper toegevoegd om daarmee tussen verschillende genres te kunnen switchen. We hebben er toen samen naar gekeken omdat Maks er niet helemaal uit kwam.

Ik heb dus de hele code om de artiesten te zoeken op basis van de vragenlijst even in comments gezet en een nieuwe opzet geschreven. Ik heb op de pagina waar de artiesten die bij je voorkeuren passen ook nog een slider toegevoegd.


<img width="1665" alt="Screenshot 2025-03-31 at 15 57 13" src="https://github.com/user-attachments/assets/95db6984-0c29-45ff-96a6-62952b02d9a5" />

Daarna heb ik de vragenlijst aan de swiper en aan de slider gekoppeld.
Ik heb de geselecteerde genres veranderd van checkboxes naar radio buttons, zodat er maar één genre geselecteerd kan worden die dan ook in de slider komt te staan als eerste slide. Hiervoor heb ik een functie aangemaakt om het genre op te halen uit de backend en deze als textcontent in een nieuwe slide te stoppen die als eerste slide in de swiper komt te staan.


<img width="1061" alt="Screenshot 2025-03-31 at 16 01 45" src="https://github.com/user-attachments/assets/bf0fc88b-9e89-40b8-9137-7c8c9178d496" />

Ik heb op dezelfde manier ook de value van de slider opgehaald en deze overgezet naar de value van de slider op de zoekpagina.

<img width="1011" alt="Screenshot 2025-03-31 at 16 04 57" src="https://github.com/user-attachments/assets/0d716295-db06-4d39-a69c-7d18a5ec3187" />


Daarna heb ik meer genres gegenereerd uit de API op dezelfde manier als de genre-vragenpagina en deze opgehaalde genres heb ik ook forEach als een eigen slide aan de swiper toegevoegd.


<img width="1070" alt="Screenshot 2025-03-31 at 16 03 23" src="https://github.com/user-attachments/assets/a979cbae-7664-47e8-b207-360657f8ad80" />

<img width="747" alt="Screenshot 2025-03-31 at 16 03 33" src="https://github.com/user-attachments/assets/3b3615e8-bfce-44b8-af73-254cdac8dcd5" />

Hierna heb ik een heel lange functie geschreven die eerst de value van de slider ophaalt, daarna de genre die op het moment in de swiper staat en op basis daarvan 8 keer probeert een artiest op te halen, totdat er een artiest is gevonden. Als er geen artiest wordt gevonden, wordt er een foutmelding als dialog pop-up gestuurd.

Dit is waarschijnlijk het ingewikkeldste stukje code wat ik voor dit project heb geschreven, en ik ben er heel trots op want het werkte eigenlijk meteen. Ik had me even weer moeten inlezen in for loops, maar het viel eigenlijk best mee, omdat ik al zo in de code zat, dat de logica uiteindelijk toch best wel goed uit te werken was.


`
//Zoek op basis van slider value en genre die in swiper staat
async function keuzeTonen() {
    try {
        console.log("probeer keuze te laden");

        const accessToken = await getAccessToken(); 

        // Haal het geselecteerde genre uit de actieve Swiper-slide
        let activeSlide = document.querySelector('.swiper-slide-active');
        let geselecteerdGenre = activeSlide ? activeSlide.textContent : null;

        console.log("Geselecteerd genre:", geselecteerdGenre);

        //haal de geselecteerde populariteit op
        let geselecteerdePopulariteit = rangeSliderTuneder.value;


        let gevondenArtiest = null;

        let gevondenArtiesten = null;
    
        // Probeer maximaal 8 keer een artiest te vinden
        for (let i = 0; i < 8; i++) {
            let loadingAnimation = document.getElementById("loading");
            loadingAnimation.classList.remove("hide");

            console.log(`Zoekpoging ${i + 1}...`);
    
            // Nieuwe artiesten ophalen met een willekeurige zoekletter
            const response = await fetch(`https://api.spotify.com/v1/search?q=${getRandomSearch()}&type=artist&limit=50`, {
            headers: { Authorization: 'Bearer ' + accessToken }
            });
    
            console.log("Spotify API response status:", response.status);
            const data = await response.json();

            //zorg ervoor dat geselecteerde genres altijd een array is om foutmeldigen te voorkomen bij het selecteren van maar een genre
            let genresArray;

            if (Array.isArray(geselecteerdGenre)) {
                genresArray = geselecteerdGenre;
            } else {
                genresArray = [geselecteerdGenre];
            }
    
            // Artiesten filteren op populariteit en genres
            gevondenArtiesten = data.artists.items.filter(artist => artist.popularity <= geselecteerdePopulariteit && artist.popularity > 10 && genresArray.some(genre => artist.genres.includes(genre)));
    
            console.log("Gefilterde artiesten:", gevondenArtiesten);
    
            if (gevondenArtiesten.length > 0) {

            // Kies een willekeurige artiest uit de gefilterde lijst
            const random = Math.floor(Math.random() * gevondenArtiesten.length);
            gevondenArtiest = gevondenArtiesten[random];
            console.log("Gevonden artiest:", gevondenArtiest);

            //loading animation stoppen
            let loadingAnimation = document.getElementById("loading");
            loadingAnimation.classList.add("hide");


            // Zet de artiest in de iframe
            let artiestID = gevondenArtiest.id;
            document.getElementById("artiestIframe").src = `https://open.spotify.com/embed/artist/${artiestID}?utm_source=generator`;
            document.getElementById("artiestIframe").style.display = 'block';
            
            //De id meegeven aan de button om die te kunnen opslaan
            document.getElementById('tunderInput').value=gevondenArtiest.id

            break; // Stop de loop als een artiest is gevonden
            }
        }
    
        if (gevondenArtiesten.length == 0) {
            //loading animation stoppen
            let loadingAnimation = document.getElementById("loading");
            loadingAnimation.classList.add("hide");

            console.error("Geen geschikte artiest gevonden na 5 pogingen.");
            //verbergen van Iframe als er geen artiest gevonden wordt
            document.getElementById("artiestIframe").style.display = 'none';
            //dialog laten verschijnen
            const dialog = document.getElementById("errorDialog")
            dialog.showModal();
    
            const closeButton = document.querySelector("dialog button");
    
            closeButton.addEventListener("click", () => {
            dialog.close();
            });
    
            return;
        } 
    
        
        
        } catch (error) {
        console.error("Error fetching artist source", error);
    }
}

`

# 4. Evalueren✅

Voor het evalueren van onze prototype heb ik een testplan en een draaiboek opgesteld, waardoor ik me heb verdiept in wat we met onze prototype willen bereiken en alvast een aantal dingen bedacht, waarbij een gebruiker mogelijk vast kan lopen of dingen mis kan gaan. Het werd duidelijk voor mij, dat er alleen goede feedback kan worden verzameld, als je goede vragen weet te stellen. Dus ik heb alvast voor het testen geprobeerd om problemen te voorspellen, zoals het vastlopen bij het opslaan van een artiest als je niet ingelogd bent. Dat was heel inzichtelijk om te doen, omdat het me ook zelf aanmoedigde om kritisch over onze prototype na te denken.

Het testplan heb ik verder ook gebruikt om een test te doen met een vriendin. Hierbij kwamen wel nog meer dingen op die ik niet had verwacht. Zo was vooral de opslaan/liken en dislike functionaliteit niet duidelijk. Ze durfde niet op de dislike knop te drukken en wist ook niet wat er zou gebeuren als ze dat deed, en van de like button dacht zij, dat deze gebruikt kon worden om je voorkeuren nog nauwkeuriger in te stellen. Maar het bleek wel dat de opdracht die ik had bedacht, waarbij ik haar vroeg om de artiest op te slaan, wel goed was om erachter te komen dat de knopjes niet duidelijk waren. Verder wist zij ook niet waarom de populareitsscala op gebaseerd was, dus misschien is er op de website nog wat meer uitleg hierover nodig. Het testen was dus heel inzichtelijk om mijn eigen blik op het project te veranderen, omdat voor mij alles natuurlijk heel duidelijk is.


# 5. Samen ontwerpen👭

Ik heb het gevoel dat ik tijdens dit project veel heb geleerd over teamwork. De backend heb ik samen met Sabrina gedaan, en het was eigenlijk de eerste keer dat ik echt samen met iemand anders na heb gedacht over grote stukjes code en logica van functionaliteiten die we samen wilden bouwen. Het was heel interessant om ook stukjes code van iemand anders te bekijken en te verwerken en te hergebruiken in mijn eigen code, omdat je zo ook leert hoe andere mensen denken die problemen misschien toch net anders oplossen dan jezelf. Dat was heel inzichtelijk.
Ook heb ik nooit eerder gewerkt met github branches samen met iemand anders. Ook dat was heel inzichtelijk omdat je automatisch meer rekening moet houden met je code en je meer commentaar moet schrijven en je code toch net wat netter moet zijn zodat andere mensen het ook kunnen begrijpen. Ik denk dat ik hierdoor beter ben geworden in coderen.

Verder heb ik vaak ook algemene hulp gevraagd aan Sabrina en ook andersom, en we zijn zo vaak verder gekomen omdat we net anders na de code kijken. Zo heb je vaak zelf niet door dat je misschien net naar een verkeerde route gaat of je een id in plaats van een class aanspreekt en dat soort kleine domme foutjes. Die zijn samen toch een stuk makkelijker op te lossen en laten het project sneller gaan.




# 6.1 Georganiseerd ontwerpen📚

Ik ben (samen met anderen) tijdens dit project bezig geweest met het team wiki bijwerken en daar dingen toevoegen zoals de testplan en draaiboek erin zetten, een toekomstplan schrijven, de testresultaten samenvatten en de code standaarden vastleggen, die ik in overleg met de andere teamleden heb bepaald. Ook heb ik me ermee bezig gehouden om overzicht te creeëren in onze team wiki door te kijken of het een lopend verhaal is.
Daarnaast heb ik overzicht gehouden over de taken door issues aan te maken. Wij hebben met behulp van issues onze taken verdeeld, dus zodra er iets aangepast moest worden of iets nieuws toegevoegd moest/kon worden, hebben wij een issue aangemaakt en die aan iemand toegewezen en daarvan een eigen branch gemaakt. Ik heb dit zelf vaak bijgehouden door steeds als mij iets opviel wat nog gefixt of gedaan moet worden er een nieuw issue van te maken. Met de branches voor de issues werken was ook verrassend overzichtelijk, we hadden soms wel kleine merge conflicts, maar omdat we vaak maar kleine problemen moesten in elke branch konden we deze vaak toch redelijk makkelijk implementeren. Het ging nooit echt helemaal mis, dus ik zou het in een komend project weer hetzelfde doen, ik was er heel tevreden mee. Verder hebben we voor de planning ook contact gehad via whatsapp en zijn we steeds allemaal aanwezig geweest in de werkgroepen, om samen te bespreken wie aan wat gaat werken en wanneer dingen af moeten. Misschien was een trello board nog net wat makkelijker geweest, maar het werkte zo goed op deze manier met de issue branches en de communicatie, dat we dat uiteindelijk niet hebben toegepast.


# 6.2 Professioneel ontwerpen👩‍🎓

Ik heb vaker tijdens dit project mijn proces gepresenteerd tijdens de feedbackmomenten en daarbij stukjes code en de website laten zien om daarop feedback te ontvangen. Ook tijdens de les heb ik feedback gevraagd op mijn werk toen dingen niet lukten of ik ergens vastliep. Zo heb ik zelf een beter overzicht kunnen houden en beter focus kunnen leggen op wat ik nog allemaal moest doen.
Verder heb ik verantwoordelijkheid genomen voor mijn acties, nadat ik de ejs templates had veranderd om toegankelijkheid te verbeteren, door de stukjes css die hierdoor niet meer werkten te veranderen en aan te passen. Mijn acties hadden namelijk invloed op het werk van anderen en het was dus ook aan mij om dit op te lossen.


Artist spotlight vormgeving stuk na het veranderen van sections naar articles en divs naar sections in de ejs templates:
<img width="1475" alt="Screenshot 2025-04-03 at 16 41 43" src="https://github.com/user-attachments/assets/0c1e1805-5fe4-441d-a101-b85d82a09575" />

Mijn oplossing:
<img width="1196" alt="Screenshot 2025-04-04 at 13 44 33" src="https://github.com/user-attachments/assets/9eee31f6-20ca-406c-85f2-6b3a28e7ba9d" />




# 8.1 Vakkundig ontwerpen🔍

Om de toegankelijkheid van onze website te testen heb ik getest hoe het zou zijn om door de hele website te tabben. Daarbij ben ik erachter gekomen dat er geen focus state bestaat voor de radio buttons op de genre pagina. En wat ik ook probeerde, het werkte niet. Ik probeerde de input een focus state te geven, en de label, en de form, maar het werkte allemaal niet. Ik heb ook tabindex geprobeerd, maar dat werkte ook niet. Maar ik kwam er toen achter, dat ik eigenlijk graag een focus state om de input en label samen heen wil en niet alleen om de input zelf. Hiervoor las ik een documentatie van CSS-tricks hoe ik een focus state voor een element zou kunnen toevoegen waarin de focus valt. Uiteindelijk heb ik deze css toegevoegd en de website net wat toegankelijker gemaakt!

<img width="317" alt="Screenshot 2025-04-03 at 15 03 07" src="https://github.com/user-attachments/assets/02a6b853-6c1f-4eb3-9fdc-882233da1ce8" />

<img width="604" alt="Screenshot 2025-04-03 at 15 03 16" src="https://github.com/user-attachments/assets/361ad9ca-0376-48dd-8f42-dea1211182e4" />

Daarnaast ben ik nog meer naar toegankelijkheid en code standaarden gaan kijken en ben erachter gekomen dat er in de ejs templates heel veel sections in sections en random divs worden gebruikt, dus ik ben aan de slag gegaan om dat een beetje te fixen zonder de vormgeving helemaal stuk te maken, omdat de CSS al op basis van deze tags was geschreven. 


Dus de code ging van:

<img width="1089" alt="Screenshot 2025-04-03 at 15 17 09" src="https://github.com/user-attachments/assets/d6ee5002-f51c-4d9a-b928-339aaf370ba3" />

Naar:

<img width="1130" alt="Screenshot 2025-04-03 at 15 17 45" src="https://github.com/user-attachments/assets/46ddd318-eb5b-49f8-ad0e-ecf1b0f6ead8" />

Verder heb ik ook naar indentation in de ejs templates gekeken en de code daarmee wat overzichtelijker gemaakt en ervoor gezorgd dat er overal een body is, en elke tag afgesloten is. Want dat was nog niet helemaal het geval.

Van:

<img width="1143" alt="Screenshot 2025-04-03 at 15 42 48" src="https://github.com/user-attachments/assets/f8fc9790-886a-4450-9b04-751108d14e46" />

Naar:

<img width="1126" alt="Screenshot 2025-04-03 at 15 43 16" src="https://github.com/user-attachments/assets/e79a7e3c-3360-4df4-a7df-596346876530" />

Daarnaast heb ik me bezig gehouden met de documentatie van helmet lezen en helmet uiteindelijk toe te passen in ons project door alle links en scripts die wij wel van buiten onze eigen code moesten gebruiken vrij te geven. Ik had me nog nooit beziggehouden met security, maar het was heel indrukwekkend om te leren hoe makkelijk het is voor hackers om eigen scripts op je website te draaien en daarmee security over te slaan. Het was dus heel interessant om te leren hoe je je eigen websites tegen dit soort aanvallen kan beschermen.


