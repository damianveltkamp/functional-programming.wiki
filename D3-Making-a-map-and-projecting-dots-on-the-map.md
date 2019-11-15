## Packages die ik heb gebruikt
* d3
* d3-geo-projection
* d3-scale
* topoJson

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