# Basic zu ID verwirrung ( erstmal auf ./Zitate basiert)

| Command | Description |
| --- | --- |
| zitate()| Gibt den HTML-Text für die Zitatansicht zurück. |
|zeigeZitat() in zitate.ts  |Lädt Daten und schreibt einen Zitattext in den Absatz. |
|async |Die Funktion gibt ein Promise zurück und darf await verwenden. |
|const data |Speichert die eingelesenen Daten – hier eine Liste von Zitatobjekten |
|  | |
|  | |
|  | |
## geplante lokale JSON-Datei
`export async function zeigeZitat() {
    const response = await fetch("/zitate.json");
    const daten = await response.json();

    const element = document.querySelector("#zitat");

    if (element) {
        element.textContent = daten[0].text;
    }
}`
| verweis| wo| Bedeutung|
| --- | --- |---|
| id="zitat" | HTML | gibt Element id zitat|
| querySelector("#zitat")|TS|	querySelector verwendet CSS-Selektoren. # bedeutet dort „ID“.|
|getElementById("zitat") | TS |Sucht ausdrücklich nach einer ID, deshalb wird kein # benötigt.|
|querySelector(".zitatebody") | TS |Der Punkt bedeutet „Klasse“ statt „ID“.|
| | |
| | |
| --- | --- |
<img width="867" height="1065" alt="image" src="https://github.com/user-attachments/assets/bb6905d5-cb99-4310-beeb-781c4e43e752" />

***