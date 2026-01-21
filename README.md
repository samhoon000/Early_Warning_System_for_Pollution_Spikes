---

# Early Warning System for Urban Pollution Spikes

## Overview

This project implements a machine learning–based early warning system to predict the **maximum NO₂ (Nitrogen Dioxide) concentration in the next 24 hours** using historical air pollution and weather data.

Instead of focusing on current air quality, the system forecasts **worst-case pollution levels**, enabling proactive public-health and urban-planning decisions.

---

## Problem Statement

Urban air pollution is highly dynamic and non-linear. Sudden pollution spikes pose serious health risks, yet most monitoring systems provide only real-time readings.

**Objective:**
Predict how severe air pollution will become in the next 24 hours.

---

## Methodology

The problem is formulated as a **time-series regression task**.

### Target Variable

* Maximum NO₂ concentration observed in the next 24 hours

### Input Features

Only historical and present information is used:

* Lagged pollution values (1, 3, 6, 12, 24 hours)
* Spike indicators (change compared to 24 hours ago)
* Weather variables (temperature, humidity)
* Temporal features (hour of day, month)

This setup avoids data leakage and mirrors real-world forecasting conditions.

---

## Dataset

* **Source:** UCI Air Quality Dataset
* **Frequency:** Hourly observations

### Key Variables

* Pollutants: NO₂, NOx, CO, C6H6
* Weather: Temperature, Relative Humidity, Absolute Humidity

---

## Models Used

### Linear Regression (Baseline)

* Used as a benchmark model
* Performed poorly due to strong non-linear pollution dynamics

### Random Forest Regressor (Final Model)

* Captures complex non-linear relationships
* Robust to noise and sudden pollution spikes
* Well-suited for environmental time-series data

---

## Model Performance

| Metric | Value         |
| ------ | ------------- |
| MAE    | ~32 NO₂ units |
| R²     | ~0.11         |

### Interpretation

* Air pollution is inherently stochastic, leading to modest R² values
* MAE indicates useful predictive accuracy for early warning
* Random Forest significantly outperforms linear regression

---

## Key Insights

* Pollution spikes are driven by temporal trends rather than single observations
* Sudden increases in pollution are strong indicators of future risk
* Tree-based models outperform linear models for air-quality forecasting

---

## Real-World Impact

* Enables early warnings for hazardous pollution periods
* Supports preparedness planning for hospitals and city authorities
* Encourages data-driven air-quality management

---

## Future Work

* Incorporate wind speed and wind direction
* Add traffic and holiday indicators
* Experiment with gradient boosting models (XGBoost, LightGBM)
* Deploy as an interactive dashboard

---

## Conclusion

This project demonstrates how machine learning can be applied to environmental data to generate **actionable, forward-looking insights**.

Predicting pollution spikes in advance can help reduce health risks and improve urban resilience.

---
