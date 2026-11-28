# Runde 07 → 08: Was aus dem Mistral-Feedback umgesetzt wurde

Alle Top 5 umgesetzt.

| Mistral-Punkt | Regel | Umsetzung |
|---|---|---|
| Top 1 – Held auf 01 | G10, A10 | Wandtext „TOCO“ 96 px (kleiner als die 84, berührt die Figur nicht mehr); Zieltext 15 px in Mute, Zahl in Papier |
| Top 2 – Ticker auf Lime | F7 | Band jetzt `#D0FF00` mit Ink-Text: Orange = Handlung/Fortschritt, Lime = Rekord |
| Top 3 – Flughöhen-Kurve als Held | G10 | Kurve 224 px hoch, Pin 20 px, Label 12 px |
| Top 4 – „Heute dran“ als Held auf 02 | G11 | Titel 28 px, Text 12 px, Modus-Karten 200 px hoch |
| Top 5 – Radien im 4er-Raster | G1 | `.src` 20 px, `.msg` 16 px, `.bar` 8 px |

Weiter offen: Duotone-Foto (S9, braucht ein echtes Foto vom Gründer).

## Nachtrag: Hinweis aus einer zweiten KI (Erstnutzer-Ansicht)
Eine zweite KI hat nur den Startscreen ohne Daten gesehen. Berechtigter Punkt: Neue Nutzer sehen dort lauter Nullen. Umgesetzt (Screens `10_start_leer_*`):
- Ohne Runde zeigt der Startscreen „LEG LOS.“ und einen orangen Knopf „Erste Runde starten“ statt 0 / 0 / 0 cm.
- Modus-Karten zeigen „–“ statt 0, Texte im Leerzustand lebendiger.
- Fehler behoben: Der heutige Wochentag hatte einen ungewollten Rahmen.
Nicht übernommen (falsch, weil die KI nur einen Screen sah): Farben weichen nicht vom Styleguide ab, die Rautenfigur ist vorhanden, die dritte Karte ist absichtlich angeschnitten.

## Nachtrag 2: dritte KI (wieder nur Erstnutzer-Startscreen)
Übernommen:
- Ohne Runde entfällt der Wandtext „TOCO“ (doppelt zum Logo); unter „LEG LOS.“ steht jetzt, was passiert: „Dein Ball zählt mit. Jeder Kontakt, jede Combo, jeder Rekord.“
- „Ball verbinden“ ist deutlicher: oranger Rand und Punkt, solange kein Ball verbunden ist (Orange = Handlung).
Nicht übernommen: Lime für Rekordzahlen auf den Modus-Karten (auf Orange kaum lesbar, Lime bleibt Live/Platz 1/neuer Rekord); Live-Zahl 100–140 px (ist bereits ~230 px); dritte Karte vollständig zeigen (Anschnitt ist der Wisch-Hinweis, mit Punkten und Ausblendung).

## Nachtrag 3: vierte KI (wieder nur Erstnutzer-Startscreen)
Übernommen: Hauptknopf heißt wie der Modus von „Heute dran“ („Sprint starten“) statt doppelter Wege; leere Rekorde zeigen „Noch offen“ statt Strich (wirkte wie Ladefehler); Zielbalken im Leerzustand mit sichtbarem Rand; „Heute dran:“ heller (#C9D3FF).
Nicht übernommen: grüner Verbindungspunkt (keine Markenfarbe), Figur verschieben (ist nicht abgeschnitten), Wochen-Rauten (später prüfen).
