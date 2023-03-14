# 🛴 Progressive Enhancement & Client-side Component

## Wat is progressive enhancement?
Progressive enhancement is een principe binnen webontwikkeling dat er voor zorgt dat websites en webapplicaties die moderne technologieën gebruiken, toch zullen werken in browsers waarin deze functies niet worden ondersteund (Wat is Progressive enhancement? - Online Marketing Agency, 2021).

## Voorbeelden van progressive enhancement
hieronder zie je 2 voorbeelden van progressive enhancement. Hier kun je dus goed zien in het in zijn werking gaat en dat het niet te grootte stappen moeten zijn (zoals bij de taart)

Taart voorbeeld            |  Werking
:-------------------------:|:-------------------------:
![taart](https://github.com/Kboere/Blok-Tech/blob/main/wiki-images/eh1.png)  |  ![css](https://github.com/Kboere/Blok-Tech/blob/main/wiki-images/eh2.png)

## Welke feature(s) heb ik progressive enhanced gemaakt?
In mijn project maak ik gebruik van een formulier. in 'plain' html ziet dat er natuurlijk niet, kijk maar naar hieronder:

Zonder CSS            |  Met CSS
:-------------------------:|:-------------------------:
![foto zonder css](https://github.com/Kboere/Blok-Tech/blob/main/wiki-images/withoutcss.png)  |  ![css](https://github.com/Kboere/Blok-Tech/blob/main/wiki-images/css.png)

Buiten dit wilde ik ook ervoor zorgen dat wanneer mensen het formulier incompleet versturen je een pop-up te zien krijgt. hier heb ik gebruikt gemaakt van een web api, namelijk: `alert()`. bij [API's research](https://github.com/Kboere/Blok-Tech/wiki/api) kun je zien hoe ik dit heb geïmplementeerd in mijn project. hoe ziet de melding eruit?

![pop-up](https://github.com/Kboere/Blok-Tech/blob/main/wiki-images/popup.png)

Verdere enhancements heb ik helaas niet kunnen implementeren, maar wel onderzocht. zo wilde ik net als deze [codepen](https://codepen.io/alexandracaulea/pen/YzXdNbY), een survey gaan maken waarbij je tabs hebt en een stappen bar. Dit zou een goed enhancement zijn geweest maar ik had te weinig tijd hiervoor.

## Heb ik een fallback?
Sommige developers schakelen JavaScript uit. Waarom doen ze dit? JS kan namelijk behoorlijk vervelend zijn op bepaalde websites. Aangezien die vervelende "functies" worden aangedreven door JavaScript, zal het uitschakelen van JavaScript ook voorkomen dat de website deze vervelende functies laat werken. 

Maar wat als er "key features" gebruikt worden di alleen op JS runnen? Hiervoor heb je een fallback, ergens waar je ook terug kunt vallen. En in mijn geval is dat een vrij makkelijke oplossing. je kunt namelijk standaard in een formulier `required` meegeven. dit zorgt ervoor dat het laat zien welk veld fout is, bijna dezelfde werking dus! hoe ziet dat er uit in code?
```
<input  type="text" name="naam" placeholder="bijvoorbeeld: Car Meeting Drachten" required />
```
hier zie je dus dat `required` achterin in het input tag staat.

## Browser support
In mijn project maak ik gebruik van de web api: `alert()`. Dit is een wereld wijde bekende web api waardoor alle browser dit supporten: (Window.alert() - Web APIs | MDN, 2023)

| **Browsers:**  | Chrome | Edge | Firefox | Opera | Safari | Chrome Android | Firefox for Android | Opera Android | Safari on iOS | Samsung Internet | WebView Android |  Demo |
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
| **`Alert():`**  | ja, 1 | ja, 12 | ja, 1 | ja, 3 | ja, 1 | ja, 18 | ja, 4| ja, 10.1 | ja, 1 | ja, 1.0 | ja, 4.4 |  ja, 1.5 |

