Datei: listPage.ts

Stand: 03.11.2026

Übersicht über exportierbare Variablen und Funktionen :)

## Ergänzung zu den Funktionen

### Funktionen zur Darstellung von Listen

| Name | Parameter | Rückgabewert | Export | Beschreibung |
|---|---|---|---|---|
| `renderListByIdInContainer` | `id: string`, `container: HTMLDivElement`, `clear: boolean` | `void` | Ja | Rendert eine bestimmte Liste innerhalb eines übergebenen HTML-Containers. Optional kann der Container vorher geleert und die Sortierfunktion zurückgesetzt werden. |

### Interne Funktionen zur Darstellung und Sortierung

| Name | Parameter | Rückgabewert | Export | Beschreibung |
|---|---|---|---|---|
| `destroySortables` | Keine | `void` | Nein | Zerstört alle aktuell gespeicherten SortableJS-Instanzen und leert das Array `sortableInstances`. |
| `initializeSortables` | Keine | `void` | Nein | Initialisiert SortableJS für alle Elemente mit der Klasse `.sortable-list`. Ermöglicht das Verschieben von Aufgaben zwischen Listen. |
| `renderLists` | Keine | `void` | Nein | Rendert alle vorhandenen Listen im Element `#app`. Fügt außerdem die Möglichkeit hinzu, neue Listen zu erstellen, und initialisiert anschließend die Sortierfunktion. |

## Ergänzungen zur Funktionalität

- `renderListByIdInContainer` ermöglicht es, eine einzelne Liste auch außerhalb der regulären Listenansicht darzustellen.
- Über den Parameter `clear` wird festgelegt, ob der Container vor dem Rendern geleert und die bisherige Sortierfunktion zerstört werden soll.
- Jede Liste wird als `section` mit der Klasse `.list-card` dargestellt.
- Die Aufgaben einer Liste werden in einer sortierbaren Liste mit der Klasse `.sortable-list` angezeigt.
- Aufgaben können über eine Checkbox als erledigt markiert werden.
- Über die Schaltfläche zum Auf- und Zuklappen können zusätzliche Aufgabendetails angezeigt werden. Dazu gehören Beschreibung, Priorität, Komplexität und geschätzter Zeitaufwand.
- Über die Bearbeiten- und Löschen-Schaltflächen werden die entsprechenden Dialoge aus `dialogs.ts` geöffnet.
- Nach Änderungen wird abhängig von `currentPage` entweder `renderHomePage()` oder `renderLists()` aufgerufen, um die Ansicht zu aktualisieren.
- Über das Plus-Element mit der Klasse `.add-task-item` können neue Aufgaben erstellt und der jeweiligen Liste hinzugefügt werden.
- Die Drag-and-drop-Funktion verwendet die SortableJS-Gruppe `aufgaben`. Dadurch können Aufgaben zwischen verschiedenen Listen verschoben werden.
- Beim Verschieben zwischen zwei Listen wird die Aufgabe mit `addTaskToList` der neuen Liste hinzugefügt und mit `removeTaskFromList` aus der ursprünglichen Liste entfernt.
- Das Element `.add-task-item` wird durch die Sortierfunktion herausgefiltert und kann somit nicht versehentlich verschoben werden.