*Work on Ovid2 itself — set up, find your way around, respect the invariants, extend it, and contribute.*

- **[Repository tour](Repository-tour)** — Where every subsystem lives.
- **[Invariants](Invariants-contract-tests)** — The rules, and the contract tests that enforce them.
- **[Extending Ovid2](Extending-Ovid2)** — Add a driver, engine, CDM, vocabulary, fixer, op, adapter or tool.
- **[Portable engine code](Portable-engine-code)** — Write code once for Spark, Snowpark and DuckDB.
- **[Events](Events-renderers)** — Emitting typed events and writing renderers.
- **[Testing](Testing)** — Markers, fixtures, and the verify-before-done rule.
- **[Contributing](Contributing)** — Style, change discipline, public mirror.
- **[Writing documentation](Writing-documentation)** — Add or edit pages in this manual.

## Set up

```bash
git clone https://github.com/uf-hobi-informatics-lab/Ovid2.git ovid2 && cd ovid2
uv sync --extra dev --extra spark --extra web --extra mcp
uv run pre-commit install
uv run pytest -m "unit or contract"
```

Then start a private instance with `ovid2 dev up`. See
[Dev instances](Dev-instances-on-a-shared-server).

## The quality gates

```bash
scripts/ci_checks.sh                  # lint, typecheck, contract, unit: what CI runs
scripts/ci_checks.sh --docker contract unit   # the same, in a clean python:3.14 image
uv run ruff check --fix && uv run ruff format
uv run mypy src/ovid2                 # strict
```

---

← Previous: [Maintenance](Maintenance) · Next: [Repository tour](Repository-tour) →
