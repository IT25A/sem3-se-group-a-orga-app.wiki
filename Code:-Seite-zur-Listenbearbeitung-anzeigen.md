Datei: displayEditigPage.ts

Stand: 01.11.2026

Übersicht über Variablen und Funktionen :)

## Variablen:

| Name | Werte | Funktion |
| ------------- | ------------- | ---------- |
| sortableInstances | Sortable[] | Speichert alle initialisierten SortableJS-Instanzen, damit diese bei Bedarf zerstört werden können. |

## Funktionen

### Listen-Seite verwalten

| Name | Parameter | Rückgabewert | Export | Beschreibung |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| displayListPage() | Keine | void | Ja | Öffentliche Funktion zum Anzeigen der Listen-Seite. Ruft renderLists() auf. |
| renderLists() | Keine | void | Nein | Erstellt die Listen-Übersicht im HTML-Container #app. Fügt eine Möglichkeit zum Erstellen neuer Listen hinzu, rendert alle vorhandenen Listen und initialisiert anschließend SortableJS. |

### Listen darstellen

| Name | Parameter | Rückgabewert | Export | Beschreibung |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| renderListByIdInContainer() | id: string, container: HTMLDivElement, clear: boolean | void | Ja | Rendert eine bestimmte Liste anhand ihrer ID innerhalb eines übergebenen HTML-Containers. Zeigt Titel, Beschreibung, Aufgabenanzahl, Fortschritt und die enthaltenen Aufgaben an. Bei clear = true wird der Container vorher geleert. |

### Aufgaben darstellen und verwalten

| Name | Parameter | Rückgabewert | Export | Beschreibung |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| initializeSortables() | Keine | void | Nein | Initialisiert SortableJS für alle Elemente mit der Klasse .sortable-list. Ermöglicht das Verschieben von Aufgaben zwischen Listen. Aktualisiert bei einem Listenwechsel die Zuordnungen und rendert die aktuelle Seite neu. |
| destroySortables() | Keine | void | Nein | Zerstört alle gespeicherten SortableJS-Instanzen und leert anschließend das Array sortableInstances. |

### Hinweise zur Funktionalität

- **Listen erstellen:** Über das Element "neue Liste" wird ein Dialog geöffnet. Nach der Eingabe werden Titel und Beschreibung übernommen und die Listenübersicht neu gerendert.
- **Aufgaben hinzufügen:** Über das Plus-Element am Ende einer Liste kann eine neue Aufgabe erstellt und der jeweiligen Liste zugeordnet werden.
- **Aufgaben löschen:** Über den Minus-Button wird der Löschdialog für eine Aufgabe geöffnet.
- **Aufgaben erledigen:** Über die Checkbox kann der Erledigungsstatus einer Aufgabe geändert werden.
- **Aufgabendetails anzeigen:** Über den Plus-Button können Beschreibung, Priorität, Komplexität und Zeitaufwand ein- und ausgeblendet werden.
- **Aufgaben verschieben:** SortableJS ermöglicht das Verschieben von Aufgaben zwischen verschiedenen Listen. Dabei werden die Zuordnungen in beiden Listen aktualisiert.
- **Fortschritt anzeigen:** Der Fortschritt einer Liste wird über calculateProgress() berechnet und in Prozent dargestellt.
- **Seitenaktualisierung:** Nach Änderungen wird abhängig von currentPage entweder die Startseite oder die Listen-Seite neu gerendert.