## Maandag
### Twee lectures in Amsterdam
Vandaag moesten we in Amsterdam zijn. Namelijk om twee gastcolleges bij te wonen. Deze waren absoluut interessant. De eerste ging echt over het proces wat je moet doorlopen om tot datavisualisaties te komen. Dit is een proces waarbij je telkens weer terug moet denken. De tweede ging over een freelancer die datavisualisaties maakte. Dit was meer interessant om te zien wat er mogelijk is, dan dat het direct enorm nuttig was. Zo heeft hij veel visualisaties gedaan voor de gemeente Amsterdam. Als voorbeeld had hij een spel bedacht waarbij je moet raden op welke plek in Amsterdam de foto was gemaakt. Vervolgens had hij deze data gevisualiseerd door weer te geven hoe ver mensen er gemiddeld vanaf zitten. Twee leuke lectures dus.

### Uitleg over SVG en D3
#### SVG
Hierna kregen we van Laurens een uitgebreide uitleg over SVG en D3. Eerst werd er uitgelegd hoe SVG's zijn opgebouwd en hoe je dit kan manipuleren. Eigenlijk zijn SVG's wiskundige berekeningen om een (visueel eenvoudige) afbeelding weer te geven. Omdat de afbeelding berekend wordt, kan je deze oneindig schalen zonder in te leveren op kwaliteit. Na deze uitleg kregen we de opdracht om zelf te gaan 'tekenen' met SVG. Zo heb ik gespeeld met vierkanten: het roteren, de plaatsing en de kleur hiervan. 
```html
<svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
  <rect x="0" y="0" width="100%" height="100%" fill="black"/>
  <rect x="0" y="0" width="50%" height="50%" fill="yellow"/>
  <rect x="50" y="50" width="50%" height="50%" fill="blue"/>
  <rect x="25" y="25" width="25%" height="25%" fill="green"/>
  <rect x="50" y="50" width="25%" height="25%" fill="purple"/>
  <rect x="44" y="44" width="12.5%" height="12.5%" fill="orange"/ transform = "translate(-10, 3.8) rotate(45 60 60)">
    <rect x="44" y="44" width="12.5%" height="12.5%" fill="red"/ transform = "translate(-10, 3.8) rotate(45 60 60)">
  <circle cx="50%" cy="50%" r="4" fill="white"/>
</svg>
```

#### D3
Daarna kregen we uitleg over D3. Laurens deed voor hoe de syntax eruit ziet. Hoe je elementen kan aanmaken, selecteren en kan manipuleren. D3 maakt SVG's voor je, die je volledig kan controleren. De syntax ziet er moeilijk uit, maar wanneer je dit eenmaal door hebt is het een enorm handige tool. Er wordt niet van ons verwacht om vanaf scratch D3 te schrijven, maar om voorbeelden te gebruiken en deze aan te passen naar je eigen use case. Ik ben hier vandaag verder niet zelfstandig mee bezig geweest, omdat mijn data nog verre van opgeschoond is.

## Dinsdag 
### Data opschonen
#### Map vs forEach
Vandaag ging ik weer vol goede moed verder met het opschonen van de data. Eerst gebruikte ik forEach om door mijn data heen te loopen. Ik kwam er in de ochtend achter dat dit eigenlijk helemaal niet handig is. Dit komt door twee fundamentele redenen:

1. Ik wil de data écht net maken. Dat betekent dat ik het object van elk element ook veel 'schoner' wil weergeven. Nu staan er namelijk allemaal properties in die voor mij helemaal niet relevant zullen zijn. Daarnaast wil ik properties toevoegen, bijvoorbeeld om te kunnen zien of de data voor Christus is of niet. Dit maakt namelijk heel veel uit bij het opschonen. Ik kan natuurlijk geen properties toevoegen, dus dit moet anders.
2. De data moet functioneel worden aangepast. Ik wil er voor zorgen dat de aangepaste data in een nieuwe array komt, zodat ik de oude niet aanpas. Dit is functioneler (geen side-effect) en handiger om gescheiden te houden. Daarnaast kan ik bovenstaande dan ook doen. 

Daarom heb ik er voor gekozen om .map te gebruiken ipv forEach. Hierdoor klopte mijn structuur grotendeels niet meer en dus moest ik dit allemaal omvormen. Dit heeft veel tijd gekost, maar werkt uiteindelijk veel beter. Nu pas ik verschillende functies toe. De data die hieruit gereturned wordt, koppel ik aan de nieuwe properties van het nieuwe object binnen de map. Uiteindelijk return ik telkens dit object in de map, waardoor een nieuwe array gevormd wordt met de scone data.

#### cleanCharacter
Verder heb ik vandaag de data verder opgeschoond. Ik heb een cleanCharacter functie geschreven, waarbij alle gekke karakters (zoals ., ), (, en /) heb omgeschreven. Ik heb alle rare tekens vervangen voor een lege string. De '/' heb ik vervangen door een '-', omdat ik het allemaal in een consistent format wil hebben. Dit gebeurd allemaal op een functionele manier.

#### Voor en na Christus
Daarna heb ik alle 'BC' (voor Christus) en 'AD' (na Christus) aangepakt. In deze functie replace ik deze woorden met een lege string als ze voorkomen. Daarnaast maak ik een property aan in het object waarbij ik aangeef dat voor of na Christus true is voor deze objecten. Dit ga ik later nodig hebben:
```javascript
if (itemDate.value.includes('BC')) {
    itemDate.bc = true
    itemDate.value = itemDate.value.replace('BC', '')
  }
etc.
```
De overige objecten krijgen de properties 'bc' en 'ad' als false mee. 

#### Eeuwen vervangen
Als laatste vandaag heb ik alle dingen vervangen waar eeuw in staat. Ik heb de woorden 'eeeuw', 'eeuw' en 'century' vervangen door een lege string. Om vervolgens weer een property toe te voegen met century: true. Bij alle objecten waar deze woorden niet in staan, krijgen de century: false property. Dit wederom omdat ik dit later nodig ga hebben.

## Woensdag
### Laatste fase data opschonen
In deze laatste fase van de data opschonen heb ik nog een hoop gedaan. Eerst heb ik alle '/' vervangen met een '-'. Daarna heb ik de valide data samengevoegd Wanneer de data het formaat dd-mm-jjjj, mm-dd-jjjj, d-m-jjjj, m-d-jjjj, etc. heeft, heb ik de data gesplit op de streepjes. Vervolgens heb ik alleen het jaartal gehouden en de rest weggegooid. Wanneer de data het format jjjj-jjjj heeft, heb ik dit weer gesplit op het streepje. Daarna heb ik het gemiddelde berekent en de twee strings samengevoegd tot één met dit gemiddelde met behulp van twee functies. Vervolgens heb ik alle karakters, behalve cijfers, uit elke string gegooid. Ik heb alle strings daarna met een functie omgegooid naar nummers. Om als laatste te checken of de overgebleven getallen een jaartal zijn: dus bijvoorbeeld 1900. Alle data die ik niet heb kunnen omvormen heb ik weggefilterd uit de array met filter. Ik kwam uiteindelijk uit op een succesvol conversie-ratio van 83%. 

Check de [SPARQL data opschonen](#) voor een uitgebreide breakdown van de code. 

Ik had graag nog meer willen opschonen, maar de data van de jaartallen is te divers en complex om binnen dit tijdsbestek allemaal om te vormen. Ik heb nu de keuze gemaakt om eindelijk met D3 te beginnen. Dit is tenslotte het belangrijkste van de opdracht.

### Werken met D3
#### Oefenen met de syntax en exploreren
Ik begon met het leren begrijpen van de structuur en syntax van D3. Ik ben begonnen met twee tutorials over D3. Één beginners introductie video en één iets complexere. 
- [Introductie van D3](https://www.youtube.com/watch?v=C4t6qfHZ6Tw&t=710s)
- [Update pattern van D3](https://www.youtube.com/watch?v=IyIAR65G-GQ&list=PL9yYRbwpkykvOXrZumtZWbuaXWHvjD8gi&index=12)

Een aantal aantekeningen hiervan:
```javascript
// Selecteert de eerste die d3 vindt
d3.select()

// Selecteert ze allemaal
d3.selectAll()

// Met style kan je kleur aanpassen
d3.select('h1').style('color', 'red')
// Class toevoegen
.attr('class', 'heading')
// Textcontent veranderen
.text('updated h1 tag')

// Appenden van een elementen
d3.select('body')
.append('p')
.text('hoi')

d3.select('body')
  .selectAll('p')
  // De data koppelen aan D3
  .data(finalArray)
  .enter()
  .append('p')

  // Een functie om de data weer te geven
  .text(function(d) { return d.date})
```

Vervolgens ben ik globaal door de documentatie gaan lezen, om de syntax nog een beetje beter te begrijpen. Na deze theorie te hebben gevolgd, was het tijd voor actie. Ik ben begonnen met oefenen door een hele simpele bar-chart te maken. Deze is er als volgt uitgekomen:
```javascript
let dataset = [80, 100, 56, 120, 180, 30, 40, 120, 160]
  let svgWidth = 500, svgHeight = 300, barPadding = 5
  let barWidth = (svgWidth / dataset.length)

  let svg = d3.select('svg')
    .attr('width', svgWidth)
    .attr('height', svgHeight)

  let barChart = svg.selectAll('rect')
    .data(dataset)
    .enter()
    .append('rect')
    .attr('y', function (d) {
      return svgHeight - d
    })
    .attr('height', function (d) {
      return d
    })
    .attr('width', barWidth - barPadding)
    .attr('transform', function (d, i) {
        var translate = [barWidth * i, 0]
        return `translate(${translate})`
    })
```

Hierbij heb ik een array met random waardes. Ik zet een width en height van m'n canvas (de SVG). Dan bereken ik de breedte van elke bar door de breedte van de svg te delen door de hoeveelheid items in de array. Dan koppel ik de width en height, koppel ik de de array aan de D3 data, en ga ik niet bestaande rectangles appenden. De y as wordt berekend door de svgHeight min de data te doen. De height is dan gewoon de data. Vervolgens maak ik de width van de staven de barWidth, min de padding. Daarna transform ik de staven even ver als dat ze breed zijn (met een loop).

#### D3 toepassen voor mijn eigen project
Voor mijn concept moet ik van de verschillende objecten de foto weergeven op de kaart (om later met hover nog titel en description te laten zien). Hiervoor kan ik het voorbeeld van Laurens perfect gebruiken. Ik heb deze gekopiëerd en heb een eigen 'VizHub' gemaakt. Ik heb het voorbeeld gekopiëerd en ben begonnen met dit lichtelijk aanpassen. Ik heb de stijling nu ietwat aangepast en heb mijn eigen query ingeladen. Ik moet nog fixen dat er foto's worden weergegeven in plaats van cirkels. Ook moet ik de opgeschoonde data nog gebruiken. Dit komt nu nog rechtstreeks van de query. Hier ga ik morgen mee verder.

<img width="641" alt="Screenshot 2019-11-13 at 17 25 19" src="https://user-images.githubusercontent.com/43337909/68783021-9f609c00-063a-11ea-9572-18ead4656376.png">

## Donderdag
### Format opgeschoonde data optimaliseren
Ik had de data al netjes opgeschoond, alleen is deze nog niet netjes opgeslagen in mijn nieuwe array. Er stonden nog onnodige properties in en bepaalde properties ontbraken. Daarom heb ik nu mijn eigen query gebruikt. Hiervoor gebruikte ik een query die alles ophaalt, om zo alle mogelijke 'vieze' data te kunnen bekijken en opschonen. Voor mijn query heb ik een afbeelding, land, long, lat, titel, description en categorie nodig. Mijn format ziet er hierdoor als volgt uit:

<img width="821" alt="Screenshot 2019-11-14 at 12 57 53" src="https://user-images.githubusercontent.com/43337909/68855433-7e518700-06de-11ea-802f-f46196294abb.png">

Dit heb ik gedaan door na mijn map functie een object te returnen met de nieuwe (bewerkte) data. Voor die bewerkte data heb ik allemaal functies uitgevoerd om het op te schonen. Zie hiervoor het kopje 
[API data opschonen](https://github.com/Coenmathijssen/functional-programming/wiki/API-data-opschonen)

Mijn map opzet voor het nieuwe object ziet er als volgt uit:
```javascript
let newData = fetchedData.map(item => {
    let itemDateValue = item.date.value
    
    // ALLEMAAL FUNCTIES...

    return {
      id: item.cho.value,
      image: item.imageLink.value,
      title: item.title.value,
      description: item.desc.value,
      year: item.date.value,
      dateInfo: {
        type: item.date.type,
        bc: item.date.bc,
        ad: item.date.ad,
        century: item.date.century
      },
      country: item.placeName.value,
      geoLocation: {
        long: item.long.value,
        lat: item.lat.value
      }
    }
```

### Verder met D3
Vandaag ben ik ook weer verder gegaan met het werkend krijgen van D3 voor mijn concept. Ik ben hiervoor weer doorgegaan met het voorbeeld van Laurens. Mijn eerste doel was om plaatjes weer te geven in plaats van cirkels (nog niet vanuit mijn eigen data, dat is stap 2). Na lang proberen kwam ik erachter dat een foto kan doorgeven door middel van de xlink:href in een attr. Zo kan je dus de cirkel vervangen door een foto. 
```javascript
svg
        .selectAll('circles')
        .data(results)
        .enter()
        .append('image')
        //.attr('class', 'img')
        .attr('cx', function(d) {
          return projection([d.long, d.lat])[0]
        })
        .attr('cy', function(d) {
          return projection([d.long, d.lat])[1]
        })
        .attr('r', '5px')
        .attr('xlink:href', 'TESTAFBEELDING')
        .attr('width', 200)
        .attr('height', 200)
```

De foto's werden nu wel getoond, alleen niet in de map weergegeven. Na weer een frustrerende Google zoektocht kwam ik erachter dat 'cx' en 'cy' attributen alleen werken bij cirkels (vandaar de c). Wanneer je dit weghaalt, komt de foto op de plek waar het specifieke object vandaan komt. Dit werkt nu dus! De vervolg stap is om de echte foto weer te geven, in plaats van een stock foto. Dit was opzich vrij simpel om te doen. Door de 'TESTAFBEELDING' te vervangen vervangen met een functie. In deze functie zorg ik dat de data van de image voor elk project wordt doorgegeven in de href. Let wel, dit is nog niet mijn opgeschoonde array. De properties gaan dus nog veranderen. Dit werkt als volgt:
```javascript
.attr('xlink:href', d => d.imageLink.value)
``` 

### D3 werkend krijgen met de opgeschoonde data
D3 werkt nu goed met het voorbeeld van Laurens, maar nu moet ik het nog werkend krijgen met mijn eigen opgeschoonde dataset. Ik vind het altijd moeilijk om zulke grote stukken code samen te voegen, omdat ik er snel een handje van heb om het overzicht kwijt te raken. Ook nu gebeurde dit weer. Ik wist eerst even niet wat nou waar moest en wanneer ik de data beschikbaar kon stellen. Na het even uit te tekenen kwam ik erachter dat in de laatste .then in de promise de opgehaalde data wordt gebruikt met D3. Het was dus een kwestie om in de laatste .then de functie op te roepen om de de data op te schonen. In de parameters geef ik dan de gefetchde data mee.
```javascript 
function plotLocations() {
  fetch(endpoint +"?query="+ encodeURIComponent(query) + "&format=json")
    .then(res => res.json())
  	.then(json => {
      let fetchedData = json.results.bindings

      fetchedData.forEach(item => {
        item.imageLink.value = item.imageLink.value.replace('http', 'https')
      })
      return fetchedData
    })
    .then(fetchedData => {
    	let newData = cleanDataYear(fetchedData)

    
    	console.log('data: ', newData)
      
    	svg
    	.selectAll('circle')
    	.data(newData)
    	.enter()
... Irrelevante code voor dit gedeelte 
```
De fetchedData (rauwe opgehaalde data) geef ik dus mee aan de then. Daarna kan ik de functie runnen, waar alle functies in staan om de data op te schonen. Al deze functies returnen de opgeschoonde data, om vervolgens de gehele opgeschoonde array te returnen met de cleanData() functie. De array sla ik op in een waarde. Vervolgens kan ik deze array weer doorgeven aan de `.data(newData)`. Nu kan ik er mee werken in D3! 

De data had ik al helemaal opgeschoond en in een net object gezet. De volgende opschoning van Laurens uit het voorbeeld is nu dus overbodig geworden en kan ik weghalen:
```javascript 
results.forEach(result => {
        result.lat = Number(result.lat.value)
        result.long = Number(result.long.value)
        result.imageLink.value = result.imageLink.value.replace('http', 'https')
      })   
```

### Verder werken aan Wiki
Ook ben ik vandaag weer bezig geweest met mijn wiki bijwerken. Zo heb ik mijn logboek weer verder toegelicht. Daarnaast heb ik verder toegelicht hoe ik de data opschoon (stap voor stap) en hoe ik bezig ben geweest met D3. Dit is te vinden op de bijbehorende pages. 