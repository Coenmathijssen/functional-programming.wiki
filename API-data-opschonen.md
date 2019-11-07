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