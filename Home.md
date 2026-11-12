# The Ovid2 Manual

Everything you need to run, understand and extend **Ovid2** — the domain-agnostic data ETL engine, shipping production-grade healthcare support (PCORnet and OMOP common data models). *Fidelity over fortune.*

## Start here

- **Operator** — You run pipelines, schedule jobs, watch them finish and hand the results on. Start with installation and the web panel tour. Start with: [Getting started](Getting-started), [First run — local, no Docker](First-run-local-no-Docker), [The web control panel](The-web-control-panel), [Running jobs](Running-jobs).
- **Researcher** — You consume the data. Learn what each CDM contains, how values are mapped and corrected, and how to read a data-quality report. Start with: [Data & data models](Data-data-models), [Data lineage](Data-lineage), [Reading a health report](Reading-a-health-report), [Report Studio](Report-Studio), [Glossary](Glossary).
- **Developer** — You author pipelines or extend the framework — formatters, mappers, fixers, drivers, engines, CDMs. Start with the architecture. Start with: [Architecture](Architecture), [Authoring pipelines](Authoring-pipelines), [Developer guide](Developer-guide), [Reference](Reference).
- **Administrator** — You deploy and secure Ovid2 for a team — systemd services, SSO and roles, secrets, the Docker image, upgrades. Start with: [Operations & security](Operations-security), [Authentication & roles](Authentication-roles), [Secrets](Secrets), [Configuration](Configuration).

## Chapters

1. **[Welcome](Welcome-to-Ovid2)** — What Ovid2 is, who it is for, and how this manual is organised.
2. **[Getting started](Getting-started)** — Install Ovid2, verify the host, and complete a first run — locally, in Docker, and from the web panel.
3. **[Core concepts](Core-concepts)** — The mental model — storage, compute and algorithms as three independent axes, and the nouns that connect them.
4. **[The web control panel](The-web-control-panel)** — A guided tour of every page in the browser UI, section by section.
5. **[Running jobs](Running-jobs)** — Every job type end to end — ETL, health and EDC checks, analysis, copy / move, export — plus scheduling and monitoring.
6. **[Data & data models](Data-data-models)** — For researchers — what each CDM holds, how source values become standard ones, and how to judge data quality.
7. **[Authoring pipelines](Authoring-pipelines)** — Build a pipeline package — formatter specs, mapper specs, fixer chains, dictionaries and transforms — and validate it.
8. **[Assistant & agents](Assistant-agents)** — The in-panel LLM assistant, Agent Ovid over MCP, and the human-approval gates that keep them safe.
9. **[Operations & security](Operations-security)** — Deploy, secure and maintain Ovid2 — services, configuration, SSO and roles, secrets, the image, logs and upgrades.
10. **[Developer guide](Developer-guide)** — Work on Ovid2 itself — repository layout, invariants and contract tests, extension points, portable engine code, testing and contributing.
11. **[Reference](Reference)** — Generated from the code — CLI, REST API, MCP tools, run kinds, transforms, mapper ops, adapters, fixers, drivers, engines and CDMs.
12. **[Help](Help)** — Answers to common questions, fixes for common errors, and where to go next.
