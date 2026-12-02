# Neuschnee-Live-Test 2026/27: Details

Die kurze Übersicht mit Grafiken steht in der [README](README.md). Hier stehen Methode, alle Ergebnisse und die Dateien.

Eine Prognose für den Neuschnee der nächsten 24 Stunden an 99 Schweizer Messfeldern des SLF. Sie wird jeden Morgen um
06 UTC ausgegeben und am nächsten Morgen mit der Messung verglichen. Die Modelle sind seit dem **02.12.2026
eingefroren**. Gewertet wird ab **Ausgabetag 03.12.2026** bis 29.04.2027.

Dieses Repository enthält die Ergebnisse. Der Betrieb, also Abrufe, Cloud-Läufe und Modelle, läuft in einem
getrennten Repository.

- **Vorhersage:** `HN_1D` in cm für das Fenster (D 06 UTC, D+1 06 UTC], gemessen am Morgen D+1.
- **Unser Modell (MOS):** LightGBM mit Bernoulli-Gamma-Verteilung. Eingaben sind die Wettermodelle ICON-D2 (DWD)
  und IFS 0,25° (ECMWF) aus dem Vortageslauf sowie das Gelände. Stationsmessungen gehen nicht ein. Die
  Punktprognose ist der Median.
- **Vergleiche:** die rohen Wettermodelle ICON-D2, ICON-CH1/CH2 (MeteoSchweiz), IFS und AIFS. Dazu kommen ab 03.12.
  die SLF-Neuschneekarte und der Neuschnee aus dem SLF-Lawinenbulletin.
- **Fehlermaß:** MAE in cm. Kleiner ist besser.

## Ergebnisse

### 1. Rückblick: Testwinter 2024–2026 (Stufe 3)

Jede Zeile wurde von einem Modell vorhergesagt, das **weder diese Region noch diesen Winter** im Training hatte. Das
sind 21 Teilmodelle (7 Regionen × 3 Winter) und 44 702 Stationstage.

| Winter | Stationstage | MOS | ICON-D2 roh | IFS roh | MOS gegen ICON-D2 |
|---|---|---|---|---|---|
| 2023/24 (ab 05.02.) | 8 772 | **1,56** | 1,87 | 2,42 | −16 % |
| 2024/25 | 18 366 | **0,95** | 1,15 | 1,37 | −18 % |
| 2025/26 | 17 564 | **1,01** | 1,18 | 1,47 | −14 % |
| alle | 44 702 | **1,09** | 1,30 | 1,62 | −16 % |

Das MOS hat in allen 7 Regionen einen kleineren mittleren Fehler als rohes ICON-D2. Bei starkem Schnee gilt das nicht:
An den 3 138 Stationstagen mit gemessenen ≥ 10 cm erreichte die Medianprognose 10 cm an 1 931 Tagen (484 Fehlalarme),
rohes ICON-D2 an 2 343 (1 096 Fehlalarme). CSI: Median 0,53, ICON-D2 0,55.

Die Warnregel ist eine eigene Auswertung, nicht die Punktprognose. Sie warnt, wenn die vorhergesagte
Wahrscheinlichkeit für ≥ 10 cm eine vorab festgelegte Schwelle überschreitet. Sie traf 2 398 der 3 138 Fälle bei 1 067
Fehlalarmen (CSI 0,57).

Diese Zahlen gehören zu Seed 0, so wie die eingefrorenen Modelle. Der Bericht mittelt über 3 Seeds und kommt auf
1,090.

### 2. Nachgerechnet: Herbst 2026 mit den eingefrorenen Modellen

Die eingefrorenen Modelle wurden mit Daten bis 30.04.2026 trainiert. Hier rechnen sie die Tage vom 01.10. bis
30.11.2026 nach, die sie nie gesehen haben. Die Eingaben stammen aus dem Archiv, und zwar nach derselben Zeitregel
wie live: Jede Stunde kommt aus einem Lauf, der mindestens 24 h früher gestartet ist. Gerechnet wurde auf dem
damaligen regulären ICON-D2-Gitter. Das ist eine Nachrechnung, keine Live-Prognose.

| Messtage | Stationstage | MOS gesamt | MOS ohne eigene Region | MOS nur IFS | ICON-D2 roh | IFS roh |
|---|---|---|---|---|---|---|
| Oktober | 1 753 | **0,20** | 0,19 | 0,25 | 0,26 | 0,42 |
| November | 2 712 | **1,02** | 1,05 | 1,19 | 1,18 | 1,66 |
| zusammen | 4 465 | **0,70** | 0,71 | 0,82 | 0,82 | 1,17 |

MOS gegen ICON-D2: −14 %, also so viel wie im Rückblick.

### 3. Live-Läufe vor der Wertung (Pilot, 24.11.–02.12.2026)

Die Cloud-Läufe liefen schon vor dem Einfrieren, mit denselben Modelldateien. Erst ab dem 28.11. lagen sie
pünktlich vor 06 UTC vor. Deshalb zählt der Pilot **nicht** zur Wertung.

Vergleich auf denselben 579 Stationstagen, Ausgabetage 25.11.–01.12. (Stand 02.12.2026; nach der Messung vom 03.12. kommt der Ausgabetag 02.12. dazu, aktuelle Werte in
`live/kennzahlen_pilot_gepaart.csv` und in der README):

| Prognose | MAE | Treffer bei gemessenen ≥ 10 cm (47 Fälle) | Fehlalarme ≥ 10 cm |
|---|---|---|---|
| ICON-CH1 roh, neuester Lauf (V2) | **1,07** | 21 | 5 |
| **MOS gesamt (V1), Median** | 1,13 | 3 | 1 |
| MOS ohne eigene Region (V1), Median | 1,17 | 3 | 0 |
| ICON-D2 roh (V1) | 1,17 | 16 | 9 |
| ICON-CH2 roh (V1) | 1,30 | 3 | 1 |
| ICON-CH2-EPS, Median | 1,32 | 2 | 0 |
| IFS roh (V1) | 1,33 | 10 | 2 |

- V1 bedeutet: Jede Stunde stammt aus einem Lauf, der mindestens 24 h früher gestartet ist. V2 ist der neueste
  erlaubte Lauf und damit deutlich jünger. ICON-CH1 gibt es live nur als V2.
- **Mittlerer Fehler:** Das MOS lag mit 1,13 cm knapp unter ICON-D2 mit derselben Zeitregel (1,17 cm), aber über
  ICON-CH1 mit jüngeren Läufen (1,07 cm).
- **Starker Schnee:** Bei gemessenen ≥ 10 cm traf die Medianprognose des MOS 3 von 47 Stationstagen, ICON-D2 16 und
  ICON-CH1 21.
- Ein kleinerer Durchschnittsfehler kann also mit deutlich weniger Treffern bei starken Ereignissen einhergehen. Der
  Median der vorhergesagten Verteilung minimiert den mittleren absoluten Fehler, bleibt bei schiefer Verteilung aber
  deutlich unter großen Mengen. Für Risikofragen ist das der wichtigere Befund.
- **Warnregel (eigene Auswertung):** P(≥ 10 cm) über der vorab festgelegten Schwelle traf auf denselben Stationstagen
  17 von 47 bei 6 Fehlalarmen.
- Sieben Tage mit einem großen Schneefall (26./27.11.) sind zu wenig für ein Urteil.

## Wertung ab 03.12.2026

Das eingefrorene Protokoll liegt in `praeregistrierung/PROTOKOLL.md`. Die Hypothesen:

- **H1:** MOS ohne eigene Region schlägt rohes ICON-D2.
- **H2:** MOS gesamt schlägt rohes ICON-CH1.
- **H3:** MOS gesamt schlägt rohes ICON-D2.

Getestet wird mit einem gepaarten Block-Bootstrap über Kalenderwochen mit Holm-Korrektur. Die Prüfsummen der
Modelle stehen in `praeregistrierung/EINGEFROREN.txt` und `manifest.json`. Beide Dateien sind byte-genau wie im
eingefrorenen Stand, so dass sie nachprüfbar sind:

```
sha256sum praeregistrierung/manifest.json   # 89167264061564810dfafa7f652df4c37a7a8460ce7563869ab85254eb15950e
```

Hinweis: Seit dem 30.11.2026 liefert Open-Meteo ICON-D2 nur noch auf dem nativen Gitter. Nachgerechnet für
Oktober/November kostet das MOS dadurch etwa 2,5 % MAE und rohes ICON-D2 etwa 5 %. Die Einzelheiten stehen in
Abschnitt 10 des Protokolls.

## Dateien

| Pfad | Inhalt |
|---|---|
| `rueckblick_stufe3/prognosen.csv.gz` | 44 702 Stationstage × 6 Prognosen mit Messung, Region, Winter |
| `rueckblick_stufe3/kennzahlen.csv` | Kennzahlen je Winter und je Region |
| `nachgerechnet_herbst_2026/prognosen.csv` | eingefrorene Modelle 01.10.–30.11.2026, mit Quantilen und Wahrscheinlichkeiten |
| `nachgerechnet_herbst_2026/kennzahlen.csv` | Kennzahlen je Monat, gepaart |
| `live/prognosen.csv` | alle Live-Prognosen je Ausgabetag, Station und Modell, mit Messung, sobald vorhanden |
| `live/laeufe.csv` | gewählter Lauf je Ausgabetag, Startzeit, pünktlich ja/nein, Wertung ja/nein |
| `live/kennzahlen_pilot*.csv` | Kennzahlen des Piloten, je Tag und gepaart |
| `live/kennzahlen_wertung*.csv` | Zwischenstand der Wertung ab 03.12.: je Tag, gepaart, Schweizer Vergleichsprognosen |
| `abb/` | Grafiken der README, je hell und dunkel; werden nach jedem Lauf neu gezeichnet |
| `stationen.csv` | 99 Stationen: SLF-Code, Region (1–7), Lage, Höhe |
| `praeregistrierung/` | Protokoll, Manifest, Prüfsummen |

**Wichtige Spalten:**
- `prognose_cm`: Punktprognose (Median, bei rohen Modellen der Wert selbst).
- `q10`, `q90`: 10- und 90-%-Quantil.
- `p_ab_10cm`, `p_ab_30cm`: Wahrscheinlichkeit für mindestens 10 bzw. 30 cm.
- `hn_gemessen_cm`: SLF-Messung HN_1D. Fehlt die Messung, bleibt das Feld leer, nie 0.
- **Modellnamen:**
  - `mos_gesamt`: alle Regionen.
  - `mos_loro`: Jede Station wird vom Modell ohne ihre Region vorhergesagt.
  - `mos_ifs_*`: nur IFS.
  - `roh_*`: Niederschlag × Schneeanteil ÷ Dichte, aus der Temperatur.
  - `eps_*_median`: Median der Ensemble-Member, nur wenn mindestens 2/3 der Member vollständig sind.
  - `slf_karte`: SLF-Neuschneekarte 24 h (über MeteoSchweiz), Ausgabe spätestens 06 UTC; `prognose_cm` ist die
    Klassenmitte, `q10`/`q90` sind die Klassengrenzen.
  - `slf_bulletin`: Neuschnee aus dem SLF-Lawinenbulletin, auf die Stationshöhe umgerechnet:
    10/24 × Bulletin vom Vortag 16 UTC + 14/24 × Bulletin vom Ausgabetag 16 UTC.

## Quellen und Lizenzen

- **Messungen:** WSL-Institut für Schnee- und Lawinenforschung SLF, [www.slf.ch](https://www.slf.ch), CC BY 4.0,
  doi:[10.16904/envidat.408](https://doi.org/10.16904/envidat.408).
- **Wettervorhersagen und Ensembles:** über [Open-Meteo](https://open-meteo.com) (CC BY 4.0). Die Modelle stammen
  von:
  - Deutscher Wetterdienst (ICON-D2),
  - ECMWF (IFS, AIFS),
  - MeteoSchweiz (ICON-CH1/CH2 und CH1/CH2-EPS).
- **SLF-Neuschneekarte:** SLF (OSHD), veröffentlicht über die Schneeseite von MeteoSchweiz.
- **SLF-Lawinenbulletin:** SLF, CC BY 4.0.

Die Prognosen sind ein Forschungsprojekt. Sie sind keine Warnung und kein Ersatz für das Lawinenbulletin.
