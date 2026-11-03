Datei: dialogs.ts

Stand: 01.11.2026

Übersicht über exportierbare Variablen und Funktionen :)

## Funktionen

### Aufgaben erstellen

| Name | Parameter | Rückgabewert | Export | Beschreibung |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| showDialogNewTask() | listId: string, onCreate: (listId: string, title: string, description: string, priority: Priority, complexity: Complexity, timeEstimate: TimeEstimate, dueDate?: Date) => void | void | Ja | Erstellt und öffnet einen Dialog zum Anlegen einer neuen Aufgabe. Der Benutzer kann Titel, Beschreibung, Fälligkeitsdatum, Priorität, Komplexität und geschätzte Dauer eingeben. Nach erfolgreicher Eingabe werden die Daten über den Callback onCreate an die aufrufende Funktion übergeben. |

### Listen erstellen

| Name | Parameter | Rückgabewert | Export | Beschreibung |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| showDialogNewList() | onCreate: (title: string, description: string) => void | void | Ja | Erstellt und öffnet einen Dialog zum Anlegen einer neuen Liste. Der Benutzer kann Titel und Beschreibung eingeben. Nach erfolgreicher Eingabe werden beide Werte über den Callback onCreate an die aufrufende Funktion übergeben. |

### Löschen

| Name | Parameter | Rückgabewert | Export | Beschreibung |
|---|---|---|---|---|
| `showDialogDeleteList` | `listId: string`, `onCreate: () => void` | `void` | Ja | Öffnet einen Bestätigungsdialog zum Löschen einer Liste. Der Nutzer kann wählen, ob nur die Liste gelöscht werden soll oder zusätzlich alle Aufgaben, die ausschließlich zu dieser Liste gehören. |
| `showDialogDeleteTask` | `taskId: string`, `listId: string`, `onCreate: () => void` | `void` | Ja | Öffnet einen Bestätigungsdialog zum Löschen einer Aufgabe. Der Nutzer kann die Aufgabe nur aus der aktuellen Liste entfernen oder vollständig aus allen Listen löschen. |

### Dialoge zum Bearbeiten

| Name | Parameter | Rückgabewert | Export | Beschreibung |
|---|---|---|---|---|
| `showDialogEditTask` | `taskId: string`, `listId: string`, `onCreate: (taskId: string, listId: string, title: string, description: string, priority: 'klein' \| 'mittel' \| 'hoch', complexity: 'einfach' \| 'mittel' \| 'schwierig', timeEstimate: 'kurz' \| 'mittel' \| 'lang', dueDate?: Date) => void` | `void` | Ja | Öffnet einen Dialog zum Bearbeiten einer bestehenden Aufgabe. Titel, Beschreibung, Fälligkeitsdatum, Priorität, Komplexität und geschätzte Dauer können geändert werden. Die Änderungen werden über den Callback `onCreate` weitergegeben. |
| `showDialogEditList` | `listId: string`, `onCreate: (listId: string, title: string, description: string) => void` | `void` | Ja | Öffnet einen Dialog zum Bearbeiten einer bestehenden Liste. Titel und Beschreibung können geändert werden. Die neuen Werte werden über den Callback `onCreate` weitergegeben. |


## Hinweise zur Funktionalität

- **Dialoge:** Alle Dialoge werden dynamisch mit document.createElement('dialog') erstellt und dem document.body hinzugefügt.
- **Anzeigen:** Die Dialoge werden mit showModal() geöffnet.
- **Abbrechen:** Über den Abbrechen-Button wird der jeweilige Dialog geschlossen und aus dem DOM entfernt.
- **Aufgaben erstellen:** Titel und Beschreibung sind Pflichtfelder. Das Fälligkeitsdatum ist optional. Priorität, Komplexität und geschätzte Dauer besitzen voreingestellte Werte.
- **Listen erstellen:** Titel und Beschreibung sind Pflichtfelder.
- **Aufgaben entfernen:** Es gibt zwei Möglichkeiten:
  - Nur aus dieser Liste entfernen: removeTaskFromList() wird aufgerufen. Die Aufgabe bleibt im Backlog und in anderen Listen erhalten.
  - Aus allen Listen entfernen: deleteTask() wird aufgerufen. Die Aufgabe wird vollständig gelöscht.
- **Callbacks:** Die übergebenen onCreate-Funktionen informieren die aufrufende Datei über eine abgeschlossene Aktion, damit beispielsweise die Benutzeroberfläche aktualisiert werden kann.

## Verwendete externe Funktionen

| Name | Herkunft | Funktion |
| ------------- | ------------- | ---------- |
| removeTaskFromList() | taskAndListLogik.ts | Entfernt eine Aufgabe aus einer bestimmten Liste, ohne sie vollständig zu löschen. |
| deleteTask() | taskAndListLogik.ts | Löscht eine Aufgabe vollständig aus dem Backlog und allen zugehörigen Listen. |