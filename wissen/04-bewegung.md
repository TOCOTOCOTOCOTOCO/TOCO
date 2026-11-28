# 04 · Bewegung

- **B1 – Bewegung antwortet auf etwas** (Tippen, Treffer, Rekord). Ruhe ist der Grundzustand; nichts pulsiert endlos.
- **B2 – Dauer:** Antwort auf Drücken 80–150 ms · kleine Übergänge 150–250 ms · Screenwechsel 250–400 ms · Feiermoment (Rekord) bis 800 ms. Alles über 500 ms im Alltag fühlt sich träge an.
- **B3 – Kurven:** Hineinkommen = ease-out (`cubic-bezier(.2,.8,.2,1)`), Hinausgehen schneller als Hineinkommen. Kein `linear` außer bei Laufbändern/Fortschritt.
- **B4 – Nur `transform` und `opacity` animieren** (flüssig, 60/120 fps). Keine Breiten/Höhen animieren.
- **B5 – Staffelung** (stagger) 30–60 ms pro Element, max. ~6 Elemente, sonst wartet man.
- **B6 – Bedeutung staffeln:** Der Held bekommt die auffälligste Bewegung, Nebensachen nur ein Einblenden.
- **B7 – `prefers-reduced-motion`** respektieren: Bewegung ersetzen durch Einblenden, nichts Wichtiges nur per Animation zeigen.
- **B8 – Live-Zahlen:** Zahl wechselt hart oder mit kurzem „Pop“ (scale 1.08 → 1, 120 ms), nicht hochzählen – beim Sport muss sie sofort stimmen.
