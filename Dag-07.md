# Eindelijk werkt de routing
Op dag 07 is het me eindelijk gelukt om de routing op een goede manier 
aan de praat te krijgen. Dit met de nodige hulp van Tristan en Daan. 

## Een goede template returnen
Ik besloot eerst een goede resultaten template te returnen in ```/buildResults.js```.
Zodat ik deze ook makkelijk kon gebruiken voor mijn detail page. Het is beter om voor de detailpage een
eigen template te maken. Maar door wat tijdnood koos ik ervoor om deze template te recyclen.  

```JS
const itemTemplate = `
      <a href="#artwork/${piece.id}">
           <figure>
                <img src="${piece.singleURL}" loading="lazy" alt="${piece.title}" class="item">
                <figcaption>${piece.title}</figcaption>
            </figure>
      </a>
`;
```

Vervolgens return ik ```itemTemplate``` zodat ik hem ik kan gebruiken in ```/detail.js```:

```JS
return {pieceTitle, itemTemplate, pieceMaker, pieceImage, id}
```

Hierna moest ik ervoor zorgen dat de routing goed werkte. 

## Werkende routing 🥳
Ik heb uiteindelijk de routing nog aan de praat gekregen. 

Eerst maakte een nieuwe ```<section>``` in HTML om hier de detailTemplate in te laden. 
Daarna zei ik tegen routie dat de code voor het laten zien van de template uitgevoerd mag worden als
de url ```'artwork/:id'``` is. Hierin gebruik regular expressions om aan te geven dat ID van alles kan zijn. Maar er moet 
in ieder geval altijd ```artwork/``` voor staan. Dit gebeurt alleen als ik op een zoekresultaat klik. 
Omdat om ieder zoekresultaat ```<a href="#artwork/${piece.id}">``` staat. 

Daarna voer ik meteen de volgende code uit:

```JS
 while (ul.firstChild) {
     ul.removeChild(ul.firstChild);
 }
```
Dit doe ik om de oude templates te verwijderen uit de detail ```<section>``` in mijn html. Anders stapelen 
de detailpagina's zich op in mijn DOM. En dat willen we natuurlijk niet hebben. Hierna filter ik de kunstwerken 
zonder ID eruit omdat ik hier niet mee kan werken. 

```JS
let filterOnID = newData.filter(item => item.id === id);
             filterOnID.forEach(item => {
                 const figures = item.itemTemplate;
                 const li = document.createElement('li');
                 li.innerHTML = figures;
                 ul.appendChild(li);
             })
             updateUI("detail");
         },
```
Ook roep ik ```updateUI``` aan met als parameter ```"detail"```. Hier kom ik zo op terug. 
Het is belangrijk om te weten dat ```updateUI("detail")``` alleen wordt aangeroepen als de
URL ```'artwork/:id'``` is. Als dit niet het geval is wordt ```updateUI("normal")``` aangeroepen. 

```JS
" ": () => {
             updateUI("normal");
         }
});
```

Daarna beschrijf ik de updateUI functie. 

```JS
   function updateUI(route) {
         sections.forEach((item) => {
             item.classList.add("disabled");
         });
         let activeSection = document.querySelector(`[data-route=${route}]`);
         activeSection.classList.remove("disabled");
   }
```
Deze functie zorgt er eerst voor dat de detail ```<section>``` een class van ```.disabled``` heeft. In css zeg ik 
hierbij dat de ```display: none;``` is. Zodat de ```<section>``` niet te zien is. Dit wil ik eigenlijk togglen als er
op een zoekresultaat wordt geklikt. 
En dat doe ik door naar de ```data-route``` te kijken. Mijn HTML is namelijk zo opgebouwd.

```HTML
<section class="search-section" data-route="normal"></section>
<section class="details disabled" data-route="detail"></section>
```
In de updateUI function kijk ik dus of wat de ```data-route``` is. En verwijder de ```.disabled``` class. 
Als de routie functie dus teruggeeft dat de route "details" is geworden wordt ```.disabled``` van de detail
section afgehaald. 

## Reflectie
Eindelijk werkt het! Ik had hier nog wel de nodige hulp van mijn mede studenten van nodig. Maar
van deze code heb ik heel veel geleerd. Ik weet hoe het werkt. En het is ook fijn dat Routie een paar problemen
uit zichzelf oplost. Eerst wilde ik de routing graag vanilla oplossen. Maar met Routie begreep ook veel beter 
hoe routing in de core nou eigenlijk werkt. Omdat het met het gebruik van Routie meer over het tonen van een andere pagina gaat dan 
over bijvoorbeeld de History API. De details pagina is niet gestyled omdat ik daar niet aantoe ben gekomen. Dat vind ik jammer
omdat ik dat soort dingen juist heel leuk vind. Maar ik ben ook blij met het uiteindelijke resultaat van mijn app. Er missen nog een aantal dingen. Die heb ik simpelweg niet kunnen doen door de tijdnood.
