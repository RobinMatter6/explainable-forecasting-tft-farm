# Influence of Weather Data on Forecasting Visitor Numbers at Tourist Hotspots in Lucerne

This is the code and documentation for my Bachelor's thesis at HSLU, finished in January 2025. Ramón Christen supervised it, Arcade Solutions AG provided the visitor data and computing resources, and MeteoSwiss provided the weather data.

The full thesis is available [here as a PDF](docs/BAA_Dokumentation.pdf) (too large for the GitHub preview, please download).

## What it is about

Adding external (exogenous) variables to a time-series model can improve its forecasts, but not every variable helps. This thesis uses weather data and visitor counts from five locations in Lucerne to study which variables are useful, and whether two very different methods agree on their relevance:

- **Temporal Fusion Transformer (TFT):** An explainable deep learning forecasting model by Google Research. Its variable relevance is relative to the other input features.
- **Forward Aligned Relevance Metric (FARM):** A statistical algorithm developed at HSLU that measures the relevance of one variable for a target over time.

### Research questions

1. Do weather data contain significant features that help to predict visitor numbers at tourist hotspots in Lucerne?
2. How much do exogenous variables improve the forecasts of a TFT model?
3. Can the time-dependent relevance derived from the TFT also be found with the FARM algorithm?

## Results

**Weather and visitors:** Air temperature, precipitation and sunshine duration show time-dependent relationships with visitor numbers. Rainy, cold and overcast weather generally means fewer visitors. Schwanenplatz is an exception at certain times, possibly because it is a transport hub.

**Forecast quality:** In a first test, TFT models given all weather variables at once performed clearly worse than models without any. Each variable was therefore tested separately. The table shows the mean absolute error (MAE, lower is better):

| Weather variable | 8 h forecast (1 day of context) | 24 h forecast (1 week of context) |
|---|---:|---:|
| None (baseline) | 0.59 | 0.19 |
| Precipitation duration | **0.16** | **0.18** |
| Wind speed | 0.19 | **0.18** |
| Sunshine duration | 0.26 | 0.38 |
| Absolute humidity | 0.40 | 0.19 |
| Air temperature | 0.57 | 1.35 |
| Air pressure | 0.98 | 0.92 |

Precipitation duration and wind speed helped in both setups, most clearly with the shorter context. Air pressure made both forecasts worse, and air temperature made the 24 h forecast much worse.

**TFT compared with FARM:** Although the two methods work very differently, they often detected similar daily and weekly relevance patterns:

- **Air temperature:** Both show increased relevance in the morning, around 7:00 to 8:00, and a second peak later in the evening or at night.
- **Air pressure:** On an average day, both reach their low point in the evening, only one hour apart (19:00 and 20:00), and relevance rises from there.
- **Sunshine duration:** Both follow a similar course over the first days of the week.

<img src="docs/images/tft_farm_air_temperature_week.png" alt="TFT and FARM relevance of air temperature over an average week" width="420">

*Relevance of air temperature over an average week, FARM and TFT (labels in German)*

These shared patterns are a promising starting point for further research. The R² values are negative for all variables (-0.80 to -1.06), but R² compares the curves hour by hour, so it penalises a similar pattern that is delayed. In some cases the trends also ran in opposite directions. A comparison that allows for time shifts would be a useful next step.

## Data

| Data | Source | In this repository |
|---|---|---|
| Visitor counts from WiFi sensors, every 12 min, Feb 2023 to Sep 2024 | Arcade Solutions AG | No |
| Weather measurements, every 10 min | MeteoSwiss (IDAWEB) | Yes, in `Data_preprocessing/exogen_data/` |

Locations: Kapellbrücke, Löwendenkmal, Hertensteinstrasse, Schwanenplatz and Rathausquai.

## Repository structure

| Path | Content |
|---|---|
| `Data_preprocessing/` | Cleans, resamples and merges visitor and weather data |
| `Data_analysing/` | Exploratory analysis and the resulting correlation plots |
| `TFT/` | TFT code based on Google Research, with a custom `visitors` data formatter, trained models, evaluation and relevance plots |
| `FARM/` | Runs FARM from Python (via `rpy2`) or R, with relevance plots and results |
| `PyTorch_forecasting_TFT_attempt/` | Early attempt with PyTorch Forecasting, later dropped in favour of the original implementation |
| `docs/` | Thesis and [sprint meeting notes](docs/Sprint_Protokolle.md) (both in German) |

## Running the code

The repository documents the thesis and **cannot be run end to end as is**:

- The visitor data (`BesucherMessungExport.csv`) is not included.
- The FARM R source files are not included, because it was unclear whether they may be published.
- Some scripts contain paths specific to the original environment, such as `/opt/BAA/FARM`.

The TFT code was run with Python 3.7, TensorFlow 1.5 and CUDA on a machine with 8 GPUs.

## Acknowledgements

The TFT implementation is based on the [Google Research repository](https://github.com/google-research/google-research/tree/master/tft), whose files are licensed under Apache 2.0. Thanks to Arcade Solutions AG for the visitor data and computing resources, and to MeteoSwiss for the weather data.
