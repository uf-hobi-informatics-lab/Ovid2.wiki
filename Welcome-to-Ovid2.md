*The domain-agnostic data ETL engine — healthcare first — what it does, who it serves, and where to begin.*

**Ovid2** is a **domain-agnostic data ETL engine**. It turns raw source
data — CSV dumps, warehouse schemas, Access databases — into the target
**data model** you describe in YAML, checks its quality, and delivers the
result to wherever your team works: a folder, an object store, or a
warehouse such as Snowflake. Storage, compute and the data model are all
plug-ins; nothing about a domain is hard-coded in the engine.

**Healthcare is its first and most mature domain.** Ovid2 ships
production-grade support for clinical research data: **PCORnet CDM 7.0**
and **OMOP CDM 5.3**, a PCORnet → OMOP converter, standard clinical
vocabularies, and the PCORnet EDC characterisation queries. New domains
arrive the same way — as a data model, vocabularies and specs — without
changing the engine. See [What is Ovid2?](What-is-Ovid2#domain-scope).

It is built around one promise, its creed: ***Fidelity over fortune.***
Every value that leaves Ovid2 can be traced back to the source row and the
declarative rule that produced it. Nothing is guessed, nothing is silently
dropped, and nothing runs that a human did not approve.

## Choose your path

- **[I run data](Getting-started)** — Install, connect your storage, submit a first job and watch it finish.
- **[I use the data](Data-data-models)** — Understand the CDMs, how values are mapped and fixed, and how to read a quality report.
- **[I build pipelines](Authoring-pipelines)** — Describe a new source with YAML formatter, mapper and fixer specs.
- **[I extend Ovid2](Developer-guide)** — Add drivers, engines, CDMs and fixers without breaking the invariants.
- **[I operate Ovid2](Operations-security)** — Deploy services, enable SSO and roles, scope secrets, upgrade safely.
- **[I am stuck](Help)** — FAQ, troubleshooting by error message, and where to ask.

## Ovid2 in one minute

| You bring | Ovid2 provides | You get |
| --- | --- | --- |
| Raw source files or tables | Declarative **formatters** that shape each data-model table | Tables in your target model — e.g. standard PCORnet or OMOP |
| Local value codes | **Mappers** that translate to standard vocabularies | Codes researchers can query consistently |
| Imperfect data | **Fixers** that repair or remove illogical records — always logged | Cleaner, characterised data |
| A storage account | **Drivers** for disc, S3, Azure Blob, GCS, Snowflake, Databricks, Postgres, SQL Server, Access | Reads and writes at the exact location you choose |
| A compute preference | **Engines**: PySpark, Databricks, Snowpark, DuckDB | The same results whichever engine runs |
| A question | A **web panel**, **CLI**, **REST API**, **MCP server** and optional **LLM assistant** | One job model, five ways to drive it |

## What is in this manual

The manual is organised in twelve numbered chapters. Concepts come before
procedures, and every procedure links to the reference for the full set of
options. See [How to use this manual](How-to-use-this-manual) for
conventions, or jump straight to the [glossary](Glossary) if a word is
unfamiliar.

> [!TIP]
> Press <kbd>/</kbd> anywhere in the manual to search. Inside the web panel
> the manual is also reachable from the command palette (<kbd>Ctrl</kbd>+<kbd>K</kbd>
> → *Manual*).

---

Next: [What is Ovid2?](What-is-Ovid2) →
