SSR en SSG zijn twee manieren om de bestanden van je webpagina te genereren. Ze zijn ontstaan door de opkomst van SPAs (Single Page Applications). In de begindagen zorgden SPAs voor trage websites en usability issues. Om dit probleem op te lossen is SSR en SSG bedacht. 

Het grootste verschil tussen SSR en SSG is dat met SSR de HTML tijdens `runtime` wordt gegenereerd en met SSG wordt de HTML gegenereerd tijdens de `buildtime`. Websites die gebruik maken van SSG zijn extreem snel omdat de content al wordt aangeboden voordat je een request maakt. Aan de andere kant moet de website elke keer dat er een wijziging wordt aangebracht, opnieuw worden opgebouwd en opnieuw worden geladen. Ook zijn SSG websites minder interactief dan websites die gebruik maken van SSR. Een aantal voordelen die zowel SSR en SSG hebben zijn: SEO, usability en performance. En dit zorgt vervolgens weer voor meer verkeer naar je website.

Hieronder vind je de resultaten van het verschil in netwerkgebruik tussen Server Side Rendering en Static Side Generation bij het laden van de homepagina van de Ilojo Bar website. Bij beide tests heb ik de throttle op `slow 3G` gezet om een trage internetverbinding na te bootsen.

## Server Side Rendering

![afbeelding](https://user-images.githubusercontent.com/26089533/207021388-7205c7a6-559d-4a68-ab95-b74ac323cb9e.png)

Response Time: 3 min 6 sec

Kilobytes: 9200 KB


## Static Side Generation

![afbeelding](https://user-images.githubusercontent.com/26089533/207038740-626736c7-72e3-4ec3-aec7-885e429eb0f8.png)

Response Time: 2 min 36 sec

Kilobytes: 8800 KB

## Static Side Generation (background-img compressed)

Response Time: 1 min

Kilobytes: 4200 KB

![afbeelding](https://user-images.githubusercontent.com/26089533/215188719-15fdbe56-ec20-43f6-90f9-2cb41b97f68d.png)
