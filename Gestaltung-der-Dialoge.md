Datei: dialogStyle.css

Stand: 01.11.2026

Übersicht über die CSS-Formatierungen, falls ihr davon mal was braucht, könnt ihr einfach kopieren oder euren Elementen die entsprechenden Klassen geben und diese Datei importieren :)

## Elemente und Formatierungen

### Dialogfenster

| Element | Eigenschaften | Funktion |
| ------------- | ------------- | ---------- |
| dialog | width, max-height, overflow-y, padding, border, border-radius, background, color, box-shadow, box-sizing | Legt die grundlegende Gestaltung aller Dialogfenster fest. Definiert Größe, Abstände, Farben, abgerundete Ecken und Schatten. Die maximale Höhe beträgt 85vh. Bei zu viel Inhalt wird ein vertikaler Scrollbalken angezeigt. |
| dialog::backdrop | background, backdrop-filter | Gestaltet den Hintergrund außerhalb des geöffneten Dialogfensters. Verwendet eine halbtransparente dunkle Fläche und einen Unschärfeeffekt. |

### Überschriften

| Element | Eigenschaften | Funktion |
| ------------- | ------------- | ---------- |
| dialog h2 | margin, color, font-size, font-weight, letter-spacing | Gestaltet die Überschriften innerhalb der Dialogfenster. Verwendet eine violette Schriftfarbe, größere Schrift und eine fette Darstellung. |

### Formulare

| Element | Eigenschaften | Funktion |
| ------------- | ------------- | ---------- |
| dialog form | display, flex-direction, gap | Ordnet die Formularelemente untereinander an und definiert deren Abstand. |
| dialog label | margin-top, color, font-size, font-weight | Gestaltet die Beschriftungen der Eingabefelder. |
| dialog input, dialog textarea, dialog select | width, box-sizing, padding, border, border-radius, background-color, color, font, font-size, transition | Einheitliche Gestaltung aller Eingabefelder, Textbereiche und Auswahlfelder. |
| dialog textarea | min-height, resize, line-height | Definiert die Mindesthöhe des Textbereichs. Ermöglicht eine vertikale Größenanpassung. |

### Eingabefelder und Fokus

| Element | Eigenschaften | Funktion |
| ------------- | ------------- | ---------- |
| dialog input:focus, dialog textarea:focus, dialog select:focus | outline, border-color, background-color, box-shadow | Verändert die Darstellung eines Eingabefeldes, sobald es ausgewählt ist. Entfernt den Standard-Outline und hebt das Feld durch einen violetten Rahmen und Schatten hervor. |
| dialog input::placeholder, dialog textarea::placeholder | color | Legt die Schriftfarbe der Platzhaltertexte fest. |

### Aktionsbereich

| Element | Eigenschaften | Funktion |
| ------------- | ------------- | ---------- |
| .dialog-actions | display, justify-content, gap, margin-top, padding-top, border-top | Ordnet die Dialog-Buttons nebeneinander an und richtet sie rechts aus. Fügt einen oberen Abstand und eine Trennlinie hinzu. |
| .dialog-actions button | padding, border, border-radius, font, font-size, font-weight, cursor, transition | Definiert die grundlegende Gestaltung aller Buttons innerhalb des Aktionsbereichs. |
| .dialog-actions button:hover | transform | Verschiebt einen Button beim Darüberfahren mit der Maus leicht nach oben. |
| .dialog-actions button:active | transform | Setzt die Verschiebung beim Klicken wieder zurück. |

### Abbrechen-Button

| Element | Eigenschaften | Funktion |
| ------------- | ------------- | ---------- |
| #cancel-task | background-color, color | Gestaltet den Abbrechen-Button mit einem hellvioletten Hintergrund und dunkler violetter Schrift. |
| #cancel-task:hover | background-color | Verändert beim Darüberfahren mit der Maus die Hintergrundfarbe. |

### Erstellen-Button

| Element | Eigenschaften | Funktion |
| ------------- | ------------- | ---------- |
| .dialog-actions button[type="submit"] | background, color, box-shadow | Gestaltet den Erstellen-Button mit einem violetten Farbverlauf, weißer Schrift und Schatten. |
| .dialog-actions button[type="submit"]:hover | background, box-shadow | Verändert beim Darüberfahren mit der Maus den Farbverlauf und verstärkt den Schatten. |

## Hinweise zur Gestaltung

- **Farbschema:** Verwendet hauptsächlich verschiedene Violett- und Weißtöne.
- **Dialogfenster:** Besitzen abgerundete Ecken, einen Schatten und eine begrenzte maximale Höhe.
- **Hintergrund:** Beim Öffnen eines Dialogs wird der restliche Bildschirm abgedunkelt und leicht unscharf dargestellt.
- **Formulare:** Eingabefelder werden untereinander angeordnet und einheitlich gestaltet.
- **Fokus:** Aktuell ausgewählte Eingabefelder werden durch einen violetten Rahmen hervorgehoben.
- **Buttons:** Besitzen Hover- und Active-Effekte für eine interaktive Bedienung.
- **Responsivität:** Die Dialogbreite passt sich durch min(480px, calc(100% - 40px)) an kleinere Bildschirme an.