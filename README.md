# Dhund-Khabar AI (دُھند خبر)

A machine learning project that forecasts winter smog (**PM2.5** and **US AQI**) for **Lahore** and **Peshawar** **24, 48, and 72 hours ahead**.

## What It Does

- **Leakage-free feature pipeline:** Builds lag, rolling, weather, and time-based features from hourly air-quality data (2022–2026) using past observations only.
- **Multi-horizon forecasting:** Trains Random Forest models on 2022–2024 data and evaluates them on 2025–2026 against persistence, Linear Regression, and Gradient Boosting baselines using a strict time-based split.
- **EPA tier alerts:** Maps predicted US AQI values to standard US EPA air-quality tiers with health advisories (respiratory guidance, school status, and industrial curfew notes).
- **Interactive Streamlit dashboard:** Displays city forecasts, pollutant readouts (PM2.5, PM10, NO₂, CO), model comparisons, live air-quality fetching, and a What-If Simulation Lab.
