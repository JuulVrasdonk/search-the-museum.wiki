# Start van het project

## De briefing

De dag begon met een college over web applicaties. Voor mij was deze stof niet nieuw. 
Na dit college werden de user stories uitgelegd. 

Ik kon uit 6 verschillende User Stories kiezen. Van deze 6 User Stories sprong er eentje uit:

_** As an art lover, I want to be able to search and view art from the Rijksmuseum at home, so that I can still enjoy art during a lockdown. 
Rijksmuseum - RijksData API **_

De User Story sprak me aan omdat er nog veel ruimte was voor eigen interpretatie. 


## Mijn _snelle_ schetsen
Toen ik mijn User Story koos had ik meteen al een beeld van hoe de app zou moeten gaan werken. 
Toch besloot ik nog wel een aantal schetsen te maken van de main-flow van de app. 

![](https://github.com/JuulVrasdonk/search-the-museum/blob/main/assets/wiki/Wireframes%20-%20iPhone%2012%20-%201.png | width=100)
01 - Landing page

![](https://github.com/JuulVrasdonk/search-the-museum/blob/main/assets/wiki/Wireframes%20-%20iPhone%2012%20-%202.png | width=100)
02 - Zoeken...

![](https://github.com/JuulVrasdonk/search-the-museum/blob/main/assets/wiki/Wireframes%20-%20iPhone%2012%20-%203.png | width=100)
03 - Detail page

In deze schetsen ben ik niet echt ingegaan op de details. Het was puur om mijn ideeën even op papier te zetten. 

## Ophalen van de data

Nadat ik mijn snelle schetsen had gemaakt, ging ik meteen aan de slag met het ophalen van de data van 
[de API van het Rijksmuseum](https://data.rijksmuseum.nl/object-metadata/api/).
Dit had ik al eens eerder gedaan, dus dit ging vrij soepel voor mij. 

```jsx 
const url =`${config.api}${config.key}&q=${term}`

     fetch(`${url}`)
     .then(response => response.json())
     .then(data => {
         const artObjects = data.artObjects
     })
```

De URL is hierin opgebouwd uit 3 gedeeltes. 
1. De API URL, deze staat in mijn config object.
2. De API key, deze staat voor het gemak ook in mijn config object.
3. De (zoek)term, deze staat in een variabele en moet later dynamisch worden.

```jsx
 const config = { 
     api: `https://www.rijksmuseum.nl/api/nl/collection?key=`,
     key: `JXVjejNU`
 }

  const term = 'Rembrandt';
```

## Reflectie
Vandaag heb ik denk ik een prima start gemaakt aan mijn project. Morgen wil ik ervoor zorgen dat "term"
gelijk is aan zoekterm die wordt ingevuld in de input. Daarna kan mijn website wel wat styling gebruiken.



