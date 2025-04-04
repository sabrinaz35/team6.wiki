## Week 1,2,3
Voordat ik startte met dit project had ik geen ervaring met databases, servers en eigenlijk alles wat te maken heeft met backend. De eerste weken begonnen naar mijn idee op een rustig tempo en vond ik goed te volgen qua stof. Maar vanaf week drie, kreeg ik wel steeds meer vragen. Dat kwam voornamelijk omdat je van alles en nog wat download en moet connecten met elkaar, maar je ziet er nog niet heel veel van totdat je het gaat testen.

Ik heb deze weken het meeste moeite gehad met het code schrijven in de server waarbij je die post, get request verwerkt van de formulieren die je invult, maar ook met de manier waarop je een database aan je server/code moet verbinden en daar dan dingen uit kan halen.

## Oriënteren en begrijpen
### Technische analyse
Ik heb mij tijdens deze eerste weken bezig gehouden met het onderzoek doen naar of er iets al bestaat binnen ons idee en of wij daar wat van kunnen gebruiken of juist inspiratie uit kunnen halen. Ik heb een analyse gedaan naar de mogelijk bestaande apps/sites wat overeen zou kunnen komen met ons idee, daarbij kwam ik eigenlijk alleen sites tegen waar de artiesten zich konden gaan aanmelden om kleine optredens te doen.
Voor de technische analyse ben ik de opdrachten die wij als huiswerk op kregen gaan maken, ik merkte dat ik wel veelste snel wilde om alles te doen en onder de knie te krijgen, maar dat hij bij mij juist van belang is om het stapsgewijs te doen. 

Naast dat onderzoek gedaan te hebben heb ik mij ook verdiept in de volgende library's en deze toegepast in onze prototype. 
Dat zijn Multer, BCrypt en Sessions. Ook heb ik mij een beetje verdiept in Slug om te kijken of dit relevant is voor onze prototype.

#### Database Mongodb en bcrypt
Deze week heb ik mij verdiept in het toepassen en gebruik van xss om de gegeven data van de gebruiker zo veilig mogelijk over te laten brengen naar de database en het toepassen en gebruik van Bcrypt in de code. Dit heeft er voor gezorgd dat de wachtwoorden niet te zien zijn in de database, maar door de gebruiker aangemaakte wachtwoorden wel gebruikt kan worden. Ik had per ongeluk eerder tijdens het schrijven van de code van het inloggen zelf ook al bcrypt erin staan, maar ik wist niet wat dat was, dus had ik het weg gehaald. Nu uiteindelijk heb ik het toch weer toegevoegd en weet ik ook wat het doet.

**_Hoe heb je ze gevalideerd?_**
Deze heb ik gevalideerd door het te testen in een terminal door een aantal gebruikers toe te voegen. Er stond op een gegeven moment ook een stuk code in het [voorbeeld](https://github.com/dcodeIO/bcrypt.js) en daar stond een string met "B4c0/\/" erin. Nu had ik even een moment genomen om te testen of hier een andere bcrypt uit zo komen, en dat was wel het geval, alleen kon ik deze later lastig ophalen omdat het een string was en het niet makkelijk kon vergelijken van de wachtwoorden met het inloggen. 

Hieronder is te zien dat ik dezelfde inlog gegevens heb gebruikt met een ander wachtwoord, en daar was wel in te zien dat de hash werkte ook met "B4c0/\/" code erin, maar voor mijzelf was dit niet overzichtelijk ook om te begrijpen.

<img width="200" alt="Screenshot 2025-03-07 at 15 04 34" src="https://github.com/user-attachments/assets/f63e05f4-ec73-402c-b17b-85083fbdc072" />

Dus heb ik dit aangepast naar req.body.password.
Zoals hieronder:

`    const hashedPassword = await bcrypt.hash(req.body.password, 10);

    //Om daadwerkelijk een _ID te krijgen maak je een doc aan met daarin de gegevens, in dit geval haalt hij de gegevens op uit de form
    const doc = { 
        name: xss(req.body.name),            
        emailadress: xss(req.body.email), 
        //Xss is niet nodig voor de password omdat daar al de bcrypt voor gebruikt wordt
        password: hashedPassword,
      }`






#### Sessions
Deze week ben ik verder gegaan met het verdiepen in sessions van de inlog. Hieronder zie je de code waar ik mij op heb verdiept.

En daarbij kwamen verschillende vragen kijken, zoals moet je die secret in de dotenv zetten. Dit is dus wel het geval, ik heb dit gemakkelijk nagevraagd aan Chatgpt. Nu moet ik wel zeggen dat Chatgpt op dit moment wel heeft geholpen om deze kleine vraag te beantwoorden. 

<img width="500" alt="Screenshot 2025-03-10 at 13 08 25" src="https://github.com/user-attachments/assets/546ed6e4-88a8-43fa-b24e-79ca0438a9a4" />

<img width="500" alt="Screenshot 2025-03-10 at 13 08 35" src="https://github.com/user-attachments/assets/5ff3bd6a-cbb4-4746-87bf-cc07517d51b7" />

Uiteindelijk na het uitleg tijdens de les ben ik aan de slag gegaan en is het gelukt om een session te starten. Ook ben ik mij meteen verder gaan verdiepen of het mogelijk is dat de code het onthoud dat je ingelogd bent en in een session zit en dat als je op account button klikt dat je dan niet weer doorgestuurd wordt naar de inlog pagina, maar gewoon de profiel pagina.

Als eerst had ik dit geschreven:

<img width="800" alt="Screenshot 2025-03-11 at 11 36 45" src="https://github.com/user-attachments/assets/1c9f01ab-445e-427a-9a78-3df3bcafd8d1" />
  
Maar dit was toch fout, ik heb de code van req.session.destroy van [express site](https://expressjs.com/en/resources/middleware/session.html).

Alleen dit werkte niet, omdat hij alleen een scherm aangaf met "pages/profiel". Ik had daarom Chatgpt geraadpleegd en daarbij was ik wel op de juiste weg en moest ik alleen van de req.session.destroy een functie maken. Dit heb ik gedaan en toen zag mijn code er als volgt uit. En dat werkte ook wel!

<img width="800" alt="Screenshot 2025-03-11 at 11 35 06" src="https://github.com/user-attachments/assets/5050c073-c0bb-4932-8a8c-9e48e28f6fe0" />


**_Hoe heb je ze gevalideerd?_**
Dat heb ik simpelweg gedaan door de localhost te openen, een al bestaande account te gebruiken om in te loggen en dan uiteindelijk op het account te klikken en weer op uitloggen en daar weer op account te klikken. 

Voor de gebruiksvriendelijkheid hiervan denk ik dat het wel verstandig is om ook een melding toe te voegen voor de gebruiker om aan te geven dat het uitloggen is gelukt.

#### Multer 
Naast dat ik mij heb gefocust op de database, bcrypt en de sessions heb ik mij ook bezig gehouden met Multer. Deze elementen vind ik zelf allemaal samenhangen met de database, want ook bij Multer heb ik ervoor gekozen om de profielfoto op te slaan in de database. Zodat dat ook terug te vinden is tijdens het inloggen etc.

Later bij het hoofdstuk prototypen lees je ook een uitgebreid verslag over hoe het proces bij Multer bij mij is gegaan. 

Maar in het kort ging het niet zonder slag of stoot. In eerste instantie lukte het mij om het te linken aan de route van account-aanmaak function. Dit ging wel allemaal vlekkeloos. Maar ik was daarna heel erg verward, omdat in plaats van de naam die jij aan je profielfoto had gegeven, die helemaal niet in de database terecht kwam. Maar een reeks aan willekeurige cijfers. Achteraf als ik erop terug kijk is het ontzettend logisch, maar dat heeft te maken met een uniek id die zij aan de foto geven, zodat iedereen die hun profielfoto dezelfde naam hebben gegeven ook hun eigen foto krijgen en niet die van een ander.

Daarnaast kreeg ik ook een aantal foutmeldingen als je een account aan ging maken zonder profielfoto, dat heb ik uiteindelijk opgelost door een placeholder toe te voegen als iemand niks invult.

<img width="500" alt="Screenshot 2025-04-01 at 10 14 20" src="https://github.com/user-attachments/assets/48313615-afa6-4124-8463-fc0d11a46996" />


### Gebruikers analyse
Ook heb ik aan een aantal mensen uit mijn doelgroep vragen gesteld over of zij behoefte hebben aan een applicatie waarbij je kleine artiesten kan vinden. Dit is allemaal terug te lezen in de gezamenlijke wiki. Daarnaast heb ik voor een deel geholpen bij het schrijven van de job stories om die behoefte in kaart te brengen. En heb ik een opsomming gemaakt van de gebruikersbelangen, wat heeft onze applicatie nodig volgens de gebruiker.

Op basis van al deze gegevens heb ik een doelgroep beschreven, wat in eerste instantie vrij kort was en dat heb ik uiteindelijk iets uitgebreid. 


## Conceptualiseren en verbeelden
### Visueel communiceren
Dit heb ik laten zien door de lo-fi een beetje om te toveren naar me-fi schermen, ik heb daarbij mee geholpen en daarbij een aantal ideeën proberen te verbeelden. Zoals het scherm hieronder:

<img width="200" alt="Screenshot 2025-03-04 at 09 36 31" src="https://github.com/user-attachments/assets/4ce7e1c8-eec1-4649-817a-1fed90193ea1" />
<img width="200" alt="Screenshot 2025-03-06 at 11 56 09" src="https://github.com/user-attachments/assets/90b6006c-a59e-4a0d-acfa-10c68c171c95" />

Het is nog niet het definitieve scherm, maar we hebben een begin in het design gemaakt. Ik heb hierbij rekening gehouden met de stijlgids die gemaakt is door Maks. Ook heb ik deze week een beetje het scherm voor het swipen een beetje gevisualiseerd waarvan het een van de mogelijkheden zou kunnen zijn voor onze site.


**_Welke belangen van de eindgebruiker heb je verwerkt in het concept?_**
Ook ben ik deze week bezig geweest met een van de gebruikerseisen toepassen in onze site en dat is het toevoegen van de mogelijkheid om in te loggen en een account aan te maken. Uiteindelijk willen wij in de account de favorieten van de gebruiker kunnen opslaan en heb ik daar een start voor gemaakt, door het inloggen/account aanmaken gereed te maken. 

Ik heb ook een aantal studenten gevraagd over waar zij het liefst naar luisteren of ze behoefte hebben om meer kleine artiesten tegen te komen. Dit was wel het geval, de antwoorden zijn terug te lezen in onze gezamenlijke wiki.

#### Week 8
Na de functie gemaakt te hebben voor het liken en ontliken, ben ik aan de slag gegaan om de styling van de button toe te voegen.

Als laatste heb ik voor het visueel communiceren van de error page een pagina ontworpen met ook een zelf ontworpen afbeelding erin.

Omdat het natuurlijk niet leuk is als de pagina niet tevoorschijn komt is de jukebox verdrietig.
<img width="600" alt="Screenshot 2025-04-03 at 14 47 48" src="https://github.com/user-attachments/assets/f538f369-8411-4ed8-a45d-4cdf50cf65a6" />


## Samen ontwerpen
### Hulp vragen
#### week 4
_**Stel hulpvragen aan je teamleden. Bij welke aspecten van jouw rol heb je hulp nodig?**_
In het begin van deze week had ik ontzettend veel moeite met het begrijpen van de connectie tussen mongo database en daar dan bijvoorbeeld inlog gegevens uit op te halen. Daarom heb ik hulp gevraagd aan Ivo en die heeft mij geholpen, omdat ik er samen met chatGpt al helemaal niet uitkwam. Nu ben ik op een punt dat ik het wel veel beter begrijp dan daarvoor.

Ook bij het toevoegen van deze functies aan ons project hebben Maja en ik samen contact gehad en er waren wat fouten waarbij wij elkaar hebben geholpen om deze fouten op te lossen. Een van de fouten was dat de account aanmaak gegevens helemaal niet naar de database werden gestuurd, een gegeven als undefined terug gegeven werd aan de gebruiker. Wij hebben daarbij echt samen naar het probleem gekeken en zijn wij samen tot een oplossing gekomen.

Soms loop ik simpelweg tegen dingen aan waarbij ik dan zo een tunnelvisie krijg en niet goed kan zien waar het probleem ligt. Op dat soort momenten is het bij mij van belang om gewoon om hulp te vragen. 

#### week 5 of 6 
Deze week zijn Maja en ik samen gaan kijken naar een favorieten functie, om dit toe te voegen aan de code. Het was naar ons idee een best complex iets, dus zijn we meteen samen er naar gaan kijken. 
Wij begonnen eerst net zoals het aanmaken van de van het inloggen met het connecten van de database etc.

<img width="500" alt="Screenshot 2025-03-14 at 10 19 56" src="https://github.com/user-attachments/assets/264d9429-7d99-4f3e-ae94-093565a5ac4f" />

Daarna wilden wij een if else toevoegen met daarin een controle van de volgende dingen:
* bestaat de gebruiker al?
* Heeft de gebruiker al eerder een favoriete toegevoegd aan zijn lijst
Zo niet dan.....
Alleen we zagen door het bomen het bos niet meer, zelf zat ik op de route met het updateOne of insertOne om het aan te passen in de database, maar we miste gewoon een gedeelte en we kwamen er niet meer uit.

Dus hebben we uiteindelijk de hulp van Ivo weer ingeschakeld en die heeft ons in grote lijnen verteld hoe je dit het beste kon aanpakken. 


#### week 8
Deze week heb ik ontzettend veel hulp gevraagd, omdat ik het niet meer zag en ook dingen waar ik simpelweg niet aan gedacht had om te gebruiken tijdens het oplossen van de problemen waar ik tegenaan liep. Zoals waarom de functie van het ontliken niet werkte etc. Dit wilde niet dus ik had het gevraagd en dan bleek het een veranderende waarde te zijn waardoor hij het niet deed. Hier had ik zelf op dat moment echt niet achter kunnen komen.

### Feedback op team 
Wij hebben gezamenlijke overleg de feedback die wij voor elkaar hadden besproken en daar zijn de volgende punten uitgekomen.

* Meer hulp vragen en beter communiceren als iets niet lukt en daarbij initiatief tonen.
* Verdeling had iets anders gekund, omdat de backend wel veel meer was dan de frontend.
* Meer vooraf duidelijk afspreken wie wat gaat doen.
* Voor een volgende Github project gebruik maken van het projectboard zodat we voor elkaar nog meer duidelijkheid kunnen creëren.

Naast het team feedback hebben wij tussendoor ook feedback aan elkaar gevraagd, zo hebben Maja en ik het ook gehad over de slider bij de Tuneder pagina. In eerste instantie was het idee om een dubbele slider te maken om zo een range aan te geven, maar dit lukte niet helemaal en toen kwam ik met het idee om ook gewoon een enkele te doen om in ieder geval mee te beginnen. Dan is de start er en dan kunnen we het altijd nog complexer maken.

## Prototypen en uitwerken
### prototype ontwikkeling
#### week 5 of 6
Een van deze weken ben ik bezig geweest met het toevoegen van Multer aan onze site. Zodat je tijden het inloggen een profielfoto kan toevoegen en het toch wat persoonlijker kan maken. 

De eerste stappen van het toevoegen verliepen goed en gemakkelijk, zoals het downloaden van Multer en het toevoegen aan de code.
Daarna moest het nog werkend gemaakt worden, maar dat lukte niet zo soepel als gedacht. Ik had namelijk als eerst de code een losstaande route gemaakt, waarbij hij constant een foutcode gaf met illegal.... uiteindelijk na het even naast mij neer gelegd te hebben heb ik het opnieuw bekeken en kwam ik tot het inzicht dat ik dit in de route van de andere aanmeld code moest toevoegen. Hieronder zie je de code voor multer die ik heb toegevoegd. 

<img width="500" alt="Screenshot 2025-03-13 at 13 04 00" src="https://github.com/user-attachments/assets/f1606764-f30b-40ea-8099-92a1dff9d0a5" />

Daarna had ik het getest en dit werkte toen vrijwel direct. Alleen kwam de afbeelding nog niet tevoorschijn, maar alleen de link. Plus er kwam een hele rare lange reeks van cijfers en letters in de database te staan.

<img width="500" alt="Screenshot 2025-03-13 at 13 03 52" src="https://github.com/user-attachments/assets/e49f06b2-71fe-4740-ae1d-875508f7730c" />

Na het nagevraagd te hebben, doet Multer dit automatisch dat toevoegen van een unieke code aan de afbeelding, want iedereen kan dezelfde filenaam aan iets geven. 

<img width="500" alt="Screenshot 2025-03-13 at 13 37 45" src="https://github.com/user-attachments/assets/38864681-2fbf-4396-b26b-4f21937cbd5a" />

Zoals ik al zei gaf de afbeelding niet weer in de localhost, ik dacht in eerste instantie dat het te maken had met die rare lange code in de database, dat hij het daardoor niet goed meer kon connecten, maar dat was niet helemaal het geval. Het lag namelijk aan de path die ik had gezet bij de image.

<img width="500" alt="Screenshot 2025-03-14 at 10 16 18" src="https://github.com/user-attachments/assets/e37615e2-e4da-4e26-8811-fb9eeac7ce48" />

Ik wist vooraf niet dat je variabelen en een path lokaal samen kon voegen om zo tot de juiste afbeelding te komen, maar met behulp van Ivo heb ik dit zo opgelost. En nu werkt het wel!!!

<img width="500" alt="Screenshot 2025-03-14 at 10 17 55" src="https://github.com/user-attachments/assets/014c4e14-6b4c-452f-852c-a2b94ede9f2e" />

#### week 6 of 7
Deze week ben ik aan de gang gegaan met de functie opslaan in favorieten. A.d.h.v. een richtlijn die Ivo gegeven had ben ik te werk gegaan.
{img van die instructie}

Deze functie ging echt niet zonder slag of stoot, er waren namelijk ontzettend veel foutmeldingen uit de code die eerst opgelost moest worden en ik merkte daardoor dat ik ook steeds onzekerder werd van de code die ik had geschreven voor de sessions, want ik dacht dat het om een gegeven moment daaraan lag, maar niks was minder waar. Het lag uiteindelijk aan de code die ik had geschreven er waren een aantal syntaxes die niet klopten en op de verkeerde plek stonden of niet goed. 

Ik had namelijk eerst op de plek waar $push stond, $set neergezet en los ervan nog een push ergens gezet alleen op een of andere manier maakte de code daardoor geen contact met de database.
<img width="500" alt="Screenshot 2025-03-18 at 11 57 58" src="https://github.com/user-attachments/assets/6678eea6-d8dc-4b7c-96d8-1f384a2e8fc3" />

Uiteindelijk dat aangepast te hebben stonden er tijdens het testen ontzetten veel arrays ineens in wat niet klopte, maar dat lag aan dat ik die push syntax er 3x in had verstopt wat niet hoort. 

<img width="500" alt="Screenshot 2025-03-18 at 10 35 07" src="https://github.com/user-attachments/assets/f44127a6-53eb-44e0-bf5b-1db0d887a517" />

Uiteindelijk laat hij nu de opgeslagen artiesten allemaal zien. 

<img width="300" alt="Screenshot 2025-03-18 at 16 02 02" src="https://github.com/user-attachments/assets/7c04e6c6-772c-40b7-a960-a00d82c3150a" />
<img width="300" alt="Screenshot 2025-03-18 at 11 58 13" src="https://github.com/user-attachments/assets/68c36011-0dfa-4abf-99e3-b3feeb2eae20" />

Uiteindelijk wilde ik aan de slag gaan met een functie waarbij als je weer op de button klikt dat hij dan ontliked.

#### Week 8
Hier ben ik in week 8 mee verder gegaan. Uiteindelijk op de manier waarop ik het probeerde met de syntaxes uit Mongodb werkte het niet dit was $pull en $push. Uiteindelijk ben ik gegaan voor op basis van advies van Ivo met de syntaxes die we in een van de eerste lessen hebben gehad wat javaScript je meegeeft. 

Dit is met wat moeite gelukt, ik liep namelijk tegen verschillende dingen aan, ik gaf namelijk gegevens mee die konden veranderen gedurende de tijd, dus bleek de database helemaal niet up to date te zijn zodra je de artiest ontlikete. Dus nu heb ik alleen de Id meegegeven van de artiest, want deze verandert niet. 
Alleen hierdoor liep ik weer tegen een ander probleem aan, waarbij de gegeven zoals afbeeldingen en naam niet meer uit de database kan halen, maar dat ik die nu direct vanuit de API moet opvragen. Met heel wat gestruggle heb ik uiteindelijk wel hulp gevraagd aan en Sonja en aan Maja, want Maja die was helemaal op de hoogte van de API.

Daarnaast liep ik ook nog tegen een probleem aan dat als er op de button geklikt werd, zonder dat er ingelogd werd, dat er een foutmelding kwam, zowel in de localhost als in de terminal.
<img width="500" alt="Screenshot 2025-03-26 at 09 59 02" src="https://github.com/user-attachments/assets/8aafcd5c-0247-4b03-9fbf-d1255e3a3ba2" />
Dit was makkelijk op te lossen door een if else te schrijven met als de sessie niet bestaat dat dan de pagina naar het inlogscherm gaat. 

` if (!req.session.user) {`
    `return res.redirect("/inlog"); // Voorkomt fout als er geen sessie is`
  `}`

Na dat eens getest te hebben werkt het inderdaad en word je nu doorverwezen naar het inlog scherm. 

### Documentatie
Daarnaast heb ik ook gewerkt aan de eerst opzet van onze Readme. Hierbij heb ik het voor nu nog globaal gehouden, omdat het nog mogelijk is dat een aantal dingen kunnen veranderen en we uiteindelijk nog kunnen aanvullen.
Ook hou ik wekelijks bij waar ik tegenaanloop en hoe ik dit heb opgelost.

Daarnaast heb ik een opzet geschreven voor de toekomstvisie van onze prototype:
<img width="500" alt="Screenshot 2025-03-31 at 13 45 26" src="https://github.com/user-attachments/assets/eb03e1f3-0338-419b-8963-0c3b891c1a60" /> 

#### **Error handling**

Tijdens een van de lessen kreeg ik een error 404 dat hij de pagina niet kan vinden en ik dacht dat het aan de ejs pagina's kwam. Nu heeft Ivo en Danny hier beide naar gekeken en er was een mogelijke oplossing en dat was om minder te redirecten, dus dat zou dan betekenen dat de hele code omgegooid zou moeten worden. Nu is het zo dat de laatste week al tegemoet gaan en dat het een te veel gedoe gaat worden om dit aan te passen. Ik heb er daarom in overleg met een aantal groepsgenoten ervoor gekozen om dat onderdeel weg te laten, want het is ten slotte iets wat dubbel wordt weergegeven op onze website. 

Na gedacht te hebben verder te kunnen gaan, liep ik tegen exact hetzelfde probleem aan als eerst, namelijk dat hij de pagina gewoon helemaal niet meer kon vinden, maar in dit geval was het bij de Tuneder pagina. 
Uiteindelijk na veel dingen geprobeerd te hebben, met behulp van klasgenoot Maja, maar ook van Ivo kwam ik erachter dat het aan onze error code lag. Uiteindelijk door die aan te passen, gaf hij ook meteen aan wat er fout was. 
<img width="500" alt="Screenshot 2025-03-28 at 08 35 18" src="https://github.com/user-attachments/assets/94b6a409-515e-4fd2-bce2-ee6d1795b7e9" />

Dus uiteindelijk werkte die if else hierboven ook. Uit dit moment heb ik echt ontzettend veel geleerd, want namelijk voor elk probleem in de code is een oplossing en sommige oplossingen zijn gewoon eenmaal niet zo voor de hand liggend.

Dit gaf mij toch ook weer de moed om het voor dat dat andere probleem ook nog een poging te wagen. En dit was succesvol. Ook hierbij was het probleem dat bepaalde elementen not defined waren.
<img width="500" alt="Screenshot 2025-03-28 at 08 51 19" src="https://github.com/user-attachments/assets/e126d67c-31ef-4846-ad8b-074a89923537" />

Daarnaast had ik deze week ook een constante error met daarin dat hij de gehele opgeslagen-artiesten pagina om een of andere reden niet meer op kon halen, dit bleek te komen door onze placeholder op de index pagina, die heeft namelijk geen id vanuit de API omdat het een zelf gemaakte placeholder is. Nu heb ik daar een stukje code voor geschreven, dat als de waarde "" is dat hij dan niks doet met die gegevens, dus ook niet opslaat in de database, waardoor de error eigenlijk wordt voorkomen.

<img width="500" alt="Screenshot 2025-03-27 at 15 45 20" src="https://github.com/user-attachments/assets/731dbf83-9b95-4ac2-a8da-fec6319c9464" />

Als laatste heb ik ook een pagina toegevoegd die tevoorschijn komt zodra hij de pagina niet kan vinden.
<img width="600" alt="Screenshot 2025-04-03 at 14 47 48" src="https://github.com/user-attachments/assets/f47497d9-1cf8-49fc-9753-d74055d50341" />

Na een van tests die ik heb gedaan probeerde het testpersoon om eerst in te loggen in plaats van een account aan te maken. Toen verwees de pagina door naar een witte pagina met "deze gebruiker bestaat niet", dit heb ik opgelost en aangepast zodat het wel gebruiksvriendelijk is en heb ik een pagina bij gemaakt net als de 404 pagina.

<img width="600" alt="Screenshot 2025-04-04 at 09 38 36" src="https://github.com/user-attachments/assets/752bcf7f-bb1a-4510-8246-0d8d94ab3dd2" />


## Evaluatie
In de laatste week van het project hebben wij voor een methode met testplan gekozen om zo zo veel mogelijk feedback en nieuwe iteraties te kunnen maken op onze prototype. Bij mijn test kwam er namelijk uit dat er veel storende en volgens de gebruiker niet logische buttons waren. Hij kon namelijk niet goed de like button vinden en dit is wel een essentieel onderdeel van onze prototype.
Wij zouden dit aan kunnen passen dat het meer lijkt op een button. 

Na het testen hebben we een kleine interview gehouden waar wij nog meer feedback konden krijgen die wij in eerste instantie niet uit de test konden krijgen. Hierbij waren een aantal dingen waar ik zelf ook niet aan gedacht wat wel logisch en handig is om toe te voegen aan de prototype, zoals bijvoorbeel meerdere genres laten zien dan vier, mijn tester die wist bij de eerste vier niet eens wat die genres waren.

## Georganiseerd ontwerpen
### Projectplanning
Wij hebben met elkaar in het begin afgesproken waarbij we gingen werken met issues, waarin ieder de functionaliteit zet en vanuit daar dan een branch maakt om in te werken. Dit was voor mij en hele fijne manier om in te werken, je creeërde eigenlijk een soort afvink lijstje en een mooi overzicht met wat er allemaal nog gedaan moest worden. Uiteindelijk hebben we de issues gekoppeld aan de branches om zo alles van elkaar te scheiden. Hiermee werkte ik voor het eerst dit blok en dat werkte voor de eerste keer wel goed, alleen in het begin liepen we wel tegen een aantal problemen aan. Bijvoorbeeld zodra een issue was gemerged dat je er niet gemakkelijk meer in kon werken, waardoor je een nieuwe issue aan moest maken. Dit zorgde bij mij af en toe wel voor verwarring, met waar staat nu de code, komt de code nu wel goed door etc. uiteindelijk zijn we er goed uitgekomen en is het allemaal gelukt.

Ook hebben we via de groep app aangemaakt waarbij we elkaar af en toe op de hoogte stelde en vragen aan elkaar buiten de lessen konden stellen.

### Verslaglegging
Wij hebben gewoon als groepszijnde wekelijks een beetje onze documentatie aangepast, in het begin meer dan later en daarbij ook de stijlgids en schermen toegevoegd in de team wiki.

## Professioneel ontwerpen
### Zelfreflectie
Tijdens dit project hebben we in een team van vier gewerkt en in het begin ging het naar mijn idee nog wat stroef, omdat heel Github nieuw was en we allemaal met branches begonnen te werken. En waarbij wij voor het eerst een merge conflicten kregen, waarbij we samen hebben gekeken naar de code, wat er verschillend was aan de code. Dat vond ik wel ontzettend fijn.

Ook was in het begin eigenlijk nog lastig wie welke rol zou aannemen qua frontend en backend, maar dat is geleidelijk aan zo gelopen als dat het nu is en dat verliep naar mij idee wel heel fijn. 

Soms vond ik het wel lastig als er weer merges plaats vonden waarbij de code waarin jij zit te werken oude code is en je eigenlijk de meest nieuwe code nodig hebt. Waarbij ik toen gewoon mijn deel dat werkte ook mergede en daarna weer een nieuwe issue aan had gemaakt om de meest actuele code te krijgen. Ik heb er eerlijk gezegd ook niet naar gekeken of er een mogelijkheid is om dit tussentijds ook nog te doen.

#### Gebruik van Chatgpt
Tijdens dit project heb ik veel gebruik gemaakt van Chatgpt en ik heb daardoor ook wel een sterkere mening erover gekregen. Het is natuurlijk heel makkelijk om Chatgpt alles te laten schrijven, maar achteraf begreep ik er niks van. Daarnaast als je een klein vraagje hebt zoals ik eerder in dit verslag ook had over de session codes enzo of dat handig is om in de dotenv te zetten dan weer wel. 

Ik denk dat Chatgpt mij meer problemen heeft bezorgt dan heeft opgelost, waardoor ik de laatste weken van Chatgpt af ben gestapt en de vragen/ problemen die ik had gewoon naar de docent toe te stappen.

### Verantwoordelijkheid nemen
In deze wiki ga je de globale voorbeelden lezen van mijn leerproces en daarbij de keuzes die ik heb gemaakt benoemd. Zoals de keuze waarom wij niet voor Slug hebben gekozen.

### Presenteren 
Tijdens de feedback sessies heb ik mijn werk laten zien en aan de hand van visuele ondersteuning en daarbij benoemd wat ik heb gedaan en waar ik nog aan ga werken.

#### Feedback
Daarnaast heb ik ook feedback gekregen tijdens die online sessies, bijvoorbeeld bij de verslag legging van de persoonlijke wiki daarbij kreeg:
* Een beeld geven bij de persoonlijke wiki hoe ik mij erop heb georiënteerd en wat ik eraan heb gedaan om het te begrijpen.
* Mijn kritische blik/beoordeling op Chatgpt, heeft het mij echt geholpen? 

## Vakkundig ontwerpen
Gedurende dit project ben ik hiermee aan de slag gegaan door mij te focussen op veiligheid in de website door een bcrypt toe te voegen aan onze inlog systeem en door samen met mijn groepsgenoten linter toe te voegen aan ons project.

In de laatste week ben ik toch nog even langs de standaarden gegaan en heb ik gemerkt dat we hadden afgesproken om GEEN gebruik te maken van ; dus deze heb ik nog verwijdert uit de server.js.
<img width="200" alt="Screenshot 2025-04-02 at 10 41 36" src="https://github.com/user-attachments/assets/36e5b59e-c621-49a1-aac1-bb83025db2ce" />

<img width="300" alt="Screenshot 2025-04-02 at 10 42 19" src="https://github.com/user-attachments/assets/d4b65193-ef9d-41bd-b6b9-3fb8028075b6" />

Ook heb ik bij de dynamische pagina's zoals bij het opslaan van de artiesten meteen nagedacht over een dynamische alt-tekst die zich aanpast op basis van de gegeven afbeelding die vanuit de api komt.

<img width="619" alt="Screenshot 2025-04-02 at 12 29 34" src="https://github.com/user-attachments/assets/870d2853-fec9-437d-92fd-d035925e40d8" />




