# System Architecture & Data Flow

The Unified AI Maintenance Engine connects physical machine telemetry with actionable maintenance workflows through four modular layers.

## End-to-End Pipeline Flow

```text
[IoT Telemetry / Sliders] ──▶ [Predictive AI Engine (PdM)]
  (Vibration, Temp, Amps)            │
                                     ├──▶ Risk Level = 0 (Healthy) ──▶ [Routine PM Schedule]
                                     │
                                     └──▶ Risk Level >= 1 (Warning/Critical)
                                                 │
                                                 ├──▶ [Dynamic PM Scheduler] (Tightens PM Interval)
                                                 └──▶ [Corrective AI Assistant] (Fetches RCA & Spares)
```

## Module Responsibilities
* **`config/plant_assets.json`:** Stores asset metadata, criticality ratings (`A`, `B`, `C`), run-hour counters, and ISO/OEM sensor threshold limits.
* **`src/data_simulator.py`:** Synthesizes realistic multi-state telemetry datasets (`Healthy`, `Warning`, `Critical`) for training and benchmarking.
* **`src/predictive_ai_engine.py`:** Runs dual-stage anomaly detection and multi-class health classification.
* **`src/preventive_scheduler.py`:** Recalculates remaining operating hours until next Preventive Maintenance based on live AI risk scores.
* **`src/corrective_assistant.py`:** Matches live fault symptoms against `data/historical_repair_logs.csv` to guide technicians during repairs.
* **`src/unified_orchestrator.py` & `app.py`:** Coordinates CLI batch reporting and the interactive Streamlit web dashboard.
