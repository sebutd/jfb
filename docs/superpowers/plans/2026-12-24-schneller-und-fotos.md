# Startseite schneller und mit besseren Fotos: Umsetzungsplan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Die Startseite lädt am Handy deutlich schneller und zeigt Ergebnisse statt Baustellen.

**Architecture:** Weiterhin eine statische `index.html` mit Inline-CSS und -JS. Jedes Foto steckt in einem `<picture>` mit AVIF-Quelle und WebP-Ersatz. Der gemeinsame `slider()` arbeitet künftig mit „Folien“ (ein Foto oder ein Vorher/Nachher-Paar) statt direkt mit `<img>`.

**Tech Stack:** HTML, CSS, Vanilla-JS; Pillow einmalig zum Umwandeln; Playwright nur zum Prüfen (nicht im Repo)

**Spec:** `docs/superpowers/specs/2026-12-24-schneller-und-fotos-design.md`

## Global Constraints

- Keine neuen Verbindungen zu Drittanbietern, keine Build-Werkzeuge.
- Farben, Texte, Schriften und Reihenfolge der Abschnitte bleiben.
- Zu jeder `<ordner>/[klein/|mittel/]<nr>.webp` gehört eine gleichnamige `.avif`.
- Titelbild unter 2,5 s bei 1,6 Mbit/s, 150 ms, 4× CPU-Drosselung.

## Review Focus

- Browser ohne AVIF: WebP wird geladen, auch bei nachgeladenen Fotos.
- Zweites Titelbild lädt langsam oder gar nicht: Das erste bleibt stehen, kein leeres Bild.
- 320 px breites Handy: elf Punkte auf der Mühlen-Karte passen in eine Zeile, kein seitliches Scrollen.
- Kontaktleiste: versteckt nicht per Tastatur erreichbar, verdeckt weder Formular noch Menü.
- „Bewegung reduzieren“: Titelbilder zwei und drei werden gar nicht erst geladen.

---

### Task 1: Fotos in AVIF und schneller Titelbereich

**Files:** Create 78 × `.avif`. Modify `index.html` (Hero, Slider, Karten, Großansicht, `noscript`).

**Interfaces:** Produces `foto(p,nr,{alt,gross,sizes,spaeter,attr})` → `<picture>`-HTML; `ladeFoto(el)` setzt alle `data-src`/`data-srcset` unterhalb von `el`; `slider(track,…)` behandelt `track.children` als Folien.

- [ ] Prüfung: alle geladenen Fotos sind `.avif`; beim ersten Laden kommt genau ein Titelbild; nach 6 s wechselt das Titelbild; Titelbild 2 blockiert → Bild 1 bleibt; ohne AVIF-Quelle lädt WebP; reduzierte Bewegung → nur ein Titelbild. Muss vorher fehlschlagen.
- [ ] Umwandeln, `index.html` anpassen, helle Ladefläche (`--lade`), Prüfung grün, Commit

### Task 2: Bestes Foto zuerst, Vorher/Nachher

**Files:** Modify `index.html`.

**Interfaces:** `projects[]` erhält `bilder:number[]` und optional `vorherNachher:[vorher,nachher]` statt `count`; `folien(p)` liefert die Reihenfolge für Karte und Großansicht.

- [ ] Prüfung: Karte 1, Folie 1 enthält `muehlenbau/…/1` und `/8` mit „Vorher“ und „Nachher“; Karte 2 beginnt mit Foto 7, Karte 3 mit Foto 3; Großansicht öffnet auf derselben Folie wie die Karte und zählt „Bild 1 von 11“; Pfeiltasten und Escape funktionieren. Muss vorher fehlschlagen.
- [ ] Umsetzen, Prüfung grün, Commit

### Task 3: Fotos statt Symbole bei den Leistungen

**Files:** Modify `index.html`.

- [ ] Prüfung: vier Karten, je ein Foto laut Spec, kein `.leistung-icon`. Muss vorher fehlschlagen.
- [ ] Umsetzen, Bild ansehen (390, 768, 1440 px), Commit

### Task 4: Kontaktleiste am Handy

**Files:** Modify `index.html` (`#schnellkontakt`, Klasse `an`).

- [ ] Prüfung bei 390 px: am Seitenanfang unsichtbar, bei `#projekte` sichtbar mit `tel:`- und `wa.me`-Link, bei `#kontakt`, im Footer und bei offenem Menü unsichtbar; bei 1440 px nie sichtbar. Muss vorher fehlschlagen.
- [ ] Umsetzen, Prüfung grün, Commit

### Task 5: Gesamtprüfung

- [ ] 320, 390, 768, 1024, 1440 px: kein seitliches Scrollen, keine Konsolenfehler, keine 404; ohne JavaScript nutzbar; keine fremden Hosts
- [ ] Ladezeit neu messen, Ziel unter 2,5 s
- [ ] `sitemap.xml`: `lastmod` der Startseite, Commit, Push auf den Arbeitszweig (nicht `main`)
