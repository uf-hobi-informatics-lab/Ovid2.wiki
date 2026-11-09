*Reading paths, page conventions, badges, callouts, and where the manual lives.*

## Structure

The manual is twelve numbered chapters. Chapters build on each other, but
every page is self-contained and links to what it assumes.

| # | Chapter | Read it when you want to… |
| --- | --- | --- |
| 00 | [Welcome](Welcome-to-Ovid2) | get oriented |
| 01 | [Getting started](Getting-started) | install Ovid2 and finish a first run |
| 02 | [Core concepts](Core-concepts) | understand the mental model |
| 03 | [Web control panel](The-web-control-panel) | learn the browser UI page by page |
| 04 | [Running jobs](Running-jobs) | run ETL, health checks, copies, exports, schedules |
| 05 | [Data & data models](Data-data-models) | understand and trust the output (researchers) |
| 06 | [Authoring pipelines](Authoring-pipelines) | describe a new data source |
| 07 | [Assistant & agents](Assistant-agents) | use the LLM assistant or Agent Ovid |
| 08 | [Operations & security](Operations-security) | deploy, secure and maintain a server |
| 09 | [Developer guide](Developer-guide) | change Ovid2 itself |
| 10 | [Reference](Reference) | look up every command, endpoint, op and option |
| 11 | [Help](Help) | fix a problem |

## Audience badges

Each page carries one or more badges under its title:

- <span class="om-badge om-badge-user">Operator</span> — runs jobs day to day.
- <span class="om-badge om-badge-researcher">Researcher</span> — consumes and evaluates the data.
- <span class="om-badge om-badge-developer">Developer</span> — authors pipelines or extends the framework.
- <span class="om-badge om-badge-admin">Administrator</span> — deploys and secures a server.
- <span class="om-badge om-badge-generated">Generated</span> — produced from the code; always current.

## Conventions

- `monospace` marks commands, file paths, field names and literal values.
- `<angle-brackets>` are placeholders you replace, e.g. `<account>`.
- `$XDG_CONFIG_HOME` defaults to `~/.config`; `$XDG_STATE_HOME` to
  `~/.local/state`. See [Configuration](Configuration).
- Shell examples assume a POSIX shell with `ovid2` on your `PATH`.

Callouts highlight things worth pausing for:

> [!NOTE]
> Background or a detail that is useful but not essential.

> [!TIP]
> A shortcut or a better way to do something.

> [!WARNING]
> Something that can make a run fail or produce surprising results.

> [!CAUTION]
> Something that can destroy or expose data. Read before proceeding.

## Where the manual lives

The manual is written once, as Markdown under
`src/ovid2/resources/manual/`, and delivered in two forms:

- **Inside the web panel** at `/manual` (left navigation → *System →
  Manual*). It follows your appearance theme and is available to every
  signed-in user.
- **As a static site** built with `ovid2 manual build --out site/`. The
  output is self-contained HTML that works offline, from `file://`, or on
  any static host.

The [Reference](Reference) chapter is generated from the
code itself, so it never drifts. To contribute a page, see
[Writing documentation](Writing-documentation).

---

← Previous: [What is Ovid2?](What-is-Ovid2) · Next: [Glossary](Glossary) →
