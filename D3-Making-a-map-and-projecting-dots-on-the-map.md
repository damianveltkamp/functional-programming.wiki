## Packages die ik heb gebruikt
* d3
* d3-geo-projection
* d3-scale
* topoJson

## Map opbouwen
Ik begin met het require'n van de d3 module, ook hal ik mijn feature's op en geef ik een paar instellingen voor de map mee aan de mapSettings variable. Ik selecteer ook de svg waarin ik de projection ga injecteren.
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