# ⚙️ Application Structure

## De client/server flow
In het plaatje hieronder zie je hoe de flow eruit ziet tussen de client side en server side en de database.
![flow](https://github.com/Kboere/Blok-Tech/blob/main/wiki-images/flow.jpg)

## Hoe werkt het?

- Get index: 
De index pagina is de homepagina, Op deze pagina staat een formulier waarbij de gebruiker voorkeuren kan aangeven naar welk event hij/zij wil gaan. Wanneer de de gebruiker naar bijvoorbeeld: www.voorbeeld.nl/index gaat, laadt de server side de **get** methode en geeft aan de client side de index pagina weer.

- Get add events: 
De add events is een pagina waarbij je evenementen kunt toevoegen. Op deze pagina staat ook een formulier. Wanneer de de gebruiker naar bijvoorbeeld: www.voorbeeld.nl/addevent gaat, laadt de server side de **get** methode en geeft aan de client side de add event pagina weer.

- Post zoekresultaat: 
Dit is een formulier op de index pagina. de gebruiker vult zijn of haar voorkeuren in. de gegevens worden verstuurd naar de **database**. Hier wordt er gezocht naar vergelijkbare antwoorden die de gebruikt in het formulier heeft ingevuld. Als deze zijn gevonden wordt de Zoekresultaat pagina geladen met alle gevonden evenementen.

- Post succes: 
Dit is een formulier op de add events pagina. de gebruiker vult het formulier in om een evenement toe te voegen. Dit wordt naar de **database** verstuurd en wanneer het gelukt is om het in de database te krijgen word de succes pagina gerendered en kun je vanaf daar terug naar de index pagina.

- use 404:
Wanneer een gebruiker een url opzoekt die niet bestaat krijgt hij/zij een 404 pagina te zien. dat betekent dat de pagina niet gevonden is en de gebruiker en actie moet ondernemen.