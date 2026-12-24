# Conduit: Real-Time Streaming Inference Pipeline

Event-driven scoring at low latency: Kafka ingestion, online feature computation with point-in-time correctness, model serving, and drift alerting. Demonstrates the training/serving-skew problem and how to actually prevent it.

> **Status: planning.** This repository currently holds the project documentation. There is no code and there are no results yet.

## What it does

Models often fail in production because features are computed differently online than in training.

| | |
|---|---|
| **Input** | A stream of events |
| **Output** | low-latency predictions with drift alerts |
| **Category** | MLOps / Streaming |
| **Difficulty** | Expert |

## Planned work

1. **Replay**
2. **Features**
3. **Serve**
4. **Verify parity**
5. **Monitor**

The end product: a running local pipeline with dashboards.

## Data

NYC TLC trip records replayed as a stream, and the Criteo click logs.

- <https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page>
- <https://huggingface.co/datasets/criteo/CriteoClickLogs>

Data is not stored in this repository. Download it into `data/` (git-ignored) and follow each source's licence and terms.

## Getting started

```bash
git clone <this-repository-url>
cd conduit-real-time-streaming-inference-pipeline
python -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
```

Run instructions will be added as the code is written.

**Planned stack:** Kafka or Redpanda, Python or Flink, Redis, Feast, Prometheus, Grafana

## Planned layout

```text
data/        raw and processed data (not committed)
notebooks/   exploration
src/         pipeline, training and evaluation code
tests/       unit tests
reports/     figures and written results
```

## Documentation

- [plan.md](plan.md): how the work will be done
- [info.md](info.md): full project description
