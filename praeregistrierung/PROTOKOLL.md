# Protokoll Live-Test 2026/27 (Präregistrierung)

**Status: EINGEFROREN am 02.12.2026** (Git-Tag `einfrieren-2026-12-02`). Ab dann gelten nur noch Änderungen aus
Abschnitt 11, mit Datum. Entwurf vom 24.11.2026 im Projekt (`berichte/protokoll_livetest.md`); Hintergrund:
`PLAN_LIVETEST.md`, `berichte/livetest_grundlagen.md`.

## 1. Fragen

- **H1:** Das MOS aus Stufe 3, für jede Region mit dem Modell bewertet, das diese Region nie gesehen hat (M2
  `mos_loro`), hat in einem echten neuen Winter einen kleineren MAE als die rohe ICON-D2-Prognose.
- **H2:** Die operative Prognose (M1 `mos_gesamt`) hat einen kleineren MAE als die rohe ICON-CH1-Prognose.
- **H3:** M1 hat einen kleineren MAE als die rohe ICON-D2-Prognose.

Alles Weitere in Abschnitt 8 ist beschreibend.

## 2. Zeitraum, Ausgabezeit, Ziel, Stationen

- **Wertungszeitraum:** Ausgabetage 03.12.2026 bis 29.04.2027 (erster Ausgabetag nach dem Einfrieren). Damit liegen
  die Messtage zwischen dem 04.12.2026 und dem 30.04.2027. Tage davor zählen nicht, auch nicht nachgerechnet.
- **Ausgabezeit:** t0 = Tag D 06:00 UTC.
- **Ziel:** HN_1D, gemessen am Morgen D+1 (Fenster (D 06, D+1 06] UTC, `messtag` = D+1 06:00).
- **Stationen:** `live/stationen.csv` (99 SLF-Vergleichsstationen mit Vorhersagezeilen im Winter 2025/26). Bewertet
  werden alle mit gültiger Messung.

## 3. Eingaben und Zeitregel

- **Erlaubt** sind nur Modellläufe mit Start ≤ t0 − L. L je Modell (Stunden), bestätigt nach der Regel „höchster
  gemessener Verzug plus 0,5 h, aufgerundet auf 0,5 h“ aus dem Machbarkeitstest (24.11.) und allen archivierten
  Laufmetadaten bis 02.12.2026:

  | Modell | höchster Verzug (h) | L (h) | Kandidat 24.11. |
  |---|---|---|---|
  | ICON-D2 | 2,1 (regulär, 24.11.); nativ 1,7 | 3,0 | 2,5 |
  | ICON-CH1 | 2,16 | 3,0 | 2,5 |
  | ICON-CH2 | 3,49 | 4,0 | 3,5 |
  | IFS 0,25° | 8,29 | 9,0 | 8,5 |
  | IFS 9 km | 7,4 | 8,0 | 8,0 |
  | AIFS | 5,99 | 6,5 | 6,5 |

  Für 06 UTC ändert das keinen erlaubten Lauf (ICON-D2/CH1 03 UTC, CH2 00 UTC, IFS/AIFS 18 UTC des Vortags).
- **Laufmetadaten ICON-D2:** `dwd_icon_d2_native/static/meta.json`. Die alte Datei `dwd_icon_d2` steht seit dem
  30.11.2026 15 UTC still (Abschnitt 10).
- **V1, Hauptvariante:**
  - ICON-D2 und IFS 0,25° als `_previous_day1` der Open-Meteo Previous Runs API, mit denselben Variablen und Parametern
    wie im Training (`prognosen_laden.py`).
  - Live wird bis spätestens t0 abgefragt.
  - Fehlt eine Abfrage oder war ein Lauf jünger als erlaubt (`zu_neue_laeufe` in `laeufe.json`), wird V1 aus dem Archiv
    nachgerechnet. Stunden, deren Lauf erst nach t0 − L vorlag, kommen dann aus dem neuesten erlaubten Lauf (Single
    Runs API). Der Tag wird als „nachträglich“ gekennzeichnet.
- **V1 für rohes ICON-CH1:** Je Stunde gilt der neueste erlaubte Lauf mit Start ≤ Stunde − 24 h, nachträglich aus der
  Single Runs API.
- **V2, Nebenvariante:** neuester erlaubter Lauf für alle Stunden.
- **Keine Stationsmessungen** in den Modellen (0 % Stationen).

## 4. Modelle

- Eingefroren in `live/modelle/` mit `manifest.json` (Status `eingefroren`). Prüfsummen, Merkmale, Baumzahlen, Alpha,
  Schwellen, Versionen sowie die Prüfsummen des Betriebscodes und dieses Protokolls stehen dort.
- Die Modelle sind die Kandidaten vom 24.11.2026, unverändert (Prüfsummen geprüft am 02.12.2026). Vor dem Einfrieren
  geprüft: dieselben 78 Merkmale und Parameter wie das MOS aus Stufe 3; Trainings- und Betriebscode stimmen bis auf
  Zeilenenden überein; die einzige spätere Änderung in `neuschnee/baselines.py` (optionale Zeilengewichte) ist ohne
  Gewichte wirkungslos. Die späteren Standort-Experimente (Exp. 1–3, ICON-D2 + IFS, LightGBM, GNN ohne Vorteil)
  sprechen für dieselbe Modellwahl.
- Training wie in Stufe 3 (`stufe3_prognose.Mos`, `PARAMETER`, Seed 0) auf den Wintern 2023/24 (Jan–Apr), 2024/25
  und 2025/26.
- Die Merkmale werden mit `live/merkmale.py` neu berechnet, also mit derselben Rechnung wie im Betrieb. Einzige
  Abweichung zur Stufe-3-Tabelle: `ifs_sf_stunden` ist NaN statt 0. IFS 0,25° liefert keinen Schneefall
  (`ifs_sf_om` ist im Training und im Betrieb immer leer).
- Die Modelle:
  - **M2 `mos_loro`:** 7 Modelle, je ohne eine Region. Frühes Stoppen auf der Folgeregion, Neutraining ohne die
    Testregion. Vorhersagen für eine Region nur mit deren Modell und nur aus Zeilen dieser Region.
  - **M1 `mos_gesamt`:** alle Regionen, Baumzahl = Median der M2-Läufe.
  - **M3 `mos_ifs_gesamt` und `mos_ifs_loro`:** nur IFS.
- **Punktprognose** ist der Median der Bernoulli-Gamma-Verteilung, wie in Stufe 3.
- **Warnregel:** P(HN ≥ 10) bzw. P(HN ≥ 30) ≥ Schwelle aus `manifest.json`.

## 5. Vergleichsprognosen

- **Roh:** `hn_tp` = Niederschlag × Schneeanteil(T) × 100 / Dichte(T), mit derselben Funktion wie im Training. Fehlt
  ein Wert, gilt der Tag für dieses Modell als fehlend (nicht 0).
- ICON-D2 (V1), ICON-CH1 (V1 nachträglich), dazu ICON-CH2, IFS 0,25° und 9 km sowie AIFS.
- **ICON-CH1-EPS und ICON-CH2-EPS** (MeteoSchweiz, Klasse B): Median der Mitglieder mit vollen 24 h je Station;
  gewertet nur, wenn mindestens 2/3 der Mitglieder vollständig sind.
- **OSHD-Neuschneekarte 24 h des SLF** (`schweiz_vergleich.py`, Klasse B): die Karte, die vor t0 ausgegeben wurde und
  genau das Fenster (D 06, D+1 06] abdeckt. Stationswert = Klasse des tiefsten Rings am Stationspunkt (LV95,
  1-km-Gitter, nicht auf die Stationshöhe korrigiert); keine Fläche oder weißes Loch = unter 1 cm.
  - Punktwert für den MAE: Klassenmitte (1–10 → 5,5; 10–20 → 15; …; ≥ 100 → 100), weniger als 1 cm → 0.
    Gegenprobe mit der Klassenuntergrenze.
  - Hauptkennzahl der Karte sind die Ereignisse ≥ 10 und ≥ 30 cm (Trefferquote, Fehlalarme, CSI), weil diese
    Schwellen genau auf Klassengrenzen liegen; dazu der Anteil der Messungen innerhalb der Klasse.
- **SLF-Lawinenbulletin** (`schweiz_vergleich.py`, CAAML v5, `customData.CH.weather`): Neuschnee je Warnregion für
  zwei Höhenstufen und 24-h-Perioden 16–16 UTC. Stationswert: lineare Interpolation zwischen den Höhenstufen auf die
  Stationshöhe, außerhalb konstant; Region aus `live/statisch/stationen_gebiete.csv`.
  - Täglich gespeichert wird das Bulletin, das zu t0 galt (`activeAt` = t0 − 1 min, Abendausgabe von D−1, 16 UTC).
  - Wert für HN_1D(D+1): 10/24 × Periode (D−1 16, D 16] aus dem Bulletin von D−1 plus 14/24 × Periode (D 16, D+1 16]
    aus dem Bulletin von D (gespeichert am Morgen D+1). Gleichmäßig verteilt über die Stunden.
  - Das Bulletin von D erscheint 10 h nach unserer Ausgabe und kennt den Schnee des Tages D bis 16 UTC. Das wird bei
    jedem Vergleich genannt. Die Morgenaktualisierung (07 UTC) wird nicht verwendet.
- Offizielle Prognosen und Bezugsgrößen wie in `PLAN_LIVETEST.md`, Abschnitt 5. Sie dienen nur der Beschreibung.

## 6. Zielgröße und Qualitätsregeln

- SLF HN_1D mit denselben Qualitätsregeln wie in Stufe 1–3 (`hn_nutzbar`, `ziel_ok`).
- Fehlende Messungen bleiben NaN, nie 0. Spuren (0,3 cm) werden wie bisher behandelt.
- Messwerte werden nach dem Winter aus `measurement-data.slf.ch` geladen. Wertungsstand ist der Abruf im Mai 2027,
  der Abrufzeitpunkt wird vermerkt.

## 7. Hauptauswertung

- **Menge:** Stationstage mit gültiger Messung, an denen alle Prognosen des jeweiligen Vergleichs vorliegen (gepaart).
  Für H1 gilt je Station das M2-Modell ihrer Region.
- **Kennzahl:** MAE der Punktprognose. Unterschied in Prozent: MAE(Modell) / MAE(Vergleich) − 1.
- **Test:** gepaarter Block-Bootstrap über Kalenderwochen (ISO-Wochen, alle Stationen einer Woche zusammen), 10 000
  Ziehungen, Seed 0, zweiseitiges 95-%-Intervall und p-Wert.
  - Holm-Korrektur über H1–H3, α = 0,05.
  - Eine Hypothese gilt als bestätigt, wenn der korrigierte p-Wert < 0,05 ist und der Unterschied negativ.
- **Mitberichtet:** CRPS (deterministische Prognosen: CRPS = MAE), Anzahl Tage, Stationen und Wochen sowie der Anteil
  fehlender Tage je Quelle.
- **Erwartung** (Stufe 3, ein Winter): −14 bis −18 % gegen ICON-D2, mit etwa ±8 Prozentpunkten Unsicherheit. Durch
  das native D2-Gitter erwarten wir rund 2–3 % weniger Vorsprung gegen das rohe D2 (Abschnitt 10).

## 8. Nebenauswertungen (beschreibend, ohne Korrektur)

- Variante V2.
- M3 gegen rohes IFS.
- **Schweizer Prognosen:** M1 und M2 gegen OSHD-Karte, SLF-Bulletin und ICON-CH1/CH2-EPS-Median nach Abschnitt 5
  (MAE gepaart, Ereignisse ≥ 1, ≥ 10, ≥ 30 cm), jeweils mit demselben Bootstrap wie in Abschnitt 7, ohne Korrektur.
- Ereignisse ≥ 1, ≥ 10 und ≥ 30 cm: Trefferquote, Fehlalarmanteil, CSI; dazu die Warnregel.
- Brier-Score und BSS für P(≥ 10) und P(≥ 30), Zuverlässigkeitsdiagramm, Abdeckung der 50-, 80- und 90-%-Intervalle.
- Bias nach Höhe, Region, Monat und Temperaturbereich.
- Skill gegen Klimatologie und Persistenz.
- Ereignissummen gegen MeteoSchweiz-Lokalprognose und -Warnungen, soweit mitgeschnitten.
- Vorlaufzeit-Kurve D+1 bis D+3.
- Betrieb: pünktliche Tage, Lücken, Archivtreue.

## 9. Ausfälle

- Fehlt ein Tag im Cloud-Lauf, wird er nach Abschnitt 3 aus dem Archiv nachgerechnet und gekennzeichnet.
- Zusätzlich wird die Hauptauswertung nur auf live gerechneten Tagen berichtet.
- Lässt sich ein Tag weder live noch aus dem Archiv rechnen, fehlt er für alle Prognosen dieses Vergleichs.
- Quellen der Klasse B (EPS, OSHD), die nicht vor t0 vorlagen, fehlen an diesem Tag. Das Bulletin ist über
  `activeAt` nachholbar.

## 10. Bekannte Einschränkungen

- **ICON-D2-Gitter:** Seit dem 30.11.2026 liefert Open-Meteo ICON-D2 nur noch auf dem nativen Dreiecksgitter (DWD
  liefert kein umgerechnetes Gitter mehr). Training und alle Experimente nutzen das reguläre Gitter.
  - Prüfung am 02.12.2026 mit denselben Läufen in beiden Gittern (`icon_d2` regulär gegen `dwd_icon_d2_native`,
    `_previous_day1`, 99 Stationen, Messtage 01.10.–30.11.2026, 6039 Station-Tage, 4376 mit Messung):
    - Merkmale: Niederschlag gleich (+0,003 mm, r = 0,98), Schnee aus Niederschlag +5,6 %, Open-Meteo-Schneefall
      +12 %, Temperatur −0,03 K, Feuchte, Wind, Bewölkung und Strahlung praktisch gleich. Je Station liegt das
      Niederschlagsverhältnis meist bei 1,00 (5–95 %: 0,91–1,09), unabhängig von der Höhe.
    - MAE M1 `mos_gesamt` gegen SLF HN_1D: regulär 0,711, nativ 0,729 cm (+0,018, 95 % [+0,001; +0,040]); nur
      November 1,052 gegen 1,078 (+2,5 %). M2 ähnlich (+0,021). Rohes D2: +0,043 (+5 %). M3 (nur IFS) unverändert.
    - Die Vorhersagen beider Gitter korrelieren mit 0,986. Neu trainieren geht nicht: native Daten gibt es erst ab
      22.09.2026.
  - Folge: Das native Gitter kostet M1 rund 2–3 % MAE. H1/H3 vergleichen M1/M2 mit rohem D2 auf demselben Gitter;
    beide verlieren, das rohe D2 etwas mehr.
  - Übergang: Für Stunden bis 02.12. 15 UTC lieferte `icon_d2` noch alte reguläre Läufe mit langer Vorlaufzeit,
    danach nur native. Ab den Fenstern vom 03.12. ist `icon_d2` gleich `dwd_icon_d2_native` (geprüft).
  - Im neuesten Lauf (V2) mischt Open-Meteo bei `icon_d2` seit der Umstellung ICON-D2-RUC (stündliche Läufe) ein.
    V1 (`_previous_day1`) ist davon nicht betroffen.
- `_previous_day1` ist nicht genau dieselbe Aufbereitung wie die Single Runs. Das Training nutzt dieselbe Abfrage wie
  der Betrieb.
- Die OSHD-Karte gilt für 1-km-Zellen, nicht für die Stationshöhe; ihre Klassen sind grob (1–10 cm).
- Das Bulletin ist für Lawinengelände geschrieben, nicht für Messfelder, und erscheint später als unsere Prognose.
- Wettermodelle ändern sich im Winter. Das ist Teil des Tests.
- Nur ein Winter: kleine Unterschiede und Starkschnee bleiben unsicher.

## 11. Änderungen nach dem Einfrieren

Zulässig sind nur Fehlerbehebungen in der Betriebskette, die keine Modelle, Schwellen, L, Stationen, Kennzahlen oder
Tests ändern. Jede Änderung wird hier mit Datum, Grund und betroffenen Tagen eingetragen.

| Datum | Änderung | betroffene Tage |
|---|---|---|
| | | |

## 12. Einfrieren

| Feld | Wert |
|---|---|
| Einfrier-Datum | 02.12.2026 |
| Code-Stand | Git-Tag `einfrieren-2026-12-02` |
| `manifest.json` SHA-256 | in der Tag-Nachricht und in `EINGEFROREN.txt` (das Manifest enthält die Prüfsumme dieses Protokolls) |
| Modelle | 16 Dateien, unverändert seit 24.11.2026 |
