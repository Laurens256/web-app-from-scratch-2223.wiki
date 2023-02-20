Dit project heeft een single page application (SPA) structuur. Dit betekent dat er maar 1 html pagina is en de rest van de content wordt geladen via javascript. Dit is vooral handig voor applicaties waar data vaak veranderd. In mijn project is dit niet het geval, maar het is wel een leuke uitdaging om dit te implementeren zonder framework :).

Om routing in een single page cleint-side application te implementeren, zijn 2 methodes mogelijk: hash based routing en path-based routing. Uiteindelijk heb ik gekozen voor path based routing omdat ik dat cooler vond. Hieronder een stukje over hoe deze methodes de HTML5 [History API](https://developer.mozilla.org/en-US/docs/Web/API/History_API) gebruiken.

## Hash based routing

Hash-based routing houdt in dat het deel na het "#" symbool wordt gebruikt om verschillende routes in de applicatie te vertegenwoordigen. Bijvoorbeeld, als je een applicatie hebt met routes voor "/home" en "/about", zouden de URL's er als volgt uit zien:

- http://example.com/#/home
- http://example.com/#/about

Om de route in een hash-based systeem te veranderen, kun je het hash-gedeelte van de URL bijwerken met bijvoorbeeld een `anchor` tag met een `href` met #. Deze verandering wordt in de locatiegeschiedenis van de browser getoond. Dit zorgt ervoor dat gebruikers tussen routes kunnen wisselen zonder dat de pagina refreshed.

## Path based routing

Path-based routing gebruikt de daadwerkelijke path van de URL om routes te onderscheiden. Bijvoorbeeld, dezelfde applicatie met routes voor "/home" en "/about" zou de volgende URL's gebruiken:

- http://example.com/home
- http://example.com/about

Om de route in een path-based routing-systeem te veranderen, kun je de HTML5 History API gebruiken om delen van de url te veranderen zonder opnieuw te laden. Dit wordt gedaan door `window.history.pushState({}, '', `/home`);` (of `changeState`).