In mijn project heb ik ervoor gekozen om gebruik te maken van Webpack, met Webpack kan je gemakkelijk javascript module's bundelen tot 1 minified bestand. Je kan met Webpack ook je html en css laten verwerken, maar daar moet je wel de juiste plugins voor installeren. Doormiddel van Webpack heb ik nu ook een live reload in mijn project zitten die bij elke aanpassing in mijn code de browser waarin ik mijn project geopend heb refreshed, dit is nogal een time saver.

Ik heb de [Webpack tutorial](https://www.youtube.com/watch?v=PcqYhSH44Ow) van Tanya Gray gevolgd, in deze video legt ze in een half uur uit wat Webpack is en hoe je een basis installatie kan maken. De tutorial was niet helemaal meer up to date, er kon bijvoorbeeld geen relatieve paden meer gebruikt worden in het aangeven van een output path. Dit heb ik opgelost door gebruik te maken van de path module.

```
const path = require('path');
const parsePath = path.parse(__filename);
```

De installatie kan nu:
* Development server serveren naar de browser met gebundelde bestanden.
* Production files opbouwen in de Dist folder.
* Afbeeldingen verwerken in css en html.
* Live reloaden van de browser wanneer er een aanpassing wordt gedaan in de code (html,css & js)

Ik heb gebruik gemaakt van de volgende packages 
```
"css-loader": "^3.2.0",
"file-loader": "^4.2.0",
"html-loader": "^0.5.5",
"html-webpack-plugin": "^3.2.0",
"style-loader": "^1.0.0",
"url-loader": "^2.2.0",
"webpack": "^4.41.2",
"webpack-cli": "^3.3.10",
"webpack-dev-server": "^3.9.0"
```