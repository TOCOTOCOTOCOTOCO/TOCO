# Mistral-Feedback – Runde 05 (Art-Director-Kritik)

- **Stand:** `main` @ `dac34cd` („Runde 05: Mistral-Feedback aus Runde 04 umgesetzt …“)
- **Scope:** `aktuell/screens/00_intro.png` … `09_profil.png` im Vergleich zu `Vorlagen/APP_UI_1`–`APP_UI_4`, geprüft gegen `README.md`, `Marken-Styleguide.md` und `aktuell/app/index.html` (nur als Hilfe)
- **Bilder:** alle 14 vollständig geöffnet und lesbar – **keines ausgefallen**. Zusätzlich per Pixelanalyse verifiziert: 01 (Wandtext-/Figur-Geometrie), 02 (dritte Karte), 06 (Ticker-Kanten), 03/08 (Leerraum), 05 (Flächenfarbe #FF5D20 ≈ Orange), 00 (sichtbare Inhalte), Diff Runde-04 vs. aktuell pro Screen

## 1. Noten (1–10)

| Screen | Note | | Vorlage | Note |
|---|---|---|---|---|
| **Toco gesamt** | **7** (Runde 04: 6,5) | | APP_UI_1 | 8,5 |
| 00_intro | 5,5 | | APP_UI_2 | 8 |
| 01_start_oben | 7,5 | | APP_UI_3 | 8,5 |
| 02_start_mitte | 7 | | APP_UI_4 | 8 |
| 03_start_unten | 7,5 | | | |
| 04_verbinden | 8 | | | |
| 05_countdown | 8 | | | |
| 06_live | 7,5 | | | |
| 07_ergebnis | 8 | | | |
| 08_rangliste | 6,5 | | | |
| 09_profil | 8 | | | |

## 2. Eigenständig oder KI-Template?

**Weiterhin ein sauber gebautes generisches Dark-Mode-Template, auf das Marken-Elemente aufgeklebt sind – aber die eigene Schicht ist gewachsen.** Der KI-Template-Anteil ist an diesen Stellen sichtbar:

- **01, 02, 03, 08, 09:** identisches Skelett – Top-Bar (Wortmarke links, Pill rechts) → Scroll-Bereich mit einheitlichen Karten (Radius 20–24 px, Surface `#1E2126`) → 4-Tab-Bar mit Strich-Icons + 11-px-Labels + orangenem Rauten-Indikator. Genau dieses Raster bauen KIs standardmäßig.
- **Tab-Icons (Haus/Play/Pokal/Person) auf 01/02/03/08/09:** das Standard-Stroke-Iconset, in jedem KI-Output identisch.
- **Schriften:** Archivo (variable Weite) + Inter – die beiden meistgenutzten KI-Fonts. Alle Display-Elemente sind Archivo 900 mit `font-stretch`, **nicht** Anton / Archivo Black / Houston Strike Slab wie der Styleguide fordert. Deshalb fehlt der versprochene Retro-Poster-Look auf jedem Screen außer im Logo-SVG.
- **06_live:** das schräge Laufband (`.tick`) bleibt ein KI-Laufband-Klischee, auch in Orange.
- **04_verbinden:** Standard-Bottom-Sheet mit Grabber und Scrim.
- **08/09:** Standard-Listenzeilen mit Haarlinie oben (`.item`, `.facts div`).

**Eigenständig / markentypisch sind inzwischen:** die Script-Wortmarke mit orangem Versatzschatten (korrekt nach Styleguide), konsequente Palette (Kobalt/Orange/Lime auf Schwarz), Korn-Overlay (`.grain`), die Rauten-Figur (00, 01, 09), der Wandtext „TOCO“ auf 01 (jetzt ungeclippt), die harte Vollflächen-Folge im Countdown (05), die lime Live-Zahl (06, `#D0FF00`), die vollflächigen Modus-Karten in Kobalt/Orange/Nachtblau (02), der ❋❍❋-Zickzack-Trenner im Ticker (06) und der eigene Rauten-Slider (09). Das ist inzwischen mehr als drei Stellen – aber der entscheidende Markenhebel, die Display-Schrift, fehlt noch überall.

## 3. Konkrete Fehler (mit Screen-Namen)

- **00_intro:** Im captured Frame ist **kein einziges Textelement** sichtbar – keine Wortmarke, kein Tag („Jeder Kontakt zählt.“ erscheint erst nach der Animation, CSS `opacity:0` bis `.done`), kein CTA. Unten klafft ~180 px (1x) schwarzer Leerraum; das orange Ball-Cluster hängt isoliert unten links. Als Standbild mitten in der Animation laut README gewollt, als erster Eindruck trotzdem dünn.
- **01_start_oben:** Weiterhin fünf konkurrierende Zahlen (84, 38, 1,10 m, 116 im Zieltext, 51/52 in der „Heute dran“-Karte). Neu: Die Figur überlagert den Wandtext jetzt **stärker** als in Runde 04 (in Runde 04: Figur startete bei x≈315 und war rechts abgeschnitten; jetzt x≈398–750, Wandtext bis x≈703 – Pixel-Check im Überlappungsbereich: ~19.800 Papier-Pixel auf ~17.800 Kobalt-Pixel). Das Kobalt-„TOCO“ (Kontrast zum Hintergrund nur 2,5:1) liest sich unter den weißen Rauten stellenweise schlecht – Poster-Effekt, der als Kollision wirkt.
- **02_start_mitte:** Die dritte Modus-Karte (Combo-Jagd, Nachtblau) lugt nur ~20 px (1x) rechts heraus (Pixel: x 728–768 von 780) – ohne Dots oder Scrollbar kein klarer Wisch-Hinweis. Wochenbalken: Tage mit 0 Kontakten zeigen nur einen 6-px-Stummel und eine leere Zahl (`<u>` bleibt leer).
- **03_start_unten:** Deutlich besser – nur noch ~57 px (1x) Leerraum unter der letzten Verlaufszeile (Runde 04: deutlich mehr). Rekord-Chip lime + Zahl rechts in Papier: doppelte Lime-Hervorhebung ist weg.
- **04_verbinden:** Am saubersten. Sheet `#1E2126` hebt sich vom Scrim nur **1,3:1** ab – die Kante lebt praktisch nur von der Rundung.
- **05_countdown:** ~85 % leere Farbfläche (Orange #FF5D20, Zahl „2“ in Ink, Label „Freestyle“) ohne Hinweis, welcher Countdown-Schritt (3/2/1) gerade läuft.
- **06_live:** Ticker-Glyphen sind an **beiden Screen-Kanten hart abgeschnitten** (Pixel-Check: Ink bei x<30 und x>750) – sichtbar „…NOCH 73 BIS Z“ mitten im Wort. „Letzter Kontakt: stark“ ist klein und grau unter dem, was die wichtigste Info des unteren Drittels sein sollte.
- **07_ergebnis:** Sauber: Chip „ABGEBROCHEN · NICHT GEWERTET“, „Ø Flughöhe 41 cm“ korrekt gedimmt, Kurve auf 150 px mit orangen Pin „75 cm“. Kein echter Fehler mehr.
- **08_rangliste:** Unter dem Hint „Spiel mehr Runden, dann wird die Liste länger.“ klaffen **~235 px (1x) ≈ 28 % des Screens** schwarzer Leerraum bis zur Tab-Bar (Pixel-Check: letzter Inhalt bei y=1057 von 1688, Tab-Bar ab ~1530). Größte tote Fläche der App.
- **09_profil:** Figur im Header jetzt hell und kantig (92 %), Slider mit orangen Rauten-Griff und gestrichelter Spur – gut. Aber „Alle Rekorde löschen“ ist eine destruktive Aktion, styled als dezenter unterstrichener Link in 50 % Grau – zu leise für Datenverlust.
- **Global:** Surface `#1E2126` auf `#08090B` = nur **1,23:1** (Runde 04: 1,09:1) – Karten grenzen sich weiterhin fast nicht vom Hintergrund ab, nur per Haarlinie. Nachtblau `#0B1A4A` kommt als Fläche nur auf der Combo-Karte vor, nie als Hintergrund.

## 4. Was fehlt gegenüber den Vorlagen?

- **APP_UI_1** (Score-App): eine einzige riesige Score-Karte + emotionale Headline „YOU'RE ON FIRE!“ + Status-Chips im Journal („+3 PTS“, „WINNER – SILVER“). → Übertragbar auf Toco: **eine Hero-Zahl pro Screen** (01/06/07 haben sie, 02/03/08/09 sind reine Kartenlisten) und Headlines im Styleguide-Ton („Noch 73 bis zum Rekord“ als Überschrift statt als Ticker unten auf 06).
- **APP_UI_2** (Fitness): Foto-Hero oben, eine Hero-Metrik „86 %“, helle Akzentkarten, die sich klar vom Grund lösen. → Übertragbar: **Fotografische Schicht** – der Styleguide verlangt explizit Duotone/Schwarz-Weiß mit Halbton-Raster; Toco hat null Fotografie, nur abstrakte Punkte (weiterhin blockiert auf ein Foto vom Gründer). Plus: Karten mit echtem Flächenkontrast (Toco 1,23:1 vs. Vorlagen klar lesbar).
- **APP_UI_3** (Golf): ~70 % der Fläche ist eine immersive Karte als Hero, darunter eine kompakte Info-Karte. → Übertragbar: **ein screenfüllendes Visual statt Kartenliste** – auf 07 die Flughöhen-Kurve weiter vergrößern, auf 06 den Ring als echtes Vollbild-Visual.
- **APP_UI_4** (Supplement-Tracker): riesiger persönlicher Name „Michael C.“, Fortschritt „3/5 taken today“ + Balken „60 %“, Stack mit Status-Wörtern (Done / 2 left / Pending). → Übertragbar: Fortschrittsbalken mit Klartext (Toco hat das auf 01 mit „Noch 116 Kontakte bis zum Tagesziel.“ – vorbildlich, ausbauen) und Status-Chips statt nackter Zahlen (Rekord-Chip auf 03 ist der Anfang).
- **Gemeinsam machen APP_UI_1–4 besser:** (a) genau ein Hero-Element pro Screen, (b) eine Bildschicht (Foto/Karte), die den Screen füllt, (c) Karten, die sich klar vom Hintergrund lösen, (d) Mikro-Kopien mit Emotion statt Funktionstext. Ohne zu kopieren: Toco braucht dafür seine eigene Display-Schrift und die Duotone-Fotos – beides ist Styleguide, nicht Vorlage.

## 5. Top 5 Änderungen (sortiert nach Wirkung; direkt umsetzbar, nur Gestaltung/Texte)

1. **Display-Font global wechseln (wirkt auf alle 10 Screens).** In `aktuell/app/index.html` den Fonts-Link ergänzen um `family=Anton` und in `:root` setzen: `--disp:"Anton","Archivo Black",sans-serif`. Dann überall `font-stretch` entfernen (Anton hat keine Weitenachse): `.h2,.hl,.recnum,.big,.sub2 b,.pair b,.combo b,.secs b,.first b,.item b,.hrow .n,.facts b,.card .rec,#liveNum,#cdNum{font-stretch:normal}`. Größen anpassen: `#liveNum{font-size:min(52vw,220px)}`, `#cdNum{font-size:min(74vw,290px)}`, `.recnum{font-size:128px}`, `.big{font-size:min(40vw,160px)}`. Anton ist im Styleguide explizit als freie Alternative erlaubt – das ist der fehlende Retro-Poster-Look.
2. **08_rangliste: Leerraum mit CTA-Karte füllen.** `.hint{background:var(--surface);border-radius:20px;padding:22px;color:var(--mute);font-size:15px}` und direkt darunter im `renderRanks()` einen Button einfügen: `<button class="cta press" data-go="free">Freestyle starten</button>` (Orange `#FF5B1F`, Text `#111111`, min-height 60 px, radius 18 px, 18px Anton). Hint-Text bleibt: „Spiel mehr Runden, dann wird die Liste länger.“
3. **06_live: Ticker-Kanten weich ausblenden statt hart abschneiden.** `.tick{transform:rotate(-1.5deg);-webkit-mask-image:linear-gradient(90deg,transparent,#000 28px,#000 calc(100% - 28px),transparent);mask-image:linear-gradient(90deg,transparent,#000 28px,#000 calc(100% - 28px),transparent)}`. Außerdem `.small{font-size:16px}` und darin das Label „Letzter Kontakt:“ in `var(--mute)`, der Wert „stark/mittel/leicht“ in `var(--paper)` (bisher beides 14 px Grau).
4. **02_start_mitte: Wisch-Hinweis verstärken.** `.card{width:42%}` (Peek der dritten Karte ~40 px statt ~20 px) plus unter `.cards` drei Punkte: `.dots{display:flex;gap:6px;justify-content:center;margin-top:10px}.dots i{width:6px;height:6px;border-radius:50%;background:var(--faint)}.dots i.on{background:var(--orange)}` (erster Punkt aktiv). Wochenbalken: in `renderHome()` statt `w[i]||''` → `w[i]||'–'` in das `<u>`, Farbe bleibt `var(--mute)`.
5. **00_intro und 05_countdown als Standbilder lesbar machen.** Intro: Wortmarke statisch oben sichtbar statt erst nach Animation: `#intro .wm{position:absolute;top:calc(env(safe-area-inset-top,0px) + 20px);left:50%;translate:-50% 0;width:150px;opacity:1;transform:none}` (den `.done`-Fade für den Tag „Jeder Kontakt zählt.“ im unteren Bereich behalten). Countdown: unter `#cdLbl` drei Fortschrittspunkte ergänzen – HTML `<div class="cdDots"><i></i><i></i><i></i></div>`, CSS `.cdDots{display:flex;gap:8px;margin-top:14px}.cdDots i{width:8px;height:8px;border-radius:50%;background:currentColor;opacity:.25}.cdDots i.on{opacity:1}`, in `step()` jeweils die Punkte bis `k` auf `.on` setzen. Texte bleiben „Freestyle“ / „3-2-1-Los!“.

## 6. Ein Satz

Das Stärkste an Toco ist der harte Vollbild-Farbwechsel im Countdown (05: Kobalt `#1B3FCF` → Orange `#FF5B1F` → Lime `#D0FF00`) zusammen mit der lime Live-Zahl auf 06 – das ist der einzige echte Arcade-/Poster-Moment, den keine der vier Vorlagen hat, und der darf auf keinen Fall weichgespült werden.

## 7. Runde 04 – `runden/runde-04/umgesetzt.md` im Nachhinein

**Sichtbar gelöst (verifiziert an den Screens bzw. per Pixel-Diff Runde 04 → aktuell):**

- **Top 1 (Hero 01):** Wandtext jetzt vollständig im Bild – Pixel-bbox x 37–703 von 780 (Runde 04: 0–779, beidseitig geclippt). Figur vollständig sichtbar (Inhalt bis x≈750, nicht mehr am Rand abgeschnitten). ✔
- **Top 2 (globaler Kontrast):** `--surface:#1E2126`, `--surface2:#262930`, `--mute:.68` – auf 02/03/04/09 sind 18–26 % aller Pixel geändert. ✔ (Rest: 1,23:1 bleibt mau, siehe Fehler-Liste.)
- **Top 3 (06):** „Letzter Kick“ → „Letzter Kontakt“ ✔, ⚡ durch ❋❍❋ ersetzt ✔, `rotate(-2deg)` + Padding ✔ – **aber** die Glyphen sind an den Kanten weiterhin hart abgeschnitten (Restfehler, siehe Top 5 #3).
- **Top 4 (Hierarchie):** Nebenzahlen auf 01 jetzt 20 px ✔, Fakten auf 07 jetzt 17 px ✔, „Kontakte pro Minute“ → „Ø Flughöhe“ ✔ und bei Abbruch gedimmt ✔ (07 zeigt „Ø Flughöhe 41 cm“ bei 40 % Deckkraft).
- **Top 5 (Karten-Peek 02):** Karten auf 46 % – dritte Karte lugt ~20 px (1x) heraus ✔, aber dezenter als erhofft (Top 5 #4).
- **Fehler 03 (03):** „Rekord“ als kleiner Lime-Chip, Zahl rechts in Papier (`​.hrow .n.rec{color:var(--paper)}` überschreibt Lime) – doppelte Hervorhebung weg ✔.
- **Abschnitt 4 (Diagramm 07):** Flughöhen-Kurve auf 150 px ✔ mit orangenem Pin.
- **Fehler 08 (08):** Zeile jetzt „Combo 18 · Flug 70 cm“, Datum „am 26.11.“ darunter ✔.
- **Fehler 09 (09):** Profil-Figur auf 92 % Deckkraft (hell, kantig) ✔, Slider mit eigenem Rauten-Griff in Orange + gestrichelter Spur ✔.

**Schlechter geworden bzw. unverändert geblieben:**

- **01:** Die Figur steht jetzt **mitten im Wandtext** (vorher am Rand abgeschnitten) – die Überlappung ist stärker und „TOCO“ liest sich stellenweise schlecht (Pixel-Check s. o.). Der Poster-Effekt war gewollt, kippt aber in Kollision.
- **08:** Leerraum nur von ~40 % auf ~28 % geschrumpft – weiterhin die größte tote Fläche.
- **00:** Frame weiterhin ohne Wortmarke/Tag/CTA (Diff zur Runde 04 nur 0,8 % – nur Ball-Position, keine Layoutänderung).
- **06:** Ticker-Kanten weiterhin hart geclippt.

**Sind die Gründe für das Nicht-Umgesetzte stichhaltig?**

- **Nachtblau `#0B1A4A` als App-Hintergrund:** stichhaltig – README „Feste Vorgaben“: „Hintergrund bleibt schwarz.“ ✔
- **06: Rauten-Figur hinter der Live-Zahl auf 4 %:** gegenstandslos und stichhaltig – das HTML in `aktuell/app/index.html` enthält kein `.fig` in `.counter`, nur die tote CSS-Regel; auf dem Screenshot ist nichts zu sehen. ✔
- **`.wall` mit 118 px und „TOCO TOCO“:** stichhaltig – bei 390 px Breite passt das Wort nicht zweimal; einmal „TOCO“ bei 112 px ist die richtige Entscheidung (jetzt ungeclippt). ✔
- **Duotone-Foto mit Halbton-Raster:** stichhaltig – braucht ein echtes Foto vom Gründer; bis dahin bleibt die Styleguide-Bildsprache die größte offene Markenlücke. ✔
- **Houston Strike Slab als Überschrift:** stichhaltig – nur Demo-Lizenz (privat). Die lizenzfreie Alternative Anton ist im Styleguide vorgesehen und steht jetzt in Top 5 #1. ✔
