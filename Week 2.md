# Week 2
In week 2 ben ik vooral verder gegaan met het uitwerken van de detailspagina. Hierna wil ik graag nog filters / sorteren implementeren toevoegen en een scherm om de regio zelf te kunnen kiezen.

## Voortgang
Deze week ben ik overgestapt van hash-based routing naar path-based routing. Hiervoor gebruik ik de HTML5 history api. Meer over de verschillen tussen deze twee is te lezen bij: [Routing](https://github.com/Laurens256/web-app-from-scratch-2223/wiki/routing).

Naast de routing, ben ik verder gegaan aan de 'detailpagina' van de Pokémon. Op deze pagina is wat informatie over de Pokémon en een plaatje te zien. Na een lange dag CSS'en is deze pagina eindelijk ook af en responsive. Mogelijk voeg ik later nog meer interactie toe maar de prioriteit ligt nu meer bij het filteren / sorteren.

<p align="center">
  <img src="./img/week-2-details.png" alt="details pagina week 2" />
  Over de plaatsing / styling van de 'back' button ben ik nog niet helemaal uit
</p>

### Scroll margin
Later in de week ben ik verder gegaan met het uitwerken van interactie met betrekking tot scrollen in een lijst me Pokémon. Wanneer je door een lijst scrolled, is niet het onderste item geselecteerd, maar 1 van de middelste. Dit had ik eerder met Typescript uitgewerkt en dat werkt prima. Toch heb ik nog onderzoek gedaan naar `scroll-margin` van CSS. In het kort samengevat: `scroll-margin` werkt niet hetzelfde als mijn Typescript uitwerken omdat dit niet werkt wanneer je door de lijst tabbed. Daarom houd ik de Typescript uitwerking voor nu aan.
