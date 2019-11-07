Voordat ik begon met het opschonen van de API data, leek het mij verstandig om eerst even te oefenen met het opschonen van data. De ingevulde enquette door studenten van data visualisatie van een paar weken leent hier zich prima voor. Laurens raadde ons na zijn live coding voorbeeld van data opschonen aan om data proberen op te schonen   die uitdagend genoeg was. Zo heb ik twee kolommen proberen op te schonen:

### Het opschonen van de data rondom oogkleur
Ik heb de kolom gekopiëerd en geplakt in deze string:
```javascript
const colorString = `#306B6D
#0CBCB6
#FFD733
#f5e2e3
#b02727
#309E9E
#5E80CE
#b23535
#00a2ff

#E7CC84
#562f7e
#64e5c9
#71EADB
#00ffef
#cecb9f
#000218
#40E0D0
#77dd77

#eb9c98
#ff6781
#000000
#AAF0D1
#555756
#17AB98
#2271b3
#008080
#01BABA
#BBD3DF
#28d37e
#333333
#172D55
#ff793f
#ff0000
#926000
#0c0075
alle kleuren op zijn tijd
#45150d
#00d5eb
#a85418
#ffa4b5
#346d0c
#F83064
#57AFE2
#cc7833
#ED8FAD
#0014d0
#f8bdc6
#00ffe1
#5a005a
#006699
#40E0D0
#1caed3
FCE900
#2c3e50

#832032
#567787
#e7b0f7
#24bbe0
296a9d[
#f98b88]
#000000
#FF0000
#000080
#FFFFF
#000000
#654321
#7F0000
#0163B1
#2a476f
D0021B
#55168c
#000000
#0042b5
5BBBE8

#a8ceeb
#72313e
#f2ecdf
#48d1cc`
```


Daarna heb ik een functie geschreven om elke string te kunnen parsen op een key. Deze geef je allebei mee als parameters en deze heb ik aan het eind meegegeven als parameter binnen een andere functie (volgt hierna).
```javascript
const splitStringToArray = (string, splitOnKey) => {
  return string.split(splitOnKey)
}
```


Vervolgens heb ik een functie geschreven om de data op te schonen. Deze heb ik even opgebroken in kleinere stukjes voor een begrijpelijke uitleg. 

Ik loop door de array, die net is gemaakt door de bovenstaande functie, met een for in loop (deze wou ik even proberen). Vervolgens check ik of één voor één of het item een hashtag bevat en 7 karakters heeft. Wanneer dit het geval is, test ik eerst of er een ander raar teken in zit (anders dan een letter of nummer). Als dit er wel in zit, verander ik de waarde in 'wrong input'. Wanneer de input wel gewoon valide is, transformeer ik alles naar hoofdletters voor consistentie.
```javascript
const cleanColorHex = (array, specialCharacter) => {
  for (let item in array) {
    if (array[item].indexOf(specialCharacter) !== -1 && array[item].length === 7) {
      if (formatSpecialCharacters.test(array[item])) {
        array[item] = 'Wrong input'
      } else {
        array[item] = array[item].toUpperCase()
      }
    }
```


Daarna check ik of het item geen hashtag, maar wel 6 tekens bevat. Wanneer dit het geval is en er zit ook een apart karakter in, dan verander ik de waarde van het item weer naar wrong input. Anders gooi ik een hashtag voor de 6 karakters.
```javascript
    if (array[item].indexOf(specialCharacter) === -1 && array[item].length === 6) {
      if (formatSpecialCharacters.test(array[item])) {
        array[item] = 'Wrong input'
      } else {
        array[item] = `#${array[item]}`
      }
    }
```

Als laatste check ik of er minder dan 6 of meer dan 7 karakters in de string zitten, of dat er een raar karakter in zit. Bij beide gevallen is de hex invalide en verander ik de waarde naar 'wrong input'.
```javascript
    if (array[item].length < 6 || array[item].length > 7) {
      array[item] = 'Wrong input'
    }
    if (formatSpecialCharacters.test(array[item])) {
      array[item] = 'Wrong input'
    }
  }
  return array
}
```


Nu log ik het resultaat, door als array de bovenste functie mee te geven als parameter, gevolgd door het karakter waar op getoetst moet worden (in dit geval de hashtag voor de hex code).
```javascript
console.log(cleanColorHex((splitStringToArray(colorString, '\n')), '#'))
```


Ik kwam er later pas achter dat includes bestond. Dit is natuurlijk veel handiger en korter in dit geval, maar ik ga dit toepassen in het opschonen van mijn API data.

### Het opschonen van de studieschuld
Mijn doel voor deze oefening: het splitsen van de twee waardes en deze samenvoegen tot een gemiddelde en één array plek. 

Ik heb de kolom gekopiëerd en geplakt in deze string:
```javascript
const debtString = `1000-5000
Geen studieschuld
5000-10000
Geen studieschuld
1000-5000
Geen studieschuld
20000-25000
Geen studieschuld
Geen studieschuld

Geen studieschuld
15000-20000
10000-15000
Geen studieschuld
Geen studieschuld
Geen studieschuld
5000-10000
15000-20000
15000-20000

Meer dan 25000
5000-10000
15000-20000
Geen studieschuld
5000-10000
5000-10000; 15000-20000
Geen studieschuld
Geen studieschuld
Geen studieschuld
10000-15000
5000-10000
20000-25000
10000-15000
1000-5000
1000-5000
Geen studieschuld
1000-5000

Geen studieschuld
Geen studieschuld
Geen studieschuld
10000-15000
Meer dan 25000
10000-15000
Geen studieschuld
15000-20000
5000-10000
1000-5000
Geen studieschuld
Meer dan 25000
1000-5000
Meer dan 25000
15000-20000
10000-15000
5000-10000
5000-10000
15000-20000
5000-10000
Geen studieschuld
Meer dan 25000
20000-25000
20000-25000
1000-5000
10000-15000
Geen studieschuld
Geen studieschuld
Geen studieschuld
Geen studieschuld
1000-5000
1000-5000

Geen studieschuld
5000-10000
20000-25000
1000-5000
15000-20000
Geen studieschuld
Geen studieschuld
Meer dan 25000
Geen studieschuld
Geen studieschuld
10000-15000`
```


Daarna heb ik een functie geschreven om elke string te kunnen parsen op een key. Deze geef je allebei mee als parameters en deze heb ik aan het eind meegegeven als parameter binnen een andere functie (volgt hierna).
```javascript
const splitStringToArray = (string, splitOnKey) => {
  return string.split(splitOnKey)
}
```


Vervolgens maak ik een functie aan die twee parameters accepteert: een array (wordt de functie hierboven) en een key waarop gesplitst moet worden. Ik loop door deze array heen met een forEach. Wanneer het item een string is en geen lege string is, split ik de array op het streepje. Hierdoor krijg je een array van twee waardes, bijvoorbeeld ['10000', '20000']. Vervolgens maak ik van beide waardes in de array een nummer met parseInt, tel ik ze bij elkaar op en deel ik deze waarde door twee om het gemiddelde te krijgen. Deze waarde pas ik daarna weer aan in de array.
```javascript
const multiplyTwoNumbersInString = (array, splitOnKey) => {
  array.forEach((item, count) => {
    if (typeof item === 'string' && item !== '') {
      let splittedArray = item.split(splitOnKey)
      let averageNumber = (parseInt(splittedArray[0]) + parseInt(splittedArray[1])) / 2
      array[count] = averageNumber
    }
```


Als het item meer dan 25000 is, maak ik er 27500 van (ruwe gok). Wanneer het item leeg is of 'geen studieschuld' bevat, maak ik er 0 van. 
```javascript
    if (item === 'Meer dan 25000') {
      array[count] = 27500
    }
    if (item === 'Geen studieschuld' || item === '') {
      array[count] = 0
    }
  })
  return array
}
```


Als laatste vorm ik de string om door de eerste functie toe te voegen als parameter, en de '-' als andere parameter. Zo komt het gemiddelde van alle waardes in een array. Ook bereken ik meteen de totale schuld met een reduce method. Spoiler: deze is flink hoog.
```javascript
let averageDebtArray = multiplyTwoNumbersInString(splitStringToArray(debtString, '\n'), '-')
console.log('uitkomst: ', averageDebtArray)

const totalAmountOfDebt = averageDebtArray.reduce((accumulator, currentValue) => accumulator 
```