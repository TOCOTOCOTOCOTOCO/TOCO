---
name: toco-kritikrunde
description: Führt eine komplette Mistral-Kritikrunde durch – von der Datei-Lektüre bis zur Ablage als runden/runde-NN/mistral-feedback.md per Pull Request.
---

# Skill: Kritikrunde durchführen

## 1. Vorbereitung (immer zuerst)
1. `README.md` lesen (feste Vorgaben: schwarzer Grund, nur echte Ballwerte, 00/05 sind Standbilder).
2. `Marken-Styleguide.md` lesen (Farben als Hex, Logo-Regeln, Ton).
3. **Alle** Dateien in `wissen/` lesen (Regeln G/F/T/B/S/X/A mit Nummern).
4. `skills/toco-app-design/SKILL.md` lesen.
5. Stand prüfen: `aktuell/` mit `runden/runde-NN/` vergleichen (`cmp`), Commit-Hash notieren.

## 2. Die 7 Punkte (exakt diese Reihenfolge)
1. **Noten 1–10** nach `wissen/08-bewertung.md` mit Teilnoten (Hierarchie G10–G13 · Raster G1–G3 · Farbe F1–F9 · Typografie T1–T8 · Eigenständigkeit Anti-KI · Texte X1–X7): Toco gesamt, jeder Screen einzeln, jede Vorlage. Gesamt = gerundeter Durchschnitt der Teilnoten.
2. **Eigenständig oder KI-Template?** Jede Erkennungsstelle mit Screen-Namen nennen (Anti-KI-Liste `wissen/05`, Häufungen sind das Signal).
3. **Konkrete Fehler** mit Screen-Namen **und Regel-Nummer**: Überlappungen, Lesbarkeit, schiefe Ausrichtung, leere Flächen, unklare Texte.
4. **Was fehlt gegenüber den Vorlagen** APP_UI_1–4? Was machen sie besser, und wie überträgt man das auf Toco, ohne zu kopieren (eigene Marke: Anton, Rauten-Figur, Vollton, Wortmarke)?
5. **Top 5 Änderungen**, sortiert nach Wirkung, direkt umsetzbar: Selektor, Hex-Wert, px, genauer Text. Nur Gestaltung/Texte – keine neuen Funktionen, keine Messwerte, die der Ball nicht liefert (S8).
6. **Ein Satz:** das Stärkste an Toco, das nie verloren gehen darf.
7. **Erst ganz zum Schluss:** `runden/runde-(NN-1)/umgesetzt.md` lesen und mit `toco-umgesetzt-check` gegen den Stand prüfen: sichtbar gelöst? schlechter geworden? Gründe stichhaltig?

## 3. Regeln für die Antwort
- Bewerten, **was auf dem Screenshot sichtbar ist**; Code nur als Hilfe (08).
- Feste Vorgaben aus der README sind kein Fehler (08).
- Lieber 5 starke Punkte als 20 schwache (08).
- Hart und ehrlich formulieren – keine Höflichkeitsfloskeln.
- Deutsch antworten.
- Bilder: alle öffnen; wenn einzelne nicht öffnen, genau diese nennen.

## 4. Ablage
- Antwort als `runden/runde-NN/mistral-feedback.md` per Pull Request (Branch `vibe/<slug>-ce6d17`, Draft-PR), siehe Repo-Konvention in den bisherigen Runden.
