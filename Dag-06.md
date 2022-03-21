# Problemen met de routing
Op dag 06 kwam ik erachter dat de routing niet helemaal werkt zoals het hoort. Zeg gerust **helemaal niet**.

## Het probleem
In eerste instantie leek alles goed te gaan met mijn routing. Als ik op een zoekresultaat klikte liet hij een nieuwe
"hash-pagina" zien, met daarop de titel van het resultaat. Ook veranderde de URL naar de ID van het kunstwerk, deze wordt 
in de Rijksmuseum API meegegeven. 

Maarrr...

Op het moment dat er op de terugknop van de browser werd geklikt ging het mis. De History API ging namelijk gewoon terug
in de History stack. Dit betekende dat de browser ook terugwilde naar de detailpages van kunstwerken die eerder al eens 
waren bekeken. De URL met het ID van het kunstwerk werd dan alleen niet meer gevonden. Omdat de ```/detail.js``` module 
werd gerefresht doordat de fetch alweer opnieuw was afgespeeld (bij een nieuwe zoekactie). ```/detail.js``` wist dus simpelweg 
niet meer wat het ID betekende. En ik kreeg dus een **404-error**. 

Nadat ik dit probleem helemaal had doorgrond besloot ik toch te gaan kijken naar de Routie micro-library. Ik denk dat ik het
met meer tijd wel had kunnen oplossen. Maar dan moest ik de history echt even goed onderzoeken. Heel interessant maar met enige
tijdsdruk moest ik toch naar route gaan kijken. 


## Reflectie
Dag 06 was een beetje frustrerend. Ik dacht dat ik een oplossing gevonden had. Maar mijn oplossing
van dag 05 bleek niet te werken. Tristan heeft wel een mooie oplossing voor de routing gemaakt, waarbij hij
ook gebruikt maakt van Routie. Ik ga kijken of hij me nog verder kan helpen. 