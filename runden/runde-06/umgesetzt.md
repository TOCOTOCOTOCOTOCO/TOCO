# Runde 06 → 07: Was aus dem Mistral-Feedback umgesetzt wurde

Alle Top 5 umgesetzt, dazu ein Restfehler aus der Fehlerliste.

| Mistral-Punkt | Umsetzung |
|---|---|
| Top 1 – Kartenkontrast | `--surface:#262A31`, `--surface2:#31363F`, Haarlinie `1px rgba(245,240,230,.08)` an Karten, Woche, Einstellungen, Hinweis und Sheet; Grund bleibt `#08090B` (Argument akzeptiert: Surface ≠ Hintergrund) |
| Top 2 – 00 als Standbild | „Jeder Kontakt zählt.“ dauerhaft sichtbar (18 px, Papier); Figur bei `top:10%; height:70%` |
| Top 3 – 01 Kollision + Zahlen | Wandtext 132 px, endet vor der Figur; Combo-Rekord und Flug 18 px in Mute |
| Top 4 – Wortmarke auf dem Countdown | Wortmarke oben, übernimmt die Schriftfarbe des jeweiligen Schritts |
| Top 5 – Reset-Knopf | „Alle Rekorde löschen“ als `.danger`-Knopf in Orange mit Rand; zweistufige Nachfrage bleibt |
| Fehler 02 – harter Kartenrand | Kartenreihe läuft rechts weich aus (Maske 44 px) |

Weiter offen: Duotone-Foto (braucht ein echtes Foto vom Gründer).
