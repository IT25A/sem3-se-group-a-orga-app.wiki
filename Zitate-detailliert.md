# Zitatfunktion

Die OrgaAPP zeigt motivierende Zitate mit dem Namen des Autors an. Über den Button „Nächstes Zitat“ kann ein weiteres zufälliges Zitat angezeigt werden.

## Verwendete Dateien

| Datei | Aufgabe |
|---|---|
| `zitate.ts` | Erstellt den Zitatbereich und lädt die Zitate |
| `zitate.json` | Speichert Zitate und Autoren |
| `zitate.css` | Gestaltet den Zitatbereich |
| `main.ts` | Bindet den Zitatbereich auf Home ein |

## Aufbau der Zitatdaten

Die Datei `zitate.json` enthält ein Array aus Objekten:

```json
[
    {
        "quote": "Jeder Schritt zählt.",
        "author": "Unbekannt"
    },
    {
        "quote": "Heute ist ein guter Tag, um anzufangen.",
        "author": "Unbekannt"
    }
]
```

Die Datei muss unter `/zitate.json` erreichbar sein. Bei Vite kann sie dafür im Ordner `public` liegen.

## HTML und Daten trennen

Die Funktion `mainzitatanzeiger()` gibt den HTML-Aufbau als Text zurück. Darin befinden sich zunächst leere Absätze:

```html
<p id="zitat"></p>
<p id="autor"></p>
```

Die Funktion `zeigeZitat()` lädt anschließend die Daten und füllt diese Absätze.

## Einbindung auf Home

Oben in `main.ts` werden die Funktionen importiert:

```ts
import { mainzitatanzeiger, zeigeZitat } from './zitate';
```

In `renderHomePage()` wird nach dem Kalender ein zusätzlicher Bereich erstellt:

```ts
const zitatBereich = document.createElement('div');

zitatBereich.innerHTML = mainzitatanzeiger();

app.append(zitatBereich);

zeigeZitat();

zitatBereich.querySelector('#nxtqoute')
    ?.addEventListener('click', zeigeZitat);
```

### Bedeutung der Schritte

1. `createElement('div')` erstellt einen neuen Bereich.
2. `innerHTML` fügt den HTML-Aufbau der Zitate in diesen Bereich ein.
3. `app.append()` hängt ihn an die bestehenden Home-Inhalte an.
4. `zeigeZitat()` lädt ein zufälliges Zitat.
5. `addEventListener()` verbindet den Button mit der Ladefunktion.

Die vorhandenen Listen und der Kalender bleiben dabei erhalten.

## Zitate laden und anzeigen

```ts
export async function zeigeZitat() {
    const response = await fetch("/zitate.json");
    const daten = await response.json();

    const zufallsIndex = Math.floor(Math.random() * daten.length);
    const zufallsZitat = daten[zufallsIndex];

    const textElement = document.querySelector("#zitat");
    const autorElement = document.querySelector("#autor");

    if (textElement && autorElement) {
        textElement.textContent = zufallsZitat.quote;
        autorElement.textContent = zufallsZitat.author;
    }
}
```

| Ausdruck | Bedeutung |
|---|---|
| `fetch()` | Ruft die JSON-Datei ab |
| `await` | Wartet auf das Ergebnis |
| `response.json()` | Wandelt die Antwort in JavaScript-Daten um |
| `Math.random()` | Erzeugt eine Zufallszahl zwischen 0 und kleiner als 1 |
| `Math.floor()` | Rundet auf eine ganze Zahl ab |
| `querySelector("#zitat")` | Sucht das Element mit der ID `zitat` |
| `textContent` | Setzt den Text innerhalb eines Elements |

Ein zufälliges Zitat kann auch erneut ausgewählt werden.

## Wichtige Hinweise

- Zuerst muss das HTML eingefügt werden. Danach werden das Zitat geladen und der Button verbunden.
- `mainzitatanzeiger()` allein zeigt nichts an, weil die Funktion nur HTML als Text zurückgibt.
- `app.innerHTML = ...` ersetzt den bisherigen Inhalt von `app`.
- `app.append(...)` ergänzt ein neues Element.
- `zeigeZitat()` kann sowohl beim Öffnen von Home als auch beim Button-Klick verwendet werden. Eine zweite identische Ladefunktion ist dafür nicht notwendig.
- Die IDs `zitat`, `autor` und `nxtqoute` dürfen jeweils nur einmal auf der aktuell angezeigten Seite vorkommen.

## Gestaltung

Die Klasse `.zitate` gestaltet die Karte. Die Selektoren `#zitat` und `#autor` gestalten den Zitattext und den Autor.

```css
.zitate {
    background: #ffffff;
    color: #35284a;
    width: 90%;
    max-width: 650px;
    margin: 30px auto;
    padding: 30px;
    box-sizing: border-box;
    border: 1px solid #e3d6ff;
    border-radius: 20px;
    text-align: center;
}
```

Der Punkt in `.zitate` steht für eine Klasse. Die Raute in `#zitat` steht für eine ID.