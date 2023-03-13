# Version Control

## Wat is versiebeheer?
in het kort is versiebeheer het bijhouden van de verschillende fases van een document. Zo simpel ligt het natuurlijk niet maar in korte lijnen is dat het wel. Fouten kunnen snel gemaakt worden, je stuurt bijvoorbeeld de verkeerde code door, je merged per ongeluk een branch waardoor je hele website crashed of je verliest belangrijke informatie. Allemaal voorbeelden waarin het belagrijk is om een andere versie terug te kunnen zetten.

## Hoe werkt versiebeheer
Bij versiebeheer stel je documenten op één centrale plek digitaal beschikbaar. Zo kun je met teamleden tegelijkertijd -of onafhankelijk van elkaar- wijzigingen in een document aanbrengen. Hiermee voorkom je dat er allerlei ‘eigen’ versies in diverse mappen binnen je organisatie rondgaan. En loopt niemand het risico om zijn of haar aanvullingen en wijzigingen in een document kwijt te raken. Of dat je die van een ander per ongeluk overschrijft. Versiebeheer registreert automatisch – met datum en tijdstip – wat er in een document is gewijzigd. Ook kun je fases aan een document ‘hangen’ zoals bijvoorbeeld voorlopig, 2e versie en definitief. (M, 2023)

## Welke soort versiebeheer ga ik gebruiken?
ik ga gebruik maken van **Git**.

> Git is a version control system that you download onto your computer. It is essential that you use Git if you want to collaborate with other developers on a coding project or work on your own project. (Skoulikari, 2021)

Via Github (een remote server) en de Terminal (MacOS) kun je documenten doorsturen naar een repository die je hebt aangemaakt in Github. Er zijn andere servers die hetzelfde kunnen doen an Github zoals Bitbucket en GitLab, maar Github wordt wereldwijd het meestgebruikt en is er dus ook meer informatie over te vinden. (Skoulikari, 2021)

Door een repository lokaal te clonen kun je wijzigingen aanbrengen en deze vervolgen "pushen" naar de remote repository. Bij elke verandering maakt **Git** een nieuwe versie aan. Zo kun je fouten dus makkelijk terug draaien.

![Git](https://github.com/Kboere/Blok-Tech/wiki-images/git.jpg)

## Hoe schrijf je Commit berichten?
Chris beams heeft een gitstrategie geschreven waarin hij de 7 vuistregels beschrijft die handig zijn bij het schrijven van een **commit message**. deze 7 vuistregels zijn: (c, 2021)

1. Scheid het onderwerp van de body met een witregel
2. Beperk de onderwerpregel to 50 tekens
3. Begin de onderwerpregel met een hoofdletter
4. Beëindig de onderwerpregel nooit met een punt
5. Gebruik de gebiedende wijs in de onderwerpregel
6. Maak de body niet langer dan 72 tekens
7. Gebruik de body om uit te leggen wat en waarom in plaats van hoe

## Hoe ga ik commit berichten schrijven?
Alle vuistregels die Chris omschrijft zijn erg handig en wil deze dus ook gaan gebruiken. Wel geloof ik dat het schrijven van een body om meer uitleg te geven in mijn geval nog niet nodig is, ik werk in mijn eentje aan het project en begrijp daarom mijn pushes goed waaneer ik deze zo schrijf zoals Chris in zijn gitstrategie aangeeft.

Voorbeelden van commit messages kunnen zijn:
- Added feature
- Added events
- Added images in /folder/image.png
- Fetching Data





Write about how you version control your application.

* Do you use different branches for different features?
* How do you write your commit messages?
* When do you commit? 

Additionally you can explain how you use GitHub.

* Do you use the commandline and what commands do you typically use?
* Do you use a GUI or the version control build into your code editor?

Did you encouter any problems while setting up GitHub?

* Are you using SSH or personal access token?
* Did you have any merge conflicts or problems when merging?