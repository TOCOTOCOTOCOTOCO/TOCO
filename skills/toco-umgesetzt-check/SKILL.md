---
name: toco-umgesetzt-check
description: Prüft nach einer Runde das umgesetzt.md der Vorrunde gegen den aktuellen Stand – Punkt 7 jeder Kritikrunde.
---

# Skill: Umgesetzt-Check (Punkt 7)

## Vorgehen
1. `runden/runde-(NN-1)/umgesetzt.md` lesen – jede Zeile ist ein Versprechen (Top-5-Punkt oder Einzelfehler).
2. Stand vergleichen: `aktuell/` vs. `runden/runde-(NN-1)/` per `cmp` (Screens + `app/index.html`) – wurde überhaupt etwas geändert?
3. Jedes Versprechen einzeln verifizieren:
   - **Im Code:** Selektor/Wert/Text in `aktuell/app/index.html` grep-finden (z. B. `--surface:#262A31`, `.sub2 b{font-size:18px;color:var(--mute)}`, `class="danger"`).
   - **Auf dem Screen:** sichtbar? unsichtbar? per `toco-pixelcheck` messen, wenn es um Sichtbarkeit/Kontrast/Kollision geht.
   - Status: **gelöst ✓ / teilweise / nicht umgesetzt ✗**.
4. „Schlechter geworden?“: Pixeldiff oder gezielter Vergleich Vorrunde → aktueller Screen; jede Verschlechterung mit Screen + Regel-Nr. nennen.
5. „Gründe stichhaltig?“: Nicht-Umgesetztes mit Begründung aus dem `umgesetzt.md` prüfen – externe Blocker (z. B. Foto vom Gründer) sind stichhaltig, Design-Entscheidungen („wollen wir so“) sind es nur, wenn keine Regel dagegen spricht.

## Ausgabe
Drei Abschnitte: „Sichtbar gelöst“ (Liste mit Nachweis), „Schlechter geworden“ (oder: nichts Grundlegendes), „Gründe stichhaltig?“ (pro Punkt ja/nein mit Begründung).
