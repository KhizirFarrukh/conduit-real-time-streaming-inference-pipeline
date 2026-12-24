# Real-Time Streaming Inference Pipeline

**Project name:** Conduit
**Category:** MLOps / Streaming
**Difficulty:** Expert

## Overview

Event-driven scoring at low latency: Kafka ingestion, online feature computation with point-in-time correctness, model serving, and drift alerting. Demonstrates the training/serving-skew problem and how to actually prevent it.

## Motivation

Models often fail in production because features are computed differently online than in training.

## Problem definition

- **Input:** A stream of events
- **Output:** low-latency predictions with drift alerts

## Data

NYC TLC trip records replayed as a stream, and the Criteo click logs.

- <https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page>
- <https://huggingface.co/datasets/criteo/CriteoClickLogs>

## Approach

- **Replay:** Publish historical events to Kafka in order.
- **Features:** Online windows with point-in-time correct offline equivalents.
- **Serve:** A model behind a low-latency consumer.
- **Verify parity:** Compare online and offline feature values.
- **Monitor:** Latency, lag, drift and recovery from failures.

**Models compared:** Static features model, streaming-feature model.

## How success is measured

p99 latency, throughput, feature mismatch rate and recovery time.

## Challenges

- Late and out-of-order events.
- Heavy infrastructure.

## Deliverable

A running local pipeline with dashboards.

## Technology

Kafka or Redpanda, Python or Flink, Redis, Feast, Prometheus, Grafana

## Possible extensions

- Online label joining and continuous evaluation.
