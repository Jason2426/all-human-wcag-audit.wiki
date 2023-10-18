## Handmatige tests 

### Keyboard keypoints

* Outline 

> Er is wel een outline bij de logo's en buttons maar niet bij de categorieeen. Bij categorieeen zie je een rood streepje onder de tekst, hetzelfde als je er over heen hovered met touchpad. Er zijn wel super veel categorieeen op de website waardoor het lang kan duren voordat diegene de knop of categorie kan aanklikken die hij/zij wilt ✅ 
* Tabbing works in a logical order 

> Ja het tabben werkt in een logische volgorde en slaat geen items over ✅ 

* Non-interactive content (e.g., headings) should avoid being focusable.

> Klopt de header zichzelf is geen interactief element dus die kun je niet selecteren bij het tabben. Ook de achtergrondvideo/foto kun je niet selecteren ✅ 


### Screenreader keypoints 

* All images have a proper `alt` text 

> Nee, ik heb met de browser inspector gekeken of wat images (ook op andere pagina's) een alt attribuut hebben maar die hebben ze niet. Ik kan begrijpen dat er mega veel foto's op de site staan en veel werk zou zijn maar mensen met een visuele beperking zullen werkelijk geen idee hebben hoe iets er dan ongeveer uit ziet ❌  

* Custom controls bij de aria-labels.

> //

* Reads elements in a logical order 

> Ja de screenreader van Mac leest alles in een logische volgorde ✅ 

## Interactive elements should be recognizable 

* Interactive elements like links and buttons should indicate their purpose and state

> Ja, als je door de site heen wilt tabben kun je dus duidelijk zien welk element geselecteerd is. Ook met de screenreader van Mac kan je het duidelijk zien ✅ 

* Similar to the focus requirement, interactive elements like links and buttons require a hover state

> Ja en nee. Bijna alle elementen in de navigation bar hebben een hoverstate. Een aantal niet waaronder de searchbar. Een paar buttons op de rest van de pagina hebben wel een hoverstate maar niet super zichtbaar, kan beter aangepast worden naar een zichtbare kleur. 

## Take advantage of headings and landmarks

* Proper use of h1-h6 hierarchy

> Er word geen goed gebruikt gemaakt van de h1-h6 hierarchy, bij de inspector zie ik geen h1's of tekst elementen gebruikt worden. 

* Use landmark elements and roles so users can bypass repetitive content

> Nee er worden bijna alleen maar divs gebruikt en er worden geen aria roles gegeven aan de divs. Ze hebben wel de header en footer als <header> en <footer> in de code gezet. 

* Avoid the usage of the role application 

> / 