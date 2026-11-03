Datei: dialogStyle.css

Stand: 03.11.2026

Übersicht über die CSS-Formatierungen :)

## Selektoren

| Element | Eigenschaften | Funktion |
|---|---|---|
| `dialog` | Breite, maximale Höhe, Padding, Rahmen, abgerundete Ecken, Hintergrundfarbe, Textfarbe, Schatten, `box-sizing` | Legt das grundlegende Erscheinungsbild aller Dialogfenster fest. |
| `dialog::backdrop` | Hintergrundfarbe, `backdrop-filter: blur(4px)` | Verdunkelt und verschwommen dargestellt den Hintergrund hinter einem geöffneten Dialog. |
| `dialog h2` | Außenabstand, Textfarbe, Schriftgröße, Schriftgewicht, Zeichenabstand | Gestaltet die Überschriften innerhalb der Dialoge. |
| `dialog form` | `display: flex`, `flex-direction: column`, `gap` | Ordnet die Formularelemente untereinander an und sorgt für gleichmäßige Abstände. |
| `dialog label` | Außenabstand, Textfarbe, Schriftgröße, Schriftgewicht | Gestaltet die Beschriftungen der Eingabefelder. |
| `dialog input`, `dialog textarea`, `dialog select` | Breite, Padding, Rahmen, abgerundete Ecken, Hintergrundfarbe, Textfarbe, Schriftart, Schriftgröße, Transition | Vereinheitlicht das Erscheinungsbild von Eingabefeldern, Textbereichen und Auswahlfeldern. |
| `dialog textarea` | Mindesthöhe, vertikale Größenänderung, Zeilenhöhe | Passt die Darstellung von mehrzeiligen Texteingaben an. |
| `dialog input:focus`, `dialog textarea:focus`, `dialog select:focus` | Entfernen des Standard-Outline, Rahmenfarbe, Hintergrundfarbe, Box-Shadow | Hebt das aktuell ausgewählte Eingabefeld optisch hervor. |
| `dialog input::placeholder`, `dialog textarea::placeholder` | Textfarbe | Definiert die Farbe der Platzhaltertexte. |
| `.dialog-actions` | Flexbox, Ausrichtung, Abstand, oberer Außenabstand, Padding, obere Rahmenlinie | Ordnet die Aktionsschaltflächen am unteren Rand eines Dialogs an. |
| `.dialog-actions button` | Padding, Rahmen, abgerundete Ecken, Schriftart, Schriftgröße, Schriftgewicht, Mauszeiger, Transition | Definiert das grundlegende Aussehen und Verhalten der Dialog-Schaltflächen. |
| `.dialog-actions button:hover` | `transform: translateY(-2px)` | Verschiebt eine Schaltfläche beim Darüberfahren mit der Maus leicht nach oben. |
| `.dialog-actions button:active` | `transform: translateY(0)` | Setzt die Schaltfläche während des Klickens auf ihre ursprüngliche Position zurück. |
| `#cancel-task` | Hintergrundfarbe, Textfarbe | Gestaltet die Abbrechen-Schaltfläche. |
| `#cancel-task:hover` | Hintergrundfarbe | Ändert die Hintergrundfarbe der Abbrechen-Schaltfläche beim Darüberfahren. |
| `.dialog-actions button[type="submit"]` | Farbverlauf, Textfarbe, Schatten | Gestaltet die Absenden- beziehungsweise Speichern-Schaltfläche. |
| `.dialog-actions button[type="submit"]:hover` | Farbverlauf, Schatten | Verändert die Darstellung der Absenden-Schaltfläche beim Darüberfahren. |

## Löschdialoge

| Element | Eigenschaften | Funktion |
|---|---|---|
| `dialog.delete-dialog` | Breite, Padding | Passt die Größe und den Innenabstand von Löschdialogen an. |
| `.delete-dialog h2` | Außenabstand, Schriftgröße, Zeilenhöhe | Passt die Überschrift innerhalb eines Löschdialogs an. |
| `.delete-dialog p` | Textfarbe, Schriftgröße, Außenabstand | Gestaltet den erklärenden Text innerhalb eines Löschdialogs. |
| `.delete-dialog .dialog-actions` | Flexbox, Spaltenrichtung, Abstand, Außenabstand, Padding | Ordnet die Aktionsschaltflächen eines Löschdialogs untereinander an. |
| `.delete-dialog .dialog-actions button` | Breite, Padding, abgerundete Ecken, Schriftgröße | Sorgt dafür, dass die Schaltflächen im Löschdialog die gesamte verfügbare Breite einnehmen. |
| `.delete-dialog #cancel-task` | `order: 3`, Hintergrundfarbe, Textfarbe | Platziert die Abbrechen-Schaltfläche an letzter Stelle und gestaltet sie zurückhaltend. |
| `.delete-dialog #delete-task-here` | `order: 1`, Hintergrundfarbe, Textfarbe | Platziert die Option zum Entfernen aus der aktuellen Liste an erster Stelle. |
| `.delete-dialog #delete-task-here:hover` | Hintergrundfarbe | Verändert die Hintergrundfarbe dieser Schaltfläche beim Darüberfahren. |
| `.delete-dialog #delete-task-everywhere` | `order: 2`, Hintergrundfarbe, Textfarbe, Rahmen | Platziert die Option zum vollständigen Löschen an zweiter Stelle und hebt sie farblich als Löschaktion hervor. |
| `.delete-dialog #delete-task-everywhere:hover` | Hintergrundfarbe | Verändert die Hintergrundfarbe der vollständigen Löschaktion beim Darüberfahren. |

## Hinweise zur Gestaltung

- Die Dialoge besitzen ein einheitliches violettes Farbschema mit hellen Hintergründen und abgerundeten Ecken.
- Durch `width: min(...)` passen sich die Dialoge an kleinere Bildschirmbreiten an.
- `max-height: 85vh` und `overflow-y: auto` ermöglichen das Scrollen, wenn ein Dialog höher als der verfügbare Platz wird.
- Der Hintergrund wird durch das Pseudoelement `dialog::backdrop` abgedunkelt und unscharf dargestellt.
- Eingabefelder erhalten beim Fokussieren eine violette Umrandung und einen dezenten Schatten.
- Die Aktionsschaltflächen besitzen Hover- und Active-Effekte für eine interaktive Bedienung.
- Löschdialoge verwenden eine eigene Gestaltung mit untereinander angeordneten Schaltflächen.
- Die CSS-Eigenschaft `order` bestimmt die Reihenfolge der Löschdialog-Schaltflächen unabhängig von ihrer Reihenfolge im HTML.
- Die Option zum vollständigen Löschen wird durch rote Farbtöne visuell von den anderen Aktionen abgegrenzt.