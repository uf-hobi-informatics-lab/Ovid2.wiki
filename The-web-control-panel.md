*A guided tour of the browser UI — layout, navigation, keyboard shortcuts and what each section is for.*

`ovid2 web` serves the control panel (default `http://127.0.0.1:8090`).
Everything the panel does goes through the same `/api/v1` REST API that
the MCP server and scripts use, so nothing is possible only in the browser.

## Layout

| Region | Contents |
| --- | --- |
| **Top bar** | the Ovid2 wordmark (home), the page title on narrow screens, the light/dark toggle |
| **Left drawer** | navigation in five groups, collapsible to an icon rail |
| **Main area** | the current page |
| **Right rail** | the command palette, the *Appearance* panel, and the *Agent Ovid* assistant |

The drawer adapts to the screen: it shows full labels on wide screens, an
icon rail on medium ones, and a hamburger menu on phones.

## Navigation map

Which links you see depends on your [role](Authentication-roles).

| Group | Page | What it is for | Guide |
| --- | --- | --- | --- |
| Operate | Dashboard | queue, recent runs, environment checks | [Dashboard](Dashboard) |
| | Submit | the graphical job builder | [Submit](Submit-the-job-builder) |
| | Pipelines | saved configs, packages, formatters, mappers | [Pipelines](Pipelines) |
| | Jobs | history, live run pages, reports | [Jobs & runs](Jobs-runs) |
| Explore | Data Space | browse, inspect and export any table | [Data Space](Data-Space-explorer) |
| | Reports | design, organise, share and export research reports | [Report Studio](Report-Studio) |
| Configure | Storage accounts | connections and addresses | [Storage & warehouses](Storage-accounts-warehouses) |
| | Warehouses | compute engines | [Storage & warehouses](Storage-accounts-warehouses) |
| | LLMs, Secrets, CDMs, Settings, Setup wizard | configuration | [Configure](Configure-LLMs-secrets-CDMs-settings-setup) |
| Access | Users | activation and roles | [Administration](Administration-users-approvals) |
| System | Health, **Manual**, API | diagnostics, this manual, Swagger UI | — |

## Keyboard

| Keys | Action |
| --- | --- |
| <kbd>Ctrl</kbd>/<kbd>⌘</kbd> + <kbd>K</kbd> | command palette: jump to any page by name |
| <kbd>/</kbd> | in the manual: focus search |
| <kbd>↑</kbd> <kbd>↓</kbd> <kbd>→</kbd> <kbd>←</kbd> <kbd>Enter</kbd> | navigate and select in the storage trees |
| <kbd>Esc</kbd> | close a dialog, palette or tooltip |

## Help tips

A small **?** next to a heading or field opens an explanation. Hover over
it, focus it with the keyboard, or tap it on a phone.

## Pages in this chapter

- **[Dashboard](Dashboard)** — The at-a-glance view.
- **[Submit](Submit-the-job-builder)** — Build and launch a job visually.
- **[Pipelines](Pipelines)** — Saved configs and pipeline packages.
- **[Jobs & runs](Jobs-runs)** — History, live canvas, reports.
- **[Data Space](Data-Space-explorer)** — Browse, inspect and export tables.
- **[Storage & warehouses](Storage-accounts-warehouses)** — Connections, addresses, engines.
- **[Configure](Configure-LLMs-secrets-CDMs-settings-setup)** — LLMs, secrets, CDMs, settings, setup wizard.
- **[Administration](Administration-users-approvals)** — Users, roles, approvals.
- **[Appearance](Appearance)** — Themes, colours, fonts.

---

← Previous: [Isolation & events](Isolation-events) · Next: [Dashboard](Dashboard) →
