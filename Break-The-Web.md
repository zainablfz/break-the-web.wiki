Ik heb ervoor gekozen om de website van mijn de voetbalclub in mijn dorp te testen op performance. 

# Performance Test

### Desktop

De website heeft een score van 55 voor desktop versie. Dit is niet heel slecht, maar hier kan zeker verbetering in komen. 
<img width="872" alt="Scherm­afbeelding 2024-04-17 om 14 55 57" src="https://github.com/zainablfz/break-the-web/assets/144009548/b411f8ec-dcb5-48d7-a8c5-35e6a9da9df6">


***


### Mobiele versie 

De website heeft een score van 54 voor mobiele versie. Het scheelt niet veel van de desktop versie. Dit is, zoals voor de desktop versie, niet heel slecht, maar hier kan zeker verbetering in komen. 

<img width="881" alt="Scherm­afbeelding 2024-04-17 om 15 06 11" src="https://github.com/zainablfz/break-the-web/assets/144009548/ec09d61e-9426-438f-8395-e119712f8bdc">


***

# Uitleg van de performance termen

## First Contentful Paint (FCP)

**Wat is First Contentful Paint en waarom is het belangrijk?**

* First Contentful Paint (FCP) is een metrische statistiek die meet hoe lang het duurt voordat het eerste visuele element op een webpagina wordt geladen en weergegeven aan de gebruiker.
* FCP is belangrijk omdat het een belangrijk onderdeel is van de algehele laadsnelheid van de pagina en een grote impact kan hebben op de gebruikerservaring.
* Het doel is om een zo kort mogelijke FCP-tijd te hebben om de gebruikerservaring te verbeteren en de kans te vergroten dat de bezoeker langer op de website blijft.
* Over het algemeen wordt een FCP-tijd van minder dan 2 seconden als goed beschouwd.

_Conclusie FCP SCPB '22_:
De FCP van SCPB '22 duurt 1.9s - Dat is op dit moment net goed, maar hier kan zeker nog verbetering in komen.

## Cumulative Layout Shift (CLS)

**Wat is Cumulative Layout Shift en waarom is het belangrijk?**

* CLS meet de visuele stabiliteit van een webpagina door de cumulatieve verspringing van de inhoud te meten.
* CLS-problemen kunnen worden veroorzaakt door ongeoptimaliseerde afbeeldingen, video's, advertenties of andere dynamische inhoud.
* Webontwikkelaars kunnen CLS-problemen oplossen door vaste afmetingen in te stellen en ruimte voor dynamische inhoud te reserveren.

_Conclusie CLS SCPB '22_: Heeft een score van 0, deze is perfect!

## Largest Contentful Paint (LCP)

**Wat is Largest Contentful Paint en waarom is het belangrijk?**

* Largest Contentful Paint (LCP) meet hoe lang het duurt voordat het grootste visuele element op een webpagina wordt geladen en weergegeven aan de gebruiker.
* LCP is belangrijk omdat het de perceptie van de laadtijd van de pagina door de gebruiker beïnvloedt en een belangrijke rol speelt in de algehele laadtijd van de pagina.
* Het doel is om een zo kort mogelijke LCP-tijd te hebben om de gebruikerservaring te verbeteren.
* Om de LCP-tijd te verbeteren, moeten webontwikkelaars de grootste visuele elementen (afbeeldingen) optimaliseren en de serverreactietijd verminderen.

* Conclusie LCP SCPB'22:
* Zoals je kan zien is de LCP van SCPB'22 17.3s - Dat is veels te lang! Je zou dit kunnen verbeteren door:

* De afbeeldingen te optimaliseren: Op de website zijn er veel afbeeldingen te zien. Op dit moment is een groot deel hiervan jpg of png. Je zou dit kunnen oplossen door de afbeeldingen om te zetten naar WEBP. Toen ik pas was begonnen bij Freelancers United had ik deze test al uitgevoerd en een groot deel van de afbeeldingen al veranderd naar WEBP.

## Total Blocking Time (TBT)

**Wat is Total Blocking Time en waarom is het belangrijk?**

* Total Blocking Time (TBT) meet hoe lang het duurt voordat de browser van een gebruiker kan reageren op interacties met een webpagina. Dit betekent dat het de tijd meet die nodig is om te reageren op gebruikersacties, zoals het klikken op een knop of het invullen van een formulier.
* TBT is belangrijk omdat het de gebruikerservaring direct beïnvloedt. Als de TBT te lang is, kan dit resulteren in een trage, wat de gebruiker kan frustreren en leiden tot een vervelende ervaring op de website.
* Om de TBT te verbeteren, kunnen webontwikkelaars verschillende tactieken toepassen, zoals het minimaliseren van de hoeveelheid JavaScript op de pagina, het optimaliseren van de serverresponstijd en het verminderen van de tijd die nodig is om scripts uit te voeren.

## Uitleg en verbeterpunten
Hier heb ik uitgelegd wat de punten zijn die uit de diagnostische gegevens zijn gekomen en hoe je deze kan verbeteren. 

<img width="700" alt="Scherm­afbeelding 2024-04-18 om 13 38 40" src="https://github.com/zainablfz/break-the-web/assets/144009548/2907911e-0706-4d6d-99a9-992c94a561d4">


***

* **De impact van code van derden beperken**: Dit verwijst naar de invloed van externe code, zoals scripts van advertentienetwerken of analyseservices, op de laadtijd van de pagina. Als deze externe scripts de primaire thread blokkeren, kan dit leiden tot vertragingen in het laden van de pagina. Het beperken van de impact van code van derden omvat het kritisch evalueren en beheren van welke externe scripts worden geladen en hoe ze worden geïmplementeerd om de prestaties van de website te optimaliseren.
* **Verwijder bronnen die de weergave blokkere**n: Dit verwijst naar bronnen zoals render-blokkerende scripts en CSS die de weergave van de pagina vertragen omdat ze synchroniseerbaar zijn met de weergave van de pagina. Door deze blokkerende bronnen te verwijderen of te optimaliseren, kan de paginalaadprestatie verbeteren, waardoor gebruikers sneller toegang krijgen tot de inhoud van de pagina.
* **Beperk niet-gebruikte CSS**: Dit verwijst naar CSS-regels die niet worden gebruikt om de stijl van de pagina te definiëren. Ongebruikte CSS-regels toevoegen onnodige overhead aan de paginalaadprestaties. Door niet-gebruikte CSS-regels te identificeren en te verwijderen, kan de bestandsgrootte van de pagina worden verminderd, waardoor de laadtijd wordt verkort.
* **Lever afbeeldingen in moderne indelingen**: Moderne afbeeldingsindelingen zoals WebP bieden kleinere bestandsgroottes met behoud van kwaliteit in vergelijking met traditionele formaten zoals JPEG en PNG. Door afbeeldingen in moderne indelingen te leveren, kan de totale bestandsgrootte van de pagina worden verminderd, waardoor de laadtijd wordt verkort.
* **Geef afbeeldingen het juiste formaat**: Het serveren van afbeeldingen in de juiste afmetingen voorkomt onnodige schaling door de browser, wat de laadtijd van de pagina kan vertragen. Door afbeeldingen te optimaliseren voor de juiste afmetingen, kan de totale bestandsgrootte worden verminderd en de laadtijd worden verkort.
* **Beperk niet-gebruikt JavaScript**: Dit verwijst naar JavaScript-code die niet wordt gebruikt om de functionaliteit van de pagina te ondersteunen. Ongebruikt JavaScript toevoegen onnodige overhead aan de paginalaadprestaties. Door niet-gebruikte JavaScript-code te identificeren en te verwijderen, kan de bestandsgrootte van de pagina worden verminderd, waardoor de laadtijd wordt verkort.
* **Verklein JavaScript**: Gecomprimeerd JavaScript heeft een kleinere bestandsgrootte en laadt sneller dan niet-gecomprimeerde JavaScript. Door JavaScript-bestanden te verkleinen en te comprimeren, kan de totale bestandsgrootte van de pagina worden verminderd, waardoor de laadtijd wordt verkort.
* **Afbeelding voor Grootste weergave met content (LCP) vooraf laden**: Door de afbeelding die de grootste weergave met content (LCP) beïnvloedt vooraf te laden, kan de laadtijd van de pagina worden verbeterd. Dit zorgt ervoor dat de LCP-afbeelding snel wordt weergegeven wanneer de pagina wordt geladen, wat de algehele gebruikerservaring verbetert.


***

### Hoe kan je dit verbeteren?

* **De impact van code van derden beperken**:
* Identificeer welke externe scripts en services de primaire thread blokkeren en beoordeel of ze essentieel zijn voor de functionaliteit van de website.
* Overweeg alternatieven zoals het gebruik van asynchrone of uitgestelde laden voor niet-kritieke externe scripts.
* Implementeer lazy loading voor externe scripts die niet onmiddellijk nodig zijn voor de initiële paginalaadprestaties.
* **Verwijder bronnen die de weergave blokkeren**:
* Analyseer de kritieke render-pad van de pagina om te identificeren welke bronnen de weergave blokkeren.
* Optimaliseer de volgorde van CSS- en JavaScript-lading om render-blokkerende bronnen te minimaliseren.
* Overweeg het gebruik van het async of defer attribuut voor scripts om ze asynchroon te laden zonder de weergave te blokkeren.
* **Beperk niet-gebruikte CSS**:
* Ongebruikte CSS-regels identificeren en verwijderen.
* Overweeg het toepassen van CSS op specifieke pagina's of elementen in plaats van het toevoegen van algemene regels die mogelijk niet worden gebruikt.
* **Lever afbeeldingen in moderne indelingen**:
* Converteer afbeeldingen naar moderne formaten.
* Implementeer een fallback-strategie voor browsers die geen moderne afbeeldingsindelingen ondersteunen, bijvoorbeeld door JPEG- of PNG-versies van afbeeldingen aan te bieden.
* **Geef afbeeldingen het juiste formaat**:
* Schaal afbeeldingen naar de juiste afmetingen voordat ze worden geüpload naar de server.
* Voeg de width en height attributen toe aan afbeeldingselementen om de lay-outstabiliteit te verbeteren en onnodige schaling door de browser te voorkomen.
* **Beperk niet-gebruikt JavaScript**:
* Identificeer en verwijder niet-gebruikte JavaScript-bestanden en functies met behulp van tools voor code-analyse.
* Maak gebruik van code splitting om alleen de JavaScript-code te laden die nodig is voor specifieke pagina's of functionaliteit.
* **Verklein JavaScript**:
* Vermijd het gebruik van niet-essentiële opmaak in JavaScript-code en optimaliseer waar mogelijk de code.
* **Afbeelding voor Grootste weergave met content (LCP) vooraf laden**:
* Identificeer de afbeelding die de grootste weergave met content (LCP) beïnvloedt en laad deze vooraf met behulp van het preload attribuut.
* Overweeg om belangrijke afbeeldingen die de LCP beïnvloeden bovenaan de pagina te plaatsen om hun laadtijd te minimaliseren.

# Kleur & Kleurenblindheid

Ik heb de website getest op kleurcontrast. Op deze website wordt in de header en de heading van de artikelen gebruik gemaakt van rode tekst en wit achtergrond en andersom. Hierbij is het contrast voor normale tekst niet groot en slaagt dit dus niet voor 'AAA' volgens WCAG. 

<img width="476" alt="Scherm­afbeelding 2024-04-17 om 20 34 01" src="https://github.com/zainablfz/break-the-web/assets/144009548/4dab8e2f-e1f3-4c74-aac8-82b2528cb7a8">
<img width="472" alt="Scherm­afbeelding 2024-04-17 om 20 28 10" src="https://github.com/zainablfz/break-the-web/assets/144009548/1963b985-e981-4bf2-a0ea-c364850fa036">

## Kleurenfilters mac instellingen

De kleurenfilters in de Mac-instellingen zijn een toegankelijkheidsfunctie die ontworpen is om gebruikers te helpen die moeite hebben met het onderscheiden van bepaalde kleuren of die baat hebben bij het aanpassen van het kleurenpalet van het scherm om comfortabeler te kunnen werken. Deze functie is met name handig voor mensen met kleurenblindheid of andere visuele beperkingen.

Er zijn verschillende filters beschikbaar, waaronder:

* **Grijstinten**: Dit filter converteert het kleurenpalet van het scherm naar grijstinten, waardoor het contrast verbetert en tekst gemakkelijker leesbaar wordt voor sommige gebruikers.
* **Rood/groen-filter**: Dit filter past de kleurweergave aan om de verschillen tussen rood en groen te vergroten, waardoor mensen met protanopie (moeite met het onderscheiden van rood en groen) of deuteranopie (moeite met het onderscheiden van rood en groen) geholpen worden.
* **Groen/rood-filter**: Dit is het omgekeerde van het vorige filter, ontworpen voor mensen met protanomalie of deuteranomalie, waarbij de verschillen tussen groen en rood worden vergroot.
* **Blauw/geel-filter**: Dit filter is nuttig voor mensen met tritanopie (moeite met het onderscheiden van blauw en geel), omdat het de kleurweergave aanpast om de verschillen tussen blauw en geel te vergroten.
* **Aangepaste kleurfilter**: Dit filter biedt meer aanpassingsmogelijkheden, waaronder de mogelijkheid om de tint en intensiteit van specifieke kleuren aan te passen aan de behoeften van de gebruiker.


***

### Grijstinten

Zo ziet de website eruit met het grijstinten kleurfilter:

<img width="1117" alt="Scherm­afbeelding 2024-04-18 om 14 08 27" src="https://github.com/zainablfz/break-the-web/assets/144009548/ae92e8b7-5e86-4679-9dee-d6cb4990d26a">

***


### Rood/groen filter (protanopia)

Zo ziet de website eruit met het rood/groen kleurfilter:

<img width="1118" alt="Scherm­afbeelding 2024-04-18 om 14 14 22" src="https://github.com/zainablfz/break-the-web/assets/144009548/cdb8f4bf-41cb-4e94-981d-c1088c75b281">


***


### Groen/rood filter (deuteranopia)

Zo ziet de website eruit met het groen/rood kleurfilter:

<img width="1121" alt="Scherm­afbeelding 2024-04-18 om 14 13 53" src="https://github.com/zainablfz/break-the-web/assets/144009548/7c756b9b-413e-4ba2-abb1-137d6447716c">

***


### Blauw/geel filter (tritanopia)

Zo ziet de website eruit met het blauw/geel kleurfilter:

<img width="1105" alt="Scherm­afbeelding 2024-04-18 om 14 16 20" src="https://github.com/zainablfz/break-the-web/assets/144009548/3225ff70-589c-4a0a-a01c-749859800ebb">

***


### Kleurtint

Zo ziet de website eruit met het kleurtint filter:

<img width="1118" alt="Scherm­afbeelding 2024-04-18 om 14 14 39" src="https://github.com/zainablfz/break-the-web/assets/144009548/f10d398d-8b2d-4499-878d-808b3f41bf7d">

***


# Muis / Trackpad

Wanneer een gebruiker geen muis/trackpad kan gebruiken, kunnen zij gebruik maken van het tabben door websites heen om toch deze te bekijken. De website van SCPB'22 is redelijk goed doorheen te tabben. De focus state bestaat uit een rode omlijning om het element heen. 

<img width="113" alt="Scherm­afbeelding 2024-04-18 om 13 03 42" src="https://github.com/zainablfz/break-the-web/assets/144009548/da9a84b2-2176-40e8-a158-90ccc6cd390d">
<img width="800" alt="Scherm­afbeelding 2024-04-18 om 13 13 42" src="https://github.com/zainablfz/break-the-web/assets/144009548/1305d9c6-3e32-4a50-b049-d86e50428856">


In de slideshow die op de homepagina staat hebben alle elementen hierin ook een focus state. Alleen wanneer er gefocust wordt op een van de bolletjes in de puntnavigatie ga je niet naar de volgende slide, wat wel jammer is. 
Na deze slideshow moet je een paar keer tabben voordat je naar de nieuwsartikelen gaat, in deze tijd zie je eigenlijk niet waar je momenteel bent. Hierbij heb ik ontdekt dat je aan het tabben bent in het menu (dropdown) en dit dus niet kan zien, dit is eigenlijk ook niet zo'n logische volgorde, aangezien je hier al doorheen moest zijn wanneer je aan het tabben bent in het menu en dit werd toen overgeslagen.
Naast deze aandachtspunten is deze pagina goed te gebruiken zonder muis/trackpad. 
