*Exhaustive, generated reference — every command, endpoint, tool, op, adapter, fixer, driver, engine, CDM and setting.*

Pages marked <span class="om-badge om-badge-generated">Generated</span>
are produced from the code by `ovid2 manual gen-reference`, and a contract
test checks on every commit that they match the code.

| Reference | Covers | Source of truth |
| --- | --- | --- |
| [CLI](CLI-reference) | every `ovid2` command, subcommand and flag | the argparse tree |
| [REST API](REST-API-reference) | every `/api/v1` operation | the OpenAPI schema |
| [MCP tools](MCP-tool-reference) | every Agent Ovid tool and its arguments | `ovid2.mcp.tools.*` |
| [Run kinds](Run-kinds) | job types and their behaviour | `ovid2.run_kinds` |
| [Transforms](Transforms-catalogue) | every transform op and its parameters | the transforms catalogue |
| [Mapper ops](Mapper-ops) | every mapper op and its parameters | `ovid2.mappers.registry` |
| [Formatter adapters](Formatter-adapters) | every adapter | `ovid2.formatters.adapters` |
| [Fixers](Fixer-catalogue) | every common fixer, by scope | the fixer registry |
| [Drivers & engines](Drivers-engines) | storage types and compute engines | the connection and engine registries |
| [CDMs & vocabularies](CDMs-vocabularies) | tables, keys, fields, vocabularies | the CDM and semantic YAML |
| [Environment variables](Environment-variables) | every `OVID2_*` and XDG variable | hand-maintained |

Interactive equivalents on a running server: `/docs` (Swagger UI),
`/redoc`, `/openapi.json`, `ovid2 <command> --help`, and
`GET /api/v1/transforms`.

---

← Previous: [Writing documentation](Writing-documentation) · Next: [CLI reference](CLI-reference) →
