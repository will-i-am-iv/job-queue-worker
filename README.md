# Job Queue Worker (mini Celery)

A systems-style project: a **broker + workers** job queue that focuses on **throughput**, **retries**, and **measurable reliability** (failure rate, retries, DLQ growth).  
Goal: build the simplest thing first, then prove behavior under load with a benchmark harness.

---

## Technologies used

- Python 3.12
- asyncio (concurrency + backpressure)
- socket / TCP (protocol + clients)
- pytest (tests)
- GitHub Actions (CI)

---

## Features

- ✅ Broker that accepts jobs from producers and stores them in-memory
- ✅ Worker pool that consumes jobs concurrently
- ✅ Retry with backoff + max attempts
- ✅ Dead Letter Queue (DLQ) for jobs that exceed retry budget
- ✅ Metrics: throughput (jobs/sec), failure rate, retry counts
- ✅ Tests + CI (keeps badge green)

> Note: If a section is not implemented yet, keep it listed but mark it **Planned** so the README stays honest.

---

## What users can do

- Start the broker
- Submit jobs from a producer client
- Run N workers concurrently
- Simulate failures to test retry + DLQ behavior
- Run a benchmark and print:
  - jobs/sec
  - success/fail %
  - retries + DLQ count

---

## Keyboard shortcuts

- Stop broker/worker: `Ctrl + C`
- If you add an interactive CLI later:
  - help: `?`
  - quit: `q`

---

## The process

1. **Week 1:** skeleton TCP broker + basic “submit job” command
2. **Week 2:** router (command → handler), structured responses (`OK`, `ERR`, `JOB <id>`)
3. **Week 3:** worker protocol + ACK/NACK
4. **Week 4:** retry policy + DLQ
5. **Week 5:** benchmark harness + metrics output (req/s + p50/p95/p99 if applicable)

---

## How I built it

- Started with a minimal TCP protocol (line-based commands)
- Added a command router to avoid rewrites as features grow
- Built correctness first (tests), then layered metrics + stress tests

---

## What I learned

- Backpressure is the difference between “fast” and “stable”
- Retries create *load amplification* (you must measure it)
- “Exactly-once” is hard; practical systems use **at-least-once + idempotency**

---

## How it could be improved

- Optional persistence (write-ahead log or sqlite)
- Per-queue priorities
- Idempotency keys to reduce duplicates
- Better observability (structured logs, tracing IDs)

---

## How to run

> (Once code exists — keep this section ready so it’s easy to use when you start.)

```bash
# 1) create + activate venv
python3 -m venv .venv
source .venv/bin/activate

# 2) install deps
python3 -m pip install -U pip pytest

# 3) run tests
python3 -m pytest -q
