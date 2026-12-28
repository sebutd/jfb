# Titelbereich: Bagger gräbt das Logo aus: Design

Stand: 28.12.2026 · Freigegeben im Gespräch („Einmal beim Laden bauen“)

## Warum

Beim ersten Blick auf die Startseite soll sofort klar sein, was JFB macht, und es soll in Erinnerung bleiben. (Meine Deutung, im Gespräch so genannt.)

## Ablauf (etwa 5 Sekunden)

1. Wo „JFB“ steht, liegt zuerst ein Streifen Erde.
2. Der Bagger aus dem Logo fährt vom rechten Bildrand über das Foto herein.
3. Er gräbt B, F und J nacheinander frei. Arm und Schaufel bewegen sich, Erde fliegt weg.
4. Er hebt den Arm und bleibt stehen. Das Ergebnis ist genau das heutige Logo, gleiche Größe, gleiche Stelle.

## Regeln

- Einmal bei jedem Laden der Startseite, danach steht das Logo. Nur die Fotos wechseln weiter.
- Spruch, Ortszeile und Buttons sind von Anfang an sichtbar und klickbar.
- Das erste Foto wechselt erst, wenn der Bagger fertig ist.
- Am Handy derselbe Ablauf mit kürzerem Fahrweg.
- Das Titelbild lädt so schnell wie bisher, die Animation startet erst danach.
- Bei „Bewegung reduzieren“ steht sofort das fertige Logo.

## Nicht-Ziele

- Logo, Texte, Farben und Anordnung im Titelbereich bleiben.
- Kein Ton, keine Wiederholung beim Fotowechsel.

## Was die Arbeit scheitern ließe

- Das Logo bleibt unsichtbar, wenn etwas schiefgeht (kein JavaScript, Fehler im Skript, Tab im Hintergrund).
- Ein sichtbarer Sprung beim Übergang ins fertige Logo.
- Das fertige Logo blitzt kurz auf, bevor die Erde liegt.
- Neue Drittanbieter oder ein langsameres Titelbild.

Das Design vom 24.12.2026 schloss „aufwendige Animationen“ aus. Für diese eine Stelle gilt das bewusst nicht mehr.

## Ansätze

1. **Zeichenfläche (Canvas) über dem Logo** (gewählt). Das Skript schneidet Arm, Schaufel und Bagger aus der vorhandenen Logodatei und zeichnet sie bewegt. Keine neue Datei, keine Bibliothek; die Erde verschwindet dort, wo die Schaufel wirklich gräbt.
2. Fertiges Video oder animiertes Bild. Verworfen: mehrere Hundert KB, durchsichtige Videos laufen nicht in jedem Browser gleich, der Fahrweg passt nicht zu jeder Bildschirmbreite.
3. Einzelteile als Bilder, bewegt mit CSS. Verworfen: Erde lässt sich nicht glaubwürdig wegnehmen, mehrere neue Dateien.

## Meine Entscheidungen

- Am Ende wird die Zeichenfläche entfernt und die echte Logodatei gezeigt, damit nichts vom heutigen Logo abweicht.
- Während der Fahrt ist der Bagger schwarz hinterlegt, sonst wären die Linien auf hellen Fotos kaum zu erkennen. Die Fläche blendet am Ende aus.
- Ist der Titelbereich beim Start nicht zu sehen (Aufruf mit `#kontakt`), steht gleich das fertige Logo.
- Ändert sich die Fensterbreite während der Fahrt, springt die Animation ans Ende.
- Das Titelbild wird höchstens 4 Sekunden abgewartet.
