# Het zoeken verbeteren. 
Vandaag heb ik gekeken naar zoeken en tonen van de zoekresultaten. 

## Kunnen annuleren❌
Met classlist.add heb ik ervoor gezorgd dat de main een donkere background krijgt als
het form wordt gefocust. Ook verschijnt de "annuleren" knop als het form wordt gefocust.

```jsx
searchBar.addEventListener('focus', () => {
     main.classList.add('focussed-main');
     searchBar.classList.add('focussed-searchbar');
     hideButton.classList.add('focussed-hidebutton');
})
```

Daarna remove ik de classlists weer als er op de "hideButton" oftewel annuleren-knop
wordt geklikt 

```jsx
hideButton.addEventListener('click', () => {
     main.classList.remove('focussed-main');
     searchBar.classList.remove('focussed-searchbar');
     searchBar.value = '';
     hideButton.classList.remove('focussed-hidebutton');
})

```

Dit verwijderde de gezochte kunstwerken alleen niet. Dus voegde ik dit toe:

```jsx
hideButton.addEventListener('click', () => {
    document.querySelectorAll('.item').forEach(item => {
         item.remove();
     }) 
```

Daarna wilde ik wat meer controle over het tonen van mijn zoekresultaten. 
Ik zette de images in een figure zodat ik er ook nog een figcaption aan toe kan voegen. 

```jsx
         pieces.forEach(piece => {
             const figure = document.createElement("figure")
             const img = document.createElement("img");
             const figCaption = document.createElement("figcaption")
             img.src = piece.singleURL;
             img.setAttribute("loading", "lazy");
             img.setAttribute("alt", piece.title);
             img.classList.add('item');
             figCaption.textContent = piece.title
             figure.appendChild(img)
             figure.appendChild(figCaption)
             const src = document.querySelector("main > section");
             src.appendChild(figure);
         });
```

Daarna haalde ik de scrollbar weg en zorgde ik voor wat scroll-snap.

```jsx
     -ms-overflow-style: none;  
     scrollbar-width: none; 
     scroll-snap-type: x mandatory;
     scroll-snap-points-x: repeat(300px);
```

Als laatste zorgde ik ervoor dat de titels niet langer konden worden dan 40 karakters.
En ronde ik het af met "...".

```jsx
figCaption.textContent = piece.title.length > 40 ? piece.title.substring(0, 40 - 3) + "..." : piece.title;
```

***

## Reflectie
Deze wiki is eigenlijk een samenvoeging van twee halve (vakantie) dagen achter elkaar. 
Wel lekker gewerkt. Ik wil me verder gaan focussen op routing. Dat heb ik nog nooit echt gebruikt
maar klink wel heel interessant. 

