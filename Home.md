Welcome to the unified-ai-maintenance-engine wiki!

# Welcome to the Unified AI Maintenance Engine Wiki

This Wiki documents the engineering architecture, machine learning models, and closed-loop maintenance logic powering the **Unified AI Maintenance Engine** (`unified-ai-maintenance-engine`).

## Core Philosophy: The Closed-Loop Maintenance Ecosystem
Traditional manufacturing plants run Preventive (PM), Predictive (PdM), and Corrective (CM) maintenance in separate silos. This system unifies all three into a single intelligent feedback loop:

1. **[[System Architecture & Data Flow]]** – How IoT telemetry flows from sensors into ML models and maintenance schedules.
2. **[[AI Models & Reliability Math]]** – Deep dive into Isolation Forest, Random Forest, RUL estimation, and TF-IDF NLP retrieval.
3. **[[Deployment & Customization Guide]]** – How to configure new plant machinery, tune sensor thresholds, and deploy on Streamlit Cloud.

## Quick Impact Summary
* **Predictive → Preventive Ripple:** Early anomaly alerts automatically shorten PM intervals before a breakdown occurs.
* **Predictive → Corrective Ripple:** Fault detections trigger instant NLP searches across historical repair logs to recommend exact Root Cause Analysis (RCA) steps and spare parts, cutting **MTTR (Mean Time To Repair)**.
