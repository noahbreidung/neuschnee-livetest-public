# Snowfall forecasting

This page briefly explains the project, its long-term goal, and what we have found so far. The [live benchmark](BENCHMARK.md) shows the latest 24-hour snowfall forecast for the Swiss Alps and how it compares with observations and other models.

## Long-term goal

We want to make useful snowfall forecasts for mountain ranges where few stations measure new snow. A weather model already provides a first estimate. We use past forecasts, terrain and station measurements to learn how to turn that estimate into a local prediction of both how much snow might fall and how uncertain that prediction is.

The long-term question is whether a model trained in regions with good station coverage can transfer to sparsely observed ranges, such as the Himalayas, with only a small local dataset for calibration.

## What we have found so far

### Training across eleven regions helps most when local data are scarce

We took turns treating each of eleven regions as the target region. We compared training on local stations alone with pretraining on the other ten regions and then training on the same local stations. Both approaches were tested at held-out stations in a winter excluded from training.

![Two CRPS curves. Local training falls from 0.677 at 2% to 0.590 at 100%. International pretraining plus local training falls from 0.611 at 0% to 0.585 at 100% and is lower at every comparable share.](figures/station-density-loss.svg)

The chart shows the **continuous ranked probability score (CRPS)**, a loss for the full probability forecast. The scores are geometric means across eleven regions, relative to the raw IFS snowfall estimate. Lower is better. At 0%, only the international model can be evaluated. At 100%, all eligible local training stations are used and the test stations are still held out.

- With **1–6 local training stations** (2% of those eligible), international pretraining reduced CRPS by **10.2%** on average (95% interval: 8.0–12.4%). The heavy-snow score (twCRPS from 20 cm) fell by **28.8%**.
- The CRPS advantage fell to **3.4%** at 10% local coverage and **0.9%** with all eligible local training stations.
- With no local training data, the international model roughly matched local-only training at 10% on average. In Norway and Japan, adding a few local stations helped the model adapt to different measurement methods.

![At 2% local training coverage, all eleven regions improved. The reduction ranged from 2.3% in Japan to 26.9% in Piedmont.](figures/station-density-regions.svg)

### Swiss Alps forecast benchmark

In retrospective tests across three winters, the forecast median had a mean absolute error of **1.09 cm**, compared with **1.30 cm** for raw ICON-D2 across the same 44,702 station-days. Heavy snowfall remains harder to predict. The live benchmark tracks new forecasts at 99 Swiss stations through winter 2026/27 under a preregistered protocol.
