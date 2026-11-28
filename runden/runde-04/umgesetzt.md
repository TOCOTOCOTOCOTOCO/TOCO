# Runde 04 → 05: Was aus dem Mistral-Feedback umgesetzt wurde

## Umgesetzt
| Mistral-Punkt | Umsetzung |
|---|---|
| Top 1 – Hero 01: Wandtext geclippt, Figur abgeschnitten | Wandtext jetzt einmal „TOCO“ (112 px, komplett im Bild), Figur vollständig sichtbar (`right:8px; height:280px`) und bewusst *vor* dem Wort wie auf einem Poster |
| Top 2 – Globaler Kontrast | `--surface:#1E2126`, `--surface2:#262930`, `--faint:.16`, `--mute:.68` |
| Top 3 – Live 06 | „Letzter Kick“ → „Letzter Kontakt“; Ticker `rotate(-2deg)` + seitliches Padding; ⚡-Emoji durch Zickzack-Zeichen (Styleguide-Motiv) ersetzt |
| Top 4 – Hierarchie 01/07 | Nebenzahlen auf 01 von 28 auf 20 px; Fakten auf 07 auf 17 px; „Kontakte pro Minute“ → „Ø Flughöhe“; bei abgebrochener Runde wird die Zeile gedimmt |
| Top 5 – Karten-Peek 02 | Karten 46 % breit, dritte Karte lugt rechts heraus |
| Fehler 03 – doppelte Rekord-Hervorhebung | „Rekord“ jetzt als kleiner Lime-Chip, Zahl rechts in Papier |
| Abschnitt 4 – Diagramm zu klein | Flughöhen-Kurve auf 07 von 96 auf 150 px |
| Fehler 08 – Datum als Titel | Zeile zeigt jetzt „Combo 18 · Flug 70 cm“, darunter „am 26.11.“ |
| Fehler 09 – grauer Geist, Standard-Slider | Figur auf 92 % Deckkraft; Regler mit eigener Optik (Rauten-Griff in Orange, gestrichelte Spur) |

## Nicht umgesetzt (mit Grund)
| Punkt | Grund |
|---|---|
| Nachtblau `#0B1A4A` als Hintergrund | Feste Vorgabe des Gründers: Hintergrund bleibt schwarz |
| 06: Rauten-Figur hinter der Live-Zahl auf 4 % | Die Figur war im Live-Screen schon seit Runde 03 entfernt (nur eine ungenutzte CSS-Regel stand noch im Code); auf dem Screenshot ist sie nicht zu sehen |
| `.wall` mit 118 px und „TOCO TOCO“ links bündig | Passt bei 390 px Breite rechnerisch nicht; stattdessen einmal „TOCO“ vollständig |
| Duotone-Foto mit Halbton-Raster (Styleguide-Bildsprache) | Braucht ein echtes Foto vom Gründer – offen, folgt sobald vorhanden |
| Houston Strike Slab als Überschrift | Nur Demo-Lizenz (privat); ein Wechsel auf Anton/Archivo Black ist möglich, aber noch nicht entschieden |
