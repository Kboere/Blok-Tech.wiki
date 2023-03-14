# ℹ Formatters

## wat is een formatter?
Het woord zegt het al een beetje, het "formatteert" een bestand in de gewenste stijl. Een formatter heeft als voordeel dat bestanden makkelijk te lezen zijn en andere geen wazige blur aan code zien maar een strak document dat goed overdraagbaar is. Formatters zijn er zodat je het jezelf makkelijk kunt maken en geen uren bezig bent om een eigen code stijl te maken.

## Waar kan een formatter opletten?
En formatter let op veel punten. Vaak zijn het standaard punten die in de programmer wereld wordt gebruikt. Denk bijvoorbeeld aan de aantal spaties of enters naar een code regel, de puntkomma's na het afsluiten van een code. Formatters kunnen zowel als in HTML, CSS of JS gebruikt worden en zijn custizable naar eigen smaak

## Welke formatter gebruik ik?
Prettier is een van de meest voorkomende formatter die er wordt gebruikt. Het handige aan deze formatter is dat het meerdere talen kan formateren en kun je een aantal opties aanpassen om jouw stijl te creëren. Kijk maar naar het voorbeeld hieronder, wat is fijner om te lezen?

```javascript
function HelloWorld({greeting = "hello", greeted = '"World"', silent = false, onMouseOver,}) {

  if(!greeting){return null};

     // TODO: Don't use random in render
  let num = Math.floor (Math.random() * 1E+7).toString().replace(/\.\d+/ig, "")

  return <div className='HelloWorld' title={`You are visitor number ${ num }`} onMouseOver={onMouseOver}>

    <strong>{ greeting.slice( 0, 1 ).toUpperCase() + greeting.slice(1).toLowerCase() }</strong>
    {greeting.endsWith(",") ? " " : <span style={{color: '\grey'}}>", "</span> }
    <em>
	{ greeted }
	</em>
    { (silent)
      ? "."
      : "!"}

    </div>;

}
```
## VS

```
function HelloWorld({
  greeting = "hello",
  greeted = '"World"',
  silent = false,
  onMouseOver,
}) {
  if (!greeting) {
    return null;
  }

  // TODO: Don't use random in render
  let num = Math.floor(Math.random() * 1e7)
    .toString()
    .replace(/\.\d+/gi, "");

  return (
    <div
      className="HelloWorld"
      title={`You are visitor number ${num}`}
      onMouseOver={onMouseOver}
    >
      <strong>
        {greeting.slice(0, 1).toUpperCase() + greeting.slice(1).toLowerCase()}
      </strong>
      {greeting.endsWith(",") ? (
        " "
      ) : (
        <span style={{ color: "grey" }}>", "</span>
      )}
      <em>{greeted}</em>
      {silent ? "." : "!"}
    </div>
  );
}
```