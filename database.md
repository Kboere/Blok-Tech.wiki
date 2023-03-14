# 📊 Database Structure

## MongoDB database
Om de app werkend te krijgen is er een database nodig. Vanuit school gaan we werken met MongoDB. Het aanmaken van een database is voor beginnende wellicht wat moeilijk maar de documentatie is goed te begrijpen en er is ook veel te vinden op het internet.

Mijn database bestaat uit 2 collections. De ene colllections is voor de ingezonden formulieren en heet "forms" en de ander het "events" voor de toegevoegde evenementen. maar hoe zet je nu data in de database?

## Data in de database zetten
In het voorbeeld hieronder zie je hoe je door middek van de "Insert" methode document naar de "forms" collection kan versturen.
```
// adds a event to collection "events"
app.post('/succes', upload.single('uploaded'), async (req, res, next) => {
  try {
    // Construct a document
    const addevents = {
      eventnaam: req.body.naam,
      datum: req.body.datum,
      tijd: req.body.tijden,
      foto: req.file.path,
      grootte: parseInt(req.body.grootte),
      reistijd: parseInt(req.body.reistijd),
      soort: req.body.soort,
      locatie: req.body.locatie
    }
    console.log(addevents.foto)
    // Insert a single document, wait for promise so we can read it back
    await cole.insertOne(addevents)
    res.render('pages/succes')
  } catch (err) {
    console.log(err.stack)
  }
})
```

Zoals je ziet maak ik gebruik van de **req.body**. Dat is een variabele waarin de gegevens van het verzonden formulier wordt opgeslagen. Om specifiek data uit het formulier te halen moet je binnen je HTML of ander template engine in de input een name: '' meegeven. een voorbeeld is: `<input type="radio" name="test"/>`. Nu kun je door middel van `req.body.test` de input krijgen van dat veld.

## Hoe krijg je data uit de database?
Hiervoor gebruik we de "find" methode of de "findOne" methode als we 1 document willen krijgen. In het voorbeeld hieronder zie je hoe ik door middel van 3 verschillende variabele die ik het het formulier van de gebruiker pak een aantal events te zien krijg.
```
// checks if all elements compare to a event
    const data = await cole.find(
      { 
        $and: [
          { reistijd: { $not: { $gte: parseInt(req.body.reistijd) } } }, 
          { grootte: { $not: { $gte: parseInt(req.body.grootte) } } }, 
          { soort: req.body.soort }
        ] 
      }).toArray()
```

In de documentatie van MongoDB kun je vele verschillen parameters vinden waardoor je jouw zoekopdracht kunt verfijnen. Ik heb gebruik gemaakt van: $and, $gte en $not

## Hoe ziet de data er in de database uit?
In de "forms" collection zie je deze gegevens binnen komen:

![form collection](https://github.com/Kboere/Blok-Tech/blob/main/wiki-images/formcol.png)


In de "events" collection zie je deze gegevens binnen komen:

![event collection](https://github.com/Kboere/Blok-Tech/blob/main/wiki-images/eventscol.png)