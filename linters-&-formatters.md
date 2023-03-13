# 📎 Linters & formatters

## Wat zijn linters?
Een linter is een tool om jou te helpen bij het opsporen cab errors en fouten in de code die je hebt geschreven. Welke fouten dit zijn, zijn bijvoorbeeld syntaxfouten, typefouten, variabelen die niet zijn gedeclareerd of niet gedefineerd of "Deprecated" functies die op een betere of mooiere manier geschreven kunnen worden. Deze bugs zijn makkelijk op te sporen doordat er precies wordt aangegeven op welke lijn de fout/error zit en welke oplossing ervoor kan zorgen dat deze fout/error voorkomen kan worden. 

Linters kunnen er in groepsverband voor zorgen dat iedereen dezelfde stijl gebruikt tijdens het coderen, zodat het lijkt alsof het bestand door 1 iemand is gemaakt. Door instellingen aan te passen kun je ervoor zorgen dat je berichten juist aan of uit kunt zetten. Soms bepaal je als team/individueel om bijvoorbeeld wel een Semi-colon (;) te gebruiken en dan kan het vrij irritant zijn als je hier een foutcode van krijgt.

## Welke Linters heb ik onderzocht en welke ga ik gebruiken?
Er zijn best wel wat linters met elk hun eigen handige of onhandige functies. JSHint, JSLint of ESlint, deze 3 heb ik bekeken en hieronder zie je een kort beschrijving van wat welke linter in het algeeemn goed doet: (JavaScript Linters, 2018)

- JSLint: Vele opties & goed customizable. Gebaseerd op Douglas Crockford's Javascript. Hij is een Amerikaanse computerprogrammeur die betrokken is bij de ontwikkeling van de JavaScript-taal. Hij specificeerde o.a. het gegevensformaat JSON.

- JSHint: Wordt geleverd met handige standaardinstellingen, maar biedt veel meer configuratiemogelijkheden dan JSLint. Hierdoor kan het zijn dat dit ook minder gebruiksvriendelijk is.

- ESLint: Misschien wel de meest wereldwijd gebruikte linter en een uiterst configureerbare linter die ook JSX ondersteunt en scripts automatisch kan opmaken zodat deze overeenkomen met de opmaakstijl van jouw voorkeur.

### welke linter ga ik gebruiken?
Tijdens het onderzoeken naar een linter kwam ik er al snel achter dat er veel documentatie te vinden was over ESLint. En omdat ik gebruik maak van VS Code en zag dat ESLintmeer werd gedownload dan de andere 2, waarbij JSHint ook nog een niet meer werd ondersteunt, was de keuze snel gemaakt.

**Voordelen van ESLint**
ESLint zorgt ervoor dat het je tijd kan besparen om fouten en errors op te sporen in plaats van handmatig door de code te kijken. Ook is ESLint gratis te gebruiken en focust het zich vooral op de kwaliteit van de code zodat het duidelijk en makkelijk te lezen valt. Naast deze dingen kun je ESLint goed customizen zodat je jouw eigen code-stijl kunt hanteren.

**Nadelen van ESLint**
Een nadeel van ESLint is vooral dat het voor de beginnende gebruiker moeilijk is om het te gebruiken omdat de documentatie wat vaag en abstract is. Gelukkig is er veel online te vinden.
