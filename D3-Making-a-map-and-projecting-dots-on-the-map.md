## Packages die ik heb gebruikt
* d3
* d3-geo-projection
* d3-scale
* topoJson

## Gebruikte resources
* [Laurens, voorbeeld](https://beta.vizhub.com/Razpudding/b42c2072180348658542212b91614b82?edit=files&file=index.js)
* [Bubblemap template](https://www.d3-graph-gallery.com/graph/bubblemap_template.html)
* [d3 projection github](https://github.com/d3/d3-geo)
* [Plotting points on a map](http://bl.ocks.org/phil-pedruco/7745589)

## Map opbouwen
Ik begin met het require'n van de d3 module, ook haal ik mijn feature's op en geef ik een paar instellingen voor de map mee aan de mapSettings variable. Ik selecteer ook de svg waarin ik de projection ga injecteren.
```
const d3 = require('d3');
import {getFeatures} from './fetchfeatures.js'
import {drawMap} from './buildmap'
const mapSettings = {
    projection: d3.geoNaturalEarth1(),
    plotingDelay: 11,
    circleSize: 5
}
const svg = d3.select('svg')
```

Voor het bouwen van mijn visualisatie heb ik een async function geschreven, dit zodat ik de kaart alvast kan inladen voordat ik mijn opgehaalde data heb verwerkt. In de async function roep ik de function drawMap aan die ik heb geïmporteerd vanuit de buildmap.js bestand.
```
drawMap(svg, mapSettings.projection)
```

In de buildmap geef ik aan dat ik een geopath wil maken met de projectie die ik mee geef in mijn mapSettings.
```
export function drawMap(svg, projection) {
    const path = d3.geoPath().projection(projection)
    mapSetup(svg,path)
    drawCountries(svg, path)
}
```
Vervolgens ga ik een setup voor de map draaien door de functie mapSetup te draaien, aan de functie geef ik de svg en de projectie mee die ik wil gaan gebruiken in mijn visualisatie. Door de mapSetup te draaien kan ik een achtergrond kleur gaan toevoegen voor mijn projectie, dit wordt gedaan aan de hand van de sphere class.
```
function mapSetup(svg,path) {
    svg
        .append('path')
        .attr('class', 'sphere')
        .attr('d', path({ type: 'Sphere' }))
}
```
Nu ik de mapSetup heb gedraaid kan ik de landen gaan tekenen in de svg, dit doe ik aan de hand van [een json bestand met coordinates om vectoren te maken](https://unpkg.com/world-atlas@1.1.4/world/110m.json).
Ik geef aan dat ik in de svg alle paden wil selecteren, deze zijn er nog niet dus deze kan ik gaan aanmaken door gebruikt te maken van .enter()

### .enter
.enter zorgt ervoor dat wanneer er niet genoeg objecten zijn gevonden die je zoekt in de .selectAll nieuwe objecten aangemaakt worden totdat er genoeg objecten zijn om alle data weer te geven. Deze paden worden vervolgens aan de svg toegevoegd door .append te gebruiken

### Attr 'd'
Hierin geef je aan welke projectie je gebruikt zodat d3 weet hoe hij de coordinaten moet interpreteren.

```
function drawCountries(svg, path) {
    d3.json('https://unpkg.com/world-atlas@1.1.4/world/110m.json').then(data => {
        const countries = topojson.feature(data, data.objects.countries);
        svg
            .selectAll('path')
            .data(countries.features)
            .enter()
            .append('path')
            .attr('class', 'country')
            .attr('d', path)
    })
}
```

## Plotten can circles op de map
Nu de map getekend is in de svg kan ik beginnen met het plotten van mijn circles, maar eerst moet ik afwachten totdat mijn fetch voltooid is, dit doe ik door gebruik te maken van await. (await kan alleen op async functies)
Wanneer ik de data binnen heb ga ik voor elke entry in de data een "bubble" plotten, dit doe ik met de functie plotBubbles. Aan de functie geef ik de svg, het te gebruiken object en de projection mee.
```
const data = await getFeatures('/data/output/geoJsonData_0.json')
    data.forEach(country => {
        plotBubbles(svg,country.featureObj,mapSettings.projection)
    })
```
### Scaling radius instellen
Als eerst begin ik met het aangeven van de radius die ik wil gebruiken voor mijn bubbles, dit doe ik door gebruik te maken van de d3scaleLinear functie. Deze functie verwacht een domain en een range terug te krijgen. De domain is de laagste en de hoogste waarde uit de set, in de range geef ik aan vanaf welke pixels ik hem wil gaan schalen, in dit geval loopt de range van 0px tot 50px.

### Aanmaken van de bubbles
Vervolgens selecteer ik alle circles, net zoals bij het opbouwen van de map worden er nu circle objecten aangemaakt door gebruik te maken van .enter en append. De circles moeten op de juiste plek op de kaart vertoond worden, dit doe ik door het instellen van een cx en een cy waarde, deze worden gepopulate aan de hand van het d.coordinates object waarin een long/lat staan opgeslagen.

### Radius meegeven
Nu de bubbles op de juiste plek op de kaart zijn geplot kan ik ze gaan schalen, dit doe ik aan de hand van de aangegeven radius, vervolgens geef ik de waarde d.amount mee. Deze waarde bepaalt vervolgens hoe groot hij geschaald moet worden.
```
function plotBubbles(svg, data, projection) {

        // TODO domain dynamisch aan de hand van de data populaten, niet hardcoded 10000 entries
        var radius = d3.scaleLinear()
            .domain([0, 10000])
            .range([0, 50]);

        svg
            .selectAll('circles')
            .data([data])
            .enter()
            .append('circle')
            .attr('class', data.country)
            .attr('cx', function (d) { return projection(d.coordinates)[0] })
            .attr('cy', function (d) { return projection(d.coordinates)[1]; })
            .attr("r", function(d) { return radius(d.amount); })
            .style('fill', '#002951')
    }
```