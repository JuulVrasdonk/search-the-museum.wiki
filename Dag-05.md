# Routing fixed?!
Op dag 05 heb ik verder gekeken naar de routing van mijn app. Ik wilde ervoor 
zorgen dat ik per zoekresultaat de data kon opvragen van dat zoekresultaat. 

## Geen data doorgegeven
Dit lukte me in het begin niet omdat ik geen data door had gegeven in de modules die 
mijn ```/detail.js``` voorgingen. 

Deze data returnde ik in ```/buildResults.js```:

```js
return {pieceTitle, figure}
```

Het duurde me best lang om erachter te komen dat ik data moest returnen om er nog bij te kunnen in ```/detail.js```.
Maar het zorgde wel voor een beter begrip van modulaire JS in combinatie met de fetch API. 


Hierna kon ik de ```pieceTitle``` gebruiken in de vanilla Routing die ik op dag 04 al had opgezet. Zodat ik uiteindelijk een 
template kon opzetten waarbij ieder kunstwerk opdezelfde manier wordt getoond. 

## Reflectie
Op dag 05 was ik lang bezig met het krijgen van de juiste data in de juiste module. Uiteindelijk is dit gelukt en snap ik 
nu beter hoe modules en de fetch api werken. Dag 05 was dus een erg leerzame dag voor mij. 
