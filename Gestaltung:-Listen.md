Datei: listStyle.css

Stand: 01.11.2026

Übersicht über die CSS-Formatierungen :)

## Elemente und Formatierungen

### Hauptbereich

| Element | Eigenschaften | Funktion |
| ------------- | ------------- | ---------- |
| #app | display, flex-direction, align-items, gap, flex, min-width, width, padding, box-sizing | Definiert den Hauptbereich der Anwendung. Ordnet die Listen untereinander an, zentriert sie und legt Abstände sowie Innenabstände fest. |

### Listen

| Element | Eigenschaften | Funktion |
| ------------- | ------------- | ---------- |
| #app .list-card | display, flex-direction, gap, width, max-width, box-sizing, margin, padding, background-color, border, border-radius, box-shadow | Gestaltet eine einzelne Liste als weiße Karte mit abgerundeten Ecken und Schatten. Die enthaltenen Elemente werden untereinander angeordnet. |
| #app .list-card h2 | margin, color | Gestaltet die Überschrift einer Liste in violetter Schriftfarbe. |
| #app .list-card > p | margin, color, line-height | Gestaltet die direkten Textabsätze einer Liste, beispielsweise Beschreibung, Aufgabenanzahl und Fortschritt. |

### Aufgabenliste

| Element | Eigenschaften | Funktion |
| ------------- | ------------- | ---------- |
| #app .list-card ul.sortable-list | display, flex-direction, gap, width, box-sizing, margin, padding, background-color, border-radius, list-style | Gestaltet den Aufgabenbereich einer Liste. Ordnet die Aufgaben untereinander an und definiert den hellvioletten Hintergrund. Dient gleichzeitig als Sortierbereich für Drag & Drop. |

### Einzelne Aufgaben

| Element | Eigenschaften | Funktion |
| ------------- | ------------- | ---------- |
| #app .list-card ul.sortable-list li.task-item | display, flex-direction, gap, width, box-sizing, margin, padding, background-color, border, border-radius, box-shadow, cursor, transition | Gestaltet eine einzelne Aufgabe als weiße Karte. Der Cursor zeigt an, dass die Aufgabe verschoben werden kann. |
| #app .list-card ul.sortable-list li.task-item:hover | box-shadow | Verstärkt beim Darüberfahren mit der Maus den Schatten der Aufgabe. |

### Aufgabenkopf

| Element | Eigenschaften | Funktion |
| ------------- | ------------- | ---------- |
| #app .task-header | display, align-items, gap, width, min-height, box-sizing, padding | Ordnet Checkbox, Aufgabentitel sowie die Aktionsbuttons horizontal an. Definiert die Mindesthöhe und Innenabstände des Kopfbereichs. |
| #app .task-title | flex, min-width, color, font-size, overflow-wrap | Gestaltet den Aufgabentitel. Nimmt den verfügbaren Platz ein und verhindert, dass lange Texte das Layout sprengen. |

### Checkbox

| Element | Eigenschaften | Funktion |
| ------------- | ------------- | ---------- |
| #app .task-checkbox | appearance, display, place-content, flex-shrink, width, height, margin, padding, border, border-radius, background-color, cursor | Gestaltet die Checkbox als runden Kreis. Entfernt die Standarddarstellung des Browsers und ermöglicht eine eigene Gestaltung. |
| #app .task-checkbox:checked | background-color, border-color | Ändert den Hintergrund und Rahmen der Checkbox bei ausgewähltem Zustand in Violett. |
| #app .task-checkbox:checked::after | content, color, font-size, font-weight | Zeigt bei aktivierter Checkbox ein weißes Häkchen an. |
| #app .task-checkbox:hover | border-color, box-shadow | Hebt die Checkbox beim Darüberfahren mit der Maus durch einen violetten Rahmen und Schatten hervor. |

### Aktionsbuttons

| Element | Eigenschaften | Funktion |
| ------------- | ------------- | ---------- |
| #app .task-header button | display, align-items, justify-content, flex-shrink, width, height, padding, color, background-color, border, border-radius, font-size, cursor, transition | Gestaltet die Buttons im Aufgabenkopf. Dazu gehören beispielsweise die Buttons zum Löschen und Ein- bzw. Ausklappen der Aufgabendetails. |
| #app .task-header button:hover | background-color | Verändert beim Darüberfahren mit der Maus die Hintergrundfarbe des Buttons. |

### Aufgabendetails

| Element | Eigenschaften | Funktion |
| ------------- | ------------- | ---------- |
| #app .task-details | display, flex-direction, gap, margin, padding, border-top | Gestaltet den ausklappbaren Detailbereich einer Aufgabe. Ordnet die Informationen untereinander an und trennt sie durch eine obere Linie vom Aufgabenkopf. |
| #app .task-details[hidden] | display | Blendet den Detailbereich vollständig aus, wenn das HTML-Attribut hidden gesetzt ist. |
| #app .task-details p | margin, color, font-size, line-height, overflow-wrap | Gestaltet die Textabsätze innerhalb der Aufgabendetails, beispielsweise die Beschreibung. |

### Informationsbereich

| Element | Eigenschaften | Funktion |
| ------------- | ------------- | ---------- |
| #app .task-info | display, grid-template-columns, gap | Definiert einen Grid-Bereich für zusätzliche Aufgabeninformationen. Ordnet die Informationen in zwei gleich großen Spalten an. |
| #app .task-info-item | display, flex-direction, gap, min-width, padding, background-color, border, border-radius | Gestaltet eine einzelne Information als separate kleine Karte. |
| #app .task-info-label | color, font-size, font-weight, text-transform, letter-spacing | Gestaltet die Bezeichnung einer Information, beispielsweise Priorität oder Komplexität. Verwendet kleine, großgeschriebene Schrift. |
| #app .task-info-value | color, font-size, font-weight, overflow-wrap | Gestaltet den eigentlichen Wert einer Information. |

### Erledigte Aufgaben

| Element | Eigenschaften | Funktion |
| ------------- | ------------- | ---------- |
| #app .task-item.completed | background-color, box-shadow | Verändert den Hintergrund einer erledigten Aufgabe und entfernt ihren Schatten. |
| #app .task-item.completed .task-title | color, text-decoration | Stellt den Aufgabentitel ausgegraut und durchgestrichen dar, sobald die Aufgabe erledigt ist. |

### Neue Aufgabe hinzufügen

| Element | Eigenschaften | Funktion |
| ------------- | ------------- | ---------- |
| #app .list-card ul.sortable-list li.add-task-item | display, align-items, justify-content, margin, padding, color, background-color, border, border-radius, box-shadow, cursor, font-size | Gestaltet das Plus-Element am Ende einer Aufgabenliste. Dient als Schaltfläche zum Erstellen einer neuen Aufgabe. |
| #app .list-card ul.sortable-list li.add-task-item:hover | background-color | Verändert beim Darüberfahren mit der Maus die Hintergrundfarbe des Plus-Elements. |

### Neue Liste erstellen

| Element | Eigenschaften | Funktion |
| ------------- | ------------- | ---------- |
| #app #neue-liste-erstellen-feld | display, align-items, justify-content, width, max-width, min-height, box-sizing, margin, padding, color, background-color, border, border-radius, text-align, font-weight, cursor | Gestaltet das Element zum Erstellen einer neuen Liste. Wird als hervorgehobene Schaltfläche oberhalb der vorhandenen Listen angezeigt. |
| #app #neue-liste-erstellen-feld:hover | background-color | Verändert beim Darüberfahren mit der Maus die Hintergrundfarbe des Elements. |

### Drag & Drop

| Element | Eigenschaften | Funktion |
| ------------- | ------------- | ---------- |
| #app .sortable-ghost | opacity, background-color | Gestaltet die Platzhalterdarstellung einer Aufgabe während des Verschiebens mit SortableJS. Die Transparenz wird reduziert. |
| #app .sortable-chosen | box-shadow | Hebt die aktuell ausgewählte und verschobene Aufgabe durch einen verstärkten Schatten hervor. |

## Hinweise zur Gestaltung

- **Farbschema:** Verwendet hauptsächlich Violett-, Weiß- und Grautöne.
- **Listenübersicht:** Alle Listen werden untereinander im Hauptbereich dargestellt.
- **Listen-Karten:** Jede Liste besitzt einen eigenen Kartenbereich mit Titel, Beschreibung, Aufgabenanzahl und Fortschritt.
- **Aufgaben:** Werden innerhalb ihrer jeweiligen Liste als einzelne Karten dargestellt.
- **Checkboxen:** Besitzen eine eigene runde Gestaltung und zeigen bei erledigten Aufgaben ein Häkchen.
- **Aufgabendetails:** Können ein- und ausgeklappt werden. Sie enthalten zusätzliche Informationen zur jeweiligen Aufgabe.
- **Erledigte Aufgaben:** Werden durch einen durchgestrichenen und ausgegrauten Titel gekennzeichnet.
- **Neue Aufgaben:** Können über das Plus-Element am Ende einer Liste hinzugefügt werden.
- **Neue Listen:** Können über ein eigenes Element oberhalb der Listenübersicht erstellt werden.
- **Drag & Drop:** SortableJS-Klassen sorgen für eine optische Rückmeldung beim Verschieben von Aufgaben zwischen Listen.
- **Flexbox und Grid:** Flexbox wird für die grundlegende Anordnung verwendet. Grid ist für die optionale zweispaltige Darstellung zusätzlicher Aufgabeninformationen vorgesehen.

