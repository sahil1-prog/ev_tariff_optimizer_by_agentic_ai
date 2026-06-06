# ⚡ ev_tariff_agentic_ai_optimizer

> **Agentic AI system that dynamically optimizes EV charging tariffs using demand forecasting, elasticity-aware surge/discount pricing, and adaptive closed-loop feedback — validated on real-world datasets.**

---

## 🔗 Live Demo

Open `app/index.html` via `python app/server.py` → [http://localhost:8000](http://localhost:8000)

---

## 📌 Overview

Flat-rate EV charging tariffs cause **peak-hour congestion** and **off-peak underutilization**. This project builds a self-improving agentic pipeline that:

- **Predicts** hourly EV charging demand using LightGBM regression
- **Prices** dynamically using elasticity-aware surge & discount logic
- **Learns** via a closed-loop monitoring agent that adjusts elasticity coefficients
- **Visualizes** everything in an interactive web simulation dashboard

---

## 🗂️ Project Structure

```
ev_tariff_agentic_ai_optimizer/
├── app/                        # Interactive web dashboard
│   ├── index.html              # Main UI
│   ├── style.css               # Dark-mode glassmorphism design
│   ├── main.js                 # Simulation engine + charts
│   ├── server.py               # Local HTTP server
│   └── data/                   # Pre-computed simulation JSON
├── notebooks/
│   └── agentic_ev_tariff_optimization.ipynb  # Full ML pipeline
├── outputs/                    # Simulation CSVs + charts
├── Datasets OP_26 Analytics/   # Raw datasets (ACN + UrbanEV)
└── OP_26 Analytics.pdf         # Final project report
```

---

## 📊 Datasets

| Dataset | Description | Size |
|---|---|---|
| **Caltech ACN-Data** | Real EV session data from USA workplace chargers (Apr–Dec 2018) | 30,000+ sessions |
| **Shenzhen UrbanEV (ST-EVCDP)** | Public charging pile occupancy grid, Shenzhen China | 24,798 piles |

---

## 🤖 Agentic Pipeline

```
[Demand Prediction Agent]  →  LightGBM R² up to 98.68%
         ↓
[Tariff Pricing Agent]     →  Surge (>80% util) / Discount (<30% util)
         ↓
[Monitoring & Learning Agent] → Adaptive elasticity feedback loop
```

### Key Results

| Metric | Value |
|---|---|
| UrbanEV Occupancy R² | **98.68%** |
| ACN Occupancy R² | **95.24%** |
| Off-Peak Volume Uplift | **+2.09%** |
| Avg Dynamic Price | **₹14.55/kWh** |
| Observed Elasticity | **0.229** |

---

## 🚀 Running Locally

```bash
# Clone the repo
git clone https://github.com/sahil1-prog/ev_tariff_agentic_ai_optimizer.git
cd ev_tariff_agentic_ai_optimizer

# Launch the dashboard
python app/server.py
# Open http://localhost:8000
```

For the Jupyter notebook:
```bash
pip install lightgbm pandas numpy scikit-learn matplotlib jupyter
jupyter notebook notebooks/agentic_ev_tariff_optimization.ipynb
```

---

## 🛠️ Tech Stack

| Layer | Tools |
|---|---|
| ML / Forecasting | Python, LightGBM, Pandas, NumPy, Scikit-learn |
| Dashboard | HTML5, CSS3 (Glassmorphism), Vanilla JS, Chart.js |
| Serving | Python `http.server` |
| Data | CSV (ACN sessions + UrbanEV grids) |

---

## 👤 Author

**Sahil** — Enrollment: 23115127  
Society of Business · EV Dynamic Tariff Optimization Project  
GitHub: [@sahil1-prog](https://github.com/sahil1-prog)

---

## 📄 License

MIT License — free to use, fork, and build upon.
