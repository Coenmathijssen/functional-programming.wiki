## Maandag - 4 nov
Een nieuwe week, een nieuwe opdracht. De aankomende twee weken gaan we echt aan de slag met datavisualisatie. Namelijk in het D3.js framework. De planning is om de eerste twee weken een statische datavisualisatie te maken en deze weken vooral bezig te zijn met het ophalen en opschonen van data. Om vervolgens de laatste twee weken volop bezig te zijn met D3. Vandaag ging het voornamelijk over een concept bedenken, een repo aanmaken en de wiki een beetje bijwerken. 

### Spreker Rick over de opdracht
Rick vertelde over een expositie die eraan komt en waarbij hij onze hulp nodig heeft. Hij zou graag willen tonen aan de bezoekers van de expositie wat de stichting nationaal museum wereldculturen nog meer voor objecten te bieden heeft. Hij zou dus graag een overview hebben waarin dit allemaal naar voren komt. Hier heeft hij een grote muur voor vrijgemaakt. Aan ons dus de taak om **een visualisatie te maken waarbij de gehele collectie naar voren komt en de bezoeker een idee krijgt van wat er nog meer is**

Het is voor ons niet verplicht om deze opdracht aan te houden. We mogen ook een andere interactieve visualisatie maken met behulp van de database van objecten. Na deze informatie ben ik begonnen aan de idee generatie voor deze opdracht. Zie voor mijn concept generatie en uitleg over het gekozen concept [Idee generatie en gekozen idee](https://github.com/Coenmathijssen/functional-programming/wiki/Idee-generatie-en-gekozen-idee)

## Dinsdag - 5 nov
### Uitleg van Danny en Laurens 
Danny en Laurens hebben in de ochtend uitleg gegeven hoe je data kan opschonen. Dit is uitgelegd door middel van een live coding session. Ik vond dit heel nuttig, omdat je door een denkproces wordt heen genomen en direct de achterliggende logica snapt. Daarna werd er nog verteld over het werkelijke verschil tussen Functional en Object-oriented programming. Over dat het beide een soort van filosofie is. Geen van beide zijn goed of fout. Het unieke van Javascript is wel dat je functies kan meegeven als parameters (in een andere functies). Javascript is hier vrij uniek in (in vergelijking tot andere programmeertalen) en hier leent functional programming zich dan weer heel goed voor. Voor een eigen onderzoek en bevindingen hierover, zie [functional vs object-oriented programming](#) 

### Feedback op concept
Vandaag kregen we feedback op ons concept van Cindy en Rick. Aan beide personen heb ik mijn concept voorgelegd, omdat het de opdracht van Rick betreft en mij de feedback van Cindy ook nuttig acht. 

De twee draaiende schijven van de schijf (het 'rad van fortuin') binnen mijn concept zijn een leuk spelelement. Het mooie ervan is is dat het op digitale wijze en fysieke wijze werkt. Het rad kan namelijk ook daadwerkelijk in de vrije ruimte van de expositie staan, waardoor de gebruiker een fysieke en digitale ervaring krijgt van wat er allemaal te zijn zal zijn in de volgende exposities van het museum. 

Nadat ik mijn concept had uitgelegd, kwamen er een aantal verbeterpunten naar boven:
- **Danny**: De objecten op de kaart kunnen allemaal over elkaar heen vallen. Het zou mooi zijn als de bijv. 100 objecten mooi evenredig op de kaart zouden verschijnen. Dit kan ik oplossen door een randomizer over alle objecten binnen de categorie en het tijdsvak van een bepaald gebied te gooien en degene die hier uit komt op de kaart weer te geven. Dit voor alle gebieden en dan ontstaat er een eerlijke verdeling op de kaart.
-**Cindy**: Wij willen graag de mooiste stukken van onze collectie tonen. Misschien is het een idee om voorrang te geven aan objecten die al ooit zijn tentoongesteld. Het nadeel hiervan is dat je dan juist niet alle mogelijkheden van het museum ziet. Daarom heb ik bedacht om er een toggle aan te koppelen. Zo kan je als het ware filteren tussen alle objecten en objecten die al zijn tentoongesteld om mee te laten doen aan het rad.

### Data opschonen oefenen
Na de live coding van Laurens leek het mij een mooie oefening om de studieschuld op te schonen van de dataset de studenten. Hierbij had ik het doel om de 'range', dus bijvoorbeeld tussen 15000 - 20000 schuld, samen te voegen tot een gemiddelde. Ik moet dus twee plekken in de array samenvoegen tot één. Hier ben ik een aantal uur mee bezig geweest en ik kwam er maar niet uit om het goed op te lossen. Ik ben nu wel dichtbij, dus ik ga hier morgen mee verder.

## Woensdag
### Verder met data opschonen oefenen
- Het is mij eindelijk gelukt om de data van studieschuld op te schonen. De data heb ik eerst veranderd in een array. Vervolgens heb ik de string van de studieschuld opgesplitst en heb ik de strings veranderd naar nummers. Toen heb ik deze bij elkaar opgeteld en gedeeld door twee gedaan om het gemiddelde te krijgen. Om daarna de twee arrays samen te voegen tot één array. Zie [oefenen data opschonen](#) voor uitleg met code.

- Verder heb ik de data opgeschoond van de oogkleur. Ik heb de string weer veranderd in een array. Daarna heb ik gecheckt of er een hashtag in zat of niet. Wanneer dit er niet bij zat, heb ik er één voor geplaatst. Ook heb ik alles uppercase gemaakt. Wanneer de input niet valide was, heb ik alles veranderd naar 'wrong input'. Zie [oefenen data opschonen](#) voor uitleg met code.


## Donderdag
### Proberen de query in te laden om te gebruiken in Javascript
Hier ben ik, tot het frustrerende toe,  het gros van de dag mee bezig geweest. Het lukte mij maar niet om de query  goed in te laden. Eerst heb ik geprobeerd de data gewoon als JSON te downloaden vanuit SPARQL. Om dit vervolgens in mijn project te zetten, te parsen en te exporteren als module. Om het daarna te importeren en gebruiken in mijn main.js. Dit bleek niet de beste manier. Dus heb ik geprobeerd de data vanuit de API rechtstreeks in te laden in mijn javascript. Dit lukte na een tijdje, alleen lukte het mij niet om de data vervolgens buiten de functie te gebruiken. Dit bleek omdat de functie gebruik maakt van een promise en dus asynchronous is. Hierdoor kwam de data niet snel genoeg in de variabele. Daarom heb ik er nu voor gekozen om de data telkens door te geven aan een andere functie, om het zo op te schonen.

### API data opschonen
Na het oefenen met de data opschonen van de enquette, was ik er klaar voor om dit toe te passen binnen mijn concept. Voor mijn concept heb ik de data van het jaartal (date) nodig. Helaas is deze data in de database vrij 'vies'. Ik heb samen met Roy een lijstje opgesteld van wat er allemaal gebeuren om de data glad te strijken. Hierbij heb ik het volgende bedacht.

**Algemeen**
- Alles uppercase
- Alle punten weghalen
- Alle haakjes weg
- Alle spaties weghalen
- Alle CA weghalen
- [*1] weghalen
- “Voor “ weghalen

**Gemiddelde twee jaartallen (2019 - 2020)**
- Breken op streepje obv karakters & charAt(5) = “-”
- Als dit klopt voer splitStringCalcAverage functie uit

**Eeuw**
Eeuw v.Chr. weghalen
- 5e eeuw v.Chr.

Eeuw weghalen met tweejaartallen
- 9e-20e eeuw

Eeuw weghalen met een jaartal
- 19e eeuw

Daarna moeten er nog meer dingen gebeuren, maar voor nu is dit een mooi lijstje om mee te beginnen. Wanneer alle data opgeschoond is, ga ik het gemiddelde van het tijdvak berekenen. Zodat er één jaartal uitkomt. Deze ga ik vervolgens filteren met het jaartal wat is gedraaid. Bekijk [API data opschonen](#) voor meer info hierover

## Vrijdag
### Wiki bijgewerkt
Vandaag heb ik een groot deel van de dag besteed om mijn wiki op orde te brengen. Ik merk dat ik het moeilijk vindt om dit bij te houden, omdat ik heel erg gefocust ben op het coderen. Dus ook vandaag moest ik dit weer even inhalen. Ik heb moeilijke onderwerpen beter toegelicht en mijn logboek aangevuld.

### Voortgangsgesprek Danny en Laurens
Wheel of fortune met d3 maken, anders te karig. Wees concreet met wat gevisualiseerd gaat worden: lang en long laten kloppen op een vlak, eerlijke verdeling per gebied, etc.
