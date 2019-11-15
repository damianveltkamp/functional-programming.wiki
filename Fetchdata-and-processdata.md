## Introductie
Om te beginnen met het maken van een visualisatie moet ik ervoor zorgen dat ik de data uit de api kan ophalen, en vervolgens moet deze data opgeschoond worden zodat ik het in d3 kan stoppen.

## Gebruikte packages
* Node fetch
* fs

## Query
In mijn "sprql-playground" heb ik de query geschreven die ik ga gebruiken voor het ophalen van mijn data, onderstaande query haalt alle wapens op met de long/lat van het parentcountry.
```
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX gn: <http://www.geonames.org/ontology#> 
PREFIX wgs84: <http://www.w3.org/2003/01/geo/wgs84_pos#>

SELECT ?cho ?title ?typeLabel ?long ?lat ?landLabel WHERE {

  <https://hdl.handle.net/20.500.11840/termmaster12435> skos:narrower* ?type .
  ?type skos:prefLabel ?typeLabel .
  ?foobar skos:exactMatch/wgs84:lat ?lat .
  ?foobar skos:exactMatch/wgs84:long ?long .
  ?foobar skos:exactMatch/gn:parentCountry ?land .
  ?land gn:name ?landLabel .
  ?cho edm:object ?type .
  ?cho dc:title ?title .
} LIMIT 10000
```