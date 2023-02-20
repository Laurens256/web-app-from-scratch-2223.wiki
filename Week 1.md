# Week 1
In week 1 zijn we begonnen met het kiezen van een api en bijpassende user story. De api die ik heb gekozen is de [PokeApi](https://pokeapi.co/). Deze api levert data over alles random de Pokémon franchise. De user story bij mijn project is: **Ik wil de Pokémon FireRed pokedex kunnen bekijken op mijn telefoon.**

## Voortgang
Na de opzet van mijn project ben ik begonnen met het fetchen van data uit de Pokeapi. Omdat mijn focus ligt op Pokemon uit Pokémon FireRed / LeafGreen, heb ik ervoor gekozen om de Pokémon per regio uit de game te fetchen. Voor Pokémon FireRed gebruik ik de Kanto regio omdat dit de regio is waar de game zich (voornamelijk) afspeelt.

In week 1 is het me gelukt om de Pokémon uit de Kanto regio te fetchen en met wat metadata te tonen in de browser. Dit is hoe het er nu uitziet:
<p align="center">
  <img src="./img/week-1-pokedex.png" alt="pokedex week 1" />
</p>

### Structuur
De huidige structuur van het project is al erg modulair zodat ik later minder code hoef te schrijven en meer overzicht heb. Dit zorgt ervoor dat ik later makkelijk kan uitbreiden met meer functionaliteiten zoals filteren / sorteren.

### Routing
Voor de routing binnen mijn project, gebruik is hash-based routing. Omdat ik niet eerder een single page application heb gemaakt zonder framework moest ik hier eerst nog even naar kijken. Ik heb gekozen voor hash-based routing omdat het relatief makkelijk is te implementeren. Hieronder een stukje code wat de routing regelt:
```ts
const router = () => {
	const path = window.location.hash.substring(1) || '/';
	const route = routes.find((_route) => {
		// kijk of de huidige path evenveel delen heeft als de route
		const urlPathSegments = path.split('/').slice(1);
		const routeSegments = _route.path.split('/').slice(1);
		if (urlPathSegments.length !== routeSegments.length) return false;

		// loop om te kijken welk deel van de route een parameter is
		let param!: string;
		for (let i = 0; i < routeSegments.length; i++) {
			if (routeSegments[i].startsWith(':')) {
				param = urlPathSegments[i];
			} else if (routeSegments[i] !== urlPathSegments[i]) {
				// als de route niet overeenkomt met de url en geen param is gevonden, bestaat de route niet
				return false;
			}
		}
		_route.view(param);
		return true;
	});
	if (!route) {
		mainElement.innerHTML = '<h1>404 Page Not Found</h1>';
	}
};
```