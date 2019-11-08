# Functional programming
Functional programming is een manier van code schrijven waarin geen rekening wordt gehouden met states, deze manier van het schrijven van code is vele malen minder gevoelig voor bugs. Bij functional programming is het belangrijk dat een functie maar 1 ding doet, het kan dus niet zijn dat 1 functie 3 verschillende taken heeft. Een functie moet ook altijd een waarde terug geven doormiddel van een return. 

Functional programming is handig wanneer je een kleiner project aan het bouwen bent, wanneer je een groot project maakt is het beter om object oriented te gaan schrijven.

## Fun Fun Function tutorial
Tutorial by: [Fun Fun Function](https://www.youtube.com/watch?v=BMUiFMZr7vk&list=PL0zVEGEvSaeEd9hlmCXrk5yUyqUag-n84)

## Higher-order functions
Onderstaande functies transformeren een lijst in een ander resultaat.

## MAP
Met deze functie kan je een array transformeren in een array van dezelfde lengte maar met elke item uit de array met aangepaste waardes.
```
let animals = [
  { name: 'name1', species: 'dog' },
  { name: 'name2', species: 'cat' },
  { name: 'name3', species: 'cat' },
  { name: 'name4', species: 'cat' }
]

let names = animals.map(function(animal) {
  return animal.name + ' ' + 'is a' + ' ' + animal.species
})

console.log(names)
```
[Code pen met map functie](https://codepen.io/damian-veltkamp/pen/ZEExZBW?editors=1111)

## FILTER
Met deze functie transformeer je een array in een kleinere array met alleen de items waarop je filtert
```
let animals = [
  { name: 'name1', species: 'dog' },
  { name: 'name2', species: 'cat' },
  { name: 'name3', species: 'cat' },
  { name: 'name4', species: 'cat' }
]
let cats = animals.filter(function(animal) {
  return animal.species === 'cat'
})
console.log(cats);
```
[Codepen met filter functie](https://codepen.io/damian-veltkamp/pen/gOOeMGv)

## REJECT
In de tutorial wordt de functie reject behandeld, echter is dit niet een standaard ES6 javascipt functie. Deze functie kan alleen gebruikt worden wanneer je de [Lodash](https://lodash.com/) Javascript utility library gebruikt.

Om toch hetzelfde voor elkaar te krijgen kan je gewoon gebruik maken van de filter functie op deze manier
```
let animals = [
  { name: 'name1', species: 'dog' },
  { name: 'name2', species: 'cat' },
  { name: 'name3', species: 'cat' },
  { name: 'name4', species: 'cat' }
]

let isNotCat = function(animal) {
    return animal.species != 'cat'
}

let arrayWithNoCats = animals.filter(isNotCat)

console.log('These are not cats',arrayWithNoCats)
```
[Codepen met filter functie en toegepast om een value te rejecten](https://codepen.io/damian-veltkamp/pen/OJJvYWM?editors=1111)
## Find
Deze functie doet hetzelfde als filter, alleen krijg je als return alleen het eerste item dat gevonden wordt in de array die voldoet aan de parameters.

In onderstaande voorbeeld zie je in de array 2x een veryspecialanimal staan, de find functie zal alleen het eerste object terug geven en niet allebei.

```
let animals = [
  { name: 'name1', species: 'dog' },
  { name: 'name2', species: 'cat' },
  { name: 'name3', species: 'cat' },
  { name: 'name4', species: 'cat' },
  { name: 'name5', species: 'veryspecialanimal' },
  { name: 'name6', species: 'veryspecialanimal' },
]

let isVerySpecialAnimal = function(animal) {
    return animal.species === 'veryspecialanimal'
}

let verySpecialAnimal = animals.find(isVerySpecialAnimal)

console.log(verySpecialAnimal)
```

[Codepen met find functie](https://codepen.io/damian-veltkamp/pen/LYYdoLa?editors=1111)