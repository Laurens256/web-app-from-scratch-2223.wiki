# Week 3
Tijdens week 3 ben ik bezig geweest met het filters scherm en heb ik veel andere (kleine) dingetjes opgepakt die nog moesten gebeuren.

## Voortgang

### Filters
Op de filterpagina kan je filters of een sorteer-volgorde kiezen. De code voor het sorteren van de Pokémon had ik eerder al geschreven en hoefde ik dus alleen aan dit scherm te koppelen. Voor het filteren moet nog wat code worden geschreven. 

In de originele Fire Red Pokédex kan je filteren op de habitat van de Pokémon. Hiervoor heeft de PokeApi wel een endpoint maar die ga ik niet gebruiken. Omdat mijn Pokédex specifiek over één regio gaat, en het habitat endpoint geen regio als parameter aanneemt, haal ik eerst alle Pokémon uit mijn regio op en filter ik daarna zelf met Javascript op habitat. Hoe ik dit precies ga uitwerken weet ik nog niet helemaal.

<p align="center">
  <img src="./img/week-3-filters.png" alt="filters pagina week 3" />
  Details pagina met placeholder image rechts
</p>