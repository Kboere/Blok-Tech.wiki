# 📄 Templating

## Welke "templating engine" heb ik gebruikt?

Ik heb naar verschillende soort templating engines gekeken. denk bijvoorbeeld aan EJS, Handlebars, Pug etc. Via google zocht ik naar templating engines en vond deze link (Ivanovs (2023)). Hier kon ik vele templating engines zien en kon ik bekijken wat ik het handigst vond.

In de les hadden we al een aantal voorbeelden gezien, en toen ik eenmaal wat verder onderzoek had gedaan kwam ik uit op EJS. 
De voordelen van EJS zijn:
- Fast compilation and rendering
- Simple template tags: <% %>
- Custom delimiters (e.g., use [? ?] instead of <% %>)
- Sub-template includes
- Ships with CLI
- Both server JS and browser support
- Static caching of intermediate JavaScript
- Static caching of templates
- Complies with the [Express](http://expressjs.com/) view system
- Veel over te vinden

En dankzij deze punten heb ik besloten hiermee te gaan werken. Ik vond het makkelijk om te begrijpen en doordat er dus veel over te vinden was, kon ik heel snel op weg om pagina's te gaan maken voor mijn feature. Duidelijke instructies, veel forums met handige info (sommige wel outdated door de verschillende versies) en ook gelijk handig met JS zodat ik dat nog beter kan leren.

Veel van deze features begrijp ik nu natuurlijk nog niet, maar omdat het er zoveel hefet zou dit in een later stadium heel handig kunnen zijn denk ik.

Tijdens de installatie heb ik op verschillende pagina's info gevonden. Zo heb ik een [tutorial gedaan](https://levelup.gitconnected.com/render-dynamic-content-in-nodejs-using-templates-a58cae681148) over de set-up + een login systeem. Hier kwam ik goed mee uit de voeten en besloot dus om naar geen andere templating engine te gaan kijken.

## Handige tags voor EJS
```
<% 'Scriptlet'-tag, voor control-flow, geen uitvoer
<%_ 'Whitespace Slurping' Scriptlet-tag, stript alle witruimte ervoor
<%= Voert de waarde uit in de sjabloon (HTML-escaped)
<%- Voert de niet-escape-waarde uit in de sjabloon
<%# Commentaar-tag, geen uitvoering, geen uitvoer
<%% Voert een letterlijke '<%' uit
%> Gewoon eindigende tag
-%> Trim-mode ('newline slurp') tag, trimt na nieuwe regel
_%> 'Witruimte Door de eindtag te slurpen, wordt alle witruimte erna verwijderd
```

