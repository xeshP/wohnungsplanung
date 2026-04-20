# Wohnungsplanung

Interaktiver Grundriss-Planer als **Single-File Web-App** (HTML + CSS + Vanilla JS + SVG). Kein Build-Step, keine externen Dependencies — einfach `index.html` im Browser öffnen.

**Live-Demo:** https://wohnungsplan.vercel.app

## Features

- Räume mit cm-genauen Maßen zeichnen (Flächenberechnung automatisch)
- Möbel-Bibliothek mit 60+ vordefinierten Stücken: Schlafzimmer, Wohnzimmer, Esszimmer, Küche, Bad, Arbeitszimmer, Flur, Strukturelemente (Türen, Fenster, Heizkörper)
- Drag & Drop zum Bewegen, R zum Drehen, Entf zum Löschen, Pfeiltasten zum Nudgen (Shift = 1 cm fein, Alt beim Ziehen = ohne Raster)
- Eigenschaften-Panel rechts mit Live-Update: jede Eingabe wird sofort übernommen ohne Enter/Focus-Verlust
- Wand-Beschriftungen: horizontaler Pfeil ↔ an der unteren Wand, vertikaler ↕ gedreht an der linken Wand
- Custom-Möbel mit eigenen Maßen/Farben
- Export/Import als JSON, LocalStorage-Autosave
- Drucken (Seitenleisten werden automatisch ausgeblendet)
- Zoom per Mausrad, Pan per Mittelklick-Drag

## Nutzung

1. `index.html` im Browser öffnen — alles läuft lokal
2. Oder **Demo laden** klicken für eine Beispielwohnung
3. Oder `meine-wohnung.json` über **Import** laden (Vorlage mit typischen Raumgrößen)

## Dateien

- `index.html` — die komplette App
- `meine-wohnung.json` — Beispiel-Wohnungsgrundriss (6 Räume, ca. 50 m²)
