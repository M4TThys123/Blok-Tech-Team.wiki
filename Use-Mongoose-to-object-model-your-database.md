## Wat is Mongoose

Mongoose is een soort extra laag bovenop MongoDB, met de hulp van schema's en models kan je de collecties in je database definiëren en deze makkelijk ophalen. 

## Models
Voor elke collectie die je in de database ziet maakt je een model aan. Elk model heeft een eigen JavaScript bestand in een mapje models.

![](https://github.com/M4TThys123/Blok-Tech-Team/blob/main/imagesWiki/models.png)

In het model bestand definieer je de velden die in je in de database collectie staan. Je geeft aan welk data type elke veld heeft en of ze required zijn of niet. 

![](https://github.com/M4TThys123/Blok-Tech-Team/blob/main/imagesWiki/profielmodel.png)

De models roep je aan in de index.js pagina 

![](https://github.com/M4TThys123/Blok-Tech-Team/blob/main/imagesWiki/modelsindex.png)

Waar je normaal de collectie ophaalde in je code verwijs je nu naar je model

![](https://github.com/M4TThys123/Blok-Tech-Team/blob/main/imagesWiki/modelaanroepen.png)

## Keuzes
Vanwege tijd gebrek heb ik besloten niet verder in te gaan op Mongoose, ook omdat ik niet teveel de code van andere wilde veranderen zodat ze er zelf ook nog aan konden werken. 