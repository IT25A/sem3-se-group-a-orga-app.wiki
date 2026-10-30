# Listen und Aufgabenverwaltung

Datei: taskAndListLogic.ts

Stand: 30.10.2026

Übersicht über exportierbare Variablen und Funktionen :)

## Variablen:

| Name | Werte | Funktion |
| ------------- | ------------- | ---------- |
| lists  | List[]  | Enthält alle Listen |
| backlog  | Backlog  | Hier liegen später alle Aufgaben drin (Backlog.tasks) |

## Typen

### Listen

`export type List = {`
  `id: string;`
  `title: string;`
  `description: string;`
  `createdAt: Date;`
  `tasks: string[];`
`}`

### Backlog
Der einzige Unterschied zu Listen ist, dass in tasks nicht nur Ids, sondern richtige Aufgaben liegen.

`export type Backlog = {`
  `id: string;`
  `title: string;`
  `description: string;`
  `createdAt: Date;`
  `tasks: Task[];`
`}`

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

## Funktionen
### Listen verwalten

| Name | Parameter | Rückgabewert | Export | Beschreibung |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| generateUniqueId() | Keine | string | Ja | Erstellt eine eindeutige ID mithilfe von crypto.randomUUID(). |
| createList() | title: string, description: string | List | Ja | Erstellt ein neues Listenobjekt, ohne es im Array lists zu speichern. |
| addList() | title: string, description: string | void | Ja | Erstellt eine neue Liste und fügt sie dem Array lists hinzu. |
| deleteList() | id: string | void | Ja | Löscht eine Liste und entfernt deren ID aus allen Aufgaben, die auf sie verweisen. |
| renameList() | id: string, newTitle: string | void | Ja | Ändert den Titel einer vorhandenen Liste. |
| changeListDescription() | id: string, newDescription: string | void | Ja | Ändert die Beschreibung einer vorhandenen Liste. |
| deleteListsRecursivly() | listId: string | void | Ja | Löscht eine Liste. Zugeordnete Aufgaben werden abhängig von ihren weiteren Listen-Zuordnungen ebenfalls gelöscht oder nur aus der Liste entfernt. |

### Aufgaben verwalten

| Name | Parameter | Rückgabewert | Export | Beschreibung |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| createTask() | title: string, description: string, priority?: Priority, complexity?: Complexity, timeEstimate?: TimeEstimate, dueDate?: Date | Task | Ja | Erstellt eine neue Aufgabe, fügt sie dem Backlog hinzu und gibt das Aufgabenobjekt zurück. |
| addTaskToList() | taskId: string, listId: string | void | Ja | Fügt eine Aufgabe einer Liste hinzu und aktualisiert beide Zuordnungen. |
| deleteTask() | taskId: string | void | Ja | Löscht eine Aufgabe vollständig aus dem Backlog und entfernt sie aus allen zugehörigen Listen. |
| removeTaskFromList() | taskId: string, listId: string | void | Ja | Entfernt eine Aufgabe aus einer bestimmten Liste, ohne die Aufgabe selbst zu löschen. |
| editTaskTitle() | taskId: string, newTitle: string | void | Ja | Ändert den Titel einer vorhandenen Aufgabe. |
| editTaskDescription() | taskId: string, newDescription: string | void | Ja | Ändert die Beschreibung einer vorhandenen Aufgabe. |
| editTaskDueDate() | taskId: string, newDueDate?: Date | void | Ja | Ändert das Fälligkeitsdatum einer Aufgabe oder entfernt es, wenn undefined übergeben wird. |
| editTaskPriority() | taskId: string, newPriority: Priority | void | Ja | Ändert die Priorität einer Aufgabe (klein, mittel, hoch). |
| editTaskComplexity() | taskId: string, newComplexity: Complexity | void | Ja | Ändert die Schwierigkeit einer Aufgabe (einfach, mittel, schwierig). |
| editTaskTimeEstimate() | taskId: string, newTimeEstimate: TimeEstimate | void | Ja | Ändert die geschätzte Bearbeitungszeit (kurz, mittel, lang). |
| editTaskCompleted() | taskId: string, completed: boolean | void | Ja | Ändert den Erledigungsstatus einer Aufgabe (true = erledigt, false = nicht erledigt). |
