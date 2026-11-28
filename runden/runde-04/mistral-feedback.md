# Mistral-Feedback – Runde 04 (Art-Director-Kritik)

- **Stand:** `main` @ `7823cf5` („Repo-Aufbau für Review-Runden, Runde 04“)
- **Scope:** `aktuell/screens/00_intro.png` … `09_profil.png` im Vergleich zu `Vorlagen/APP_UI_1`–`APP_UI_4`, geprüft gegen `README.md`, `Marken-Styleguide.md` und den Code in `aktuell/app/index.html`
- **Bilder:** alle 14 vollständig geöffnet und lesbar – keines ausgefallen

## 1. Noten (1–10)

| Screen | Note | | Vorlage | Note |
|---|---|---|---|---|
| **Toco gesamt** | **6,5** | | APP_UI_1 | 8,5 |
| 00_intro | 6 | | APP_UI_2 | 8 |
| 01_start_oben | 6 | | APP_UI_3 | 8,5 |
| 02_start_mitte | 7 | | APP_UI_4 | 8 |
| 03_start_unten | 7 | | | |
| 04_verbinden | 8 | | | |
| 05_countdown | 8 | | | |
| 06_live | 7,5 | | | |
| 07_ergebnis | 7 | | | |
| 08_rangliste | 7 | | | |
| 09_profil | 7 | | | |

## 2. Eigenständig oder KI-Template?

**Ehrliche Antwort: ein sauber gebautes generisches Dark-Mode-Template, auf das Markenfarbe und Logo aufgeklebt wurden.** Die eigene Identität zeigt sich nur an drei Stellen; überall sonst sieht man das Standard-KI-Mobilfunk-App-Raster:

- **01, 02, 03, 08, 09** haben alle dasselbe Skelett: Top-Bar (Logo links, Pill rechts) → Scroll-Bereich mit einheitlichen Karten (Radius 20–24 px, Surface `#141518`, Lücken 20–28 px) → 4-Tab-Bar mit Strich-Icon + 11-px-Label. Genau diese Struktur haben auch APP_UI_2 und APP_UI_4 – das ist das Default-Raster, das jede KI zuerst baut.
- **Icons überall** (Haus, Play, Pokal, Person) sind das Standard-Stroke-Iconset – in jedem KI-Output identisch.
- **Schriften:** Archivo + Inter, die beiden meistgenutzten KI-Fonts. Der Styleguide fordert für Überschriften Houston Strike Slab / Anton / Archivo Black – tatsächlich ist die „Retro-Trikot"-Schrift nur im Logo-SVG versteckt; alle Überschriften sind neutrales gestauchtes Archivo. Deshalb fehlt der versprochene Poster-Look fast vollständig.
- **01_start_oben:** Der „TOCO TOCO"-Riesenlettering existiert zwar (Styleguide will das), ist aber in `.wall` bei `left:-30px` und rechts per `overflow:hidden` mitten im Buchstaben abgeschnitten – sieht aus wie ein Rendering-Bug, nicht wie Poster-Typo.
- **06_live:** Das schräge ⚡-Laufband (`.tick`) ist ein KI-Laufband-Klischee.
- **Eigenständig sind:** die harte Vollflächen-Farbfolge im Countdown (05: Kobalt → Orange → Lime), die lime Live-Zahl (06, `#D0FF00`) und die Rauten-Figur (00, 01, 09) – plus Korn-Overlay (`.grain`) und konsequente Palette, die den Styleguide treffen. Das ist das Gesicht von Toco; alles andere ist austauschbar.

## 3. Konkrete Fehler (mit Screen-Namen)

- **01_start_oben:** Wandtext „TOCO TOCO" bei `font-size:150px; left:-30px` wird beidseitig mitten im Buchstaben beschnitten (sichtbar als „TOC…") – wirkt wie ein Cropping-Fehler. Die Rauten-Figur bei `.hero .fig{right:-70px}` ist zu gut einem Drittel abgeschnitten und liest sich nicht mehr als Person. Fünf konkurrierende Zahlen auf einem Screen: 84, 38, 1,10 m, 116, 51/52.
- **02_start_mitte:** Die dritte Modus-Karte (Combo-Jagd) liegt komplett außerhalb des Viewports – kein Peek, kein Punkt, kein Hinweis auf horizontales Wischen (`.card{width:58%}`). Auf der orangefarbenen Sprint-Karte liegt das Zickzack-Watermark bei `opacity:.5` in Ink auf Orange – matschig. Wochenbalken: Tage mit 0 Kontakten zeigen nur einen 6-px-Stummel ohne Zahl – die Reihe wirkt löchrig.
- **03_start_unten:** Unter der 4. Verlaufszeile bis zur Tab-Bar eine große schwarze Leere. In den Zeilen konkurriert das lime „Rekord" in der Caption mit der lime-Zahl rechts – doppelte Hervorhebung desselben Fakts.
- **04_verbinden:** Am saubersten umgesetzter Screen; keine echten Fehler. Sheet-Fläche `#141518` auf `#08090B` hebt sich kaum ab (Kontrast ~1,3:1).
- **05_countdown:** Als Standbild ~90 % leere Farbfläche ohne Kontext (welcher von 3 Schritten) – laut README gewollt, als Frame trotzdem dünn.
- **06_live:** Die Rauten-Figur hinter der Live-Zahl (`.counter .fig{opacity:.1}`, 96 % Höhe) liegt genau hinter der wichtigsten Zahl des Screens und raubt ihr Pop. Ticker `.tick{transform:rotate(-4deg); margin:4px -30px 32px}` – die Glyphen werden an den Screen-Kanten mitten im Zeichen abgeschnitten. Text „Letzter Kick: stark" – der Ball misst Kontakte/Stoßstärke, „Kick" ist Schuss-Sprache; inkonsistent zu „Kontakte" überall sonst.
- **07_ergebnis:** Chip „ABGEBROCHEN · NICHT GEWERTET" steht, aber darunter „Kontakte pro Minute 105" – bei einer abgebrochenen ~7-Sekunden-Runde eine sinnlose Zahl, und „Kontakte pro Minute" ist kein Ball-Messwert (README erlaubt nur Kontakte, Combo, Flughöhe, Stoßstärke). Zwischen Faktenliste und Flughöhen-Diagramm klafft eine tote Zone; das Diagramm (`.fly svg`) ist nur 96 px hoch.
- **08_rangliste:** Unter „Spiel mehr Runden, dann wird die Liste länger." bis zur Tab-Bar ~40 % schwarzer Leerraum. In den Listenzeilen steht das Datum („26.11.") fett als Titel – liest sich wie ein Platzhalter für einen Namen.
- **09_profil:** Rauten-Figur im Header bei `.phead .fig{opacity:.6}` ist ein grauer Geist auf Schwarz – unscharf statt kantig. Der Empfindlichkeits-Slider ist nativ (`accent-color:var(--orange)`) und sieht aus wie eine Einstellungs-App von der Stange, nicht wie Toco.
- **Global:** `--surface:#141518` auf `--bg:#08090B` – Karten grenzen sich kaum vom Hintergrund ab (die Vorlagen lösen das klar). `--mute:rgba(245,240,230,.58)` liefert für 13-px-Captions nur ~4,5:1 – WCAG-Grenzwert. Das Styleguide-Nachtblau `#0B1A4A` wird als Hintergrund nie benutzt; die Palette verliert dadurch Tiefe.

## 4. Was fehlt gegenüber den Vorlagen? (und wie auf Toco übertragbar, ohne zu kopieren)

- **Eine einzige Hero-Metrik pro Screen.** APP_UI_1 („YOU'RE ON FIRE!" + eine Zahl), APP_UI_2 („86 %"), APP_UI_4 („3/5 taken today") stellen genau eine Zahl riesig hin, alles andere ist sekundär. Toco hat auf 01 fünf konkurrierende Zahlen, auf 06 Zahl + Combo + zwei Kacheln + Ticker. → Übertragbar: pro Screen eine Zahl auf 120 px+, Rest ≤ 20 px.
- **Flächen-Kontrast und „schwimmende" Karten.** Bei APP_UI_2/4 lesen sich Karten klar vom Hintergrund; bei Toco verschmelzen Surface und Hintergrund. → Übertragbar: `--surface` auf `#1E2126` anheben.
- **Fotografische Schicht.** APP_UI_1 (Tennisbälle, Duotone), APP_UI_2 (Foto-Hero), APP_UI_4 (Kapsel) – der Styleguide verlangt explizit Schwarz-Weiß/Duotone-Fotos mit Halbton-Raster und dickem orangem Rand. Toco hat null Fotografie, nur abstrakte Punkte. → Übertragbar: auf 00/01 ein Duotone-Foto mit Halbton-Raster und 4-px-Orange-Rand hinter die Rauten-Figur legen (Styleguide-Bildsprache).
- **Status-Chips.** „Done", „2h left", „+9 PTS" – kleine farbige Zustands-Labels. Toco hat Chips nur auf 07. → Übertragbar: „Rekord" auf 03 als lime Chip statt lime Text in der Caption.
- **Eine sofort lesbare „Wo bin ich"-Karte.** APP_UI_3 hat die Platzkarte als Hero. Toco hat kein Äquivalent – die Flughöhen-Kurve auf 07 wäre das, ist aber nur 96 px klein. → Übertragbar: Kurve auf 07 vergrößern (z. B. 160 px hoch).

## 5. Top 5 Änderungen (sortiert nach Wirkung; direkt umsetzbar, nur Gestaltung/Texte)

1. **01_start_oben Hero reparieren** – `.wall{left:20px; top:48px; font-size:118px}` (dann passt „TOCO TOCO" komplett in die 740 px, kein Buchstaben-Clip mehr); `.hero .fig{right:8px; height:280px}` (Figur komplett im Bild, nicht abgeschnitten).
2. **Globaler Kontrast** – `:root{--surface:#1E2126; --surface2:#262930; --faint:rgba(245,240,230,.16); --mute:rgba(245,240,230,.68)}`. Betrifft alle Karten-Screens (02, 03, 04, 08, 09) auf einen Schlag.
3. **06_live fokussieren** – `.counter .fig{opacity:.04}` (die lime Zahl gewinnt); Label-Text in `index.html` von „Letzter Kick: " auf „Letzter Kontakt: " ändern; `.tick{transform:rotate(-2deg); padding:12px 20px}` (weniger Schiefe, keine abgeschnittenen Glyphen an den Kanten). Lime-Zahl bleibt `#D0FF00`.
4. **01/07 Hierarchie** – `.sub2 b{font-size:20px}` (statt 28 px, damit nur die 84 dominiert); `.facts b{font-size:17px}`; auf 07 den dritten Fakt von „Kontakte pro Minute" auf **„Ø Flughöhe"** ändern (Mittel der gespeicherten Flughöhen, z. B. „58 cm" – erlaubter Ballwert) und bei Abbruch (Chip `.ab`) diese Zeile auf `opacity:.4`, weil die Runde nicht gewertet wird.
5. **02_start_mitte Discoverability** – `.card{width:46%; min-width:170px}` (statt 58 %): die Combo-Jagd-Karte lugt als ~60-px-Sliver rechts raus = klarer Wisch-Hinweis, ohne neues Element.

## 6. Ein Satz

Das Stärkste an Toco ist der Countdown-Moment auf 05 – wenn der ganze Screen hart auf Kobalt, dann Orange, dann Lime kippt – zusammen mit der lime Live-Zahl auf 06: das ist echter Arcade-/Poster-Charakter, den keine der Vorlagen hat und der auf keinen Fall weichgespült werden darf.
