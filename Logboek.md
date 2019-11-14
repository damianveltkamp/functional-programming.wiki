## 04-11

### Uitleg over functional-progamming
In de ochtend krijgen wij een presentatie waarin werd uitgelegd wat ons de aankomende 2 weken te wachten staan, hierna kwam een gastspreker een mogelijke richting voor de opdracht aan ons vertellen. In de presentatie werd verteld dat er een visualisatie omtrent de gehele collectie gewenst was, die was er namelijk nog niet. Hiermee willen ze bereiken dat de bezoeker in een oogopslag kunnen zien wat er allemaal in de collectie zit.

### Concept bedenken
Na de presentaties zijn we aan de slag gegaan met het bedenken van een concept waar we de aankomende 2 weken mee aan de slag gaan. Ik ben begonnen met het duiken in de database en heb ik gezocht naar een onderwerp voor mijn concept. Ik wou graag verder werken met een kaart, dit is nu ook mooier te doen aangezien er sinds kort geonames en lang lats zijn toegevoegd aan de items in de database. 

Ik heb ervoor gekozen om te gaan werken met de wapen collectie, aan de hand van de geonames wil ik op een kaart laten zien waar de meeste wapens gevonden zijn en welk type wapens dit zijn.

### Functional programming
Rond het einde van de dag kregen we een functional programming uitleg waarin Laurens de urls van afgelopen 2 weken ging omzetten naar de huidige GitHub urls doormiddel van code. Tijdens de presentatie werd uitgelegd hoe je je code begrijpbaar kan schrijven door te kiezen voor duidelijke namen van variabelen en functies. Door je code op te knippen in kleine functies die 1 ding doen wordt het een stuk makkelijker te lezen en sneller te begrijpen voor mensen die de code niet zelf geschreven hebben.

## 05-11

### Uitleg functional programming (Danny)
Vandaag hebben wij een presentatie gekregen waarin Danny uitlegde hoe functional programming werkt. Het belangrijkste bij functional programming is dat en functie een waarde return en niet een al bestaande waarde overschrijft. Ook moet een functie maar 1 ding doen, en dat moet de functie ook zo efficient mogelijk doen. Het kan dus niet zijn dat een functie 3 verschillende acties uitvoert.

Danny gaf ook handige referenties naar sources waar meer geleerd kan worden over functional programming, een daarvan is het YouTube kanaal van fu fu functional programming. Met hun 12-delige YouTube serie over functional programming ga ik aan de slag om het nog better te kunnen begrijpen.

### Concept pitch (Richard)
Om 2 uur heb ik mijn idee bij Richard gepitcht, hij gaf mij als tip mee om goed te kijken naar de categorie waarin een “wapen” valt. Dit omdat het nogal divers is, bijvoorbeeld een harpoen die bedoelt is om te vissen is een heel ander soort “wapen” dan een kanon die voor oorlogsdoeleinden  gebruikt wordt. 

## 07-11

### Fun Fun Function tutorial
Vandaag heb ik een gedeelte van de functional programming tutorial van [Fun Fun Function](https://www.youtube.com/watch?v=BMUiFMZr7vk&list=PL0zVEGEvSaeEd9hlmCXrk5yUyqUag-n84) gevolgd en heb ik gedocumenteerd wat ik heb gedaan in mijn wiki pagina [Functional programming](https://github.com/damian1997/functional-programming/wiki/Functional-programming)

### Reference vs Value
Na het volgen van de functional programming tutorial heb ik de video [Reference vs Value](https://www.youtube.com/watch?v=-hBJz2PPIVE) gekeken.

In de video werd uitgelegd dat variabelen van bijvoorbeeld type string, boolean, int en string een value opslaan, bij objecten en array's is dat niet het geval. Voor objecten en array's wordt er een referentie opgeslagen in de value van de array/object. De referentie verwijst naar een locatie in je geheugen van de code waar de "waardes" staan opgeslagen. Dit zorgt ervoor dat wanneer je de waarde van een array verandert het voor elke array/object die verwijst naar dezelfde referentie de waardes aangepast zijn.

### Node en express
Ook heb ik gekeken hoe ik een met node en express een locale server kon draaien, echter liep ik hier al snel tegen een paar muren aan en heb ik dit voor een andere keer gelaten.

### Schrijven van datacleaning script
Nadat ik geprobeerd had een locale server op te zetten ben ik aan de slag gegaan met het schrijven van een script waarmee ik de data van de enquete kan opschonen, hiervoor heb ik gekeken naar het voorbeeld van [Laurens](https://github.com/Razpudding/preprocessing-survey) en heb ik aan de hand van deze logica mijn eigen script geschreven.

#### Problemen
Tijdens het schrijven van mijn script kwam ik tegen het probleem aan dat ik mijn csv niet kon omzetten naar JSON, ik kwam er in het begin niet achter wat er aan de hand was en dacht dat ik een fout in mn code had staan. Echter kwam ik erachter dat mijn csv een andere delimiter had dan wat d3 verwachte, ik ging dus kijken op de [Github page van d3](https://github.com/d3/d3-dsv) om er achter te komen hoe ik een andere delimiter kon aangeven. Al snel kwam ik bij de oplossing en kon ik verder met het schrijven van mijn script.


## 08-11

### Cleandata script uitleg schrijven
Vanochtend ben ik begonnen met het schrijven van een uitleg over mijn data cleaning script. Voor elke functie heb ik een klein stukje tekst getypt die uitleg geeft over de code, hierdoor kan ik zometeen gemakkelijk aantonen dat ik de materie snap.

### Ophalen data uit API async functions
In de middag heb ik mij bezig gehouden met het schrijven van async functies om vervolgens data uit de api op te halen.

### Opschonen cleandata script
Aan de hand van de feedback die ik gekregen had van Danny heb ik mijn cleandata script opgeschoond, in het oude script gebruikte ik nog regelmatig if else statements, deze heb ik omgeschreven naar de ES6 manier van het schrijven van if else statements.

## 11-11

### Introductie les D3
Vandaag hebben we uitleg gekregen over de werking van D3, in de presentatie liet Laurens zien hoe je met D3 kan werken om data visualisaties te maken.