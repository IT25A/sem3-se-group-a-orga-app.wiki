<html>
<body>
<!--StartFragment--><h2 data-pm-slice="1 1 []"><span>1. Überblick</span></h2><p><span>Die Timer-Seite der OrgaAPP bietet vier vordefinierte Countdowns und einen benutzerdefinierten Wecker. Nutzer können die Countdowns starten, stoppen und zurücksetzen. Für den eigenen Wecker wird ein Datum mit Uhrzeit gewählt; daraus berechnet die Anwendung die verbleibende Zeit.</span></p><p><strong><span>Technologien:</span></strong><span> TypeScript, HTML (dynamisch gerendert), CSS und Vite.</span></p><blockquote><p><strong><span>Stand dieser Dokumentation:</span></strong><span> Sie basiert auf dem bisher besprochenen Code. Die vollständige Implementierung aller Funktionen wurde nicht im Repository geprüft. Wo Details noch zu kontrollieren sind, ist dies gekennzeichnet.</span></p></blockquote><h2><span>2. Relevante Dateien und Zuständigkeiten</span></h2>
Datei / Ort | Aufgabe
-- | --
src/timer.ts | HTML für die Timer-Seite (renderTimer()), Countdown-Funktionen und Logik des eigenen Weckers.
src/main.ts | Navigation zur Timer-Seite, Einfügen des HTML in #app, Registrierung der Klick-Events.
CSS-Datei für die Timer-Seite | Layout und Design, insbesondere .timebody, .hero, .timer-container, .timebox, .wecker und .btn-65.
public/ | Audiodateien, die im Browser über Pfade wie /audio1.mp3 geladen werden.

<h3><span>Dynamischer Seitenaufbau</span></h3><p><code dir="ltr"><span>renderTimer()</span></code><span> gibt den HTML-Code als </span><strong><span>String</span></strong><span> zurück. Beim Klick auf den Navigationslink </span><code dir="ltr"><span>timer-link</span></code><span> wird die Seite in </span><code dir="ltr"><span>#app</span></code><span> eingesetzt:</span></p><pre dir="ltr"><code dir="ltr"><span>document.getElementById("timer-link")?.addEventListener("click", () =&gt; {
    document.getElementById("app")!.innerHTML = renderTimer();
    zeigeDatum();
    initEigenerWecker();
    // Weitere EventListener für die vier Timer ...
});</span></code></pre><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><p data-pm-slice="1 1 []"><strong><span>Entscheidend:</span></strong><span> </span><code dir="ltr"><span>initEigenerWecker()</span></code><span> und die übrigen EventListener müssen </span><strong><span>nach</span></strong><span> </span><code dir="ltr"><span>innerHTML = renderTimer()</span></code><span> ausgeführt werden. Andernfalls ist der Button noch nicht im DOM vorhanden. Im Projekt führte das zuvor zu:</span></p><pre dir="ltr"><code dir="ltr"><span>Uncaught TypeError: Cannot read properties of null (reading 'addEventListener')</span></code></pre><h2><span>3. Vordefinierte Timer</span></h2>
Timer   | Anfangswert | Anzeige-ID        | Buttons
--      | --          | --                | --
Timer 1 | 5 Minuten   | countdown-display1 | starten-btn1, stoppen-btn1, reseten-btn1
Timer 2 | 30 Minuten  | countdown-display2 | starten-btn2, stoppen-btn2, reseten-btn2
Timer 3 | 60 Minuten  | countdown-display3 | starten-btn3, stoppen-btn3, reseten-btn3
Timer 4 | 5 Sekunden  | countdown-display4 | starten-btn4, stoppen-btn4, reseten-btn4

<h3><span>Starten, Stoppen, Resetten</span></h3><ul data-spread="false"><li><p><strong><span>Starten:</span></strong><span> Ein </span><code dir="ltr"><span>setInterval(..., 1000)</span></code><span> reduziert die verbleibenden Sekunden ungefähr einmal pro Sekunde.</span></p></li><li><p><strong><span>Stoppen:</span></strong><span> Mit </span><code dir="ltr"><span>clearInterval(...)</span></code><span> wird das laufende Intervall beendet; der Sekundenstand bleibt für das Fortsetzen erhalten.</span></p></li><li><p><strong><span>Resetten:</span></strong><span> Der Sekundenstand wird auf den ursprünglichen Anfangswert zurückgesetzt und die Anzeige aktualisiert.</span></p></li><li><p><strong><span>Beim Ablauf:</span></strong><span> Das Intervall wird beendet. Beim 5-Sekunden-Timer wurde zudem ein Alarmton mit Meldung implementiert. Für andere Timer sind die jeweiligen Alarmaufrufe im Code zu prüfen.</span></p></li></ul><p><span>Beispiel für die Button-Verknüpfung von Timer 4 in </span><code dir="ltr"><span>main.ts</span></code><span>:</span></p><pre dir="ltr"><code dir="ltr"><span>document.getElementById("starten-btn4")
    ?.addEventListener("click", startTimer4);
document.getElementById("stoppen-btn4")
    ?.addEventListener("click", stoppTimer4);
document.getElementById("reseten-btn4")
    ?.addEventListener("click", resetTimer4);</span></code></pre><h3><span>Zeitberechnung und Anzeige</span></h3><pre dir="ltr"><code dir="ltr"><span>const minuten = Math.floor(restSekunden / 60);
const sekunden = restSekunden % 60;

anzeige.textContent =
    `${String(minuten).padStart(2, "0")}:${String(sekunden).padStart(2, "0")}`;</span></code></pre><p><code dir="ltr"><span>Math.floor()</span></code><span> berechnet die ganzen Minuten, </span><code dir="ltr"><span>% 60</span></code><span> die verbleibenden Sekunden. </span><code dir="ltr"><span>padStart(2, "0")</span></code><span> ergibt die Darstellung </span><code dir="ltr"><span>05:09</span></code><span> statt </span><code dir="ltr"><span>5:9</span></code><span>.</span></p><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h3 data-pm-slice="1 1 []"><span>Intervall-Verwaltung</span></h3><p><span>Die Variable für die Intervall-ID wird mit </span><code dir="ltr"><span>null</span></code><span> initialisiert, zum Beispiel:</span></p><pre dir="ltr"><code dir="ltr"><span>let intervall4: ReturnType&lt;typeof setInterval&gt; | null = null;</span></code></pre><p><span>Vor dem Start wird geprüft, ob bereits ein Intervall läuft. Beim Stoppen oder Ablauf wird es mit </span><code dir="ltr"><span>clearInterval(intervall4!)</span></code><span> beendet und </span><code dir="ltr"><span>intervall4 = null</span></code><span> gesetzt. So werden parallele Intervalle für denselben Timer vermieden.</span></p><h2><span>4. Benutzerdefinierter Wecker</span></h2><h3><span>HTML-Elemente</span></h3><p><span>Die folgenden IDs werden im Code verwendet:</span></p>
Element | ID
-- | --
Wecker-Container | wecker
Datum/Uhrzeit-Eingabe | selbstdefiniert
Bestätigen-Button | btn
Stoppen-Button | stoppeneiegner
Countdown-Anzeige | countdown-display-eigen

<h2><span>9. Mögliche Erweiterungen</span></h2><ul data-spread="false"><li><p><span>Mehrere benutzerdefinierte Wecker verwalten.</span></p></li><li><p><span>Eigene Alarmtöne auswählbar machen.</span></p></li><li><p><code dir="ltr"><span>alert()</span></code><span> durch eine nicht blockierende Meldung ersetzen.</span></p></li><li><p><span>Weckzeiten z. B. in </span><code dir="ltr"><span>localStorage</span></code><span> speichern.</span></p></li><li><p><span>Exaktere Zeitberechnung anhand des Zielzeitpunkts.</span></p></li><li><p><span>Gemeinsame Countdown-Logik für alle vier vordefinierten Timer.</span></p></li></ul><div><hr></div><p><strong><span>Hinweis für die Weiterentwicklung:</span></strong><span> Vor größeren Änderungen die derzeitige </span><code dir="ltr"><span>timer.ts</span></code><span>, </span><code dir="ltr"><span>main.ts</span></code><span> und die zugehörige CSS-Datei prüfen, da sich Funktionsnamen, Pfade und EventListener gegenüber dieser Dokumentation geändert haben können.</span></p><!--EndFragment-->
</body>
</html>