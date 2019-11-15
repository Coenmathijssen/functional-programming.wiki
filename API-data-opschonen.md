## Proces 
Na het oefenen met de data opschonen van de enquette, was ik er klaar voor om dit toe te passen binnen mijn concept. Voor mijn concept heb ik de data van het jaartal (date) nodig. Helaas is deze data in de database vrij 'vies'. Ik heb samen met Roy een lijstje opgesteld van wat er allemaal gebeuren om de data glad te strijken. Hierbij heb ik het volgende bedacht.

### lijstje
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

### Code
Ik ben nog niet heel ver. Maar dit is wat ik voorlopig heb:

Eerst haal ik de data op en geef de data vervolgens mee als parameter aan een nieuwe functie die ik meteen oproep.  Ik kan deze data namelijk niet zomaar opslaan buiten de functie, omdat het een asynchronous promise is. De waarde komt er namelijk niet optijd in. 
```javascript
function runQuery(url, query) {
  // Test if the endpoint is up and print result to page
  fetch(url)
  // Call the url with the query attached, output data
  fetch(url + '?query=' + encodeURIComponent(query) + '&format=json')
    .then(res => res.json())
    .then(json => {
      let fetchedData = json.results.bindings
      console.log('fetched data: ', fetchedData)

      // Replace "http" in the img url to "https". Wiebe helped me with this code.
      // fetchedData.forEach(item => {
      //   item.imageLink.value = item.imageLink.value.replace('http', 'https')
      // })

      self.apiData = fetchedData
      return fetchedData
    })
    .then(fetchedData => {
      cleanDataYear(fetchedData)
    })
}
```


Daarna loop ik door elk item heen met een forEach loop. Eerst verander ik elke data naar uppercase, zodat ik geen dingen dubbel hoef te doen in het vervolg. Daarna vervang ik alle punten met een lege string. Om vervolgens alle '(' en ')' te vervangen met een lege string. Na nog veel meer handelingen, return ik de fetchedData weer. Zo blijft deze functie functional en puur.
```javascript
function cleanDataYear (fetchedData) {
  fetchedData.forEach((item, count) => {
    // Transform all elements to uppercase
    item.date.value = item.date.value.toUpperCase()

    // Replace all dots with empty string
    item.date.value = item.date.value.replace(/\./g, '')

    // Replace all ( and ) with empty string
    item.date.value = item.date.value.replace(/[()]/g, '')
    console.log(item.date.value)
  })
  return fetchedData
}
```
Ik kwam erachter dat een forEach loop eigenlijk helemaal niet handig is. Dit komt door twee fundamentele redenen:

1. Ik wil de data écht net maken. Dat betekent dat ik het object van elk element ook veel 'schoner' wil weergeven. Nu staan er namelijk allemaal properties in die voor mij helemaal niet relevant zullen zijn. Daarnaast wil ik properties toevoegen, bijvoorbeeld om te kunnen zien of de data voor Christus is of niet. Dit maakt namelijk heel veel uit bij het opschonen. Ik kan natuurlijk geen properties toevoegen, dus dit moet anders.
2. De data moet functioneel worden aangepast. Ik wil er voor zorgen dat de aangepaste data in een nieuwe array komt, zodat ik de oude niet aanpas. Dit is functioneler (geen side-effect) en handiger om gescheiden te houden. Daarnaast kan ik bovenstaande dan ook doen.

Daarom heb ik er voor gekozen om .map te gebruiken ipv forEach. Hierdoor klopte mijn structuur grotendeels niet meer en dus moest ik dit allemaal omvormen. Dit heeft veel tijd gekost, maar werkt uiteindelijk veel beter. Nu pas ik verschillende functies toe. De data die hieruit gereturned wordt, koppel ik aan de nieuwe properties van het nieuwe object binnen de map. Uiteindelijk return ik telkens dit object in de map, waardoor een nieuwe array gevormd wordt met de scone data.

## Uitleg stuk voor stuk
Eerst fetch ik de data zoals ik al eerder heb gedaan. Het verschil is deze keer dat ik de data niet opsla in de data() zoals dat bij Vue wel het geval was.
### Overkoepelende functie
```javascript
function runQuery (url, query, cb) {
  // Call the url with the query attached, output data
  fetch(url + '?query=' + encodeURIComponent(query) + '&format=json')
    .then(res => res.json())
    .then(json => {
      let fetchedData = json.results.bindings

      //Replace "http" in the img url to "https". Wiebe helped me with this code.
      fetchedData.forEach(item => {
        item.imageLink.value = item.imageLink.value.replace('http', 'https')
      })

      console.log('fetchedData: ', fetchedData)
      return fetchedData
    })
    .then(fetchedData => {
      let newData = cleanDataYear(fetchedData)
      console.log('testingg: ', newData)

    })
}
```
Vervolgens roep ik de functie `cleanDataYear()` aan. Hierin geef ik de de opgehaalde data mee. Met deze functie worden heel veel andere functies afgevuurd om de data op te schonen. Dit gebeurt allemaal in een map. Zo kan ik één voor één de objecten opschonen met een functie. Ik zal één voor één door de functies heen lopen. Ik begin in ieder geval met alles naar uppercase maken. Vervolgens run ik andere functies. Dit is de gehele functie: 
```javascript
function cleanDataYear (fetchedData) {
  let newData = fetchedData.map(item => {
    let itemDateValue = item.date.value

    // Transform all elements to uppercase
    item.date.value = itemDateValue.toUpperCase()

    // Replace all bc and ad with an empty string and turn the corresponding properties into true
    item = replaceChrist(item)

    // Replace all unnecessary characters with an empty string
    item.date.value = cleanCharacter(item)

    // Replace all 'eeuwen' en 'centuries' with an empty string
    item = replaceCenturies(item)

    // Replace all left letters with an empty string
    item.date.value = replaceWithWhichString(itemDateValue, /([a-zA-Z ])/g)
 
    // Clean data if they have this format: 12-03-1990, or this format: 1900-2000. Returns the (average) year
    item = convertToYear(item)

    // Convert all strings to numbers
    item = convertToNumber(item)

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
  })
```

### replaceChrist functie 
Hier schoon ik de data op die voor Christus of na Christus in de naam heeft. Deze haal ik weg en replace ik met een empty string. Wel geef ik een property mee aan de objecten die een voor Christus bevatten, deze noem ik bc. Degene die een na Christus bevatten, noem ik ac. De overige objecten geef ik beide een false waarde. Zo kan ik hier later nog rekening mee houden bij het goed omzetten van deze jaartallen. De berekeningen hiervan zijn namelijk anders.
```javascript
// Cleans all data which contain a before and after Christ.
// I create a property to the keep in mind that the year was before or after Christ. I will need this later in my data cleaning.
function replaceChrist (item) {
  let itemDate = item.date
  if (itemDate.value.includes('BC')) {
    itemDate.bc = true
    itemDate.value = itemDate.value.replace('BC', '')
  }
  if (itemDate.value.includes('AD')) {
    itemDate.ad = true
    itemDate.value = itemDate.value.replace('AD', '')
  } else {
    itemDate.bc = false
    itemDate.ad = false
  }
  item.date = itemDate
  return item
}
```

### cleanCharacter functie
Met de `cleanCharacter()` functie vervang ik alle rare tekens. Alle rare tekens die ik had gevonden zijn de '.', ')', '(' en '/'. De slash vervang ik met een streepje, zodat het format van elke datum hetzelfde is. Om de string te vervangen gebruik ik een andere functie.
```javascript 
function cleanCharacter (item) {
  let itemDateValue = item.date.value

  // Replace the dot, (, ) and /
  itemDateValue = replaceWithWhichString(itemDateValue, /\./g)
  itemDateValue = replaceWithWhichString(itemDateValue, /[()]/g)
  itemDateValue = replaceWithWhichString(itemDateValue, /[()]/g)
  itemDateValue = replaceWithWhichString(itemDateValue, /\s/g)
  itemDateValue = replaceWithWhichString(itemDateValue, /\?/g)
  itemDateValue = replaceWithWhichString(itemDateValue, /\//g, '-')

  // Replace all left letters with an empty string
  itemDateValue = replaceWithWhichString(itemDateValue, /([a-zA-Z ])/g)

  return itemDateValue
}
```

Met deze functie vervang ik alle karakters die je invoert met een ander karakter dat je invoert. Deze wordt hierboven de hele tijd aangeroepen. De replacedString parameter krijgt een default van een lege string, omdat dit slechts in één geval een ander karakter hoeft te worden. Zo kan ik deze functie hergebruiken en wordt het functioneel.
```javascript 
// A function for replacing a character with a string. The replaced string will be empty by default,
// because this happens most of the time.
function replaceWithWhichString (item, specialCharacter, replacedString = '') {
  return item.replace(specialCharacter, replacedString)
}
```

### replaceCenturies
Met de replaceCenturies functie doe ik eigenlijk precies hetzelfde als de replaceChrist functie. Hierbij vervang ik alleen de woorden 'eeeuw', 'eeuw' en 'century' met een lege string. Weer sla ik deze uitzondering wel op als property, zodat ik weet dat ik hier anders mee moet rekenen dan de rest van de data.

```
// Here I replace all years which has a century in them with an empty string. Again, I create a property to keep in mind
// it had a century in it. I will need this later for the data cleaning
function replaceCenturies (item) {
  let itemDate = item.date
  if (itemDate.value.includes('EEEUW') || itemDate.value.includes('EEUW') || itemDate.value.includes('CENTURY')) {
    itemDate.value = itemDate.value.replace('EEEUW', '')
    itemDate.value = itemDate.value.replace('EEUW', '')
    itemDate.value = itemDate.value.replace('CENTURY', '')
    itemDate.century = true
  } else if (itemDate.value.includes('TH')) {
    // Throw everything away after the 't'
    itemDate.value = itemDate.value.replace(/\t.*/, '')
    itemDate.century = true
  } else {
    itemDate.century = false
  }
  item.date = itemDate
  // console.log(itemDate)
  return item
}
```

### Alle overige letters weggooien
Alle overige letters gooi ik met deze functie weg. Zo verwijder ik alle uitzonderingsgevallen die ik nog niet heb behandeld.
```javascript
// Replace all left letters with an empty string
    itemDateValue = replaceWithWhichString(itemDateValue, /([a-zA-Z ])/g)
```

### Alle bruikbare jaartallen converteren tot één jaartal. Hierbij maak ik onderscheid tussen een aantal formats. Elk format staat beschreven met comments. In deze formats maak ik onderscheid door middel van de length van de string, of het nummers zijn of niet, een split en de hoeveelheid items na de split.
```javascript
function convertToYear (item) {
  let itemDateValue = item.date.value

  // Here I check if the date has this format: '01-2005'. I only keep the year (last four numbers)
  if (itemDateValue.length === 7) {
    let splittedArray = itemDateValue.split('-')
    if (splittedArray[0] &&
     splittedArray[1] &&
      splittedArray[0].match(/^[0-9]+$/) != null &&
      splittedArray[1].match(/^[0-9]+$/) != null) {
      if (splittedArray[1].length === 4) {
        item.date.value = splittedArray[0]
      }
    }
  }

  // Here I check if the date has this format: '1-2-2005'. I only keep the year (last four numbers)
  if (itemDateValue.length === 8) {
    let splittedArray = itemDateValue.split('-')
    // Check if the array has 3 items, only contain numbers and if the last item in the array is a year
    if (splittedArray[0] && splittedArray[1] && splittedArray[2] && splittedArray[0].match(/^[0-9]+$/) != null && splittedArray[1].match(/^[0-9]+$/) != null && splittedArray[2].match(/^[0-9]+$/) != null) {
      if (splittedArray[2].length === 4) {
        item.date.value = splittedArray[2]
      }
    }
  }

  if (itemDateValue.length === 9) {
    let splittedArray = itemDateValue.split('-')
    // Here I check if the date has this format: '1900-2000'. I split the two, count them up and divide them by 2.
    // So I only keep one average number
    if (splittedArray[0] && splittedArray[1] && splittedArray[0].match(/^[0-9]+$/) != null && splittedArray[1].match(/^[0-9]+$/) != null) {
      if (splittedArray[0].length === 4 && splittedArray[1].length === 4) {
        item.date.value = splitStringCalcAverage(itemDateValue)
      }
    }

    // Here I check if the date has this format: '02-4-2000' or this format '2-04-2000'. I only keep the year (last four numbers)
    if (splittedArray[0] && splittedArray[1] && splittedArray[2] && splittedArray[0].match(/^[0-9]+$/) != null && splittedArray[1].match(/^[0-9]+$/) != null && splittedArray[2].match(/^[0-9]+$/) != null) {
      if (splittedArray[2].length === 4) {
        item.date.value = splittedArray[2]
      }
    }
  }

  // Here I check if the date has this format: '02-05-2000'. I only keep the year (last four numbers)
  if (itemDateValue.length === 10) {
    let splittedArray = itemDateValue.split('-')
    if (splittedArray[2] && splittedArray[2].length === 4) {
      // console.log(item.date.value, splittedArray[2])
      item.date.value = splittedArray[2]
    } // Check if first array item is a year and only contains numbers
    if (splittedArray[0].length === 4 && splittedArray[0].match(/^[0-9]+$/) != null) {
      item.date.value = splittedArray[0]
    }
  }
  return item
}
```

### Het format '1900-2000' omzetten tot één
Met deze functie voeg ik alle formats met twee jaartallen samen tot één. Ik split de string op het streepje en voer de `average()` functie uit. De average functie checkt of het een nummer is (door * 1 te doen), telt ze bij elkaar op en doet het gedeeld door twee. Dit gemiddelde wordt afgerond en teruggegeven aan splitStringCalcAverage. 

```javascript
// Merge the two arrays into one with the average function
function splitStringCalcAverage (item) {
  let splittedArray = item.split('-')
  return average(splittedArray[0], splittedArray[1])
}
// Wiebe helped me with this function
function average (a, b) {
  // Multiply by 1 to make sure it's a number
  return Math.round(((a * 1 + b * 1) / 2))
}
```

### Alle strings omzetten naar getallen
Als allerlaatste converteer ik alle strings naar getallen. Zo kan ik er mee rekenen en is het een echt jaartal. Dit doe ik met parseInt. Deze functie gooit ook nog alle letters weg, als die op de één of andere manier er nog in staan. Vervolgens wordt dit weer teruggegeven aan de overkoepelende functie.

```javascript
// Convert all left strings to number
function convertToNumber (item) {
  let itemDateValue = item.date.value
  item.date.value = parseInt(itemDateValue)
  return item
}
```

### Alle data opslaan in een nieuw object 
Nadat alle functies zijn afgevuurd, sla ik de nieuwe data één voor één op in een object. Dit object is nu schoon en alle bewerkte data staat erin. Deze objecten zijn dus gemapped in een nieuwe array: newData. Dit kan ik nu gebruiken om mee verder te werken!

```javascript 
function cleanDataYear (fetchedData) {
  let newData = fetchedData.map(item => {
    let itemDateValue = item.date.value

    // Transform all elements to uppercase
    item.date.value = itemDateValue.toUpperCase()

    // Replace all bc and ad with an empty string and turn the corresponding properties into true
    item = replaceChrist(item)

    // Replace all unnecessary characters with an empty string
    item.date.value = cleanCharacter(item)

    // Replace all 'eeuwen' en 'centuries' with an empty string
    item = replaceCenturies(item)

    // Replace all left letters with an empty string
    itemDateValue = replaceWithWhichString(itemDateValue, /([a-zA-Z ])/g)

    // Clean data if they have this format: 12-03-1990, or this format: 1900-2000. Returns the (average) year
    item = convertToYear(item)

    // Convert all strings to numbers
    item = convertToNumber(item)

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
  })
```

# Hoe heb ik geprobeerd mijn code functioneel te maken? 
**Een kleine recap**
De kern van functional programming (FP): een proces waarbij code geschreven wordt door middel van pure functies, waarbij een gedeelde staat, aanpasbare data en side-effects worden vermeden. Een functie is puur wanneer de functie altijd dezelfde output geeft, met dezelfde input. Daarnaast moet het dus geen side-effects hebben.

**Hoe heb ik dit toegepast?**
Ik heb één master functie die één voor één andere functies uitvoert. Deze functies returnen allemaal uiteindelijk één ding: namelijk de data na de bewerking. Hierdoor ontstaat nergens side effects: alleen de data die meegegeven wordt in de parameter (in dit geval elk object van de array) wordt tekens bewerkt. Zo hou ik mijn functies schoon en functioneel. Wanneer ik merkte dat ik een taak vaak moest uitvoeren, heb ik dit in een aparte functie geschreven. Bijvoorbeeld:
```javascript
  itemDateValue = replaceWithWhichString(itemDateValue, /\./g)
  itemDateValue = replaceWithWhichString(itemDateValue, /[()]/g)
  itemDateValue = replaceWithWhichString(itemDateValue, /[()]/g)
  itemDateValue = replaceWithWhichString(itemDateValue, /\s/g)
  itemDateValue = replaceWithWhichString(itemDateValue, /\?/g)
  itemDateValue = replaceWithWhichString(itemDateValue, /\//g, '-')

function replaceWithWhichString (item, specialCharacter, replacedString = '') {
  return item.replace(specialCharacter, replacedString)
}
```

Zo voorkom ik DRY en maak ik er een algemene functie van. Ook probeer ik waar het kan, zoveel mogelijk data binnen de functie mee te geven in parameters. Bijvoorbeeld:
```javascript
function splitStringCalcAverage (item) {
  let splittedArray = item.split('-')
  return average(splittedArray[0], splittedArray[1])
}
// Wiebe helped me with this function
function average (a, b) {
  // Multiply by 1 to make sure it's a number
  return Math.round(((a * 1 + b * 1) / 2))
}
```
Zo zorg ik ervoor dat de functie ook met andere data toepasbaar blijf en probeer ik het zoveel mogelijk te abstraheren. Het vervelende is alleen dat de jaartallen die ik bewerk super specifieke data is. In veel gevallen heeft het dus niet heel veel zin om enorm functioneel te maken. De functie is namelijk voor dit hele specifieke geval geschreven. Zo kon ik een aantal functies (zoals degene met heel veel if statements) wel functioneler maken, alleen had ik het gevoel dat het niet zoveel zin zou hebben. De functie is namelijk extreem specifiek en daarom niet super geschikt om functioneel te maken.