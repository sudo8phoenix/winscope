<div align="center">

# WinScope

**Record system activity. Investigate slowdowns. Measure the tradeoffs.**

![Python 3.9+](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=flat-square)
![SQLite](https://img.shields.io/badge/storage-SQLite-12516A?style=flat-square)
![Platforms](https://img.shields.io/badge/platforms-Windows%20%C2%B7%20macOS%20%C2%B7%20Linux-007E74?style=flat-square)
[![MIT License](https://img.shields.io/badge/license-MIT-545B77?style=flat-square)](LICENSE)

[Quick start](#quick-start) · [Experiment results](#what-did-batching-change) · [CLI](#headless-capture-and-reporting) · [Architecture](docs/architecture.md) · [Windows guide](docs/setup-windows.md)

</div>

Based on [WinScope by jiya2000](https://github.com/jiya2000/winscope), distributed under the [MIT license](LICENSE).

WinScope helps you answer two questions after a slowdown. **Which processes were busy? Did a change help?** Capture CPU, memory and disk activity, inspect a timeline in your browser, then compare a second run of the same workload. Sessions stay in a local SQLite database.

## Quick start

Install **Python 3.9+**. Run the following from the repository root.

**Windows PowerShell**

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe scripts/winscope.py serve
```

**macOS or Linux**

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python scripts/winscope.py serve
```

Open [127.0.0.1:8765](http://127.0.0.1:8765), select **Start recording**, reproduce the slowdown, then stop recording. Sort processes by CPU or memory and review the session report. Normal monitoring runs without administrator privileges.

For the remaining examples, activate the environment with `.\.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` on macOS and Linux. To explore with clearly labeled simulated data, run `python scripts/winscope.py serve --simulate`.

## What did batching change?

The [recorded macOS experiment](docs/evidence/python-macos-writer-experiment.md) tested two ways to write the same synthetic telemetry stream. Batching improved median throughput by **7.7%**, but the 95th-percentile completion latency rose from **3.25 µs to 10.48 ms**. For a live dashboard, that delay matters alongside throughput.

| Median across runs | Synchronous | Batched |
|:--|--:|--:|
| Records per second | 450,459 | 485,369 |
| CPU time | 219 ms | 209 ms |
| Write and flush calls | 100,000 | 1,563 |
| p95 completion latency | 3.25 µs | 10,483.54 µs |

All paired outputs matched by byte count and SHA-256. Completion measures a flush to the OS cache. These results apply to this synthetic workload on one Mac, and say nothing about durable storage latency or Windows performance. [Inspect the raw trials](docs/evidence/python-macos-writer-experiment.json).

## How a sample reaches the dashboard

```mermaid
flowchart LR
    A[OS counters] --> B[psutil sampler]
    B --> C[Bounded queue]
    C --> D[SQLite writer]
    D --> E[Session analysis]
    E --> F[Local dashboard]
    E --> G[JSON and CSV]
```

The Python sampler reads OS counters through psutil. A separate writer batches database changes. When storage falls behind, the recorder counts dropped samples and missed deadlines so you can assess gaps before interpreting a report.

## Features

- System CPU and physical memory, process CPU/resident memory, Windows private commit where exposed, aggregate disk byte rates, and process I/O where supported.
- CPU/rate calculations from consecutive counter snapshots, with missing baselines and resets represented honestly.
- Process identity based on PID plus creation time; protected/exited processes do not stop a capture.
- A bounded queue between sampling and SQLite writes, explicit incoming-sample drops, missed-deadline accounting, transactional batches, and graceful shutdown.
- Local charts, sortable process table, session selection, report download and before/after comparisons.
- Valid-sample mean/max/p95 and sustained-load findings that break on missing observations.
- A Python synchronous-versus-batched writer experiment with repeated interleaved trials, SHA-256 correctness verification, CPU time, throughput and completion-latency percentiles.

Disk latency is intentionally unavailable in this version. Unsupported process fields stay NULL. No battery improvement, automatic tuning, root-cause diagnosis, direct ETW parsing, or Windows performance improvement is claimed without evidence.

## Headless capture and reporting

```sh
python scripts/winscope.py record --duration 30 --session baseline
python scripts/winscope.py sessions
python scripts/winscope.py report baseline --output artifacts/baseline.json
python scripts/winscope.py export baseline --output artifacts/baseline.csv
python scripts/winscope.py record --duration 30 --session candidate
python scripts/winscope.py compare baseline candidate
```

Default capture: 60 seconds at 1-second intervals. `record --interval` accepts 1000, 2000 or 5000 ms; `--duration` accepts 1..86400 seconds. `--no-processes` reduces collection work. Session IDs must be unique. Global `--db PATH` goes **before** the command:

```sh
python scripts/winscope.py --db data/demo.db record --simulate --duration 10 --session demo
python scripts/winscope.py --db data/demo.db report demo --cpu-threshold 85 --sustained-seconds 5
python scripts/preview.py --db data/demo.db --session demo
```

The last command generates `artifacts/dashboard-preview.html`, a frozen simulated-session preview with recording disabled. It does not test the HTTP server.

Database schema v1 is migrated additively to v2. Old sessions remain readable and are labelled `legacy-cpp`; they are not relabelled as Python results. Comparisons reject different implementations and reject real sessions from different operating systems. Use the same hardware and workload for both runs. Matching labels alone cannot establish causality.

Raw telemetry/logs stay under `data/`, excluded from Git. To delete a completed session explicitly:

```sh
python scripts/winscope.py delete baseline --confirm baseline
```

## Tests and experiment

```sh
python -m unittest discover -s tests -p "test_*.py" -v
python scripts/experiment.py --runs 5 --records 100000 --batch-size 64 --capacity 4096
```

The experiment saves raw trials, environment, source hash, Git state and median summaries under `artifacts/`. Completion means `file.write()` + `flush()` to the OS cache, **not durable disk commit**. Python queue/thread/GIL overhead is included. Batching can improve or worsen throughput and latency; no speedup is asserted.

CI is configured for Windows/Linux/macOS on Python 3.9 and 3.12, with real platform captures and HTTP integration tests. See [actual validation status](docs/validation-results.md); a configured workflow is not evidence of a successful run.

## Learn the code

```text
python/winscope/
  models.py       Dataclasses describing observations and missing values
  collectors.py   psutil adapter, CPU/rate calculations, process identity, simulation
  storage.py      SQLite schema/migration, transactions, session metadata
  recording.py    Monotonic scheduler, bounded queue, storage thread, shutdown
  analysis.py     Read-only queries, statistics, sustained windows, comparisons
  benchmark.py    Synchronous and batched telemetry writer experiment
  server.py       Loopback-only HTTP server and recording subprocess control
  __main__.py     CLI commands
web/              Dashboard HTML, CSS and JavaScript
tests/            Deterministic unit tests and recording/HTTP integration tests
scripts/          Entrypoints, experiment runner, workloads and capture verification
```

Start with the [code walkthrough and interview guide](docs/interview-guide.md).

- [Architecture](docs/architecture.md)
- [Metric definitions and limitations](docs/metrics.md)
- [Windows setup and validation](docs/setup-windows.md)
- [Optimization experiment and WPR/WPA workflow](docs/performance-investigation.md)
- [Testing](docs/testing.md)
- [Python resume bullets](docs/resume.md)

The [upstream project](https://github.com/jiya2000/winscope/tree/c776099) preserves the earlier C++ implementation. Its [archived results](docs/history/README.md) describe that version only.
