*For researchers — what Ovid2's output contains, how it was produced, and how to judge whether it is fit for your question.*

This chapter is for people who **use** the data Ovid2 produces:
analysts, investigators, data stewards and reviewers. You don't need to
run Ovid2 to read it.

- **[PCORnet CDM 7.0](PCORnet-CDM-7-0)** — The tables, keys and valuesets of the default output model.
- **[OMOP CDM 5.3](OMOP-CDM-5-3)** — The OHDSI model, and how Ovid2 fills it.
- **[PCORnet → OMOP](PCORnet-OMOP-conversion)** — Table-by-table conversion rules and known limitations.
- **[Vocabularies](Vocabularies)** — ICD, LOINC, SNOMED, RxNorm, NDC and OMOP concepts.
- **[Data lineage](Data-lineage)** — Trace any value back to its source row and rule.
- **[Reading a health report](Reading-a-health-report)** — Interpret EDC checks and health panels.
- **[Report Studio](Report-Studio)** — Design, share and export reports from your runs.
- **[Privacy & identifiers](Privacy-identifiers)** — Hashed ids, tokens, and what never leaves the executor.

## Four questions to ask of any delivery

1. **Which model and version?** The output's CDM is recorded in the run
   and, for PCORnet, in `HARVEST.CDM_VERSION`. → [PCORnet](PCORnet-CDM-7-0),
   [OMOP](OMOP-CDM-5-3)
2. **Which rules produced it?** Every table comes from a declarative
   formatter, mapper and fixer chain that you can read. →
   [Data lineage](Data-lineage)
3. **What was corrected or removed?** Every fixer logs an event per table.
   → [Data lineage](Data-lineage#what-the-fixers-changed)
4. **How good is it?** Run a health check and read the report. →
   [Reading a health report](Reading-a-health-report); turn it into a
   shareable, exportable report in the [Report Studio](Report-Studio)

> [!TIP]
> Every CDM can be browsed in the web panel under **Configure → CDMs**:
> tables, fields, types, keys and allowed values. The generated
> [CDM reference](CDMs-vocabularies) shows the same information.

---

← Previous: [Monitoring & control](Monitoring-control) · Next: [PCORnet CDM 7.0](PCORnet-CDM-7-0) →
