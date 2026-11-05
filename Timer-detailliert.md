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