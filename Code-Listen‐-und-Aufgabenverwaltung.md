Datei: taskAndListLogik.ts

Stand: 01.11.2026

Übersicht über exportierbare Variablen und Funktionen :)

## Variablen:

| Name | Werte | Funktion |
| ------------- | ------------- | ---------- |
| lists | List[] | Enthält alle erstellten Listen. |
| backlog | Backlog | Enthält alle Aufgaben zentral im Array backlog.tasks. Neue Aufgaben werden standardmäßig hier gespeichert. |

## Typen

### Backlog

`export type Backlog = {`
  `id: string;`
  `title: string;`
  `description: string;`
  `createdAt: Date;`
  `tasks: Task[];`
`}`

Enthält die grundlegenden Informationen des Backlogs. Im Unterschied zu normalen Listen werden hier vollständige Task-Objekte statt Aufgaben-IDs gespeichert.

### Listen

`export type List = {`
  `id: string;`
  `title: string;`
  `description: string;`
  `createdAt: Date;`
  `tasks: string[];`
`}`

Enthält die grundlegenden Informationen einer Liste. Die Aufgaben werden anhand ihrer IDs referenziert.

### Aufgaben

`export type Task = {`
  `id: string;`
  `title: string;`
  `description: string;`
  `dueDate?: Date;`
  `createdAt: Date;`
  `priority: Priority;`
  `complexity: Complexity;`
  `timeEstimate: TimeEstimate;`
  `completed: boolean;`
  `lists: string[];`
`};`

Speichert alle Informationen einer Aufgabe. Über das Array lists wird festgehalten, welchen Listen die Aufgabe zugeordnet ist.

### Priorität

`export type Priority = 'klein' | 'mittel' | 'hoch';`

Legt die möglichen Prioritätsstufen einer Aufgabe fest.

### Komplexität

`export type Complexity = 'einfach' | 'mittel' | 'schwierig';`

Legt die möglichen Schwierigkeitsstufen einer Aufgabe fest.

### Zeitaufwand

`export type TimeEstimate = 'kurz' | 'mittel' | 'lang';`

Legt die möglichen Schätzungen für den Zeitaufwand einer Aufgabe fest.

## Funktionen

### Allgemeine Funktionen

| Name | Parameter | Rückgabewert | Export | Beschreibung |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| generateUniqueId() | Keine | string | Ja | Erstellt eine eindeutige ID mithilfe von crypto.randomUUID(). |

### Listen verwalten

| Name | Parameter | Rückgabewert | Export | Beschreibung |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| createList() | title: string, description: string | List | Nein | Erstellt ein neues Listenobjekt mit einer eindeutigen ID, einem Erstellungsdatum und einem leeren Aufgaben-Array. Speichert die Liste nicht selbstständig im Array lists. |
| addList() | title: string, description: string | void | Ja | Erstellt eine neue Liste mithilfe von createList() und fügt sie dem Array lists hinzu. |
| deleteList() | id: string | void | Ja | Löscht eine Liste anhand ihrer ID und entfernt deren ID aus allen Aufgaben, die auf sie verweisen. Die Aufgaben selbst bleiben erhalten. |
| renameList() | id: string, newTitle: string | void | Ja | Ändert den Titel einer vorhandenen Liste. |
| changeListDescription() | id: string, newDescription: string | void | Ja | Ändert die Beschreibung einer vorhandenen Liste. |
| deleteListsRecursivly() | listId: string | void | Ja | Löscht eine Liste und behandelt die darin enthaltenen Aufgaben abhängig von ihren weiteren Listen-Zuordnungen. Aufgaben, die genau zwei Zuordnungen besitzen, werden vollständig gelöscht. Bei anderen Zuordnungen wird lediglich die ID der gelöschten Liste entfernt. |
| calculateProgress() | listId: string | number | Ja | Berechnet den Fortschritt einer Liste anhand der erledigten Aufgaben. Gibt den prozentualen Fortschritt gerundet zurück. Bei leeren Listen wird 0 zurückgegeben. |

### Aufgaben verwalten

| Name | Parameter | Rückgabewert | Export | Beschreibung |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| createTask() | title: string, description: string, priority?: Priority, complexity?: Complexity, timeEstimate?: TimeEstimate, dueDate?: Date | Task | Ja | Erstellt eine neue Aufgabe mit eindeutiger ID und aktuellem Erstellungsdatum. Fügt sie automatisch dem Backlog hinzu und gibt das Aufgabenobjekt zurück. Nicht angegebene optionale Werte werden standardmäßig auf 'mittel' gesetzt. |
| addTaskToList() | taskId: string, listId: string | void | Ja | Fügt eine Aufgabe einer Liste hinzu und aktualisiert beide Zuordnungen. Prüft vorher, ob die Aufgabe und die Liste existieren und die Zuordnung noch nicht vorhanden ist. |
| deleteTask() | taskId: string | void | Ja | Löscht eine Aufgabe vollständig aus dem Backlog und entfernt ihre ID aus allen zugehörigen Listen. |
| removeTaskFromList() | taskId: string, listId: string | void | Ja | Entfernt eine Aufgabe aus einer bestimmten Liste und löscht die entsprechende Listen-ID aus der Aufgabe. Die Aufgabe selbst bleibt im Backlog erhalten. |

### Aufgaben bearbeiten

| Name | Parameter | Rückgabewert | Export | Beschreibung |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| editTaskTitle() | taskId: string, newTitle: string | void | Ja | Ändert den Titel einer vorhandenen Aufgabe. |
| editTaskDescription() | taskId: string, newDescription: string | void | Ja | Ändert die Beschreibung einer vorhandenen Aufgabe. |
| editTaskDueDate() | taskId: string, newDueDate?: Date | void | Ja | Ändert das Fälligkeitsdatum einer Aufgabe oder entfernt es, wenn undefined übergeben wird. |
| editTaskPriority() | taskId: string, newPriority: Priority | void | Ja | Ändert die Priorität einer Aufgabe (klein, mittel, hoch). |
| editTaskComplexity() | taskId: string, newComplexity: Complexity | void | Ja | Ändert die Komplexität einer Aufgabe (einfach, mittel, schwierig). |
| editTaskTimeEstimate() | taskId: string, newTimeEstimate: TimeEstimate | void | Ja | Ändert den geschätzten Zeitaufwand einer Aufgabe (kurz, mittel, lang). |
| editTaskCompleted() | taskId: string, completed: boolean | void | Ja | Ändert den Erledigungsstatus einer Aufgabe (true = erledigt, false = nicht erledigt). |

## Hinweise zur Funktionalität

- **Backlog:** Jede neu erstellte Aufgabe wird zunächst automatisch im Backlog gespeichert.
- **Listen-Zuordnung:** Aufgaben können mehreren Listen gleichzeitig zugeordnet werden.
- **Synchronisierung:** Änderungen an Aufgaben-Zuordnungen werden sowohl im Aufgabenobjekt als auch in den jeweiligen Listen gespeichert.
- **Löschen:** Beim Löschen einer Aufgabe werden sämtliche Zuordnungen entfernt.
- **Fortschritt:** Der Fortschritt einer Liste ergibt sich aus dem Verhältnis erledigter Aufgaben zur Gesamtzahl ihrer Aufgaben.
- **Standardwerte:** Neue Aufgaben erhalten standardmäßig die Priorität 'mittel', die Komplexität 'mittel' und den Zeitaufwand 'mittel'.
- **IDs:** Neue Listen und Aufgaben erhalten ihre IDs über generateUniqueId().