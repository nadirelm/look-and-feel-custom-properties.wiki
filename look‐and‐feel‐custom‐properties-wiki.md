## Schets
![](https://github.com/nadirelm/look-and-feel-custom-properties/blob/main/IMG_7487.jpg?raw=true)

## Bouwen
Ik ben begonnen met research doen naar custom properties. Van https://css-tricks.com/a-complete-guide-to-custom-properties/ heb ik al mijn informatie vandaan over custom properties. ik ben begonnen met een kleur variable aan te maken in :root. Zo hoef ik maar 1 keer de kleur aan te passen in de css en veranderd de kleur bij meerdere classes.

![Voorbeeld](https://github.com/nadirelm/look-and-feel-custom-properties/blob/main/Screenshot%202023-11-24%20at%2011.29.38.png?raw=true)

Ik kan op deze manier bijvoorbeeld ook een dark/light mode inbouwen die zich aanpast aan de browser instellingen.

![voorbeeld darkmode](https://github.com/nadirelm/look-and-feel-custom-properties/blob/main/Screenshot%202023-11-24%20at%2011.31.09.png?raw=true)

Darkmode:
![dark](https://github.com/nadirelm/look-and-feel-custom-properties/blob/main/Screenshot%202023-11-24%20at%2011.58.44.png?raw=true)
`@media (prefers-color-scheme: dark) {
    :root {
        /*colors*/
        --backgroundMain: #000000;
        --background: #292929;
        --color: #FFFFFF;
    }
}`

Lightmode:
![Lightmode](https://github.com/nadirelm/look-and-feel-custom-properties/blob/main/Screenshot%202023-11-24%20at%2011.59.05.png?raw=true)
`@media (prefers-color-scheme: light) {
    :root {
        /*colors*/
        --backgroundMain: #FFFFFF;
        --background: #FFFFFF;
        --color: #292929;
    }
}`

## Analyse

Ik heb geleerd hoe ik een property maak in css en kan gebruiken om bijvoorbeeld een dark theme in te stellen voor de site.