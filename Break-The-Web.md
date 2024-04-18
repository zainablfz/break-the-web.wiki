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
De FCP van SCPB '22 duurt 0.8s - Dat is op dit moment nog goed en onder 2 seconden.

## Cumulative Layout Shift (CLS)

**Wat is Cumulative Layout Shift en waarom is het belangrijk?**

* CLS meet de visuele stabiliteit van een webpagina door de cumulatieve verspringing van de inhoud te meten.
* CLS-problemen kunnen worden veroorzaakt door ongeoptimaliseerde afbeeldingen, video's, advertenties of andere dynamische inhoud.
* Webontwikkelaars kunnen CLS-problemen oplossen door vaste afmetingen in te stellen en ruimte voor dynamische inhoud te reserveren.

_Conclusie CLS SCPB '22_:
Deze is perfect!

## Largest Contentful Paint (LCP)

**Wat is Largest Contentful Paint en waarom is het belangrijk?**

* Largest Contentful Paint (LCP) meet hoe lang het duurt voordat het grootste visuele element op een webpagina wordt geladen en weergegeven aan de gebruiker.
* LCP is belangrijk omdat het de perceptie van de laadtijd van de pagina door de gebruiker beïnvloedt en een belangrijke rol speelt in de algehele laadtijd van de pagina.
* Het doel is om een zo kort mogelijke LCP-tijd te hebben om de gebruikerservaring te verbeteren.
* Om de LCP-tijd te verbeteren, moeten webontwikkelaars de grootste visuele elementen (afbeeldingen) optimaliseren en de serverreactietijd verminderen.

* Conclusie LCP SCPB'22:
* Zoals je kan zien is de LCP van Freelancers United 2.6s - Dat is te lang! Je zou dit kunnen verbeteren door:

* De afbeeldingen te optimaliseren: Op de website zijn er veel afbeeldingen te zien. Op dit moment is een groot deel hiervan jpg of png. Je zou dit kunnen oplossen door de afbeeldingen om te zetten naar WEBP. Toen ik pas was begonnen bij Freelancers United had ik deze test al uitgevoerd en een groot deel van de afbeeldingen al veranderd naar WEBP.

## Total Blocking Time (TBT)

**Wat is Total Blocking Time en waarom is het belangrijk?**

* Total Blocking Time (TBT) meet hoe lang het duurt voordat de browser van een gebruiker kan reageren op interacties met een webpagina. Dit betekent dat het de tijd meet die nodig is om te reageren op gebruikersacties, zoals het klikken op een knop of het invullen van een formulier.
* TBT is belangrijk omdat het de gebruikerservaring direct beïnvloedt. Als de TBT te lang is, kan dit resulteren in een trage, wat de gebruiker kan frustreren en leiden tot een vervelende ervaring op de website.
* Om de TBT te verbeteren, kunnen webontwikkelaars verschillende tactieken toepassen, zoals het minimaliseren van de hoeveelheid JavaScript op de pagina, het optimaliseren van de serverresponstijd en het verminderen van de tijd die nodig is om scripts uit te voeren.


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


# Muis / Trackpad

Wanneer een gebruiker geen muis/trackpad kan gebruiken, kunnen zij gebruik maken van het tabben door websites heen om toch deze te bekijken. De website van SCPB'22 is redelijk goed doorheen te tabben. De focus state bestaat uit een rode omlijning om het element heen. 

<img width="113" alt="Scherm­afbeelding 2024-04-18 om 13 03 42" src="https://github.com/zainablfz/break-the-web/assets/144009548/da9a84b2-2176-40e8-a158-90ccc6cd390d">
<img width="800" alt="Scherm­afbeelding 2024-04-18 om 13 13 42" src="https://github.com/zainablfz/break-the-web/assets/144009548/1305d9c6-3e32-4a50-b049-d86e50428856">


In de slideshow die op de homepagina staat hebben alle elementen hierin ook een focus state. Alleen wanneer er gefocust wordt op een van de bolletjes in de puntnavigatie ga je niet naar de volgende slide, wat wel jammer is. 
Na deze slideshow moet je een paar keer tabben voordat je naar de nieuwsartikelen gaat, in deze tijd zie je eigenlijk niet waar je momenteel bent. Hierbij heb ik ontdekt dat je aan het tabben bent in het menu (dropdown) en dit dus niet kan zien, dit is eigenlijk ook niet zo'n logische volgorde, aangezien je hier al doorheen moest zijn wanneer je aan het tabben bent in het menu en dit werd toen overgeslagen.
Naast deze aandachtspunten is deze pagina goed te gebruiken zonder muis/trackpad. 
