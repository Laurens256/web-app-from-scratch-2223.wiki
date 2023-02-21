Om de type badges van de Pokémon te genereren heb ik twee verschillende methodes gebruikt (en de betere gekozen). De eerste manier die ik werkend heb gekregen, is `canvas`.

## Canvas
Canvas is een HTML element 	waarop je kan tekenen. Je kan bijvoorbeeld lijnen, circels of rechthoeken tekenen. De meeste computers zullen geen probleem hebben met het tekenen en inladen van een Canvas. Uit [deze](https://stackoverflow.com/a/30117147/16071690) benchmark bleek dat dit op mijn laptop ongeveer tussen de 0 en 1000 μs (¹⁄₁₀₀₀₀₀₀ seconde) duurt. Op minder krachtigere devices, zoals mijn (best nieuwe) telefoon, duurt het genereren van de badge ongeveer tussen de 300 en 1500 μs. Hoewel dit niet heel veel is, was het wel genoeg om me een betere manier te laten implementeren.

## CSS Gradient
De tweede gebruikte methode is CSS gradient. Dit was in eerste instantie mijn idee om de badges te genereren. Het lukte me best aardig om de gradient in een rechthoek te maken, totdat ik de "hapjes" uit de hoeken van de rechthoek wilde krijgen. De enige manier om dit effect van de badge na te maken (dacht ik) was door een border radius te gebruiken. Dat zag er toch niet zo goed uit als ik had gehoopt en dus stapte ik over naar Canvas.

### Mijn redder
Ik gebruikte dus de Canvas methode totdat mijn redder in nood, Sanne, mij heeft geholpen met het maken van de CSS gradient. Hoewel de Canvas code heel cool was, is een simpele CSS gradient vele malen beter. Hieronder een stukje van de CSS die het waarmaakt.
```css
/* background uitwerking van Sanne (heel cool) */
div.typebadge {
	--corner-size: 8px;
	background: linear-gradient(
				var(--badge-top, #9cdede) 50%,
				var(--badge-bottom, #ff5a8c) 50%
			)
			center center / 100% calc(100% - var(--corner-size)) no-repeat,
		linear-gradient(var(--badge-top, #9cdede) 50%, var(--badge-bottom, #ff5a8c) 50%)
			center center / calc(100% - var(--corner-size)) 100% no-repeat;
	width: 8em;
	aspect-ratio: 8 / 3;
	/* ... */
}

@media only screen and (max-width: 400px) {
	div.typebadge {
		--corner-size: 4px;
	}
}

div.typebadge::after {
	content: attr(data-type-visual);
	/* ... */
}
div.normal {
	--badge-top: #a8a878;
	--badge-bottom: #a8a878;
}

```


## Canvas code (voor archief)
Hoewel de Canvas code niet meer wordt gebruikt, sla ik hem hier toch even op voor de volledigheid en voor mijn eigen documentatie.
```ts
const typeColors = {
	normal: '#a8a878',
	fire: '#f08030',
	water: '#6890f0',
	grass: '#78c850',
	electric: '#f8b010',
	ice: '#98d8d8',
	fight: '#e83000',
	poison: ['#f85888', '#a040a0'],
	ground: ['#d8e030', '#b8a038'],
	flying: ['#98d8d8', '#a8a878'],
	psychic: '#f85888',
	bug: '#d8e030',
	rock: '#b8a038',
	ghost: '#a040a0',
	dragon: ['#6890f0', '#e83000'],
	dark: '#507888',
	steel: ['#a8a878', '#507888'],
	fairy: '#d692d4',
	unknown: ['#9cdede', '#ff5a8c']
};

const multiplier = 4;
const width = 32 * multiplier;
const height = 12 * multiplier;

for (const type in typeColors) {
	const canvas = document.createElement('canvas') as HTMLCanvasElement;
	canvas.width = width;
	canvas.height = height;
	const ctx = canvas.getContext('2d')!;

	if (typeof typeColors[type] === 'string') {
		ctx.fillStyle = typeColors[type];
		ctx.fillRect(0, 0, width, height);
	} else {
		ctx.fillStyle = typeColors[type][0];
		ctx.fillRect(0, 0, width, height / 2);
		ctx.fillStyle = typeColors[type][1];
		ctx.fillRect(0, height / 2, width, height / 2);
	}
	ctx.clearRect(0, 0, multiplier, multiplier);
	ctx.clearRect(width - multiplier, 0, multiplier, multiplier);
	ctx.clearRect(0, height - multiplier, multiplier, multiplier);
	ctx.clearRect(width - multiplier, height - multiplier, multiplier, multiplier);

	typeBadges[type] = canvas;
}

// Blijkbaar is het ~11x sneller om een canvas nieuw te maken dan om een bestaand canvas te klonen
const getTypeBadge = (type: string) => {
	const canvas = document.createElement('canvas') as HTMLCanvasElement;
	canvas.width = width;
	canvas.height = height;
	const ctx = canvas.getContext('2d')!;

	if (!typeColors[type]) {
		type = 'unknown';
	}

	// teken de badge een kleur of twee kleuren
	if (typeof typeColors[type] === 'string') {
		ctx.fillStyle = typeColors[type];
		ctx.fillRect(0, 0, width, height);
	} else if (typeof typeColors[type] === 'object') {
		ctx.fillStyle = typeColors[type][0];
		ctx.fillRect(0, 0, width, height / 2);
		ctx.fillStyle = typeColors[type][1];
		ctx.fillRect(0, height / 2, width, height / 2);
	}
	// haalt de hoekjes weg
	ctx.clearRect(0, 0, multiplier, multiplier);
	ctx.clearRect(width - multiplier, 0, multiplier, multiplier);
	ctx.clearRect(0, height - multiplier, multiplier, multiplier);
	ctx.clearRect(width - multiplier, height - multiplier, multiplier, multiplier);

	return canvas;
};
```