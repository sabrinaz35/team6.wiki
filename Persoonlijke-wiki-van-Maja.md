
# 1. Oriënteren en begrijpen

## Gebruikersbelangen
Brengt wensen en behoeften van gebruikers door middel van onderzoek in kaart

## Technische analyse
Analyseert technische mogelijkheden die toepasbaar zijn in het ontwerpproces

Om te kijken hoe we de API kunnen gebruiken in ons project, om op basis van zelf ingestelde voorkeuren een selectie van muzikanten te krijgen, heb ik gekeken naar de spotify API, en daarvoor een "App" aangemaakt voor ons project. Ik heb de tutorials gevolgd, en het is mij uiteindelijk gelukt om artist data op te vragen via de terminal.
<img width="559" alt="Screenshot 2025-03-04 at 12 31 51" src="https://github.com/user-attachments/assets/8635a65c-a438-4abd-86f6-24e26b0adf80" /> 

Dus het is mogelijk om deze data ook in onze server op te vragen en te gebruiken om naar voorkeuren te zoeken. 

# 2. Conceptualiseren & verbeelden

## Conceptontwikkeling
Ontwikkelt conceptuele oplossingen voor een ontwerpprobleem

## Visueel communiceren
Visualiseert ideeën effectief om interactie en gebruikerservaring over te brengen (schetsen, storyboards, interactieontwerp, wireframes, etc.)

Na enig overleg hebben wij ons concept veranderd van Tuneder naar "Little Artist Machine", waarbij meer ruimte voor creatieve vormgeving bestaat. We besloten samen om onze website in het thema van een "machine" te bouwen, en hiervoor heb ik visueel onderzoek gedaan door nog een moodboard te maken. Op basis daarvan heb ik ook een aantal Me-Fi schermen gemaakt, die de visie van een op een machine lijkende website wat meer in kaart brengen. Deze gaan wij nog verder aanpassen en dingen toevoegen om een leuke gebruikerservaring te creëren.

Moodboard: 

![Moodboard 2 0 machines](https://github.com/user-attachments/assets/91eaeece-3319-4d65-ab64-6b74aed590c6) 

Idee om draaiende tandwielen toe te voegen:

<img width="368" alt="Screenshot 2025-03-06 at 15 59 48" src="https://github.com/user-attachments/assets/9baae76d-7fc8-4fb7-b1a1-c83afa80a9bb" /> 

Idee voor een "game" geinspireerde start pagina

<img width="711" alt="Screenshot 2025-03-06 at 16 00 48" src="https://github.com/user-attachments/assets/d3c9d5da-b87c-41ee-a994-2dcb69bfe434" /> 




## Stijlgids
Ontwikkelt een stijlgids die richtlijnen biedt voor consistent gebruik van visuele elementen om een uniforme visuele identiteit te waarborgen (typografie, kleuren, logo’s, etc).

## Interactie ontwerp
Ontwerpt interactieve elementen die de gebruiksvriendelijkheid en toegankelijkheid van het ontwerp waarborgen

# 3. Prototypen

## Prototypeontwikkeling

Ontwikkelt functionele en gebruiksvriendelijke prototypes die het concept volledig demonstreren

Voor het prototyperen heb ik in het begin van het project de eerste opzet van de webserver gemaakt. Vervolgens heb ik met Sabrina samengewerkt aan het accountcreatie- en inlogscherm, waarbij ik vooral bezig was met troubleshooten van connectieproblemen met de routes en de database.

Daarnaast heb ik me bezig gehouden met het aaspreken van de Spotify API. Ik had tijdens mijn onderzoek naar de APIs de API al kunnen aanspreken via de terminal, maar dit wou ik nu ook toepassen in de code. Alleen liep ik hier tegen heel veel problemen aan, want de Spotify API heeft een access token nodig, die elk uur opnieuw aangevraagd moet worden. Dus het was niet zo makkelijk als gewoon een fetch function aan te maken.

Op de Spotify for Developers website staan er wel stukjes code die je kan gebruiken om de code aan te vragen, maar in deze code zaten fouten, zoals het twee keer aanmaken van een variable en het gebruik van de dependency "request". 
Ik heb eerst zelf heel lang geprobeerd om de code aan te passen, zodat hij zou werken, maar ik liep steeds tegen andere dingen aan. Het was ook moeilijke code, dus ook de uitleg die ik online kon vinden, kon ik moeilijk toepassen omdat ik bij sommige stukjes van de code niet precies wist wat ze deden. 

Uiteindelijk heb ik toch ChatGPT gevraagd, en daardoor wel een stuk code gekregen die werkte. Het grootste verschil is, dat de functie nu een async functie is. Dit had ik waarschijnlijk zelf nog kunnen weten, maar ik ging er ook vanuit dat de code op de spotify website gewoon zou werken zonder dat ik hem zo zeer zou moeten aanpassen. Maar andere stukjes had ik zelf niet kunnen veranderen. Het werkt nu (tenminste voor het aanvragen van de data van een specifieke kunstenaar) en ik snap de code ongeveer voor de helft, en ik denk niet dat ik binnen de gegeven tijd verder dan dat had kunnen komen.


Nu wou ik kijken hoe ik artiesten van de API kan ophalen die een populariteit van minder dan 10 hebben. Ik probeerde dat te doen door de url te veranderen naar 'https://api.spotify.com/v1/artists/popularity?limit=10' maar dat werkte helaas niet. Naar heel lang zoeken op het internet kwam ik erachter dat ik bij het ophalen zelf niet kan filteren, maar pas de opgehaalde data kan filteren op wat ik wil. 

Hiervoor heb ik toen de fetch url veranderd naar een voorbeeld url van spotify, en er worden nu 3 artiesten opgehaald van spotify. Ik heb daarnaast een functie aangemaakt die de opgehaalde artiesten filterd op populariteit. Alleen heb ik nu heb probleem dat de Spotify functie telkens dezelfde 3 artiesten ophaalt. Ik wil dat meer artiesten, en telkens andere artiesten worden opgehaald. 

<img width="1012" alt="Screenshot 2025-03-10 at 13 27 40" src="https://github.com/user-attachments/assets/42ecba58-5b0e-48b3-9003-0c0bd1fb80d9" />


Ik heb nu gefixt, dat er telkens 50 random artiesten worden opgehaald, met behulp van deze bron:
[Getting random tracks](https://dev.to/perry/getting-random-tracks-using-the-spotify-api-403i)

`
// artist data van spotify opvragen
async function fetchData() {
  try {
    const accessToken = await getAccessToken(); // Access token opvragen voordat de data opgevraagd wordt
    
    //krijg een random array aan artiesten
    const response = await fetch(`https://api.spotify.com/v1/search?q=${getRandomSearch()}&type=artist&limit=50`, {
      headers: {
        Authorization: 'Bearer ' + accessToken
      }
    });

    //alle artiesten data loggen
    const data = await response.json();
    console.log("Full artist data:", data.artists.items);

    //sorteer de array en check naar artiesten die populariteit =< 10 hebben
    let kleineArtiesten = data.artists.items.filter(artist => artist.popularity <= 50);
    console.log("kleine Artiesten zijn: " + JSON.stringify(kleineArtiesten, null, 2))

  } catch (error) {
    console.error('Error fetching data:', error);
  }
 
}`

Alleen heb ik nu het probleem, dat we natuurlijk willen filteren op populariteit en genre, die de gebruiker zelf kan kiezen. Alleen kan ik in een keer niet meer dan 50 artiesten ophalen, dus de kans dat er een artiest tussen zit met precies de populariteit en genre die we nodig hebben is vrij laag. Mijn en Sabrina's idee was nu om een if else functie aan te maken, waarmee zolang nieuwe artiesten worden opgehaald totdat we een artiest vinden die bij onze kriteria past. We zijn alleen bang dat dit heel lang gaat duren. 






## Documentatie
Schrijft gedetailleerde documentatie van het prototype, inclusief specificaties en richtlijnen voor verdere ontwikkeling


# 4. Evalueren

## Productfeedback

Verzamelt feedback over het prototype door het opzetten en uitvoeren van gebruikerstests en evaluaties met belanghebbenden te organiseren

# 5. Samen ontwerpen

## Feedback op teamrol

Vraagt en verwerkt persoonlijke feedback op diens teamrol effectief in het teamproces

## Hulp vragen

Vraagt teamleden of experts tijdig om hulp om het ontwerpproces efficiënt te laten verlopen
