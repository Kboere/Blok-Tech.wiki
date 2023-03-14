# 🕸️ API's

## Wat zijn API's
Een API (Application Programming Interface) is een software-interface die het mogelijk maakt dat twee applicaties met elkaar kunnen communiceren. Je zou kunnen zeggen de boodschapper die een verzoek indient bij een provider en vervolgens het antwoord terugkoppelt (Wat is een API en wat kan je ermee?, z.d.).

## Externe API
Tijdens het onderzoek naar wat handige **externe api's** zouden kunnen zijn ben ik gaan zoek op het internet naar de top 50 api's. Hierdoor kwam ik als nel bij RapidAPI. Zij hebben een hub met ontzettend veel bruikbare API's (RapidAPI, z.d.). Ik bedacht mij dat ik wel een api met auto's kon gebruiken. zodat ik Autodata kon inladen. Dat zou namelijk best goed passen bij mij project.

Toch ben ik ik andere opties gaan verkennen en kwam toen bij een "weer API" (Free Weather API - WeatherAPI.com, z.d.). De documentatie was voor mij erg goed te begrijpen en ze hebben een tool waarmee je via hun site kunt bekijken welke opties er zijn (Interactive Weather API Explorer - WeatherAPI.com, z.d.). Naast het laten zien van alle weer gegevens van de komende dagen. kon je ook locatie based gegevens opvragen. En dat leek mij wel interessant! 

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
// in addevent.ejs file
<form name="eventToevoegen" action="succes" method="post" class="survey-add" enctype="multipart/form-data" onsubmit="return validateForm()">
...
...
</form>


// in index.js file
function validateForm () {
  const validatie = document.forms.eventToevoegen['naam', 'datum', 'locatie', 'tijden', 'grootte', 'reistijd', 'soort', 'uploaded'].value
  if (validatie === '') {
    alert('Niet alle velden zijn ingevuld! controleer het formulier.')
    return false
  }
}
```

Je ziet hier dus dat er binnen de functie wordt gekeken naar een formulier met de `name: eventToevoegen` en waarbij en binnen het formulier een aantal input's bestaan die elk ook een `name: ...` hebben. Op het moment dat deze leeg zijn en je het formulier verstuurd door op de knop te drukken geef je de formulier knop een `onsubmit` functie mee die `valditaform()` heet. Nu wordt er dus gekeken of er iets leeg is en zo ja, dan zie je een alert box met de fout die is opgetreden.

