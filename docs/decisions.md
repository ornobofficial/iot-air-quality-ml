# Design decisions and notes

## Data
- Beijing PM2.5 (outdoor) is used as a proxy for developing the method. Target sensor: 21VOC (TVOC, formaldehyde, eCO2 equivalent, temperature, humidity; UART at 3.3 V).
- PM2.5 gaps of up to 6 hours were filled by linear interpolation. Longer gaps (longest 155 hours) were left missing rather than invented.

## Analysis
- Spearman correlation was used because PM2.5 is strongly skewed.
- Category shares apply China AQI 24-hour breakpoints to hourly values, so they are approximate.
- Isolation Forest: features were PM2.5, hourly change, dew point, temperature, pressure and wind speed (scaled), 200 trees, seed 42. The 1% contamination is a choice; 0.5% flagged 212 hours and 2% flagged 846.
- KMeans: k chosen by silhouette over k=2..6.
- ARIMA: daily mean PM2.5 (days with fewer than 18 valid hours left missing), log scale, trained on 2010-2013, tested on 2014 with one-day-ahead predictions. Order chosen by AIC with d=0 after an ADF test.

## Integration notes for the robot
- The ESP32-S3 reads the 21VOC sensor and drives the green/red light. Heavy analysis runs off-device, not on the ESP32.
- The green/red threshold should come from an indoor TVOC guideline plus the sensor's own logged data, not from the Beijing PM2.5 numbers. Verify the guideline value and the sensor's units before use.
- Future work: log real VOC data and rerun this pipeline; add wind speed or other inputs to the forecast.
