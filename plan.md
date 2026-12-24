# Plan: Conduit (Real-Time Streaming Inference Pipeline)

## Objective

**Given:** A stream of events.

**Produce:** low-latency predictions with drift alerts.

## Success criteria

- The targets under Evaluation below are met, or the shortfall is explained.
- A working deliverable: a running local pipeline with dashboards.
- Another person can reproduce the results from a clean clone.

## Phases

### Phase 0: Setup and data

- Create the environment and pin dependencies.
- Obtain the data from the sources in [info.md](info.md), read the licence terms and record versions.
- Note the known issues before modelling: NYC TLC trip records replayed as a stream, and the Criteo click logs.
- Fix the evaluation split and random seeds before training anything.

### Phase 1: Replay

Publish historical events to Kafka in order.

### Phase 2: Features

Online windows with point-in-time correct offline equivalents.

### Phase 3: Serve

A model behind a low-latency consumer.

### Phase 4: Verify parity

Compare online and offline feature values.

### Phase 5: Monitor

Latency, lag, drift and recovery from failures.

### Phase 6: Package and write up

- Build the deliverable: a running local pipeline with dashboards.
- Add tests for data processing and evaluation code.
- Write up results, failure cases and limitations, and update the README with run instructions.

## Models to compare

Static features model, streaming-feature model.

Start with the simplest option and keep each added piece of complexity only if it measurably helps.

## Evaluation

p99 latency, throughput, feature mismatch rate and recovery time.

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| Late and out-of-order events | Event-time processing with watermarks |
| Heavy infrastructure | A docker-compose setup that runs on one laptop |

## Tools

Kafka or Redpanda, Python or Flink, Redis, Feast, Prometheus, Grafana

## Progress

- [ ] Phase 0: Setup and data
- [ ] Phase 1: Replay
- [ ] Phase 2: Features
- [ ] Phase 3: Serve
- [ ] Phase 4: Verify parity
- [ ] Phase 5: Monitor
- [ ] Phase 6: Package and write up
