# 🕸️ API's

## Wat zijn API's

## Externe API
Tijdens het onderzoek naar wat handige **externe api's** zouden kunnen zijn ben ik gaan zoek op het internet naar de top 50 api's. Hierdoor kwam ik als nel bij RapidAPI. Zij hebben een hub met ontzettend veel bruikbare API's (RapidAPI, z.d.). Ik bedacht mij dat ik wel een api met auto's kon gebruiken. zodat ik Autodata kon inladen. Dat zou namelijk best goed passen bij mij project.

Toch ben ik ik andere opties gaan verkennen en kwam toen bij een "weer API" (Free Weather API - WeatherAPI.com, z.d.). De documentatie was voor mij erg goed te begrijpen en ze hebben een tool waarmee je via hun site kunt bekijken welke opties er zijn. Naast het laten zien van alle weer gegevens van de komende dagen. kon je ook locatie based gegevens opvragen. En dat leek mij wel interressant! 

### Hoe ziet de code eruit?
```
// fetch current weather from API
    const response = await fetch('http://api.weatherapi.com/v1/ip.json?key=een-key=auto:ip')
    const weatherData = await response.json()

//data is from a different const
// If there is data, render these variables in zoekresultaat page
if (data) {
      res.render('pages/zoekresultaat', { data, weatherData, countEvents })
    } ....
```

In het zoekresultaat.ejs bestand moet ik vervolgens de variabele aanroepen door middel van tags. De code heironder geeft weer hoe ik dat gedaan heb:
```
<aside class="side-menu">
   <h3>Jouw locatie:</h3>
      <div class="weer-cont">
        <p><%= weatherData.country_name %></p>
        <p><%= weatherData.city %></p>
        <p><%= weatherData.ip %></p>
        <p><%= weatherData.localtime %></p>
      </div>      
</aside>
```
### Waar moet je mee opletten?
Veel van de **externe api's** hebben een "authorization key" nodig om de api te gebruiken. Dit kun je simpel verkrijgen door een account aan te maken waarna je en key kunt aanvragen of al krijgt.

## Web api's
Ook heb ik gebruik gemaakt van een web api. Via Mozilla kun je naar alle mogelijk web api's kijken die er zijn (Web APIs | MDN, 2023). Na wat rond zoeken en bedenken wat voor een web api ik in gebruik zou kunnen nemen dacht ik aan een alert box wanneer een formulier niet corect is ingevuld. Hiervoor kun je de `window.alert() of alert()` web api gebruiken. Hoe ziet dat er in mijn project uit?
```
function validateForm () {
  const validatie = document.forms.eventToevoegen['naam', 'datum', 'locatie', 'tijden', 'grootte', 'reistijd', 'soort', 'uploaded'].value
  if (validatie === '') {
    alert('Niet alle velden zijn ingevuld! controleer het formulier.')
    return false
  }
}
```






Write about what client or third party you researched and why you used specific API's for your feature.

* What web API's did you find that could be implemented in your project?
* What third party API's did you find that could be implemented in your project? Why did you choose your specific API? Based on documentation? Based on ease of use?
* Did the API hav exactly the data you were looking for or did you need to combine multiple API calls?
* How does the web API work?
* If you are using a third-party API how does it work? Do you need extensive authentication to interact with it?