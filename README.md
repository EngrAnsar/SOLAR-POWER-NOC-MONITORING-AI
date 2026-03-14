# ☀️ Solar Power Plant NOC Monitoring System

AI-powered **Solar Power Plant Monitoring Dashboard** designed for **Network Operations Center (NOC)** environments.  
This system continuously monitors solar plant telemetry, detects faults using machine learning, and generates alarms for operational abnormalities.

Built with **Python, Streamlit, and Machine Learning**, the system simulates real-world monitoring used in utility-scale solar farms.

---

# 🚀 Features

- 📡 **Real-Time Solar Plant Monitoring**
- ⚠️ **Automatic Fault Detection using AI**
- 🔔 **Alarm Generation for Operational Issues**
- 📊 **NOC Dashboard for Plant Operators**
- 📈 **Telemetry Visualization**
- 🧠 **Machine Learning Anomaly Detection**
- 🔄 **Continuous Monitoring Loop**

---

# 🏗 System Architecture
---
Solar Sensors / SCADA Data
│
▼
Telemetry Data Stream
│
▼
AI Fault Detection Model
│
▼
Alarm Engine
│
▼
NOC Monitoring Dashboard
---

---

# 🧠 Machine Learning Model

The system uses **Isolation Forest** for anomaly detection.

Model detects abnormalities such as:

- Sudden power drops
- Temperature anomalies
- Voltage irregularities
- Inverter overheating
- Operational faults

---

# 📊 Monitored Parameters

| Parameter | Description |
|--------|--------|
| Irradiance | Solar radiation received by panels |
| Panel Temperature | Temperature of PV modules |
| Inverter Temperature | Inverter operational temperature |
| Power Output | Generated power from solar plant |
| Voltage | Electrical system voltage |
| Current | Electrical current output |

---

# 📁 Project Structure
solar-noc-monitor/
│
├── app.py
├── requirements.txt
├── solar_fault_model.pkl
└── sample_solar_data.csv
---

---

# ⚙️ Installation

Clone the repository

```
bash
git clone https://github.com/yourusername/solar-noc-monitor.git
cd solar-noc-monitor
---
streamlit run app.py
---
Deploy on Hugging Face

Create a Hugging Face Space

Select Streamlit SDK

Upload the following files:
app.py
requirements.txt
solar_fault_model.pkl
sample_solar_data.csv
---
Dashboard Capabilities

The NOC dashboard displays:

Solar irradiance

Panel temperature

Power generation

System voltage & current

Fault alerts

Alarm history

Operators can quickly identify:

System faults

Performance drops

Operational abnormalities
---
Future Improvements

Possible research extensions:

Weather API integration

Solar power forecasting (LSTM)

Transformer-based fault detection

Predictive maintenance models

SCADA integration

Digital twin of solar power plant

Reinforcement learning optimization
---

🧰 Technology Stack

Python

Streamlit

Pandas

NumPy

Scikit-learn

Joblib
---

👨‍💻 Author

Engr Ansar
AI & Energy Systems Researcher
PhD Energy Engineering
---

📜 License

This project is open-source and available under the MIT License.
