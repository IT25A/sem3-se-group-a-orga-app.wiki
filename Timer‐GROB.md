# Timer 
# ⏱️ Timer und Wecker

## 1. Beschreibung

Die Timer-Funktion der OrgaAPP ermöglicht es Nutzern, vordefinierte Countdown-Timer zu verwenden oder einen eigenen Wecker mit individuellem Datum und individueller Uhrzeit einzustellen.

## 2. Funktionen

### Vordefinierte Timer

Es stehen vier Countdown-Timer zur Verfügung:

* 5 Minuten
* 30 Minuten
* 60 Minuten
* 5 Sekunden

Die Timer verfügen über folgende Funktionen:

* **Starten:** Startet den Countdown.
* **Stoppen:** Pausiert den Countdown.
* **Resetten:** Setzt den Timer auf seine ursprüngliche Zeit zurück.

### Benutzerdefinierter Wecker

Nutzer können über ein `datetime-local`-Eingabefeld ein Datum und eine Uhrzeit auswählen.

* Die verbleibende Zeit wird automatisch berechnet.
* Der Countdown wird in Minuten und Sekunden angezeigt.
* Vergangene oder ungültige Zeitangaben werden abgelehnt.
* Nach Ablauf wird ein Audiosignal abgespielt und eine Benachrichtigung angezeigt.

## 3. Technische Umsetzung

Die Implementierung erfolgt mit **TypeScript, HTML und CSS**.

Wichtige Methoden:

* `setInterval()` – Aktualisiert den Countdown jede Sekunde.
* `clearInterval()` – Beendet den laufenden Countdown.
* `Date.now()` – Ermittelt die aktuelle Zeit.
* `new Date().getTime()` – Wandelt das ausgewählte Datum in einen Zeitstempel um.
* `addEventListener()` – Verarbeitet die Button-Klicks.
* `Audio()` – Spielt den Alarmton ab.

Die verbleibende Zeit wird aus der Differenz zwischen dem ausgewählten Zeitpunkt und der aktuellen Zeit berechnet.

## 4. Aufbau

Die Timer-Oberfläche wird dynamisch mit `renderTimer()` erzeugt.

Die Funktion `initEigenerWecker()` registriert den EventListener für den benutzerdefinierten Wecker.

`eigenerwecker(restsekunden: number)` übernimmt die berechnete Zeit und startet den Countdown.

Die EventListener werden erst registriert, nachdem die HTML-Elemente in das DOM eingefügt wurden.

## 5. Benutzeroberfläche

Die Timer-Seite besitzt:

* Ein Hintergrundbild mit Timer-Motiv.
* Start-, Stopp- und Reset-Buttons.
* Countdown-Anzeigen.
* Einen separaten Bereich für den benutzerdefinierten Wecker.
* Ein Datums- und Uhrzeit-Eingabefeld.

Das Design wurde mit CSS umgesetzt und enthält abgerundete Buttons, Hover-Effekte sowie einen halbtransparenten Wecker-Container.
