# Live test: 24-hour new-snow forecast for the Swiss Alps, winter 2026/27

Every morning at 06 UTC our model forecasts the new snow of the next 24 hours at **99 study plots of the WSL Institute for Snow and Avalanche Research SLF**. The next morning the snow is measured. The models were frozen on 2 Dec 2026. Scoring runs from 3 Dec 2026 to 29 Apr 2027 under rules fixed in advance ([protocol](praeregistrierung/PROTOKOLL.md), in German).

> **Status:** forecast issued 5 Dec 2026, run 04:47 UTC (on time, before 06 UTC) · scored days with measurement: 1 · updated automatically after every run

## The next 24 hours

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="abb/heute_dunkel.svg">
  <img src="abb/heute_hell.svg" alt="Forecast for the next 24 hours per station" width="760">
</picture>

## So far: forecast vs. measurement

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="abb/saison_dunkel.svg">
  <img src="abb/saison_hell.svg" alt="Forecast vs. measurement per day" width="760">
</picture>

**Interim scoring** (88 station-days on 1 days; every forecast on the same station-days):

| Forecast | mean abs. error (cm) | hits at ≥ 10 cm measured | false alarms at ≥ 10 cm |
|---|---|---|---|
| **Our model (MOS), median** | 0.00 | 0 of 0 | 0 |
| MOS without own region, median | 0.00 | 0 of 0 | 0 |
| ICON-D2 (DWD), raw, same timing rule | 0.00 | 0 of 0 | 0 |
| ICON-CH1 (MeteoSwiss), raw, newer runs | 0.00 | 0 of 0 | 0 |
| IFS (ECMWF), raw, same timing rule | 0.00 | 0 of 0 | 0 |

**Accuracy when a lot of snow was measured** (0 station-days with at least 10 cm, 0 with at least 30 cm; mean error < 0 means the forecast was too low):

| Forecast | error at ≥ 10 cm (cm) | mean error at ≥ 10 cm (cm) | error at ≥ 30 cm (cm) | mean error at ≥ 30 cm (cm) | hits at ≥ 30 cm |
|---|---|---|---|---|---|
| **Our model (MOS), median** | – | – | – | – | 0 of 0 |
| MOS without own region, median | – | – | – | – | 0 of 0 |
| ICON-D2 (DWD), raw, same timing rule | – | – | – | – | 0 of 0 |
| ICON-CH1 (MeteoSwiss), raw, newer runs | – | – | – | – | 0 of 0 |
| IFS (ECMWF), raw, same timing rule | – | – | – | – | 0 of 0 |

**What this shows:**

- **Mean error:** our model 0.00 cm, ICON-D2 with the same timing rule 0.00 cm, ICON-CH1 from newer runs 0.00 cm. Our model's average error was slightly higher than ICON-D2's, but not higher than ICON-CH1's, which had fresher input.
- **Heavy snow:** on the 0 station-days with at least 10 cm measured, our median forecast reached 10 cm on 0, ICON-D2 on 0 and ICON-CH1 on 0.
- **A smaller average error can go together with far fewer hits on strong events.** The point forecast is the median of the predicted distribution. It minimises the average error, but for skewed snowfall it stays well below large amounts, so it is not a heavy-snow signal. For risk applications this is the more relevant finding.
- **Warning rule (a separate evaluation):** the model warns when its predicted probability of ≥ 10 cm exceeds a threshold fixed before the test. On the same station-days it caught 0 of 0, with 0 false alarms.

Swiss reference forecasts, each on the station-days where it is available:

| Forecast | station-days | its error (cm) | our model, same days (cm) | days with ≥ 10 cm measured | its error there (cm) | our model there (cm) |
|---|---|---|---|---|---|---|
| SLF new-snow map (class midpoint) | 88 | 0.00 | 0.00 | 0 | – | – |
| SLF avalanche bulletin | 88 | 0.00 | 0.00 | 0 | – | – |

The map only gives classes (1–10 cm, 10–20 cm …); its error uses the class midpoint. The bulletin covers 16–16 UTC and is written for avalanche terrain, not study plots; its second part is published 10 hours after our forecast.

This is a descriptive interim result. The hypotheses are decided in May 2027 with the pre-registered test.

Same timing rule = every forecast hour comes from a model run started at least 24 hours earlier, as for our model. ICON-CH1 is only available live from the newest allowed run.

## How did the model do in past winters?

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="abb/rueckblick_dunkel.svg">
  <img src="abb/rueckblick_hell.svg" alt="Error in three past winters" width="760">
</picture>

In three earlier winters (44,702 station-days), each predicted by a model that had seen neither that region nor that winter, our median forecast had a **16 % lower mean absolute error** than raw ICON-D2, in all 7 regions. Re-run for October–November 2026 with the frozen models: 14 % lower.

The same trade-off shows there: on the 3,138 station-days with at least 10 cm measured, the median reached 10 cm on 1,931 (484 false alarms), raw ICON-D2 on 2,343 (1,096 false alarms). The warning rule caught 2,398 with 1,067 false alarms.

## More

- [DETAILS.md](DETAILS.md) (German): method, past winters, autumn 2026 re-run, files and columns
- [live/prognosen.csv](live/prognosen.csv): every forecast per day, station and model, with the measurement
- [praeregistrierung/](praeregistrierung/): protocol, manifest and checksums of the frozen models

Data: measurements WSL Institute for Snow and Avalanche Research SLF (CC BY 4.0); weather models via [Open-Meteo](https://open-meteo.com) (CC BY 4.0) from DWD, ECMWF and MeteoSwiss; SLF new-snow map via MeteoSwiss; SLF avalanche bulletin (CC BY 4.0). A research project: not a warning and no substitute for the [avalanche bulletin](https://www.slf.ch).
