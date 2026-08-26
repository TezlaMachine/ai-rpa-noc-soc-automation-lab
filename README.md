# AI RPA NOC/SOC Automation Tool V.01

**AI-powered RPA lab using PyAutoGUI and PyTorch to automate NOC/SOC dashboard monitoring, classify alert states, generate incident reports, and collect operational evidence.**

This project is designed as a professional portfolio lab for roles such as:

- NOC Analyst
- SOC Analyst Junior
- Network Support Engineer
- Cybersecurity Support Analyst
- Infrastructure Monitoring Specialist
- Technical Support Engineer
- Python Automation Junior

---

## Why this project exists

Many support, NOC and SOC teams still perform repetitive visual checks on dashboards, alerts and tools. This lab demonstrates how to automate part of that workflow using:

- **PyAutoGUI** for desktop automation and screenshot capture.
- **PyTorch** for visual alert-state classification.
- **Python** for incident generation, logging and evidence collection.
- **Streamlit** for an operational dashboard.
- **Markdown reports** for NOC/SOC-style documentation.

---

## Architecture

```txt
[Dashboard / Alert Screen]
        ↓
[PyAutoGUI Capture]
        ↓
[Image Preprocessing]
        ↓
[PyTorch Classifier]
        ↓
[Incident Decision Engine]
        ↓
[Evidence + Logs + Markdown Reports]
        ↓
[Streamlit Dashboard]
```

See: [`docs/architecture.md`](docs/architecture.md)

---

## Current MVP

The initial version includes:

- Synthetic dashboard image generator.
- Alert-state classes: `normal`, `warning`, `critical`, `unknown`.
- PyTorch CNN classifier scaffold.
- Prediction pipeline.
- Incident report generator.
- Evidence folders.
- Streamlit dashboard.
- Tests.
- GitHub Actions workflow.
- Documentation for ethical use and model limitations.

---

## Evidence

### Synthetic dashboard examples

Normal state:

![Normal dashboard](evidence/screenshots/sample-normal.png)

Warning state:

![Warning dashboard](evidence/screenshots/sample-warning.png)

Critical state:

![Critical dashboard](evidence/screenshots/sample-critical.png)

### Generated incident report

See: [`evidence/incidents/INC-001-critical-alert.md`](evidence/incidents/INC-001-critical-alert.md)

### Metrics sample

See: [`evidence/metrics/model-metrics.json`](evidence/metrics/model-metrics.json)

---

## Quick Start

### 1. Clone

```bash
git clone https://github.com/TezlaMachine/ai-rpa-noc-soc-automation-lab.git
cd ai-rpa-noc-soc-automation-lab
```

### 2. Create virtual environment

```bash
python -m venv .venv
source .venv/bin/activate
```

On Windows:

```powershell
python -m venv .venv
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Generate synthetic dataset

```bash
python scripts/generate_synthetic_dataset.py
```

### 5. Train model

```bash
python src/ai/train_model.py
```

### 6. Predict alert state

```bash
python src/ai/predict_alert_state.py --image evidence/screenshots/sample-critical.png
```

### 7. Run dashboard

```bash
streamlit run src/dashboard/streamlit_app.py
```

---

## Demonstrated Skills

| Area | Evidence |
|---|---|
| RPA automation | PyAutoGUI capture module |
| AI classification | PyTorch CNN model |
| NOC/SOC workflow | Incident generation and triage |
| Evidence collection | Screenshots, logs, reports |
| Documentation | Architecture, runbook, model card |
| Testing | Unit tests |
| CI/CD basics | GitHub Actions |
| Remote-readiness | Reproducible setup and English documentation |

---

## Ethical Use

This project is intended for **defensive automation, authorized labs, monitoring workflows, dashboard validation and incident evidence collection**.

It is not designed for unauthorized access, evasion, abuse, credential theft, spam, platform manipulation or bypassing security controls.

See: [`docs/ethical_use.md`](docs/ethical_use.md)


## Copyright

Copyright (c) 2026 Tezla IA / David Vallejo.

All rights reserved unless a separate license is added.
