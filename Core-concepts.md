*The mental model behind Ovid2 — read this once and every other page will make sense.*

Ovid2 has a small number of nouns, and they combine in only a few ways.
This chapter introduces them in dependency order.

- **[Architecture](Architecture)** — Storage, compute and algorithms as three independent axes, and the tiers that run them.
- **[Connections & addresses](Connections-addresses)** — How Ovid2 reaches storage, and why an address is an exact location.
- **[The Data Space](The-Data-Space)** — Every storage account as one browsable folder tree.
- **[Pipelines & kinds](Pipelines-job-kinds)** — Pipeline packages, saved configs, and the seven job kinds.
- **[The ETL stages](The-ETL-stages)** — Format, deduplicate, transform, map, fix, then write: what each stage guarantees.
- **[Engines](Engines)** — PySpark, Databricks, Snowpark, DuckDB, and how to choose.
- **[Data models](Data-models-CDMs)** — How a CDM is described as YAML, so the engine stays CDM-agnostic.
- **[Trust model](Trust-model)** — Agent → API → executor, scoped secrets, and approval gates.
- **[Isolation & events](Isolation-events)** — Instance ids, per-run clusters, and the event log behind every live view.

## The whole model in one sentence

A **job** of some **kind** runs a **pipeline** on an **engine**, reading
from an input **address** and writing to an output **address**. Each
address is a location inside a **connection**, and the job shapes the data
into a **CDM**.

```text
            ┌──────────── pipeline (formatters · mappers · fixers) ───────────┐
input  ─►   │  format ─► deduplicate ─► transform ─► map ─► fix ─► write      │   ─► output
address     └──────────────────────── on an engine ───────────────────────────┘      address
(connection + location)                 shaped to a CDM                     (connection + location)
```

---

← Previous: [Dev instances on a shared server](Dev-instances-on-a-shared-server) · Next: [Architecture](Architecture) →
