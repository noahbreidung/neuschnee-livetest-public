# Neuschnee-Live-Test 2026/27

Jeden Morgen um 06 UTC (07 Uhr MEZ) sagt unser Modell den Neuschnee der nächsten 24 Stunden an **99 Messfeldern des SLF** in den Schweizer Alpen voraus. Am nächsten Morgen wird nachgemessen. Die Modelle sind seit dem 02.12.2026 eingefroren. Gewertet wird vom 03.12.2026 bis 29.04.2027, die Regeln standen vorher fest ([Protokoll](praeregistrierung/PROTOKOLL.md)).

> **Stand:** Prognose vom 02.12.2026, Lauf 05:12 UTC (pünktlich vor 06 UTC) · gewertete Tage mit Messung: 0 · wird nach jedem Lauf automatisch aktualisiert

## Die nächsten 24 Stunden

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="abb/heute_dunkel.svg">
  <img src="abb/heute_hell.svg" alt="Prognose der nächsten 24 Stunden je Station" width="760">
</picture>

## Bisher: Prognose und Messung

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="abb/saison_dunkel.svg">
  <img src="abb/saison_hell.svg" alt="Prognose gegen Messung je Tag" width="760">
</picture>

Die erste gewertete Messung kommt am Morgen des 04.12. Bis dahin der **Pilot vor dem Einfrieren** (nicht gewertet, 578 Stationstage):

| Prognose | mittlerer Fehler (cm) | Treffer bei ≥ 10 cm | Fehlalarme ≥ 10 cm |
|---|---|---|---|
| **Unser Modell (MOS)** | 1,13 | 3 von 47 | 1 |
| MOS ohne eigene Region | 1,17 | 3 von 47 | 0 |
| ICON-D2 (DWD), roh | 1,17 | 16 von 47 | 9 |
| ICON-CH1 (MeteoSchweiz), roh, neuester Lauf | 1,07 | 21 von 47 | 5 |
| IFS (ECMWF), roh | 1,33 | 10 von 47 | 2 |
| ICON-CH2, roh | 1,30 | 3 von 47 | 1 |

Fehler = mittlerer absoluter Unterschied zwischen Prognose und Messung in cm. „Treffer bei ≥ 10 cm“ zählt die Stationstage mit mindestens 10 cm Neuschnee, an denen auch mindestens 10 cm vorhergesagt waren.

## Wie gut war das Modell früher?

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="abb/rueckblick_dunkel.svg">
  <img src="abb/rueckblick_hell.svg" alt="Fehler in drei früheren Wintern" width="760">
</picture>

In drei früheren Wintern (44 702 Stationstage) lag der Fehler unseres Modells um **16 % unter** dem des rohen ICON-D2, in jeder der 7 Regionen. Dabei hatte das Modell die jeweilige Region und den Winter nie gesehen. Nachgerechnet für Oktober und November 2026 mit den eingefrorenen Modellen: 14 % unter ICON-D2.

## Mehr

- [DETAILS.md](DETAILS.md): Methode, Rückblick, Nachrechnung Herbst 2026, Dateien und Spalten
- [live/prognosen.csv](live/prognosen.csv): alle Prognosen je Tag, Station und Modell, mit Messung
- [praeregistrierung/](praeregistrierung/): Protokoll, Manifest und Prüfsummen der eingefrorenen Modelle

Daten: Messungen WSL-Institut für Schnee- und Lawinenforschung SLF (CC BY 4.0); Wettermodelle über [Open-Meteo](https://open-meteo.com) (CC BY 4.0) von DWD, ECMWF und MeteoSchweiz; SLF-Neuschneekarte über MeteoSchweiz; SLF-Lawinenbulletin (CC BY 4.0). Ein Forschungsprojekt, keine Warnung und kein Ersatz für das [Lawinenbulletin](https://www.slf.ch).
