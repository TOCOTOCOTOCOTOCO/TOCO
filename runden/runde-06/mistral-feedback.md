# Mistral-Feedback – Runde 06 (Art-Director-Kritik)

- **Stand:** `main` @ `41818b5` („Runde 06: Mistral-Feedback aus Runde 05 umgesetzt …“). `aktuell/` ist byte-identisch mit `runden/runde-06/` (per `cmp` geprüft).
- **Scope:** `aktuell/screens/00_intro.png` … `09_profil.png` im Vergleich zu `Vorlagen/APP_UI_1`–`APP_UI_4`, geprüft gegen `README.md`, `Marken-Styleguide.md` und `aktuell/app/index.html` (nur als Hilfe).
- **Bilder:** alle 14 vollständig geöffnet und lesbar – **keines ausgefallen**. Zusätzlich per Pixelanalyse verifiziert (reiner Python-PNG-Decoder, da kein PIL): 06 (Ticker-Kanten r05 vs. r06), 01 (Wandtext-/Figur-Geometrie r05 vs. r06), 02 (Karten-Peek, Dots), 05 (Countdown-Punkte, Flächenfarbe), 08 (CTA-Button, Leerraum), 00 (Wortmarke oben, Tag unten), 06 („Letzter Kontakt“-Farben), 07 (gedimmte Zeile), 09 (Reset-Link-Farbe), plus Diff r05→r06 pro Screen (2,4 %–23,5 % Pixel geändert).

## 1. Noten (1–10)

| Screen | Note | Δ zu Runde 05 | | Vorlage | Note |
|---|---|---|---|---|---|
| **Toco gesamt** | **7,5** | 7 → 7,5 | | APP_UI_1 | 8,5 |
| 00_intro | 6 | 5,5 → 6 | | APP_UI_2 | 8 |
| 01_start_oben | 7,5 | 7,5 → 7,5 | | APP_UI_3 | 8,5 |
| 02_start_mitte | 7,5 | 7 → 7,5 | | APP_UI_4 | 8 |
| 03_start_unten | 8 | 7,5 → 8 | | | |
| 04_verbinden | 8 | 8 → 8 | | | |
| 05_countdown | 8,5 | 8 → 8,5 | | | |
| 06_live | 8,5 | 7,5 → 8,5 | | | |
| 07_ergebnis | 8,5 | 8 → 8,5 | | | |
| 08_rangliste | 8 | 6,5 → 8 | | | |
| 09_profil | 8 | 8 → 8 | | | |

## 2. Eigenständig oder KI-Template?

**Kein blanker KI-Nachbau mehr – die Markenschicht ist jetzt auf jedem Screen sichtbar, aber das Skelett darunter ist noch das generische Dark-Mode-Raster.** Der Sprung von Runde 05 kam fast allein durch eine Sache: **Anton überall** (Display-Schrift, Versalien, keine `font-stretch`-Fake-Fette mehr). Damit hat Toco endlich den Retro-Poster-Look, den der Styleguide verspricht.

KI-/Template-Erkennungsstellen (mit Screen):

- **01, 02, 03, 08, 09:** identisches Skelett – Top-Bar (Wortmarke links, Pill rechts) → Scroll-Bereich mit einheitlichen Karten (Radius 20–24 px, Surface `#1E2126`) → 4-Tab-Bar mit 24-px-Strich-Icons + 11-px-Labels + orangem Rauten-Indikator. Genau dieses Raster emittiert eine KI standardmäßig.
- **Tab-Icons (Haus/Play/Pokal/Person) auf 01/02/03/08/09:** weiterhin das Standard-Stroke-Iconset.
- **04_verbinden:** Standard-Bottom-Sheet mit Grabber und Scrim.
- **01/02/03/08/09:** Karten grenzen sich nur per Haarlinie vom Hintergrund ab (Surface `#1E2126` auf `#08090B` = **1,23:1**) – das „Karten lösen sich nicht vom Grund“-Muster.
- **Inter als Fließtext** ist KI-Default, hier aber Styleguide-konform – kein Fehler.

Eigenständig/markentypisch (gewachsen seit Runde 05): Script-Wortmarke mit orangem Versatzschatten (korrekt nach Styleguide), Rauten-Figur (00, 01, 09), Korn-Overlay (`.grain`), Wandtext „TOCO“ in **Anton 150 px** auf 01, harte Vollbild-Farbschläge im Countdown (05), lime Live-Zahl (06, `#D0FF00`), schräges orangem Ticker-Band mit ➔➍➔ (06), vollflächige Modus-Karten in Kobalt/Orange/Nachtblau (02), eigener Rauten-Slider-Griff (09), Konfetti bei Rekord (07). Das ist inzwischen die Mehrheit der sichtbaren Fläche.

**Fazit:** Marke im Werden. Die Typografie trägt die Identität; das Layout-Raster darunter nicht.

## 3. Konkrete Fehler (mit Screen-Namen)

- **00_intro:** Im Standbild ist weiterhin **kein Tag-Text** sichtbar – „Jeder Kontakt zählt.“ hat `opacity:0` bis `.done` (Pixel-Check: 0 Text-Pixel in y 1400–1688). Unten klafft weiterhin ~180 px schwarzer Leerraum; das Ball-Cluster hängt isoliert in der Mitte. Wortmarke oben ist jetzt sichtbar (Top 5 aus Runde 05 greift), aber als erster Eindruck ist der Screen trotzdem dünn.
- **01_start_oben:** Figur und Wandtext kollidieren weiterhin: Figur beginnt bei x≈500, „TOCO“ reicht bis x≈574 → **74 px Überlappung** (Runde 05: 236 px). Jetzt liegt das Wort vorne (z-index), dadurch lesbar, aber die Figur wird am letzten „O“ abgeschnitten – unsaubere Kante. Außerdem **fünf konkurrierende Zahlen**: 84 (132 px), 38, 1,10 m (je 24 px Anton), 116 im Zieltext, 51/52 in der „Heute dran“-Karte. Das Kobalt-„TOCO“ auf `#08090B` hat nur ~2,5:1 – als dekorativer Wandtext ok, als Wiedererkennung schwach.
- **02_start_mitte:** Dritte Karte (Combo-Jagd) lugt jetzt ~80 px rechts heraus und es gibt drei Dots (Pixel-Check: oranger Dot bei y≈998, in Runde 05 nicht vorhanden) – beides besser. Aber die Karte wird am rechten Screen-Rand **hart abgeschnitten** (kein Fade), der Peek wirkt dadurch zufällig statt gewollt. Wochenbalken: leere Tage zeigen jetzt „–“ ✓.
- **03_start_unten:** Kein echter Fehler mehr; Verlauf füllt den Screen bis zur Tab-Bar (letzte Inhaltszeile y≈1597).
- **04_verbinden:** Sheet `#1E2126` hebt sich vom Scrim (rgba(0,0,0,.6) über `#08090B`) nur ~1,3:1 ab – die Kante lebt praktisch nur von der Rundung oben. Keine obere Haarlinie.
- **05_countdown:** Weiterhin ~80 % leere Orange-Fläche (`#FF5B1F`, Pixel: Ecke (255,93,32)); Fortschrittspunkte sind neu (8 px, Pixel-Check: zusätzliches Ink-Cluster y 1222–1237 nur in r06), aber **keine Wortmarke** auf diesem Screen (0 Papier-Pixel in den oberen 200 px) – als Standbild mitten in der Animation ist das ein nackter Farbschlag mit Zahl.
- **06_live:** Ticker-Kanten sind jetzt **weich** (Pixel-Check r06: x=2–8 ≈ (13,14,15) → Verlauf; r05: x=2 (171,66,27), x=8 (252,93,32) → hart geclippt) ✓. „Letzter Kontakt:“ Label in Mute, Wert „stark“ in Papier `#F5F0E6` ✓. Restfehler: Die Pair-Zeile (Combo / höchster Flug, je 46 px Anton) konkurriert mit der Live-Zahl (230 px Lime) darüber – zwei gleichwertige Zahlenebenen. Das schräge Band (`rotate(-1.5deg)`) ist Geschmackssache, aber ein KI-Laufband-Klischee bleibt es.
- **07_ergebnis:** Sauber: Chip „ABGEBROCHEN · NICHT GEWERTET“ in Orange, „Ø Flughöhe 60 cm“ korrekt auf 40 % gedimmt (Pixel y≈1290–1320 ≈ (73,73,72)), Kurve mit orangenem Pin „1,23 m“. Kein echter Fehler.
- **08_rangliste:** Leerraum-Problem gelöst (CTA „FREESTYLE STARTEN“ in Orange, Pixel: Orange-Zeilen y 1176–1295, in r05 keine). Rest: zwischen CTA und Tab-Bar bleiben noch ~15–20 % Schwarz – akzeptabel. „Dein bester Lauf“-Karte: 84 in Lime auf Kobalt (6,8:1) ✓.
- **09_profil:** „Alle Rekorde löschen“ ist weiterhin ein unterstrichener Link in **rgba(245,240,230,.5)** (Pixel y≈1436–1454 ≈ (129,126,123)) – eine destruktive Aktion, die aussieht wie deaktivierter Text. Der zweistufige Confirm existiert im Code („Wirklich löschen? Nochmal tippen“), das mindert das Risiko, aber die Optik täuscht trotzdem.
- **Global:** Surface-Kontrast 1,23:1 (s. o.); Nachtblau `#0B1A4A` kommt als Fläche nur auf der Combo-Karte vor, nie als Hintergrund (README-Pflicht „Hintergrund bleibt schwarz“ respektiert).

## 4. Was fehlt gegenüber den Vorlagen?

- **APP_UI_1** (Padel-Score): eine einzige Hero-Zahl (86 im Ring) + emotionale Headline „YOU'RE ON FIRE!“ + Status-Chips im Journal („+3 PTS“, „WINNER – SILVER“). → Übertragbar: **eine Hero-Zahl pro Screen** (01/06/07 haben sie, 02/03/08/09 sind reine Kartenlisten) und Headlines im Styleguide-Ton statt Funktionstext (z. B. auf 08 „Noch 74 bis zum Rekord“ als Überschrift – bei Toco steht das nur im Ticker auf 06).
- **APP_UI_2** (Fitness): Foto-Hero oben (Graustufen), eine Hero-Metrik „86 %“, **helle Akzentkarten, die sich klar vom dunklen Grund lösen**. → Übertragbar: die **fotografische Schicht** fehlt Toco komplett (Styleguide verlangt Duotone/Schwarz-Weiß mit Halbton-Raster – weiter blockiert auf ein Foto vom Gründer) und der echte **Flächenkontrast der Karten** (Toco 1,23:1 vs. Vorlagen klar lesbar).
- **APP_UI_3** (GOLFX): ~70 % der Fläche ist eine immersive Hero-Karte, darunter eine kompakte Info-Karte. → Übertragbar: **ein screenfüllendes Visual statt Kartenliste** – auf 07 die Flughöhen-Kurve größer ziehen, auf 06 den Ring als Vollbild-Visual.
- **APP_UI_4** (Supplement-Tracker): riesiger persönlicher Name „Michael C.“, Fortschritt „3/5 taken today“ + Balken „60 %“, Status-Wörter (Done / 2 left / Pending). → Übertragbar: Fortschrittsbalken mit Klartext (Toco hat das auf 01 mit „Noch 116 Kontakte bis zum Tagesziel.“ – vorbildlich, ausbauen) und Status-Chips statt nackter Zahlen.
- **Gemeinsam machen APP_UI_1–4 besser:** (a) genau ein Hero-Element pro Screen, (b) eine Bildschicht, die den Screen füllt, (c) Karten mit echtem Kontrast zum Grund, (d) Mikro-Kopien mit Emotion. Ohne zu kopieren: Toco braucht dafür seine eigene Display-Schrift (hat es jetzt: Anton) und die Duotone-Fotos – beides Styleguide, nicht Vorlage.

## 5. Top 5 Änderungen (sortiert nach Wirkung; direkt umsetzbar, nur Gestaltung/Texte)

1. **Global: Karten-Kontrast erhöhen, ohne den schwarzen Grund anzufassen.** In `aktuell/app/index.html` in `:root` `--surface:#1E2126` → **`--surface:#262A31`** und `--surface2:#262930` → **`#31363F`**; dazu auf `.card,.week,.set,.hint,.empty,.src,.msg` ergänzen: `border:1px solid rgba(245,240,230,.08)`. Betrifft 01/02/03/04/08/09 auf einen Schlag. Hintergrund bleibt `#08090B` (README-Pflicht erfüllt) – der Grund für „nicht weiter erhöhen“ aus Runde 05 greift hier nicht, denn Surface ≠ Hintergrund.
2. **00_intro als Standbild lesbar machen.** `.tag` dauerhaft sichtbar: `#intro .tag{opacity:.9}` (statt erst nach `.done`), `font:600 18px/1 var(--body)`, `color:var(--paper)`. Figur größer und zentrierter: `#introCanvas{top:10%;height:70%}` – damit ist der tote Streifen unten (bisher ~180 px) weg. Texte bleiben „Jeder Kontakt zählt.“.
3. **01_start_oben: Kollision und Zahlen-Konkurrenz beseitigen.** `.wall{font-size:132px}` (TOCO endet dann bei ≈ x490, Figur beginnt x500 – keine Überlappung mehr; Pixel-Geometrie geprüft). `.sub2 b{font-size:18px;color:var(--mute)}` – die 84 bleibt der einzige große Wert, Combo-Rekord und Flug stehen als kleine Fakten darunter. Zieltext und „Heute dran“-Karte bleiben.
4. **05_countdown: Wortmarke auf den Farbschlag.** Im `#count`-HTML oben ergänzen: `<svg class="wm" viewBox="-4 -179 460 230" style="position:absolute;top:calc(env(safe-area-inset-top,0px) + 20px);left:50%;translate:-50% 0;width:110px;color:inherit"><use href="#wmg" class="sh" style="fill:rgba(0,0,0,.35)" transform="translate(10 10)"/><use href="#wmg" class="fg" style="fill:currentColor"/></svg>` – erscheint in Ink auf Orange/Lime, in Papier auf Kobalt. Countdown-Punkte bleiben.
5. **09_profil: Reset-Button ehrlich gestalten.** Vorhandene, ungenutzte Klasse nutzen: `<button class="danger press rv" id="resetBtn" …>Alle Rekorde löschen</button>` statt `class="link"` mit 50-%-Grau – also Orange `#FF5B1F`, `border:1px solid rgba(255,91,31,.5)`, Radius 16 px, min-height 52 px. Der zweistufige Confirm („Wirklich löschen? Nochmal tippen“) bleibt.

## 6. Ein Satz

Das Stärkste an Toco ist der harte Vollbild-Farbwechsel im Countdown (05: Kobalt `#1B3FCF` → Orange `#FF5B1F` → Lime `#D0FF00` → Papier `#F5F0E6`) zusammen mit der lime Live-Zahl auf 06 in Anton – das ist der einzige echte Arcade-/Poster-Moment, den keine der vier Vorlagen hat, und der darf auf keinen Fall weichgespült oder verkleinert werden.

## 7. Runde 05 – `runden/runde-05/umgesetzt.md` im Nachhinein

**Sichtbar gelöst (verifiziert an den Screens bzw. per Pixel-Diff r05 → r06):**

- **Top 1 (Anton global):** ✔ im Code (`family=Anton`, `--disp:"Anton",…`, `font-stretch:normal!important`, Größen angepasst) und auf allen 10 Screens sichtbar – Pixeldiff r05→r06: 2,4 %–23,5 % pro Screen, Überschriften jetzt kondensiert in Versalien. Das ist der größte sichtbare Sprung der Runde.
- **Fehler 01 (Figur kollidiert mit TOCO auf 01):** ✔ weitgehend – Überlappung von 236 px (r05) auf 74 px (r06) geschrumpft, Wandtext liegt jetzt vorne (z-index 1) und ist voll lesbar. Rest: 74 px „Kuss“ am letzten O (siehe Fehler-Liste).
- **Top 2 (Leerraum 08):** ✔ CTA „FREESTYLE STARTEN“ als orangener Button in der Hint-Karte (Orange-Zeilen y 1176–1295 in r06, in r05 keine); größte tote Fläche ist weg.
- **Top 3 (Ticker 06):** ✔ Kanten weich per Maske (Pixel: r06 x=2–8 ≈ Schwarz-Verlauf vs. r05 hart (171,66,27)/(252,93,32) an der Kante), `rotate(-1.5deg)` im Code, „Letzter Kontakt:“ 16 px mit Wert in Papier (Pixel: Wert (245,240,230), Label (170,168,161)).
- **Top 4 (Wisch-Hinweis 02):** ✔ drei Dots unter den Karten (oranger Dot bei y≈998 nur in r06), Karten auf 42 % (Peek ~80 px), leere Wochentage zeigen „–“ (auf dem Screen lesbar).
- **Top 5 (00/05 als Standbild):** ✔ 00: Wortmarke oben sichtbar (Papier-Pixel oben 220 px: 8 402 → 15 383). ✔ 05: drei Fortschrittspunkte (zusätzliches Cluster y 1222–1237 nur in r06). **Teilweise:** Der Tag „Jeder Kontakt zählt.“ ist im Standbild von 00 weiterhin unsichtbar (opacity 0 bis `.done`).

**Schlechter geworden:**

- **01:** Die Figur berührt trotz Verkleinerung weiterhin das „O“ (74 px) – die Kollision ist milder, aber nicht weg.
- **02:** Pixeldiff 19,4 % – durch Anton wirken die Karten dichter; der harte rechte Kartenrand ohne Fade ist jetzt deutlicher sichtbar, weil der Peek größer ist.
- **Nichts Grundlegendes** ist schlechter geworden; 06/07/08 sind klar besser.

**Sind die Gründe für das Nicht-Umgesetzte stichhaltig?**

- **„Alle Rekorde löschen bewusst leise“ (09):** halb stichhaltig – der Code hat einen zweistufigen Confirm, deshalb ist die leise Optik vertretbar; **aber** eine destruktive Aktion, die wie deaktivierter Text aussieht, ist trotzdem irreführend. Es existiert bereits die ungenutzte `.danger`-Klasse – Top 5 #5 oben.
- **„Kartenkontrast nicht weiter erhöhen, schwarzer Grund“:** **nicht stichhaltig in dieser Form** – die README-Pflicht betrifft den Hintergrund (`#08090B`), nicht die Karten-Surface. `#262A31` + Haarlinie bleibt schwarzer Grund und hebt die Karten trotzdem ab (Top 5 #1).
- **„Fünf konkurrierende Zahlen auf 01 bleiben, weil Tagesziel/Karte den Einstieg liefern“:** keine harte Vorgabe, eine Design-Entscheidung – und sie kostet weiterhin Hierarchie. Die Daten können bleiben, die **Größe** nicht (Top 5 #3). Nicht stichhaltig als „geht nicht“, nur als „wollen wir so“.
- **Duotone-Foto:** stichhaltig – braucht ein echtes Foto vom Gründer; bis dahin bleibt die Styleguide-Bildsprache die größte offene Markenlücke.
