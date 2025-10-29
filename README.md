# ⚡ spark-blackbox

A personal engineering vault for **Apache Spark (PySpark)** — experiments, performance deep dives, reusable snippets, and production-grade patterns.  
This isn’t a tutorial. It’s a **working directory** — the kind of place where code evolves, breaks, gets benchmarked, and sometimes ends up saving hours in production.

---

## 🧩 Purpose

This repo acts as my **technical scratchpad** for:
- Random PySpark experiments and internal prototypes.
- Performance profiling, AQE exploration, and benchmarking.
- Delta Lake, Kafka, and streaming integration tests.
- Small reusable snippets (session builders, schema tools, etc.).
- Documenting things that *matter* when Spark behaves weirdly.

> Think of it as my Spark “blackbox” — where insights, bugs, and fixes are logged before they’re forgotten.

---

## 🗂️ Structure

| Folder | Purpose |
|---------|----------|
| `spikes/` | Throwaway experiments and POCs (one per topic/date). |
| `snippets/` | Small reusable utilities — importable across projects. |
| `patterns/` | Proven design patterns and mini frameworks for production. |
| `perf/` | Benchmark results, profiling logs, and performance notes. |
| `notes/` | Raw markdown notes, tuning guides, architecture thoughts. |
| `jobs/` | Batch and streaming Spark jobs (C360, fraud, rollups, etc.). |
| `configs/` | Spark and logging configuration templates. |
| `infra/` | Scripts for running on local, EMR, or Databricks. |
| `datasets/` | Tiny mock datasets for experimentation. |

### 🧱 Example Layout

```
spark-blackbox/
├── spikes/
│   └── 2025-10-29_adaptive-query-exec/
│       └── spike.py
│
├── snippets/
│   └── session/
│       └── spark_session_builder.py
│
├── patterns/
│   └── idempotent_upserts_delta/
│       └── upsert.py
│
├── perf/
│   └── aqe_join_strategies.md
│
└── notes/
    └── shuffle-costs.md
```

---

## ⚙️ Setup

### 1️⃣ Create environment
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 2️⃣ Run something quick
```bash
python snippets/session/spark_session_builder.py
```

You should see your local Spark version print and a small DataFrame display.

---

## 🧰 requirements.txt

```txt
pyspark
pandas
pyarrow
numpy
pyyaml
```

(Add `delta-spark`, `kafka-python`, or others only when used.)

---

## 🧠 Conventions

- **Spikes** → `YYYY-MM-DD_topic_name/`
- **Commits** → short, descriptive, and tagged  
  Example:  
  - `spike: AQE vs broadcast join (10M rows)`  
  - `snippet: add schema_from_json util`  
  - `pattern: reliable streaming sink with checkpointing`
- **Data** → only small mock data. Never commit real data.
- **Notes** → informal is fine. This repo values honesty over polish.

---
[Priyesh (priyesh-aix)](https://github.com/priyesh-aix)  
**Status:** Active R&D  
**Keywords:** PySpark, SparkSQL, Delta, AQE, Structured Streaming, Performance Engineering
