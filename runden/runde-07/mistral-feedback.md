# Mistral-Feedback – Runde 07 (Art-Director-Kritik)

- **Stand:** `main` @ `0795d53` (»Runde 07: Mistral-Feedback aus Runde 06 umgesetzt …«). `aktuell/` ist byte-identisch mit `runden/runde-07/` (per `cmp` geprüft).
- **Scope:** `aktuell/screens/00_intro.png` … `09_profil.png` (alle 780 × 1688 px) gegen `Vorlagen/APP_UI_1–4`, geprüft nach `README.md`, `Marken-Styleguide.md`, `wissen/01–09` und `skills/toco-app-design/SKILL.md`; `aktuell/app/index.html` nur als Hilfe.
- **Bilder:** alle 14 vollständig geöffnet und lesbar – **keines ausgefallen**. Stichproben per Pixelanalyse verifiziert (reiner Python-PNG-Decoder): 00 (Tag unten sichtbar: 950 helle Samples in den unteren 15 %), 01 (Wandtext endet x≈508, Figur berührt das letzte „O“ mit ~71 Pixeln), 02 (44-px-Maske rechts als Verlauf messbar), 05 (Hintergrund exakt `#FF5B1F`, Wortmarke oben in Ink: 3338 Non-Orange-Samples in den oberen 220 px), 06 (Lime-Zahl ~210 px hoch, Ticker-Band y 1363–1442), 09 (Orange-Reihen unten = Slider-Griff + Danger-Button).

## 1. Noten (Maßstab aus `wissen/08-bewertung.md`, Teilnoten: Hierarchie G10–G13 · Raster G1–G3 · Farbe/Kontrast F1–F9 · Typografie T1–T8 · Eigenständigkeit Anti-KI · Texte X1–X7; Gesamt = gerundeter Durchschnitt)

| Screen | Hier. | Raster | Farbe | Typo | Eigen. | Texte | **Note** | Δ zu R06 |
|---|---|---|---|---|---|---|---|---|
| **Toco gesamt** | | | | | | | **8,0** | 7,5 → 8,0 |
| 00_intro | 8 | 8 | 8 | 8 | 8 | 8 | **8** | 6 → 8 |
| 01_start_oben | 6 | 7 | 8 | 8 | 8 | 8 | **7** | 7,5 → 7 |
| 02_start_mitte | 6 | 8 | 8 | 8 | 8 | 8 | **7** | 7,5 → 7 |
| 03_start_unten | 7 | 8 | 8 | 8 | 7 | 8 | **8** | 8 → 8 |
| 04_verbinden | 8 | 8 | 8 | 8 | 7 | 8 | **8** | 8 → 8 |
| 05_countdown | 9 | 9 | 9 | 9 | 9 | 8 | **9** | 8,5 → 9 |
| 06_live | 7 | 8 | 7 | 8 | 8 | 8 | **8** | 8,5 → 8 |
| 07_ergebnis | 9 | 8 | 8 | 8 | 8 | 9 | **8,5** | 8,5 → 8,5 |
| 08_rangliste | 8 | 8 | 8 | 8 | 7 | 8 | **8** | 8 → 8 |
| 09_profil | 8 | 7 | 8 | 8 | 8 | 7 | **8** | 8 → 8 |

| Vorlage | Hier. | Raster | Farbe | Typo | Eigen. | Texte | **Note** |
|---|---|---|---|---|---|---|---|
| APP_UI_1 (Padel-Score) | 8 | 9 | 8 | 9 | 9 | 8 | **8,5** |
| APP_UI_2 (Recovery) | 8 | 8 | 9 | 8 | 8 | 7 | **8** |
| APP_UI_3 (GOLFX) | 9 | 9 | 8 | 8 | 9 | 8 | **8,5** |
| APP_UI_4 (Supplement-Tracker) | 9 | 8 | 8 | 8 | 8 | 8 | **8** |

Vorlagen-Schnitt 8,25. Toco ist jetzt auf Veröffentlichungsniveau (8), bleibt aber unter dem Vorlagen-Schnitt – der Abstand sitzt in der Hierarchie von 01/02, nicht in Farbe oder Typografie.

## 2. Eigenständig oder KI-Template?

**Kein blanker KI-Nachbau mehr – aber das Skelett ist noch das generische Dark-Mode-Raster, die Markenschicht sitzt sichtbar oben drauf.** Der Sprung kam durch Anton + Vollton-Flächen + Wortmarke; das Raster darunter emittiert weiter KI-Default.

KI-/Template-Erkennungsstellen (mit Screen):

- **01, 02, 03, 08, 09:** identisches Skelett – Top-Bar (Wortmarke links, Pill rechts) → Scroll-Bereich mit einheitlichen Karten (Radius 20–28 px) → 4-Tab-Bar (A7).
- **Tab-Icons auf 01/02/03/08/09:** weiterhin das dünne Standard-Stroke-Iconset (Haus/Play/Pokal/Person, 24 px) (A6). Der orangene Rauten-Indikator darüber ist zwar Form+Farbe (F6 ✓), die Icons selbst sind austauschbar.
- **04_verbinden:** Standard-Bottom-Sheet mit Grabber und Scrim (A2-Muster), nur die Oberflächenfarbe hebt es leicht ab.
- **06_live:** das schräge orange Laufband mit wiederholtem Text (»NOCH 78 BIS ZUM REKORD ⟲ …«) ist ein bekanntes KI-Laufband-Klischee (C1/C2-nah) – im Standbild additionally statisch.
- **03, 08:** reine Listenreihen mit Haarlinien – ohne die Lime-Rekord-Chips und die Kobalt-Hero-Karte wären sie austauschbar (A8-Restrisiko, aktuell durch Inhalt kaschiert).

Eigenständig / markentypisch (sichtbar auf den Screens): Script-Wortmarke mit orangem Versatzschatten (korrekt nach Styleguide, 00/01/05), Anton in Versalien überall (T1), Rauten-Figur (00, 01, 09), Korn-Overlay, harter Vollbild-Farbschlag 05 (`#FF5B1F` mit Ink-Zahl und -Wortmarke), Lime-Live-Zahl auf 06 (`#D0FF00`), Vollton-Modus-Karten in Kobalt/Orange/Nachtblau auf 02, Zickzack auf Karten und »Heute dran«-Karte, Diamant-Slider-Griff auf 09.

**Fazit:** Marke im Werden – Typografie und Farbe tragen die Identität, das Layout-Raster darunter nicht. Noch kein Preis-Design, aber kein Template mehr.

## 3. Konkrete Fehler (mit Screen-Namen und Regel-Nr.)

- **01_start_oben:** Der **dekorative Wandtext ist größer als der Held** – „TOCO“ in 132 px Anton vs. die Rekord-Zahl „84“ in 120 px (G10, A10: Held ≥ 3× größtes Nebenelement – hier ist das Deko-Element das größte). Dazu fünf konkurrierende Zahlen: 84 (120 px), 38 und 1,10 m (18 px), 116 im Zieltext, 51/52 in der »Heute dran«-Karte (G11). Figur berührt das letzte „O“ des Wandtexts noch minimal (Pixel: Wandtext bis x≈508, Figurpixel ab x≈446 in derselben Zeile) – unsaubere Kante (G3). Wandtext Kobalt `#1B3FCF` auf `#08090B` ≈ 2,5:1 – als Deko ok (F5), als Wiedererkennung schwach.
- **02_start_mitte:** **Kein Held** – »Heute dran«-Karte (Kobalt), zwei Modus-Karten (Kobalt/Orange) und Wochenbalken sind drei gleich starke Blöcke (G11, A10). Die Dots sind scroll-gekoppelt (Code ok), im Standbild steht der aktive Punkt mittig, während die erste Karte im Fokus ist – wirkt inkonsistent (G14).
- **00_intro:** Weiterhin ~20 % schwarzer Leerraum um die Figur; als Standbild mitten in der Animation gewollt (G13), aber der erste Blick ist dünn – Figur endet bei 80 % Höhe, Tag bei ~95 %.
- **05_countdown:** Kein echter Fehler mehr. Wortmarke oben in Ink auf `#FF5B1F` = 6,1:1 (Styleguide-konform ✓), Fortschrittspunkte 8 px klein aber lesbar (F4 ok, da dekorativ F5).
- **06_live:** **Orange doppelt belegt** – Ring (Fortschritt) UND Ticker (Info) sind beide `#FF5B1F`; Orange soll laut Styleguide/F7 nur Handlung sein (F7). Vier sichtbare Ebenen (Ring, 210-px-Lime-Zahl, 46-px-Pair, Ticker) – grenzwertig gegen G11, aber das 4,5:1-Verhältnis Zahl/Pair rettet es knapp.
- **07_ergebnis:** Flughöhen-Kurve nur 150 px hoch – beim Ergebnis-Screen fehlt das screenfüllende Visual (G10, A10; Vorlagen-Prinzip aus APP_UI_3 nicht übertragen).
- **09_profil:** Hilfstext „Zählt der Ball Schritte oder Wackler mit? Regler nach links.“ zu langatmig (X2, T7). Slider-Track ist gestrichelt und liest sich wie „deaktiviert“ (F6-nah).
- **Global:** Radien 18 px (`.cta`, `.src`) und 14 px (`.msg`) verstoßen gegen das 4er-Raster (G1); `.bar` 9 px ebenso.

## 4. Was fehlt gegenüber den Vorlagen?

- **APP_UI_1** (Padel): eine einzige Hero-Zahl (86 im Ring) + emotionale Headline + Status-Chips im Journal (»+3 PTS«, »WINNER – SILVER«). Übertragbar auf Toco: 07 könnte eine Headline im Sport-Ton tragen („6 Kontakte – neuer Rekord?“ statt nackter Zahl), 03 hat die Rekord-Chips bereits ✓.
- **APP_UI_2** (Recovery): Foto-Hero oben + Karten mit echtem Kontrast zum Grund + eine Hero-Metrik „86 %“. Der **Kartenkontrast ist bei Toco inzwischen gelöst** (`#262A31` + Haarlinie, F1); was weiter fehlt, ist die **fotografische Schicht** – Styleguide verlangt Duotone/Schwarz-Weiß mit Halbton (S9), blockiert auf ein Foto vom Gründer.
- **APP_UI_3** (GOLFX): ~70 % der Fläche ist eine immersive Hero-Karte, darunter kompakte Info. Übertragbar: auf 06 den Ring als Vollbild-Visual denken, auf 07 die Kurve groß ziehen (siehe Top 5 #3).
- **APP_UI_4** (Supplements): riesiger persönlicher Name + Fortschritt in Klartext (»3/5 taken today« + Balken »60 %«) + Statuswörter. Toco hat das auf 01 mit „Noch 116 Kontakte bis zum Tagesziel.“ vorbildlich und auf 09 mit „5 Runden seit 26. November“ – ausbauen statt kopieren.
- **Gemeinsam machen APP_UI_1–4 das besser:** (a) genau ein Hero pro Screen, (b) eine Bildschicht, die den Screen füllt, (c) Karten mit echtem Kontrast, (d) Mikrokopie mit Emotion. Ohne zu kopieren: Toco muss dafür seine eigenen Formen nehmen – Anton-Zahlen, Rauten-Figur, Vollton-Flächen, harte Farbschläge – nicht die der Vorlagen.

## 5. Top 5 Änderungen (sortiert nach Wirkung, direkt umsetzbar, nur Gestaltung/Texte)

1. **01_start_oben – Held wieder herstellen (G10, A10).** `.wall{font-size:132px}` → **`font-size:96px`** (Wandtext dann Deko, endet ≈ x370, keine Berührung mit der Figur mehr); `.recnum` bleibt 120 px. `.goal p` → **`font:500 15px/1.35 var(--body); color:var(--mute)`** mit `<b>` in `var(--paper)` (statt 17 px paper) – Text: „Noch **116** Kontakte bis zum Tagesziel.“
2. **06_live – Ticker auf Lime statt Orange (F7).** `.tick{background:var(--orange)…}` → **`background:var(--lime); color:var(--ink)`** (`#D0FF00` / `#111111`). Orange bleibt damit Handlung (Ring, CTA), Lime = Rekord-Moment. Text unverändert: „NOCH 78 BIS ZUM REKORD ⟲“.
3. **07_ergebnis – Flughöhen-Kurve als Hero (G10, A10).** `.fly svg{height:150px}` → **`height:224px`**; `.fly .pl rect{height:18px}` → **20 px**, `.fly .pl text` → **`font:700 12px var(--body)`**. Pin-Label „60 cm“ bleibt.
4. **02_start_mitte – »Heute dran« als klaren Held (G11).** `.next .h2{font-size:24px}` → **`font-size:28px`**, `.next .cap` → **`font:500 12px/1.35 var(--body)`**; `.card{height:220px}` → **`height:200px`**. Damit eine starke Ebene über zwei schwächeren; Dots-Verhalten (scroll-gekoppelt) bleibt.
5. **Global – Radien auf das 4er-Raster (G1).** `.cta{border-radius:18px}` → **20 px**, `.src{border-radius:18px}` → **20 px**, `.msg{border-radius:14px}` → **16 px**, `.bar{border-radius:9px}` → **8 px** (und `.bar i` ebenso).

## 6. Ein Satz

Das Stärkste an Toco ist der harte Vollbild-Farbwechsel im Countdown (05: `#1B3FCF` → `#FF5B1F` → `#D0FF00` → `#F5F0E6`) mit Anton-Zahl und mitgefärbter Wortmarke, zusammen mit der lime Live-Zahl auf 06 in Anton – das ist der einzige echte Arcade-/Poster-Moment, den keine der vier Vorlagen hat, und der darf auf keinen Fall weichgespült oder verkleinert werden.

## 7. Runde 06 – `runden/runde-06/umgesetzt.md` im Nachhinein

**Sichtbar gelöst (an Screens + Code verifiziert, `aktuell/` == `runden/runde-07/` byte-identisch, alle 10 Screens haben sich gegen r06 verändert):**

- **Top 1 Kartenkontrast:** ✓ Code: `--surface:#262A31`, `--surface2:#31363F` + Haarlinie `border:1px solid rgba(245,240,230,.08)` auf `.card,.week,.set,.hint,.empty,.src,.msg,.sheet` – sichtbar auf 02/03/04/08/09. Grund bleibt `#08090B` (README-Pflicht erfüllt).
- **Top 2 – 00 als Standbild:** ✓ Tag „Jeder Kontakt zählt.“ dauerhaft sichtbar (Pixel: 950 helle Samples in den unteren 15 %; CSS `opacity:.9`), Figur `top:10%; height:70%`. Gelöst.
- **Top 3 – 01 Kollision + Zahlen:** ✓ Wandtext 132 px (Pixel: endet x≈508), `.sub2 b` 18 px in Mute (CSS-Zeile 254). **Teilweise:** die Figur berührt das letzte „O“ weiter minimal (~71 Berührpixel) – „endet vor der Figur“ stimmt nicht ganz, lesbar ist es aber.
- **Top 4 – Wortmarke auf 05:** ✓ Pixel: 3338 Non-Orange-Samples in den oberen 220 px, Farbe folgt der Schrittfarbe (Ink auf Orange `#FF5B1F`, Kontrast 6,1:1 ✓).
- **Top 5 – Reset-Knopf 09:** ✓ `.danger`-Button mit Orange-Rand/Text (Pixel: Orange-Reihen y 1111–1461), zweistufiger Confirm im Code („Wirklich löschen? Nochmal tippen“). Gelöst.
- **Fehler 02 – harter Kartenrand:** ✓ 44-px-Maske rechts (Pixel y 850: Verlauf zu `#08090B` am rechten Rand). Gelöst.

**Schlechter geworden:** nichts Grundlegendes. 01 ist durch die gedämpften Sub-Zahlen ruhiger, 00 dichter, 05 markenstärker. Einziger Wermutstropfen: 06 ist durch die Farbrollen-Unklarheit (Orange doppelt) in der Teilnote Farbe von 8 auf 7 gerutscht – nicht schlechter geworden, nur ehrlicher sichtbar.

**Sind die Gründe für das Nicht-Umgesetzte stichhaltig?**

- **Duotone-Foto (weiter offen):** **stichhaltig** – braucht ein echtes Foto vom Gründer (Styleguide Bildsprache, S9); bis dahin bleibt es die größte offene Markenlücke. Einzige Ausnahme in der Liste, die wirklich ein externer Blocker ist.
- Alle anderen Punkte aus Runde 06 wurden umgesetzt – es gibt keine „bewusst nicht umgesetzt“-Begründungen mehr zu prüfen.
