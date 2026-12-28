# Bagger gräbt das Logo aus: Umsetzungsplan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Beim Laden der Startseite fährt der Bagger aus dem Logo von rechts herein, gräbt „JFB“ aus der Erde und wird zum heutigen Logo.

**Architecture:** Eine Zeichenfläche (`<canvas>`) liegt während der Animation über dem Logo im Titelbereich. Das Skript schneidet Baggerkörper, Ausleger, Stiel, Schaufel und Buchstaben mit Umrissen aus `icons/logo-frei.webp`. Danach wird die Fläche entfernt und das echte Bild gezeigt.

**Tech Stack:** HTML, CSS, Vanilla-JS inline in `index.html`; Playwright nur zum Prüfen (nicht im Repo)

**Spec:** `docs/superpowers/specs/2026-12-28-bagger-graebt-logo-aus-design.md`

## Global Constraints

- Keine neuen Dateien zum Laden, keine Bibliothek, keine Drittanbieter.
- Das fertige Logo ist pixelgleich mit heute (Größe 150 px, am Handy 112 px, gleiche Stelle).
- Ablauf etwa 5 Sekunden, Start erst nach dem Titelbild, höchstens 4 Sekunden Wartezeit.
- Titelbild so schnell wie bisher.

## Review Focus

- Skript bricht ab oder läuft nicht: Das Logo ist trotzdem zu sehen.
- Seite im Hintergrund-Tab geöffnet: Die Animation läuft erst beim Hinsehen, das Logo fehlt danach nicht.
- Handy wird während der Fahrt gedreht: Es steht sofort das fertige Logo, kein verzerrtes Bild.
- Aufruf mit `#kontakt`: fertiges Logo, keine Animation im Verborgenen.
- 320 px breites Handy: kein seitliches Scrollen, Buttons während der Fahrt antippbar.

---

### Task 1: Ablauf und Absicherung

**Files:** Modify `index.html` (Hero-Markup, Hero-CSS, Skript „TITELBILD“, neuer Abschnitt „BAGGER GRÄBT DAS LOGO AUS“).

**Interfaces:** Produces Klasse `grabung` an `<html>` (Logo-Bild verborgen, Animation steht an oder läuft); `<canvas class="hero-grabung">` in `<div class="hero-logo" id="hero-logo">`, nur während der Animation; der Fotowechsel setzt aus, solange `grabung` gesetzt ist.

- [ ] Prüfung (390 und 1440 px): direkt nach dem Laden `grabung` gesetzt, Logo-Bild unsichtbar, Zeichenfläche da, Buttons klickbar; nach spätestens 8 s Klasse und Fläche weg; Bildschirmfoto des Titelbereichs gleich dem Stand vorher; Titelfoto wechselt nicht vor dem Ende, danach schon. Reduzierte Bewegung, ohne JavaScript, `#kontakt`: nie eine Zeichenfläche, Logo sofort sichtbar. Titelbild blockiert: Start trotzdem nach 4 s. Hauptskript kaputt: Logo nach 12 s sichtbar. Breite geändert: sofort fertig. Muss vorher fehlschlagen.
- [ ] Umsetzen, Prüfung grün

### Task 2: Bild und Bewegung

**Files:** Modify `index.html` (Abschnitt „BAGGER GRÄBT DAS LOGO AUS“).

- [ ] Einzelbilder über den ganzen Ablauf ansehen (390 und 1440 px): Schaufel erreicht den unteren Rand jedes Buchstabens, Reihenfolge B, F, J, keine Lücken an den Gelenken, Bagger auf allen Fotos erkennbar, kein Sprung am Ende
- [ ] Commit

### Task 3: Gesamtprüfung

- [ ] 320, 390, 768, 1024, 1440 px: kein seitliches Scrollen, keine Konsolenfehler, keine fremden Hosts
- [ ] Ladezeit des Titelbilds vorher/nachher messen (1,6 Mbit/s, 150 ms, 4× CPU-Drosselung)
- [ ] Commit, Push auf den Arbeitszweig (nicht `main`)
