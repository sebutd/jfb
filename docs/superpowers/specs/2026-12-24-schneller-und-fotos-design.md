# Startseite schneller und mit besseren Fotos: Design

Stand: 24.12.2026 · Freigegeben im Gespräch („Beides umsetzen“)

## Warum

Die neue Startseite ist gut, lädt am Handy aber zu viel auf einmal: Die drei Titelbilder kommen gleichzeitig (rund 890 KB von 1 MB). Bei langsamem Handynetz steht das Titelbild erst nach 5,6 Sekunden. Außerdem zeigen die Projektkarten zuerst die Baustelle statt des Ergebnisses, und die Symbole bei den Leistungen sind beliebig.

## Ziele

- Titelbild bei langsamem Handynetz (1,6 Mbit/s, 150 ms, 4× gedrosselter Prozessor) unter 2,5 Sekunden sichtbar.
- Fotos stehen im Vordergrund und zeigen Ergebnisse.
- Anrufen und WhatsApp sind am Handy immer mit einem Tipp erreichbar.

## Nicht-Ziele

- Farben, Texte, Schriften und Reihenfolge der Abschnitte bleiben.
- Kein Baukastensystem, keine Build-Werkzeuge, keine aufwendigen Animationen.
- „Über uns“ bekommt noch kein Teamfoto; bis dahin steht dort der Firmenwagen (`strassenbau/4`).

## Was die Arbeit scheitern ließe

- Neue Verbindungen zu Drittanbietern.
- Ältere Browser ohne AVIF sehen keine Bilder.
- Großansicht, Tastaturbedienung oder die Seite ohne JavaScript gehen kaputt.
- Die Kontaktleiste verdeckt das Formular oder das Menü.

## Ansätze

1. **Vorhandene Seite gezielt nachbessern** (gewählt). Eine HTML-Datei wie heute, zu jedem Foto kommt eine AVIF-Datei neben die WebP-Datei.
2. Nur die Titelbilder umstellen. Weniger Dateien, aber Karten und Großansicht blieben schwer.
3. Bilder über einen Bilddienst ausliefern. Verworfen: neuer Drittanbieter, Datenschutz.

## Entschieden

1. **Fotos:** AVIF in den drei vorhandenen Größen, WebP bleibt als Ersatz. Das zweite Titelbild lädt erst, wenn die Seite fertig ist, das dritte erst beim Wechsel auf das zweite. Gewechselt wird nur auf ein fertig geladenes Bild.
2. **Ladefläche:** hell statt schwarz.
3. **Projektkarten:** Die Mühle beginnt mit „Vorher“ (Foto 1) und „Nachher“ (Foto 8) nebeneinander; in der Großansicht am hochkant gehaltenen Handy stehen beide untereinander. Haselünne beginnt mit der fertigen Straße (Foto 7), Meppen mit dem Bagger (Foto 3). Danach folgen die übrigen Fotos in der bisherigen Reihenfolge.
4. **Leistungen:** Fotos statt Symbole. Landschaftsbau `muehlenbau/5`, Straßen- und Tiefbau `strassenbau/5`, Erdbau `muehlenbau/4`, Abbruch `abbruch/6`. So taucht beim Herunterscrollen kein Titelfoto doppelt auf.
5. **Kontaktleiste am Handy** (bis 860 px): „Anrufen“ (grün) und „WhatsApp“ fest am unteren Rand. Sie erscheint, sobald der Titelbereich weggescrollt ist, und verschwindet beim Kontaktbereich, im Footer und bei offenem Menü.

## Meine Entscheidungen

- AVIF-Qualität 50, Farbprofil bleibt erhalten, keine Aufnahmedaten (Ort, Gerät) in den Dateien.
- Am Handy lädt das Titelbild in der mittleren Größe. Das reicht für scharfe Darstellung und spart weitere 40 %.
- Leistungen am Handy: Foto links, Text rechts, damit die Seite nicht länger wird.
- Die Leistungsfotos laden erst nach dem Titelbild oder sobald gescrollt wird. Ohne diese Regel brauchte das Titelbild 3,8 s, mit ihr 1,8 s.
- Der Pfeil ohne Ziel (erste und letzte Folie) wird ausgeblendet, weil er sonst den Torbogen auf dem Vorher-Foto verdeckt.
