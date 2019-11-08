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
### Csv ophalen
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
### Data omzetten naar json
Nadat ik de csv had opgehaald moest deze omgezet worden naar het json format, dit heb ik aan de hand van het volgende script gedaan. In dit script geef ik aan dat ik de volgende delimiter gebruik in mijn csv ";" en dat d3 de file moet parsen. De json stuur ik vervolgens terug.

```
function parseData(source){
    // Roept de functie aan die csv naar json omzet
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

### Filteren van data
Het bestand is vrij groot, dit wil ik dus gaan filteren zodat ik alleen de waardes heb waarmee ik verder wil werken. Dit doe ik aan de hand van een filterProperties functie. In de functie return ik alleen de items die de volgende waarde hebben "Hoe hoog is je studieschuld op dit moment?".

```
function parseData(source){
    var json = convertCsv(source)
    // Roept filterProperties functie aan voor elk item in selectie
    let selection = json.map(filterProperties)
    //TODO: Parse everything to int
    selection = selection
        .filter(removeEmptyEntries)
        .map(checkIfNoLoan)
        .map(removeNonNumericals)
        .map(calculateAvarage)
    writeData(selection)
}

function filterProperties(item){
    return {
        studieschuld: item['Hoe hoog is je studieschuld op dit moment?']
    }
}
```

Nu kon ik de data gaan opschonen, er stonden namelijk niet alleen getallen tussen maar ook woorden en special characters. Dit heb ik doormiddel van een aantal functies opgelost. 

### Verwijderen van empty value's
In de data stonden 4 lege waardes, deze heb ik aan de hand van de onderstaande functie verwijdert uit de selectie.

```
function removeEmptyEntries(item) {
    return item.studieschuld != ''
}
```

### Geen studieschuld omzetten in 0
In de data stonden meerdere waardes waar "Geen studieschuld" stond, dit heb ik doormiddel van de onderstaande functie omgezet naar 0.

```
function checkIfNoLoan(item) {
    if(item.studieschuld === 'Geen studieschuld') {
        item.studieschuld = '0'
        return item
    } else {
        return item
    }
}
```

### Omzetten van nonnumerical's 
Tussen de waardes stonden ook non numerical waardes. Deze heb ik aan de hand van split's en splice's weten te verwijderen uit de resultaten.

Non numerical waardes
* Meer dan 25000
* 5000-10000

#### Meer dan 25000
Voor deze waardes heb ik ze op een spatie gesplit, hierdoor kon ik vervolgens doormiddel van slice de "Meer dan" verwijderen en bleef ik over met de waarde 25000. De meer dan heeft echter wel een betekenis, ik heb deze betekenis meegegeven door een object te maken waarin de waarde 25000 is en de operator het ">" teken mee geeft.

#### 5000-10000
Voor deze waarde heb ik de string gesplit op de "-". Vervolgens moest het gemiddeld nog berekend worden. Dit heb ik gedaan door een calculateAvarage functie te schrijven.

```
function removeNonNumericals(item) {
    item.studieschuld =  item.studieschuld.split('-')
    if(!item.studieschuld[1]) {
        item.studieschuld =  item.studieschuld[0].split(' ')
        if(item.studieschuld[2]) {
            item.studieschuld = {
                amount: item.studieschuld.splice(2,1),
                operator: '>'
            }

        }
    }
    return item
}
```

### Gemiddelde berekenen
In de onderstaande functie bereken ik voor de waardes 5000-10000 het gemiddelde en stuur ik een object terug met de 2 waardes en de uitkomst van de berekening, de average.

```
function calculateAverage(item) {
    if(item.studieschuld[1]) {
        const val1 = parseInt(item.studieschuld[0])
        const val2 = parseInt(item.studieschuld[1])
        const calc = (val1 + val2) / 2
        item.studieschuld = [
            {
                value1: val1.toString(),
                value2: val2.toString(),
                avarage: calc.toString()
            }
        ]
        return item
    } else {
        return item
    }
}
```

### Schrijven van de data naar een output file
Met de fs module kan je ook file's schrijven, dit doe je met de fs.writeFile. Ik heb de onderstaande functie geschreven voor het schrijven van een file naar een bepaald output path.

#### fs.writeFata
Aan de fs.writeFile moet een pad en naam voor het bestand meegegeven worden, dit doe ik aan de hand van mijn settings die ik eerder gezet heb. Ook geef ik een fileindex mee, dit zorgt er later voor dat ik meerdere keren het script kan uitvoeren en de file word opgeslagen met een fileindex achter de naam.

#### JSON.stringify
Nu moest de data nog omgezet worden naar JSON, dit doe ik doormiddel van json.stringify. Ik geef de data mee en zeg dat ik geen gebruik wil maken van de replacer en dat ik 4 characters wil gebruiken voor de whitespace zodat de file beter te lezen valt. De data wordt vervolgens encoded door het utf-8 om de tekens op te slaan.

#### Controleren of het bestand niet al bestaat
Vervolgens moet er gekeken worden of er niet all een bestand in de output folder staat, wanneer dit wel het geval is wordt er bij de fileindex 1 opgeteld, de file wordt vervolgens correct opgeslagen en er staan dan dus nog een file in de output folder.

```
function writeData(data) {
    fs.writeFile(settings.outputPath + settings.outputFileName +".json",
        JSON.stringify(data,null,4),
        { encoding: 'utf8', flag: 'wx'},
        function(err) {
            if (err && err.code == "EEXIST") {
                writeDataFile(data, ++fileIndex)
            } else if (err) {
                return console.log(err)
            } else {
                console.log("The file was saved!")
            }
        })
}
```