# CLAUDE.md

Projektgedächtnis für Claude-Sessions in diesem Repository. Sprache mit dem Nutzer: Deutsch.

## Repository

Lern-Repository von Roliamant für den GitHub-Workflow (siehe README). Enthält außerdem die
App **Major Master** (`major-master.html`).

## Major Master (`major-master.html`)

Eigenständige HTML-Datei ohne Abhängigkeiten (Doppelklick genügt), deutschsprachig,
Hell-/Dunkel-Design. Zweck: Slot-Bewertung für die Mnemotechnik-Systeme des Nutzers –
**99er** (00–99) und **999er** (000–999), oben per Schalter wählbar. Entstanden im August 2026
auf Branch `claude/99er-999er-slot-rating-ki1oxt` (PR #2).

Drei Reiter:

- **Abfrage**: Einzelne Zahlen werden abgefragt; Bewertung per Klick oder Tastatur `1`/`2`/`3` als
  **Perfekt** (✓, „nie mehr anfassen“ – wird standardmäßig nicht mehr abgefragt), **Gut** (~),
  **Schwach** (!). Leertaste = überspringen, `U` = rückgängig, `W` = Merkwort ein-/ausblenden.
  Filter: Bereich (Zehner- bzw. Hunderterblöcke), Slot-Auswahl (Standard „Alle außer Perfekt“),
  Reihenfolge zufällig/aufsteigend.
- **Master**: Farbcodiertes Raster aller Slots (999er in zehn aufklappbaren
  `<details>`-Hunderterblöcken mit Mini-Bilanz), Statistik-Kacheln, gestapelter
  Fortschrittsbalken, Filter-Hervorhebung; Klick auf eine Zelle öffnet ein Panel zur
  Direktbewertung und für das Merkwort.
- **Daten**: JSON-Export/-Import (zusammenführen oder ersetzen), zweistufiges Zurücksetzen je
  System.

### Datenmodell (bei Änderungen kompatibel halten!)

- localStorage-Schlüssel: `major-master.v1` (Bewertungen), `major-master.ui.v1` (UI-Zustand).
- Struktur (sparse, Keys nullgepolstert auf 2 bzw. 3 Stellen):
  `{ "99": { "07": { "bewertung": "perfekt|gut|schwach", "datum": "YYYY-MM-DD", "wort": "…" } }, "999": { … } }`
- Export-Wrapper: `{ "app": "major-master", "version": 1, "exportiertAm": "…", "systeme": { … } }`;
  der Import akzeptiert den Wrapper oder das rohe Systeme-Objekt und normalisiert/validiert Keys.

### Design-Entscheidungen

- Statusfarben (nie Farbe allein, immer mit Glyphe ✓/~/! und Text): Perfekt `#0ca30c`,
  Gut `#fab219`, Schwach `#d03b3b`; Akzent Indigo; Neutraltöne leicht kühl.
- Themes über CSS-Tokens auf `:root`, Dunkel via `prefers-color-scheme` (mit
  `:not([data-theme="light"])`-Guard) und `[data-theme="dark"]`.
- Schriften: IBM Plex Sans (UI) und IBM Plex Mono (Zahlen) über Google Fonts, mit
  System-Fallbacks – die App funktioniert auch offline.

### Verweise und offene Punkte

- Artifact-Ausgabe derselben App (sofort im Browser nutzbar):
  https://claude.ai/code/artifact/93fe52a4-83b1-41b6-9f16-6fc24abdb8a7
  – aus anderen Sessions aktualisieren, indem diese URL beim Artifact-Publish als `url`
  übergeben wird. Achtung: localStorage von Artifact und lokaler Datei sind getrennt;
  die Brücke ist der JSON-Export im Reiter „Daten“.
- Das eigentliche **Major-Projekt** des Nutzers (bestehende HTML mit Reitern) liegt NICHT in
  diesem Repository. Offener Wunsch: Major Master ggf. als zusätzlichen Reiter dort
  integrieren, sobald der Nutzer die Datei bereitstellt.

### Testen

Browser-Smoke-Test mit `playwright-core` (npm) gegen `file://…/major-master.html`;
Chromium liegt in Remote-Sessions unter `/opt/pw-browsers` (Headless-Shell verwenden,
kein `playwright install`). Bei Änderungen mindestens prüfen: Bewerten per Klick und
Tastatur, Überspringen/Rückgängig, Systemwechsel 99er↔999er, Master-Raster (100 bzw.
1000 Zellen) samt Panel, Export/Import, Persistenz nach Reload sowie Screenshots in
Hell und Dunkel.
