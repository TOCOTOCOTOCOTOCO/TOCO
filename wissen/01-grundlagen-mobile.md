# 01 · Grundlagen Mobile-Layout

## Raster und Abstände
- **G1 – 4/8-Punkt-Raster.** Alle Abstände, Größen und Radien sind Vielfache von 4 (besser 8): 4, 8, 12, 16, 24, 32, 48, 64. Krumme Werte (13 px, 27 px) sind ein Zeichen für Zufall.
- **G2 – Wenige Abstandsstufen, bewusst eingesetzt.** Nähe zeigt Zusammengehörigkeit (Gestalt-Gesetz der Nähe): Innerhalb einer Gruppe eng (8–12), zwischen Gruppen weit (32–48). Wenn alles gleich weit auseinander steht, gibt es keine Gruppen.
- **G3 – Seitenrand 16–24 px**, auf allen Screens gleich. Elemente, die bewusst ausbrechen (randlose Bilder, Karussells), brechen *ganz* aus, nicht um 6 px.
- **G4 – Safe Areas** (Notch, Dynamic Island, Home-Indikator) einhalten: `env(safe-area-inset-*)`.

## Bedienung
- **G5 – Touch-Ziele min. 44×44 pt** (Apple) bzw. 48×48 dp (Google), auch wenn das Sichtbare kleiner ist.
- **G6 – Daumenzone.** Häufige Aktionen ins untere Drittel (Hauptknopf, Tab-Leiste). Oben nur Lesen und Seltenes.
- **G7 – Ein Hauptknopf pro Screen.** Die wichtigste Aktion ist gefüllt in Akzentfarbe, alles andere ist sekundär (Umriss, Text-Link).
- **G8 – Navigation:** 3–5 Tabs unten, aktiver Tab eindeutig (Farbe + Form, nicht nur Farbe).
- **G9 – Zustände** für jedes Bedienelement: normal, gedrückt, deaktiviert, lädt, Fehler. Gedrückt = sichtbare Rückmeldung < 100 ms (z. B. scale .97).

## Hierarchie
- **G10 – Ein Held pro Screen.** Ein Element ist klar das größte/kontrastreichste (die Zahl, das Bild). Faustregel: Held ≥ 3× so groß wie das nächstgrößere Element.
- **G11 – Squint-Test.** Augen zukneifen: Man sieht genau einen Fleck zuerst, dann 2–3 weitere. Sieht man fünf gleich starke Flecken, stimmt die Hierarchie nicht.
- **G12 – Hierarchie über Größe, Gewicht, Farbe, Position** – nicht nur über Größe. Nebensächliches wird leiser (Grau, kleiner), statt Wichtiges immer lauter.
- **G13 – Leere ist gewollt oder ein Fehler.** Weißraum um den Helden = gewollt. Ein halber leerer Screen unter einer Liste = Fehler (Inhalt verteilen, Leerzustand gestalten, Screen kürzen).
- **G14 – Karussells zeigen an, dass sie weitergehen** (angeschnittene Karte, Punkte), sonst sieht niemand die dritte Karte.
