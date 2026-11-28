---
name: toco-top5
description: Verwandelt Kritik in genau 5 Änderungen, sortiert nach Wirkung – jede direkt umsetzbar mit Selektor, Hex, px und exaktem Text.
---

# Skill: Top 5 formulieren

## Regeln
1. **Genau 5 Punkte**, sortiert nach Wirkung (sichtbarer Effekt × betroffene Screens).
2. Jeder Punkt **direkt umsetzbar**: CSS-Selektor, exakter Wert (Hex, px), exakter Text – ein Entwickler kann ihn 1:1 eintippen.
3. Jeder Punkt mit **Regel-Nummer** begründet (G/F/T/X/A/S).
4. Nur Gestaltung und Texte – **keine neuen Funktionen**, keine Messwerte, die der Ball nicht liefert (S8, README).
5. Gegencheck (aus `toco-app-design`): verletzt der Punkt eine feste Vorgabe (schwarzer Grund, echte Ballwerte) oder schwächt etwas Gelobtes? Wenn ja, umformulieren.
6. Nicht mehr als ~5 starke Punkte – lieber 5 als 20 schwache (`wissen/08`).

## Muster für einen Top-5-Punkt
> **Screen – Titel (Regel-Nr.).** Konkrete Änderung: `.selektor{eigenschaft:wert}` (Hex/px), Text: „…“. Wirkung: …

## Beispiel (aus Runde 07)
> **06_live – Ticker auf Lime (F7).** `.tick{background:var(--lime);color:var(--ink)}` → `#D0FF00`/`#111111`. Text bleibt „NOCH 78 BIS ZUM REKORD ⟲“. Wirkung: Orange bleibt Handlung, Lime = Rekord.
