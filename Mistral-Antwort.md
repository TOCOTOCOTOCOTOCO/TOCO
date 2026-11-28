# Mistral-Antwort – Runde 04 (Art-Director-Kritik)

Ehrliche, unabhängige Kritik der 10 Toco-Screens gegen die 4 Vorlagen und den Marken-Styleguide. Alle Angaben beziehen sich auf die Dateien in `Toco-Screens/` und `Vorlagen/`.

## 1. Noten (1–10)

**Toco gesamt: 5/10** — erkennbare Idee, aber keine durchgängige Marke, inkonsistente Farben und mehrere „KI-Artefakte".

| Screen | Note | Begründung |
|---|---|---|
| 00_intro | 2 | Nur eine Pixelkarte (weiß/schwarz) mit orangem Pixel-Cluster unten links. Kein Logo, kein Text, kein CTA. Sieht aus wie ein stehengebliebenes Animations-Frame ohne Inhalt. |
| 01_start_oben | 4 | Zu dichter Text-Stapel oben (6 Zeilen gleichrangig), „TOC" in Riesenbuchstaben wirkt wie Platzhalter, Blau ist nicht die Markenfarbe. |
| 02_start_mitte | 6 | Modi-Karten und Wochenbalken sind sauber; lesbarer als 01. |
| 03_start_unten | 5 | Rekord-Boxen funktionieren, aber der Header ist überfüllt („Ball verbinden" klebt neben der orangen 51-Box). |
| 04_verbinden | 6 | Bottom-Sheet „Womit spielst du?" ist klar und gut gegliedert (Toco-Ball / Handy als Ball / Demo). Oberer Bereich erbt die Header-Probleme von 03. |
| 05_countdown | 4 | Vollorange Fläche mit einer „2" — mutig, aber leer. Verstößt gegen die 60/30/10-Regel und zeigt weder Logo noch Kontext. |
| 06_live | 6 | Stärkster Screen: eine riesige Zahl im orangen Ring ist sofort lesbar. Aber das Banner unten ist kaputt (siehe Fehler). |
| 07_ergebnis | 5 | Klar aufgebaut, aber Grammatikfehler, doppelte Metrik und ein verwirrender Status. |
| 08_rangliste | 7 | Sauberster Screen: Tabs, „Dein bester Lauf", klare Liste. Abzug: Liste enthält nur eigene Läufe, keine Gegner — „Rangliste" verspricht mehr. |
| 09_profil | 5 | Slider mit Hilfetext ist gut; grauer Pixel-Klumpen oben rechts (Avatar-Platzhalter) sieht nach Fehler aus. |

| Vorlage | Note |
|---|---|
| APP_UI_1 | 8 |
| APP_UI_2 | 8 |
| APP_UI_3 | 8 |
| APP_UI_4 | 7 |

## 2. Eigenständig oder KI-Template?

**Eher KI-Template.** Konkrete Stellen:

- **Alle Screens:** Generisches „Dark-Mode-Fitness-Dashboard"-Muster — große Zahl in der Mitte, zwei gleich große Stat-Kacheln darunter, 4-Icon-Bottom-Nav (Haus/Play/Pokal/Person). Das ist das Standard-Repertoire generierter Sport-App-UI.
- **00_intro:** Pixelkarte ohne jeglichen Text oder Logo — klassischer Platzhalter-Stand.
- **01_start_oben:** Die riesigen „TOC“-Buchstaben in Blau — niemand gestaltet so ein Hero-Element; das schreit „Platzhalter für Logo".
- **06_live:** Banner unten doppelt und abgeschnitten („72 BIS ZUM REKORD" + „NOCH 72 BIS ZUM") — typisches Generierungs-Artefakt bei Laufband-/Marquee-Text.
- **07_ergebnis:** „Höchstes Flug" (Grammatikfehler) neben „Flughöhe pro Kontakt" im selben Screen — inkonsistente Label-Qualität.
- **Kein einziges Styleguide-Element** in den Screens: weder Script-Wortmarke, noch Halbton-Freestyler, noch Zickzack-Blitze (außer einem einzelnen Blitz auf 06), kein Korn, keine Poster-Typo. Die Marke existiert nur im Markdown, nicht in der App.

## 3. Konkrete Fehler (mit Screen-Name)

- **06_live:** Banner-Text überlappt/abgeschnitten — „72 BIS ZUM REKORD" und „NOCH 72 BIS ZUM" stehen kollidierend im schrägen Balken. Doppelte Information.
- **07_ergebnis:** „Höchstes Flug“ → muss „Höchster Flug“ heißen. „67 cm" erscheint zweimal (Chart + Kachel „Höchstes Flug 67 cm“). Status „ABGEBROCHEN · NICHT GEWERTET“ bei einer normalen 12-Kontakte-Runde verwirrt.
- **01_start_oben:** Sechs gleichrangige Textzeilen oben (TOC / 84 / Kontakte · Freestyle-Rekord / 38 Combo-Rekord / 1,10 m höchster Flug / Noch 116 Kontakte…) — keine Hierarchie.
- **03_start_unten & 04_verbinden:** „Ball verbinden“ steht gequetscht direkt neben der orangen „51 Rekord“-Box oben — schlechte Ausrichtung, Kollision zweier Funktionen im Header.
- **00_intro:** Komplette leere Fläche ohne Text/Logo/CTA.
- **05_countdown:** Ganze Fläche Signal-Orange, nur „2“ + „Freestyle“ — 90 % leere Fläche, kein Logo.
- **09_profil:** Grauer, verpixelter Klumpen oben rechts (Avatar) sieht wie ein Ladefehler aus.
- **Farben (alle Screens):** Blau ist ein helles #0066FF-artiges Blau statt Kobalt **#1B3FCF**; Hintergrund ist reines Schwarz statt Nachtblau **#0B1A4A**; Orange schwankt zwischen #FF6600-artig und Signal-Orange **#FF5B1F**.
- **Datenkonsistenz (Testdaten, aber sichtbar):** 08_rangliste nennt bester Lauf „Combo 22 · 90 cm“, 01_start_oben nennt „38 Combo-Rekord · 1,10 m höchster Flug“ — widersprüchlich.

## 4. Was fehlt gegenüber den Vorlagen?

- **Ein dominanter Fokuspunkt.** APP_UI_1 hat eine ovale Hero-Metrik (86) mit Seitenwerten — sofort klar, worum es geht. Toco verteilt die Aufmerksamkeit auf 5–6 gleich große Elemente (01).
- **Microcopy mit Stimme.** APP_UI_1 („YOU'RE ON FIRE!“) spricht den Nutzer an. Toco-Texte sind funktional („306 Kontakte“), nur 06 („Letzter Kick: stark“, „Noch 72 bis zum Rekord“) hat Ansätze davon.
- **Kontrollierte Farbpalette mit Akzent.** APP_UI_2/4 arbeiten mit wenigen Farben und lassen eine Akzentfarbe arbeiten. Toco wirft Blau + Orange + Lime + Grau auf schwarz ohne die 60/30/10-Regel.
- **Typografische Hierarchie.** Vorlagen: eine sehr große Zahl, sekundäre Zahlen halb so groß, Fließtext klein. Toco: viele Elemente in ähnlichen Größen.
- **Oberflächen mit Substanz.** APP_UI_3 (Karte mit Distanzen), APP_UI_4 (Foto-Hintergrund, Fortschrittsbalken) — Toco-Screens sind flache dunkelgraue Kacheln auf Schwarz.
- **Übertragbar ohne zu kopieren:** eine Hero-Metrik pro Screen, eine Akzentfarbe pro Zustand (Lime nur für Rekord-Momente), Microcopy im Bolzplatz-Ton des Styleguides, großzügige Abstände (24 px Raster).

## 5. Top 5 Änderungen (sortiert nach Wirkung, direkt umsetzbar)

1. **06_live Banner reparieren.** Schrägen Balken entfernen. Eine Zeile, zentriert: **„NOCH 72 BIS ZUM REKORD“**, Neon-Lime **#D0FF00**, Inter Bold 16 px, auf Nachtblau **#0B1A4A**, mit Blitz-Icon links daneben. Die Dublette „72 BIS ZUM REKORD“ streichen.
2. **Farben global an den Styleguide angleichen.** Blau #0066FF → **#1B3FCF** (01 „TOC“, Rekord-Boxen in 01/03/04, „Heute dran“-Chip in 01/02). Hintergrund #000000 → **#0B1A4A**. Orange vereinheitlichen auf **#FF5B1F**. Betrifft alle 10 Screens.
3. **01_start_oben Hierarchie neu bauen.** „TOC“-Riesenbuchstaben streichen. Hero-Metrik: **„84“** in Inter Bold 64 px, darunter **„Kontakte · Freestyle-Rekord“** 14 px. Darunter zwei Kacheln nebeneinander: **„38“ / „Combo-Rekord“** und **„1,10 m“ / „Höchster Flug“**, je Zahl 28 px. „Noch 116 Kontakte bis zum Tagesziel.“ als Lime-Text 14 px. Block-Abstände 24 px.
4. **07_ergebnis aufräumen.** „Höchstes Flug“ → **„Höchster Flug“**. Die zweite „67 cm“-Kachel streichen (Chart behalten). Status-Zeile: wenn nicht wirklich abgebrochen **„FREESTYLE · 60 SEKUNDEN“** in Weiß statt Orange. „NOCHMAL“-Button: Orange **#FF5B1F** mit Text in Tinte **#111111** (Kontrast!, Papier auf Orange wäre 2,7 und failt WCAG). „Fertig“ als sekundärer Ghost-Button darunter.
5. **Logo auf alle Screens bringen.** Der Text „Toco“ oben links (01–04, 07) durch die Script-Wortmarke aus dem Styleguide ersetzen (SVG, min. 24 px hoch, Orange-Versatzschatten 4 % nach rechts unten). Auf **00_intro** das Logo zentriert über die Pixelkarte setzen plus CTA-Button **„LOS GEHT'S“** (Lime #D0FF00, Text #111111). Auf **09_profil** den grauen Pixel-Klumpen durch die Bildmarke (Halbton-Freestyler) oder Initialen ersetzen.

## 6. Ein Satz: Was auf keinen Fall verloren gehen darf

Der Live-Screen (06) mit der einen riesigen Kontakt-Zahl im orangen Ring und der „Noch X bis zum Rekord“-Motivation ist der stärkste Moment der App — dieses arcade-artige „eine Zahl zählt“-Gefühl ist das, was Toco von jeder Fitness-App unterscheidet, und das muss das Zentrum jedes Screens bleiben.
