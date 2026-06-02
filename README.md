# FraudMatrix-Banking-Grade-Fraud-Intelligence-Risk-Detection-Platform
# 🛡️ FraudMatrix — Banking-Grade Fraud Intelligence & Risk Detection Platform

[![Version](https://img.shields.io/badge/version-2.4.1-stable-green)](https://github.com/fraudmatrix/core)
[![Python](https://img.shields.io/badge/python-3.10%2B-blue)](https://python.org)
[![License](https://img.shields.io/badge/license-MIT-yellow)](LICENSE)
[![PCI-DSS](https://img.shields.io/badge/PCI--DSS-Level%201-red)](docs/compliance.md)

> Real-time fraud intelligence and risk detection platform for financial institutions — built for high-throughput transaction pipelines, regulatory compliance, and ML-powered anomaly scoring.

---

## ⚡ Key Metrics

| Metric | Value |
|--------|-------|
| Avg. scoring latency | < 8ms |
| Detection accuracy | 99.97% |
| Throughput | 50,000 transactions/sec |
| False positive rate | 0.02% |

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Quick Start](#quick-start)
- [Configuration](#configuration)
- [Detection Modules](#detection-modules)
- [API Reference](#api-reference)
- [Testing](#testing)
- [Deployment](#deployment)
- [Compliance](#compliance)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

FraudMatrix is an end-to-end fraud detection and prevention platform designed for banks, payment processors, and financial institutions. It combines real-time ML scoring, graph analytics, and a full case management workflow into a single deployable system.

**Tech Stack:** Python 3.10+, Apache Kafka, PostgreSQL, Redis, Docker, Kubernetes

---

## Features

- **Real-time scoring** — Sub-10ms transaction risk scores using ensemble ML models with streaming inference
- **Graph analytics** — Entity relationship graphs detect collusion rings and synthetic identity fraud
- **Case management** — Full investigation workflow with analyst dashboards, audit trails, and SAR generation
- **Core banking APIs** — Pre-built connectors for Temenos, Finacle, Oracle FLEXCUBE, and ISO 20022
- **Velocity engine** — Multi-dimensional velocity checks across 1s / 1m / 1h / 24h / 7d windows
- **AML screening** — OFAC, EU, and UN sanctions list screening with PEP and adverse media checks
- **Model monitoring** — Drift detection, champion/challenger testing, and automated retraining pipelines

---

## Architecture

```
┌─────────────┐    ┌──────────────┐    ┌─────────────┐    ┌─────────────┐    ┌──────────┐
│  Ingestion  │───▶│ Feature Store│───▶│  ML Engine  │───▶│  Decision   │───▶│   Ops    │
│             │    │              │    │             │    │   Layer     │    │          │
│ Kafka       │    │ Redis        │    │ XGBoost     │    │ Risk thresh │    │ Case mgmt│
│ REST API    │    │ Feast offline│    │ LSTM seqs   │    │ Policy eng  │    │ SAR exp  │
│ Webhook     │    │ 180+ features│    │ GNN identity│    │ Challenge   │    │ Model mon│
│ ISO 8583    │    │ Velocity bkts│    │ Rule engine │    │ Deny lists  │    │ Audit log│
└─────────────┘    └──────────────┘    └─────────────┘    └─────────────┘    └──────────┘
```

---

## Quick Start

### Prerequisites

- Python 3.10+
- Docker & Docker Compose
- Apache Kafka 3.x
- Redis 7+
- PostgreSQL 14+

### Installation

```bash
# Clone the repository
git clone https://github.com/fraudmatrix/core.git
cd core

# Install dependencies
pip install -r requirements.txt

# Set environment variables
export FM_DB_URL="postgresql://user:pass@localhost/fraudmatrix"
export FM_KAFKA_BROKERS="localhost:9092"
export FM_SECRET_KEY="your-secret-key"

# Start all services with Docker Compose
docker-compose up -d

# Run database migrations
python manage.py migrate
```

### Score your first transaction

```python
from fraudmatrix import FraudMatrix, Transaction

fm = FraudMatrix(api_key="your-api-key")

txn = Transaction(
    transaction_id="TXN-882991",
    amount=4299.50,
    currency="USD",
    merchant_id="MCH-4421",
    card_hash="sha256:ae7bc...",
    ip_address="203.0.113.44",
    device_fingerprint="dfp:9a2d..."
)

result = fm.score(txn)
print(result.risk_score)   # 0.87
print(result.signals)      # ["velocity_spike", "geo_anomaly"]
print(result.action)       # "BLOCK"
```

---

## Configuration

```yaml
# fraudmatrix.yaml

scoring:
  model_ensemble: ["xgb_v4", "lstm_seq_v2", "rule_engine"]
  risk_thresholds:
    block: 0.85
    review: 0.55
    challenge: 0.30
  latency_budget_ms: 10

velocity:
  windows: ["1s", "1m", "1h", "24h", "7d"]
  dimensions: ["card", "device", "ip", "merchant"]

features:
  realtime_store: redis
  offline_store: feast
  feature_count: 180

compliance:
  pci_dss: true
  data_residency: "EU"
  audit_retention_days: 2555   # 7 years

kafka:
  brokers: "localhost:9092"
  input_topic: "transactions.raw"
  output_topic: "transactions.scored"
  consumer_group: "fraudmatrix-scorer"

database:
  pool_size: 20
  max_overflow: 10
  echo: false
```

---

## Detection Modules

### 💳 Card Fraud
- CNP (card-not-present) fraud and anomaly detection
- Velocity checks across 1s / 1m / 1h / 24h windows
- BIN intelligence and issuer risk scoring
- 3DS authentication bypass detection
- Lost/stolen card pattern recognition

### 🧑‍💼 Identity Fraud
- Synthetic identity detection via Graph Neural Networks
- Account takeover behavioral signals
- Device fingerprint and IP reputation scoring
- Dark web credential exposure checks
- Biometric mismatch signals

### 🏦 AML Signals
- Structuring and smurfing pattern detection
- Sanctions list screening (OFAC, EU, UN)
- Correspondent banking risk scoring
- PEP (Politically Exposed Person) screening
- Adverse media monitoring

### 🕸️ Network Fraud
- Mule account network graph detection
- First-party fraud collusion ring identification
- Merchant-collusion signals
- Bust-out credit fraud patterns
- Organized retail crime network detection

---

## API Reference

### Score a Transaction

```http
POST /api/v1/score
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "transaction_id": "TXN-882991",
  "amount": 4299.50,
  "currency": "USD",
  "merchant_id": "MCH-4421",
  "card_hash": "sha256:ae7bc...",
  "ip_address": "203.0.113.44",
  "device_fingerprint": "dfp:9a2d..."
}
```

**Response**

```json
{
  "transaction_id": "TXN-882991",
  "risk_score": 0.87,
  "risk_level": "HIGH",
  "action": "BLOCK",
  "signals": ["velocity_spike", "geo_anomaly"],
  "latency_ms": 6.4,
  "model_version": "xgb_v4"
}
```

### Bulk Scoring

```http
POST /api/v1/score/batch
```

Supports up to 1,000 transactions per batch request.

### Case Management

```http
GET    /api/v1/cases
POST   /api/v1/cases
GET    /api/v1/cases/{case_id}
PATCH  /api/v1/cases/{case_id}
POST   /api/v1/cases/{case_id}/sar
```

---

## Testing

```bash
# Run full test suite
pytest tests/ -v --cov=fraudmatrix

# Run unit tests only
pytest tests/unit/ -v

# Run integration tests
pytest tests/integration/ -v --env=staging

# Run with synthetic transaction replay
python tools/replay.py --dataset data/synthetic_txns.jsonl

# Load test (requires locust)
locust -f tests/load/locustfile.py --host=http://localhost:8000
```

---

## Deployment

### Docker Compose (Development)

```bash
docker-compose up -d
```

### Kubernetes (Production)

```bash
# Apply manifests
kubectl apply -f deploy/k8s/

# Or use Helm
helm upgrade --install fraudmatrix ./charts/fraudmatrix \
  --set replicaCount=3 \
  --set scoring.gpuEnabled=true \
  --set kafka.brokers="kafka-broker:9092" \
  --namespace fraudmatrix
```

### Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `FM_DB_URL` | PostgreSQL connection string | ✅ |
| `FM_KAFKA_BROKERS` | Kafka broker addresses | ✅ |
| `FM_SECRET_KEY` | Application secret key | ✅ |
| `FM_REDIS_URL` | Redis connection string | ✅ |
| `FM_HSM_ENDPOINT` | HSM endpoint for key management | Production |
| `FM_MODEL_PATH` | Path to ML model artifacts | ✅ |
| `FM_LOG_LEVEL` | Logging level (INFO/DEBUG/WARN) | Optional |

---

## Compliance

| Standard | Status | Notes |
|----------|--------|-------|
| PCI-DSS Level 1 | ✅ Compliant | Card data never stored in plaintext |
| GDPR | ✅ Compliant | Data residency controls, right-to-erasure supported |
| SOC 2 Type II | ✅ Certified | Annual audit |
| ISO 27001 | ✅ Certified | Information security management |
| DORA (EU) | ✅ Ready | Operational resilience controls in place |

> ⚠️ **Production requirement:** HSM (Hardware Security Module) is required for cryptographic key management in production environments.

Audit logs are retained for 2,555 days (7 years) by default to meet financial regulatory requirements.

---

## Project Structure

```
fraudmatrix/
├── fraudmatrix/          # Core library
│   ├── scoring/          # ML scoring engine
│   ├── features/         # Feature engineering
│   ├── rules/            # Rule engine
│   ├── graph/            # Graph analytics (GNN)
│   ├── cases/            # Case management
│   └── compliance/       # AML / sanctions screening
├── api/                  # REST API (FastAPI)
├── workers/              # Kafka consumers / async workers
├── models/               # ML model artifacts
├── tests/                # Test suite
├── deploy/               # Kubernetes & Helm charts
├── tools/                # CLI utilities and replay tools
├── docs/                 # Documentation
├── docker-compose.yaml
├── fraudmatrix.yaml      # Main config
└── README.md
```

---

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting a pull request.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/my-feature`)
3. Commit your changes (`git commit -m 'Add my feature'`)
4. Push to the branch (`git push origin feature/my-feature`)
5. Open a Pull Request

Please ensure all tests pass and coverage remains above 90% before submitting.

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## Support

- 📖 [Documentation](https://docs.fraudmatrix.io)
- 🐛 [Issue Tracker](https://github.com/fraudmatrix/core/issues)
- 💬 [Discord Community](https://discord.gg/fraudmatrix)
- 📧 [Enterprise Support](mailto:enterprise@fraudmatrix.io)

---

*FraudMatrix — Built for financial institutions that can't afford to miss.*
