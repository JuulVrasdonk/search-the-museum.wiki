# Refactoren!!! 🏭
Vandaag heb ik gekeken naar het refactoren van de JS in mijn app. 
Ook kregen we een korte introductie naar Routing, dit had ik nog nooit gebruikt
maar ik wist wel ongeveer wat het was. 

## Modules, Modules, Modules ⚙️
Ik begon na het college met het modulair maken van mijn code
dit heb ik al meerdere keren gedaan. Maar toch is het iedere keer
nog best een beetje gezeur. Vandaag was dat niet anders.  

Ik vind het het lastigst om de verschillende modules met elkaar te laten 
communiceren. Door heel wat console loggen kwam er achter hoe ik dit makkelijk kon doen. 

Om een overzicht te creeëren van mijn modules heb ik hier een kleine lijst gemaakt de belangrijkste. 
* getData => selecteert de juiste stukjes data uit de API en stuurt ze door.
* cleanData => zorgt ervoor dat items zonder image-URL worden gefilterd en stuurt dit door.
* buildResults => bouwt figures van de resultaten uit de API.
* detail => Maakt een route naar de details pagina's van de kunstwerken. 

## Route naar details 🚏
Ik heb gebruik gemaakt van vanilla routing. Hierin gebruik de ID die de API met ieder kunstwerk 
meegeeft om zo voor ieder kunstwerk een eigen detail pagina te kunnen maken. Dit ID geef ik eerst 
als ID attribute mee in de DOM. Dit doe ik in de buildResults module. 

```jsx
figure.setAttribute("id", piece.id)
``` 
Dit ID gebruik ik vervolgens in de detail module om voor alle zoekresultaten 
een eigen URL te maken. Dit is gelukt.🥳

```jsx
const detail = () => {
     const allResults = document.querySelectorAll('figure');

     allResults.forEach(figure => {

         const detailTemplate = `<h1>About</h1>`

         const key = `/${figure.id}`;

         const routes = {
             [key]: detailTemplate    
         };

         console.log(Object.keys(routes));



         const rootDiv = document.getElementById('root');
         rootDiv.innerHTML = routes[window.location.pathname];



         const onNavigate = (pathname) => {
             window.history.pushState({}, 
                 pathname,
                 window.location.origin + pathname
             )
             rootDiv.innerHTML = routes[pathname]
         }



         window.onpopstate = () => {
             rootDiv.innerHTML = routes[window.location.pathname]
         }


         figure.addEventListener('click', event => {
             onNavigate(Object.keys(routes));
         })

             })
}
```

***
## Reflectie
Ik heb vandaag echt heel lekker door gewerkt. Al mijn code staat in overzichtelijke 
code en ik heb mijn eerste stappen gezet in de wereld van routing. 
Morgen wil ik een detail-pagina-template maken waarin ieder kunstwerk past. 
Ook wil ik nog kijken naar de states van mijn app.


