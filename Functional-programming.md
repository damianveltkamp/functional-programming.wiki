# Functional programming tutorial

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
Deze functie doet hetzelfde als filter maar dan omgedraaid (het haalt dus de gewenste items uit de array in plaats van alleen die items te tonen)

## Find
Deze functie doet hetzelfde als filter, alleen krijg je als return alleen het eerste item.