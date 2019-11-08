## Survey data opschonen
Afgelopen periode hebben wij een survey moeten invullen, echter heeft niet iedereen dit op een nette manier gedaan. In de enquete staat veel vervuilde data, dit moet dus opgeschoond worden, en dit gaan we niet met de hand doen. Dit ga ik aan de hand van een script oplossen.

## Enquete csv
De enquete heb ik opgeslagen als csv en de file heb ik opgeslagen in mijn project folder onder het mapje data. Deze csv wil ik gaan omzetten naar een json file zodat ik makkelijk met de data aan de slag kan gaan. Dit ga ik doen door gebruik te maken van [d3-dsv](https://github.com/d3/d3-dsv), deze module zet delimiter-separated value's om in een json format. Om de csv uit te kunnen lezen maak ik gebruik van de fs module, met deze module kan je file's uitlezen.

Ik ben op dit idee gekomen door [Laurens](https://github.com/Razpudding/preprocessing-survey) die dit in zijn voorbeeld heeft laten zien.

Om te beginnen heb een paar settings ingesteld voor het script en heb ik de module's doormiddel van een require ingeladen.

```
const fs = require('fs')
const d3 = require('d3-dsv')

const settings = {
    filePath: 'data/functional-programming-enquete.csv',
    outputPath: 'data/output/',
    outputFileName: 'jsonData'
}
```

Vervolgens moest de file ingeladen worden, dit heb ik gedaan door een functie loadFile te schrijven die doormiddel van fs.readFile de csv in laad.

```
loadFile()

function loadFile(){
    fs.readFile(settings.filePath, {encoding: 'utf-8'}, function(err,data){
        if (!err) {
            parseData(data)
        } else {
            console.log(err);
        }
    })
}
```

Nadat ik de csv had opgehaald moest deze omgezet worden naar het json format, dit heb ik aan de hand van het volgende script gedaan. In dit script geef ik aan dat ik de volgende delimiter gebruik in mijn csv ";" en dat d3 de file moet parsen. De json stuur ik vervolgens terug.

```
function parseData(source){
    var json = convertCsv(source)
    let selection = json.map(filterProperties)
    //TODO: Parse everything to int
    selection = selection
        .filter(removeEmptyEntries)
        .map(checkIfNoLoan)
        .map(removeNonNumericals)
        .map(calculateAvarage)
    writeData(selection)
}

function convertCsv(source) {
    const psv = d3.dsvFormat(';');
    const data = psv.parse(source)
    return data
}
```