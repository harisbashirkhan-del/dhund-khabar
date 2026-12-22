# Dhund-Khabar AI

Winter smog (PM2.5 & US AQI) forecasting dashboard for Lahore and Peshawar using Random Forest models (24h, 48h, 72h horizons) and Streamlit.

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate  # Windows
pip install -r requirements.txt
```

## Run

```bash
# Build features and train models
python -m src.pipeline
python scripts/train_all.py

# Launch dashboard
streamlit run app.py
```

## Test

```bash
pytest
```

## Structure

- `app.py` — Streamlit dashboard
- `src/` — Data pipeline, models, alerts, charts, live data
- `scripts/` — Data audit and training scripts
- `tests/` — Unit tests
