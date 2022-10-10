# Uitleg
Om mijn schetsen te kunnen realiseren in code heb ik in de css gebruik gemaakt van de volgende properties:
* `grid-template-columns` hiermee kan je aangeven hoeveel kolommen er moeten komen op je site.
* `grid-template-rows` met deze property kan je aangeven hoeveel kolommen je wilt op je site.
* `grid-gap` door deze property kan je een gap geven in de grid. Dit zou je kunnen zien als een gutter.
* `grid-template-areas` hiermee kan je met namen aangeven wat waar moet komen in welke cell in de grid. Deze namen pas je later toe in de selector van een HTML element.
* `grid-area` deze gebruik je in de HTML element waarvan je deze in een bepaalde area van de grid wilt hebben. Hier moet je dan de naam van de area benoemen die jij hebt aangewezen in de `grid-template-areas` property.

# Voorbeeld
Voorbeeld van hoe ik dit heb toegepast in mijn eigen code:
* Basic layout 1

Hier maak ik een grid en geef ik een letter aan elke cell die ik aan een bepaalde element wil toepassen.

      body {
        display: grid;
        grid-template-columns: 1fr 1fr 1fr 1fr;
        grid-template-rows: 1fr 1fr 1fr 1fr 1fr 1fr;
        grid-gap: 15px;
        grid-template-areas: 
        "h h h h"
        "n m m m"
        "n m m m"
        "n m m m"
        "n m m m"
        "f f f f"
        ;
      }


Hier wijs ik de letters van de grid areas toe aan de HTML elementen.

      header {
        grid-area: h;
      }

      nav {
        grid-area: n;
      }

      main {
        grid-area: m;
      }

      footer {
        grid-area: f;
      }