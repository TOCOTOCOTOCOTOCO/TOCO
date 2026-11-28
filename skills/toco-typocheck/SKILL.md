---
name: toco-typocheck
description: Prüft Typografie der Toco-Screens nach wissen/03-typografie.md (T1–T8) und dem Styleguide (Anton + Inter, Wortmarke als Bild).
---

# Skill: Typocheck

## Verbindliche Schriften (Styleguide)
- Display/Überschriften/Zahlen: **Anton** (Google Fonts, Versalien), `font-weight:400` (kein Fake-Fett, T6).
- Fließtext: **Inter** 400–700.
- Wortmarke: SVG-Bild, nie als dritte Schrift setzen (T1).

## Prüfungen pro Screen (T1–T8)
1. **T1:** Höchstens 2 Schriften + Wortmarke als Bild.
2. **T2 Skala:** Größen aus 12 · 14 · 16 · 20 · 24 · 32 · 48 · 64 · 96 · 132 …, Sprünge ~1,25–1,5×. Krumme Zwischenwerte = Verstoß (z. B. 18 px ok nur wenn bewusst, 17/19 nicht).
3. **T3:** Fließtext 15–17 px, nie < 12 px; Zeilenhöhe Text 1,4–1,5, Display 0,85–1,0.
4. **T4:** Hero-Zahlen riesig (100–300 px), `font-variant-numeric: tabular-nums` bei live wechselnden Zahlen.
5. **T5:** Versalien klein → letter-spacing leicht positiv; Anton groß → 0.
6. **T7:** Zeilenlänge 35–60 Zeichen; Überschriften nicht mitten im Wort umbrechen.
7. **T8:** Einheit kleiner als die Zahl („1,10“ groß, „m“ 50 %).
8. **Held-Verhältnis (mit G10):** größtes Display-Element vs. nächstes messen (Pixel oder CSS).

## Ausgabe
Pro Screen: verwendete Größen (px), Skalen-Verstöße, Held-Verhältnis, Regel-Nr.
