# Toco – Design-Review-Runden

**Toco** ist ein App-Prototyp für einen Fußball mit Sensor. Beim Jonglieren zählt der Ball Kontakte, Combos (Kontakte ohne Pause) und die Flughöhe und misst die Stoßstärke pro Kontakt. Modi: Freestyle (60 s), Sprint (30 s), Combo-Jagd (bis der Ball liegt).

Dieses Repo dient einem Hin und Her: Eine KI baut die App, eine **andere** KI (Mistral) kritisiert sie unabhängig. Jede Runde wird hier abgelegt.

## Aufbau
| Ordner | Inhalt |
|---|---|
| `aktuell/` | **Immer der neueste Stand**: `screens/` (10 Screenshots) und `app/index.html` (die App, im Browser lauffähig, Demo-Modus ohne Ball) |
| `runden/runde-NN/` | Archiv jeder Runde: Screens, App-Stand, Prompt, Mistral-Feedback (`mistral-feedback.md`) und was daraus umgesetzt wurde (`umgesetzt.md`) |
| `Vorlagen/` | APP_UI_1–4: professionelle Designs, die als Inspiration und Maßstab dienen |
| `Marken-Styleguide.md` | Farben, Schrift, Bildsprache, Ton der Marke |
| `PROMPT.md` | Der Prompt für die aktuelle Runde |

**Aktuelle Runde: 08** (Vorrunde: `runden/runde-07/` mit Mistral-Feedback und `umgesetzt.md`)

## Direkte Bild-Links (aktueller Stand)
- [00_intro](https://raw.githubusercontent.com/TOCOTOCOTOCOTOCO/TOCO/main/aktuell/screens/00_intro.png)
- [01_start_oben](https://raw.githubusercontent.com/TOCOTOCOTOCOTOCO/TOCO/main/aktuell/screens/01_start_oben.png)
- [02_start_mitte](https://raw.githubusercontent.com/TOCOTOCOTOCOTOCO/TOCO/main/aktuell/screens/02_start_mitte.png)
- [03_start_unten](https://raw.githubusercontent.com/TOCOTOCOTOCOTOCO/TOCO/main/aktuell/screens/03_start_unten.png)
- [04_verbinden](https://raw.githubusercontent.com/TOCOTOCOTOCOTOCO/TOCO/main/aktuell/screens/04_verbinden.png)
- [05_countdown](https://raw.githubusercontent.com/TOCOTOCOTOCOTOCO/TOCO/main/aktuell/screens/05_countdown.png)
- [06_live](https://raw.githubusercontent.com/TOCOTOCOTOCOTOCO/TOCO/main/aktuell/screens/06_live.png)
- [07_ergebnis](https://raw.githubusercontent.com/TOCOTOCOTOCOTOCO/TOCO/main/aktuell/screens/07_ergebnis.png)
- [08_rangliste](https://raw.githubusercontent.com/TOCOTOCOTOCOTOCO/TOCO/main/aktuell/screens/08_rangliste.png)
- [09_profil](https://raw.githubusercontent.com/TOCOTOCOTOCOTOCO/TOCO/main/aktuell/screens/09_profil.png)

## Vorlagen
- [APP_UI_1.jpg](https://raw.githubusercontent.com/TOCOTOCOTOCOTOCO/TOCO/main/Vorlagen/APP_UI_1.jpg)
- [APP_UI_2.jpeg](https://raw.githubusercontent.com/TOCOTOCOTOCOTOCO/TOCO/main/Vorlagen/APP_UI_2.jpeg)
- [APP_UI_3.jpeg](https://raw.githubusercontent.com/TOCOTOCOTOCOTOCO/TOCO/main/Vorlagen/APP_UI_3.jpeg)
- [APP_UI_4.jpeg](https://raw.githubusercontent.com/TOCOTOCOTOCOTOCO/TOCO/main/Vorlagen/APP_UI_4.jpeg)

## Feste Vorgaben
- Hintergrund bleibt schwarz.
- Keine Messwerte, die der Ball nicht liefern kann (nur Kontakte, Combo, Flughöhe, Stoßstärke).
- Screen 00 (Intro) und 05 (Countdown) sind Standbilder mitten in einer Animation; alle Daten sind Testdaten.

## Wissen und Skills
Bevor du bewertest oder baust: lies [`wissen/`](wissen/README.md) (Regeln moderner App-Gestaltung mit Nummern) und den Skill [`skills/toco-app-design/SKILL.md`](skills/toco-app-design/SKILL.md). Noten nach [`wissen/08-bewertung.md`](wissen/08-bewertung.md).
