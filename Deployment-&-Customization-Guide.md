# Deployment & Customization Guide

Follow these steps to adapt the Unified AI Maintenance Engine to any manufacturing plant or deploy the interactive dashboard online.

## 1. Adding New Plant Machinery
Open `config/plant_assets.json` and append a new asset block with your machine's OEM limits:

```json
{
  "asset_id": "FURNACE-BLOWER-04",
  "name": "Firing Furnace Exhaust Blower",
  "criticality": "A",
  "base_pm_interval_hours": 600,
  "current_run_hours": 410,
  "limits": {
    "max_vibration_mm_s": 4.2,
    "max_temp_c": 75.0,
    "max_current_a": 19.0
  }
}
```

## 2. Expanding the Historical Repair Knowledge Base
Open `data/historical_repair_logs.csv` and add real or domain-specific breakdown records using these columns:
* `log_id`, `asset_type`, `symptom_description`, `root_cause`, `corrective_action`, `spare_part_used`, `mttr_mins`
* The NLP Corrective Assistant automatically indexes all new rows on startup.

## 3. Running Locally & Testing
```bash
# Install dependencies
pip install -r requirements.txt

# Run automated unit tests
pytest

# Run CLI report
python -m src.unified_orchestrator

# Launch interactive web dashboard
streamlit run app.py
```

## 4. Cloud Deployment (Streamlit Community Cloud)
1. Push all code to your public GitHub repository (`RAH333/unified-ai-maintenance-engine`).
2. Log into [Streamlit Community Cloud](https://streamlit.io) with GitHub.
3. Click **Create app**, select your repository, set branch to `main` and main file path to `app.py`, and click **Deploy**.
