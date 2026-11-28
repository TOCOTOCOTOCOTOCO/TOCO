---
name: toco-farbcheck
description: Prüft Farbe und Kontrast der Toco-Screens nach wissen/02 (F1–F9) und Marken-Styleguide – inkl. WCAG-Kontrastwerten und Farbrollen.
---

# Skill: Farbcheck

## Palette (Styleguide, verbindlich)
Kobalt `#1B3FCF` (Fläche) · Nachtblau `#0B1A4A` (Grund/Text) · Signal-Orange `#FF5B1F` (Handlung) · Neon-Lime `#D0FF00` (Live/Rekord/Platz 1) · Himmelblau `#A9DEF9` · Papier `#F5F0E6` (Text) · Tinte `#111111`. Hintergrund der App bleibt schwarz/near-black (README).

## Prüfungen pro Screen
1. **F1 Ebenen:** Karten heller als Grund (+6–10 %), plus 1-px-Kante 6–10 % Weiß. Miss Kontrast Surface vs. Grund (Ziel: klar > 1,5:1, sonst F1-Verstoß).
2. **F2:** Kein reines `#FFFFFF` für Text; Nebentext 60–70 % von Papier.
3. **F4 Kontrast (WCAG):** Fließtext ≥ 4,5:1, groß ≥ 3:1. Styleguide-Werte: Papier auf Kobalt 7,0 ✓ · Lime auf Nachtblau 14,3 ✓ · Lime auf Kobalt 6,8 ✓ · Tinte auf Orange 6,1 ✓ · Orange auf Nachtblau 5,4 ✓ · **Papier auf Orange 2,7 ✗** → auf Orange immer Tinte/Nachtblau.
4. **F5:** Dekoration (Wandtext) darf < 3:1 sein, nichts Lesbares nicht.
5. **F6:** Information nie nur über Farbe (aktiver Tab = Farbe + Raute, Rekord = Farbe + Wort).
6. **F7 Farbrollen:** Orange = **nur** Handlung, Kobalt = Fläche, Lime = **nur** Rekord/Live/Platz 1, Papier = Text. Doppelt belegte Farbe = Fundstelle mit Screen.
7. **F8 60/30/10:** Akzent ≤ 10 % der Fläche.
8. **F9:** Statusfarben nicht größer als die Hauptaktion.

## Messen
Pixelfarben direkt aus den PNGs lesen (siehe `toco-pixelcheck`), Kontrast als `(L1+0,05)/(L2+0,05)` mit relativer Leuchtdichte berechnen.

## Typische Befunde bei Toco (Runde 07)
- 06: Orange doppelt belegt (Ring + Ticker) → F7.
- 01: Wandtext Kobalt auf Schwarz ≈ 2,5:1 → als Deko ok (F5).
