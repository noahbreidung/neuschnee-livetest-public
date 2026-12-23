# Probabilistic 24-hour new-snow forecasts for the Swiss Alps

[Project overview](README.md)

**A pre-registered live test, winter 2026/27.** Every morning before 06 UTC, a statistical post-processing model turns two numerical weather forecasts, ICON-D2 (DWD) and IFS (ECMWF), into a probabilistic forecast of the next 24 hours' new snow at 99 study plots of the WSL Institute for Snow and Avalanche Research SLF. The next morning the forecast is compared with the measurement. The models were frozen on 2 December 2026; forecasts issued from 3 December 2026 to 29 April 2027 are scored under rules fixed in advance.

> **Live status** (updated automatically after every run): forecast issued 23 Dec 2026, run started 05:12 UTC, on time · 19 scored days with a measurement so far

## Key results

| Evaluation | Station-days | Our model | Raw ICON-D2 | Difference |
|---|--:|--:|--:|--:|
| Hindcast of three winters (2024–2026); every forecast from a model that had seen neither that region nor that winter | 44,702 | 1.09 | 1.30 | **−16 %** |
| Re-run of October–November 2026 with the frozen models | 4,465 | 0.70 | 0.82 | **−14 %** |
| Live test since 3 Dec 2026, interim (19 days) | 1,748 | 1.46 | 1.89 | −23 % |

Mean absolute error of the forecast median in cm; both forecasts on the same station-days.

- **Consistent gain:** lower error than raw ICON-D2 in each of the 3 winters and each of the 7 regions (−7 % to −25 % by region).
- **Useful probabilities:** the forecast is a full predictive distribution. Its probability of at least 10 cm has a Brier skill score of 0.58 against the observed base rate; observed frequencies lie close to, but somewhat above, the forecast probabilities.
- **Weak spot, heavy snow:** on the 560 station-days with at least 30 cm measured, the median forecast averaged 21.4 cm against 39.5 cm measured (raw ICON-D2: 34.0 cm).

## Today's forecast

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/today_dark.svg">
  <img src="figures/today_light.svg" alt="Forecast medians by station elevation, and the stations with the highest forecast" width="760">
</picture>

Our model expects the most new snow at **Weissfluhjoch (2536 m)**: 6 cm, with an 80 % interval of 2 to 12 cm. Raw ICON-D2 gives 16 cm there, raw ICON-CH1 5 cm. At least 1 cm is expected at 32 of 99 stations, at least 10 cm at 0.

Yellow triangles: new snow from the SLF avalanche bulletin of yesterday 16 UTC, the newest at forecast time, converted to station elevation. It covers 16 to 16 UTC and is written for avalanche terrain, not study plots, so it is shown for orientation only.

## Live scoring so far

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/season_dark.svg">
  <img src="figures/season_light.svg" alt="Forecast vs. measurement per day" width="760">
</picture>

**Interim scores** (1,748 station-days on 19 days; every forecast on the same station-days):

| Forecast | Mean abs. error (cm) | Hits at ≥ 10 cm measured | False alarms at ≥ 10 cm |
|---|--:|--:|--:|
| **Our model (MOS), median** | 1.46 | 100 of 196 | 28 |
| MOS without own region, median | 1.54 | 98 of 196 | 32 |
| ICON-D2 (DWD), raw, same timing rule | 1.89 | 120 of 196 | 53 |
| ICON-CH1 (MeteoSwiss), raw, newer runs | 1.83 | 124 of 196 | 57 |
| IFS (ECMWF), raw, same timing rule | 2.26 | 133 of 196 | 109 |

**What this shows so far:**

- **Average error:** our model 1.46 cm, raw ICON-D2 with the same timing rule 1.89 cm (−23 % for our model), raw ICON-CH1 from newer runs 1.83 cm (−20 %). 530 of the 1,748 station-days had at least 1 cm of new snow.
- **Heavy snow:** on the 196 station-days with at least 10 cm measured, our median forecast reached 10 cm on 100, raw ICON-D2 on 120 and raw ICON-CH1 on 124. The median minimises the average error but stays below large amounts; it is not meant as a heavy-snow signal.
- **Warning rule** (separate evaluation: the predicted probability of ≥ 10 cm exceeds a threshold fixed before the test): 148 of 196 caught, 84 false alarms.

**When a lot of snow was measured** (196 station-days with at least 10 cm, 20 with at least 30 cm; a negative mean error means the forecast was too low):

| Forecast | Abs. error at ≥ 10 cm (cm) | Mean error at ≥ 10 cm (cm) | Abs. error at ≥ 30 cm (cm) | Mean error at ≥ 30 cm (cm) | Hits at ≥ 30 cm |
|---|--:|--:|--:|--:|--:|
| **Our model (MOS), median** | 7.31 | -5.58 | 16.20 | -16.20 | 1 of 20 |
| MOS without own region, median | 7.74 | -5.96 | 15.82 | -15.62 | 3 of 20 |
| ICON-D2 (DWD), raw, same timing rule | 8.57 | -1.32 | 12.51 | -4.82 | 10 of 20 |
| ICON-CH1 (MeteoSwiss), raw, newer runs | 8.23 | -0.97 | 11.70 | -3.14 | 11 of 20 |
| IFS (ECMWF), raw, same timing rule | 8.13 | -1.82 | 13.29 | -10.34 | 8 of 20 |

Swiss reference products, each on the station-days where it is available:

| Product | Station-days | Its error (cm) | Our model, same days (cm) | Station-days with ≥ 10 cm measured | Its error there (cm) | Our model there (cm) |
|---|--:|--:|--:|--:|--:|--:|
| SLF new-snow map (class midpoint) | 1,748 | 1.96 | 1.46 | 196 | 7.40 | 7.31 |
| SLF avalanche bulletin | 1,748 | 2.29 | 1.46 | 196 | 7.98 | 7.31 |

Neither product is designed for this comparison: the new-snow map only gives classes (1–10 cm, 10–20 cm …; scored at the class midpoint), and the avalanche bulletin covers 16 to 16 UTC, is written for avalanche terrain rather than study plots, and its second half is published 10 hours after our forecast.

These are descriptive interim numbers. The pre-registered hypotheses are tested once, after the season (May 2027).

*Same timing rule:* every forecast hour comes from a model run started at least 24 hours earlier, as for our model. Raw ICON-CH1 is shown from the newest allowed run, which gives it fresher input; for the pre-registered test it is rebuilt with the same timing rule.

## Past winters

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/hindcast_dark.svg">
  <img src="figures/hindcast_light.svg" alt="Mean absolute error in three past winters" width="760">
</picture>

Over three winters (44,702 station-days, February 2024 to April 2026) the median forecast had a mean absolute error of 1.09 cm, against 1.30 cm for raw ICON-D2 and 1.62 cm for raw IFS. Each forecast came from a model trained without that region and without that winter (21 folds). Re-run for October–November 2026 with the frozen models: 0.70 cm against 0.82 cm.

## How it works

- **Target:** new snow of the last 24 hours (HN_1D, cm), measured by observers every morning at 99 SLF study plots; forecast window 06 UTC to 06 UTC the next day.
- **Inputs:** hourly forecasts of ICON-D2 (DWD, about 2 km) and IFS (ECMWF, 0.25°), only from runs started at least 24 hours before each forecast hour, plus terrain descriptors from the Copernicus GLO-30 elevation model. No station measurements.
- **Model:** gradient-boosted trees (LightGBM) with a Bernoulli–Gamma output: the probability of new snow and a Gamma distribution of the amount. Point forecast: the median. Warning: P(≥ 10 cm) above a threshold fixed in advance.
- **Validation:** leave-one-region-out × leave-one-winter-out cross-validation; all comparisons paired on identical station-days, with a block bootstrap over calendar weeks.
- **Operations:** a private repository runs the forecast on GitHub Actions, started by an external scheduler at 04:47 and 05:12 UTC. It archives the inputs and the reference forecasts that are not archived elsewhere (MeteoSwiss ensembles, SLF new-snow map, SLF avalanche bulletin) and publishes the results here.

## Pre-registration

The protocol was frozen on 2 December 2026, before the first scored forecast. It fixes three hypotheses on the mean absolute error, tested once after the season with a paired block bootstrap over calendar weeks and Holm correction (α = 0.05):

- **H1:** the model evaluated per region by the variant that never saw that region (`mos_loro`) beats raw ICON-D2.
- **H2:** the operational model (`mos_gesamt`) beats raw ICON-CH1 (MeteoSwiss, 1 km).
- **H3:** the operational model beats raw ICON-D2.

## Sources and licences

- **Measurements:** WSL Institute for Snow and Avalanche Research SLF, CC BY 4.0, DOI `10.16904/envidat.408`.
- **Weather forecasts:** via Open-Meteo (CC BY 4.0), from the Deutscher Wetterdienst (ICON-D2), ECMWF (IFS, AIFS) and MeteoSwiss (ICON-CH1/CH2 and their ensembles).
- **SLF new-snow map:** SLF (OSHD), published on the MeteoSwiss snow page. **SLF avalanche bulletin:** SLF, CC BY 4.0.

This page presents research forecasts. Consult the official SLF avalanche bulletin for avalanche conditions.
