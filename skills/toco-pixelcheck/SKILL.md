---
name: toco-pixelcheck
description: Verifiziert Behauptungen über Screens per Pixelanalyse – auch ohne PIL, mit purem Python-PNG-Decoder (zlib + struct).
---

# Skill: Pixelcheck

Wann: Behauptungen wie „Text ist sichtbar“, „zwei Elemente überlappen“, „Kante ist hart/weich“, „Farbe ist genau #FF5B1F“ sollen bewiesen, nicht geschätzt werden.

## Vorgehen
1. PNG laden (8-bit RGB/RGBA, non-interlaced – die Toco-Screens sind 780 × 1688 RGB):
   - Chunks parsen (`IHDR`, `IDAT`), `zlib.decompress`, Filter (0–4) pro Zeile rückrechnen.
2. Dann gezielt messen statt Vollscans (Vollscans in purem Python sind langsam – Schrittweite 2–4 px wählen):
   - **Farbe:** Ecke/Punkt samplen → Hex vergleichen (z. B. 05-Hintergrund = (255,93,32) = `#FF5B1F`).
   - **Text sichtbar:** helle Pixel (>420 Summe RGB) in einer Region zählen.
   - **Überlappung:** zwei Farbbereiche in derselben Zeile schneiden (z. B. Kobalt-Wandtext-x-Range vs. Papier-Figur-x-Range auf 01).
   - **Kante hart/weich:** letzte 30 px einer Zeile samplen – Verlauf = Maske/Fade, Konstant = hart.
3. Befund mit Screen, Koordinaten (x/y), Messwerten und Regel-Nr. notieren.

## Beispiel (Runde 07)
- 05: Ecke (255,93,32) → `#FF5B1F` exakt; obere 220 px: 3338 Samples ≠ Orange → Wortmarke sichtbar.
- 01: Wandtext-Kobalt bis x≈508; Figur-Papier in derselben Zeile ab x≈446 → ~71 Berührpixel.
- 02: rechte 44 px der Kartenzeile Verlauf zu `#08090B` → Maske wirkt.

## Grenzen
- Nur RGB-PNGs ohne Interlacing und ohne Palette (ct 2/6) direkt; sonst Decoder erweitern.
- Screenshots sind Standbilder – Bewegung (B-Regeln) nie aus ihnen beweisen.
