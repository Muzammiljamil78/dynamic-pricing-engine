```
╔═══════════════════════════════════════════════════════════════╗
║                                                               ║
║    ██████╗ ██╗   ██╗███╗   ██╗ █████╗ ███╗   ███╗██╗ ██████╗ ║
║    ██╔══██╗╚██╗ ██╔╝████╗  ██║██╔══██╗████╗ ████║██║██╔════╝ ║
║    ██║  ██║ ╚████╔╝ ██╔██╗ ██║███████║██╔████╔██║██║██║      ║
║    ██║  ██║  ╚██╔╝  ██║╚██╗██║██╔══██║██║╚██╔╝██║██║██║      ║
║    ██████╔╝   ██║   ██║ ╚████║██║  ██║██║ ╚═╝ ██║██║╚██████╗ ║
║    ╚═════╝    ╚═╝   ╚═╝  ╚═══╝╚═╝  ╚═╝╚═╝     ╚═╝╚═╝ ╚═════╝ ║
║                                                               ║
║    ██████╗ ██████╗ ██╗ ██████╗██╗███╗   ██╗ ██████╗           ║
║    ██╔══██╗██╔══██╗██║██╔════╝██║████╗  ██║██╔════╝           ║
║    ██████╔╝██████╔╝██║██║     ██║██╔██╗ ██║██║  ███╗          ║
║    ██╔═══╝ ██╔══██╗██║██║     ██║██║╚██╗██║██║   ██║          ║
║    ██║     ██║  ██║██║╚██████╗██║██║ ╚████║╚██████╔╝          ║
║    ╚═╝     ╚═╝  ╚═╝╚═╝ ╚═════╝╚═╝╚═╝  ╚═══╝ ╚═════╝          ║
║                                                               ║
║         🤖 AI-Powered Dynamic Pricing Engine v1.0             ║
║         for E-Commerce Marketplaces (50,000+ SKUs)            ║
║                                                               ║
╚═══════════════════════════════════════════════════════════════╝
```

# Dynamic Pricing Engine

An end-to-end **AI-powered dynamic pricing engine** for e-commerce marketplaces. Continuously adjusts prices based on demand signals, inventory levels, competitor pricing, and temporal patterns to maximize revenue.

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        DYNAMIC PRICING ENGINE                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌──────────┐   ┌────────────┐   ┌───────────────┐   ┌──────────────┐ │
│  │ Synthetic │──>│  Feature   │──>│  XGBoost /    │──>│   Price      │ │
│  │   Data    │   │ Engineering│   │  DQN Agent    │   │  Blender     │ │
│  │ Generator │   │  Pipeline  │   │  (ML Models)  │   │ + Guardrails │ │
│  └──────────┘   └────────────┘   └───────────────┘   └──────┬───────┘ │
│                                                              │         │
│                                                              ▼         │
│  ┌──────────┐   ┌────────────┐   ┌───────────────┐   ┌──────────────┐ │
│  │  Kafka   │──>│   Event    │──>│   FastAPI      │──>│  Streamlit   │ │
│  │ Producer │   │  Consumer  │   │  Pricing API   │   │  Dashboard   │ │
│  │ (Events) │   │ (Updates)  │   │  (Port 8000)   │   │ (Port 8501)  │ │
│  └──────────┘   └────────────┘   └───────────────┘   └──────────────┘ │
│                                                              │         │
│  ┌──────────┐                    ┌───────────────┐          │         │
│  │Competitor│───────────────────>│  Prometheus   │<─────────┘         │
│  │  API     │                    │  + Grafana    │                     │
│  │(Port 8001│                    │  Monitoring   │                     │
│  └──────────┘                    └───────────────┘                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 🛠️ Tech Stack

| Layer              | Technology                                |
|--------------------|-----------------------------------------|
| **ML Models**      | XGBoost, Random Forest, scikit-learn     |
| **RL Agent**       | Stable-Baselines3 (DQN), Gymnasium       |
| **Hyperparameter** | Optuna (Bayesian optimization)           |
| **API**            | FastAPI + Uvicorn                        |
| **Streaming**      | Apache Kafka + Zookeeper                 |
| **Dashboard**      | Streamlit + Plotly                        |
| **Monitoring**     | Prometheus + Grafana                     |
| **Data**           | Pandas, NumPy, SQLite                    |
| **Containers**     | Docker + Docker Compose                  |
| **Cloud**          | AWS EC2 (Free Tier) + S3                 |

---

## 🚀 Quickstart

### Prerequisites
- Python 3.10+
- Docker & Docker Compose (for Kafka/monitoring)

### 1. Install Dependencies
```bash
pip install -r requirements.txt
```

### 2. Generate Data & Train Models
```bash
python src/data_generator.py    # Generate 200K rows → data/raw/
python src/features.py          # Feature engineering → data/processed/
python src/train.py             # Train RF + XGBoost → models/
python src/evaluate.py          # Revenue simulation & metrics
python rl/dqn_pricing.py        # Train DQN agent → models/
```

### 3. Start Services
```bash
# Start APIs
uvicorn api.main:app --port 8000 &
uvicorn src.competitor_api:app --port 8001 &

# Start Dashboard
streamlit run dashboard/app.py

# (Optional) Start Kafka streaming
cd streaming && docker-compose up -d
python streaming/kafka_producer.py &
python streaming/kafka_consumer.py
```

### 4. Docker Compose (All Services)
```bash
docker-compose up -d
# Visit: http://localhost:8501 (Dashboard)
```

---

## 📡 API Examples

### Single Price Prediction
```bash
curl -X POST http://localhost:8000/predict \
  -H "Content-Type: application/json" \
  -d '{
    "product_id": 42,
    "base_cost": 100.0,
    "inventory_level": 150,
    "demand_score": 0.7,
    "hour": 14,
    "day_of_week": 3,
    "is_weekend": false,
    "is_holiday": false,
    "category": "Electronics"
  }'
```

### Batch Prediction
```bash
curl -X POST http://localhost:8000/predict/batch \
  -H "Content-Type: application/json" \
  -d '{
    "products": [
      {"product_id": 1, "base_cost": 50, "inventory_level": 100, "demand_score": 0.6, "hour": 10, "day_of_week": 1, "is_weekend": false, "is_holiday": false, "category": "Fashion"},
      {"product_id": 2, "base_cost": 200, "inventory_level": 5, "demand_score": 0.9, "hour": 20, "day_of_week": 5, "is_weekend": true, "is_holiday": false, "category": "Electronics"}
    ]
  }'
```

### Health Check
```bash
curl http://localhost:8000/health
```

---

## 📊 Performance

| Model          | MAE ($) | RMSE ($) | Revenue Uplift | Stockout Reduction | Latency  |
|----------------|---------|----------|----------------|--------------------|----------|
| Random Forest  | ~12.0   | ~18.0    | —              | —                  | <50ms    |
| XGBoost        | <8.0    | ~12.0    | 10-20%         | ~15%               | <30ms    |
| DQN Agent      | —       | —        | 8-15%          | ~20%               | <10ms    |
| Price Blender  | —       | —        | 12-22%         | ~18%               | <100ms   |

---

## 🧠 Reinforcement Learning

The DQN pricing agent learns optimal pricing strategies through trial-and-error:

- **State**: Current price, competitor price, inventory, demand, time features (8 dims)
- **Actions**: 21 price multipliers (0.80× to 1.20×)
- **Reward**: Revenue - stockout penalty - price volatility penalty
- **Training**: 200,000 timesteps with experience replay

The agent learns to:
- Raise prices during high-demand periods
- Match or undercut competitors when demand is low
- Apply scarcity premiums for low-inventory products
- Smooth price changes to avoid customer friction

---

## 🔧 Business Rules (Guardrails)

| Rule                      | Logic                              |
|---------------------------|------------------------------------|
| Minimum margin            | Never below `base_cost × 1.05`     |
| Maximum markup             | Never above `base_cost × 3.00`     |
| Low inventory premium     | `<10 units → price × 1.15`        |
| Flash sale response       | `Detected → price × 0.85`         |
| Competitor blending       | `0.7 × ML + 0.3 × competitor`     |

---

## 📁 Project Structure

```
dynamic-pricing/
├── data/
│   ├── raw/pricing_data.csv          # 200K synthetic rows
│   └── processed/                     # Featured, split data
├── notebooks/01_eda.ipynb             # Exploratory analysis
├── src/
│   ├── data_generator.py             # Synthetic data creation
│   ├── features.py                   # Feature engineering
│   ├── train.py                      # RF + XGBoost training
│   ├── evaluate.py                   # Revenue simulation
│   ├── competitor_api.py             # Mock competitor feed
│   └── price_blender.py              # ML + competitor blending
├── streaming/
│   ├── kafka_producer.py             # Market event publisher
│   ├── kafka_consumer.py             # Price update consumer
│   └── docker-compose.yml            # Kafka infrastructure
├── api/
│   ├── main.py                       # FastAPI pricing API
│   ├── schemas.py                    # Pydantic models
│   └── Dockerfile
├── dashboard/app.py                   # Streamlit dashboard
├── rl/dqn_pricing.py                  # Deep Q-Learning agent
├── models/                            # Trained model artifacts
├── monitoring/                        # Prometheus + Grafana
├── deployment/                        # AWS scripts
├── tests/test_api.py                  # API tests
├── docker-compose.yml                 # Full stack compose
├── requirements.txt
└── README.md
```

---

## 🧪 Testing

```bash
pytest tests/ -v
```

Tests cover:
- ✅ Health endpoint
- ✅ Single product prediction
- ✅ Batch prediction (10 products)
- ✅ Price guardrail enforcement
- ✅ Flash sale endpoint
- ✅ Input validation (422 errors)

---

## ☁️ AWS Deployment

```bash
# Deploy to EC2 Free Tier
bash deployment/aws_deploy.sh

# Sync models to S3
python deployment/s3_sync.py upload
```

Services accessible at:
- **Pricing API**: `http://<PUBLIC_IP>:8000`
- **Dashboard**: `http://<PUBLIC_IP>:8501`
- **Kafka UI**: `http://<PUBLIC_IP>:8080`
- **Grafana**: `http://<PUBLIC_IP>:3000`

---

## 🔮 Future Work

- 🧠 **LLM-Based Personalized Pricing** — Use language models to factor in user behavior and preferences
- 🔗 **Graph Neural Networks** — Model product substitutes and complements for cross-product pricing
- 📈 **A/B Testing Framework** — Automated price experimentation with statistical significance testing
- 🌍 **Multi-Region Pricing** — Geo-specific pricing with currency and purchasing power adjustments
- ⚡ **Real-time Feature Store** — Redis/Feast integration for sub-millisecond feature serving
- 🔄 **Online Learning** — Continuous model retraining on incoming sales data

---

## 📄 License

MIT License — See [LICENSE](LICENSE) for details.

---

*Built with ❤️ for e-commerce marketplaces that want to stop leaving money on the table.*
