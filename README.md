# iot-air-quality-ml

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ornobofficial/iot-air-quality-ml/blob/main/notebooks/01_air_quality.ipynb)

Machine learning pipeline for air quality monitoring on IoT devices: data cleaning, exploratory analysis, anomaly detection, clustering and forecasting. It is the air quality module of an ESP32-S3 robot that will use a 21VOC gas sensor and a green/red light to signal good or bad air.

## What this repo does
The pipeline is developed on the public Beijing PM2.5 dataset, so it can be tested before the robot hardware exists. The same steps are meant to be re-run later on real readings logged from the robot's VOC sensor.

## Key results (Beijing PM2.5, 2010-2014)
| Step | Result |
|---|---|
| Data | 43,824 hourly rows; 2,067 PM2.5 values missing (4.7%), 1,487 still missing after filling gaps of up to 6 hours |
| Correlations (Spearman) | PM2.5 vs wind speed -0.36, vs dew point +0.30, vs pressure -0.14, vs temperature 0.01 |
| Air quality categories | 29.0% of hours Good; 48.5% Unhealthy (sensitive) or worse (hourly values vs China AQI breakpoints, approximate) |
| Anomaly detection (Isolation Forest) | 423 of 42,281 hours flagged at 1% contamination |
| Clustering (KMeans) | k=2 best, silhouette 0.359 (weak separation); clusters follow weather regime, not PM2.5 level |
| Forecast (ARIMA(2,0,0), 1 day ahead, test year 2014) | RMSE 70.35, MAE 47.41 (yesterday's value: 74.61 / 52.56; training mean: 81.32 / 59.35) |

![ARIMA forecast](results/05_arima_forecast.png)

## Repository layout
- `notebooks/01_air_quality.ipynb`: the full pipeline, run top to bottom
- `results/`: all plots (.png) and metric tables (.csv), prefixed 01-05 in pipeline order
- `data/beijing_pm25_clean.csv`: cleaned dataset (the notebook downloads the original itself)
- `docs/decisions.md`: design choices, limitations and integration notes

## How to run
Click the Open in Colab badge and use Runtime > Run all. A CPU runtime is enough. The notebook downloads the dataset automatically.Library versions used for the reported results are in requirements.txt (Google Colab, CPU runtime).

## Limitations
- The data is outdoor PM2.5 from Beijing, not indoor VOC. It demonstrates the method, not VOC thresholds.
- The anomaly detection has no ground-truth labels, so the flagged hours are unusual events, not verified errors.
- The ARIMA test covers one year, predicting one day ahead; it underestimates pollution spikes.

## Data and credits
Beijing PM2.5 dataset from the UCI Machine Learning Repository (Liang et al., 2015). Check the dataset page for the exact citation and license before reuse.

## License
MIT
