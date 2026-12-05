*A guided tour of the browser UI — layout, navigation, keyboard shortcuts and what each section is for.*

`ovid2 web` serves the control panel (default `http://127.0.0.1:8090`).
Everything the panel does goes through the same `/api/v1` REST API that
the MCP server and scripts use, so nothing is possible only in the browser.

## Layout

| Region | Contents |
| --- | --- |
| **Top bar** | the animated Ovid2 mark and wordmark (home link), your user chip, *Logout* and the **full screen** button |
| **Left drawer** | the menu button, then navigation in five groups (*Operate*, *Explore*, *Configure*, *Access*, *System*); collapsible to an icon rail |
| **Main area** | the current page |
| **Right rail** | the command palette, the *Appearance* panel, and the *Agent Ovid* assistant |

The drawer adapts to the screen. On wide and medium screens the **menu
button** (☰) sits at the top of the drawer and switches between full labels
and a compact icon rail. The button stays in the same place either way, and
the choice is remembered. On phones the drawer is hidden, and the menu
button is in the top bar.

### Full screen

The **full screen** button at the right end of the top bar (or
<kbd>Ctrl</kbd>/<kbd>⌘</kbd> + <kbd>Shift</kbd> + <kbd>F</kbd>) makes the
panel fill the whole screen. The browser's tabs and address bar and your
desktop disappear. The panel itself is unchanged: the top bar, the menu,
the right rail and the footer all stay, and everything works as usual.

Following a link keeps you in full screen.

To leave, press <kbd>Esc</kbd>, click the same button (now **Exit full
screen**), or press the shortcut again. You stay on the page you were
viewing. In full screen <kbd>Esc</kbd> belongs to the browser, so it leaves
full screen even while a dialog or the palette is open.

*Logout* and signing in always open in the normal window, which ends full
screen. The button is hidden in browsers without full-screen support.

### The Ovid2 mark

The leaf mark next to *Ovid2* shows pipeline activity:

| Mark | Meaning |
| --- | --- |
| breathing gently, blue gradient | nothing is running |
| leaves lighting up in turn (O → I → D) | a job is running or queued |
| left / centre / right leaf highlighted | the job on this page is reading, transforming or writing |
| green rustle | the job on this page finished |
| amber stem | a data-quality check on this job reported exceptions |
| red, drooping | the job on this page failed |

On a job page the mark follows that job. On every other page it shows
whether *any* job you can see is running. The browser-tab icon follows the
same colours. If your operating system asks for reduced motion, the mark
changes colour but does not move.

### The left menu

The menu is compact, so the whole list fits on a typical laptop screen.
The *Navigation* size in the [Appearance](Appearance) panel still
overrides the default text size.

When the menu is taller than the window, the list scrolls on its own and
fades at the top or bottom edge. A **▾ N more** button at the bottom
counts the items hidden below the fold; click it to scroll them into
view. On load, the menu scrolls so the current page's item is visible.

### Assistant panel

The **Agent Ovid** button on the right rail opens the assistant. Its
header has these controls:

- **Session history** opens the list of saved conversations;
- **Search sessions** searches their titles and messages;
- the **context meter** shows how much of the model's context the last
  turn used;
- **New session** starts a fresh conversation.

Every conversation is saved on the server as a session. See
[Sessions, history & context](Sessions-history-context).

## Navigation map

Which links you see depends on your [role](Authentication-roles).

| Group | Page | What it is for | Guide |
| --- | --- | --- | --- |
| Operate | Dashboard | queue, recent runs, environment checks | [Dashboard](Dashboard) |
| | Submit | the graphical job builder | [Submit](Submit-the-job-builder) |
| | Pipelines | saved pipeline configs: run, edit, schedule | [Pipelines](Pipelines) |
| | Workflows | chain pipelines on a canvas; triggers, runs, rollback | [Workflows](Workflows) |
| | Packages | installed pipeline packages, the pipeline builder, **Delete package** | [Pipeline packages](Pipelines#pipeline-packages) |
| | Navigator | one line per workflow and pipeline, fitted to the page; run history, run, pause, stop, input / output / engine, transforms, lineage, UDFs | [Navigator](Navigator) |
| | Transforms | the reusable transform library (UDFs) | [Transform library](Pipelines#transform-library) |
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
| <kbd>Ctrl</kbd>/<kbd>⌘</kbd> + <kbd>Shift</kbd> + <kbd>F</kbd> | enter or leave full screen |
| <kbd>/</kbd> | in the manual: focus search |
| <kbd>↑</kbd> <kbd>↓</kbd> <kbd>→</kbd> <kbd>←</kbd> <kbd>Enter</kbd> | navigate and select in the storage trees |
| <kbd>Esc</kbd> | close a dialog, palette or tooltip; in full screen, leave full screen |

## Help tips

A small **?** next to a heading or field opens an explanation. Hover over
it, focus it with the keyboard, or tap it on a phone. Pages keep their
descriptions there, so the forms themselves stay short.

## Forms only show what applies

When you create, edit or run a pipeline, the form shows only the fields
that matter for the job type, engine and trigger you picked. For example,
*Workers* shows only for Spark engines (never for copy / move, DuckDB or
Snowpark), and *Transformations*
disappears for data-health jobs. Rarely used options, such as mirroring
events to stderr or extra bind mounts, sit under **Advanced**. When a field
must be one of a known set (a CDM, engine, table, column, file format,
role or secret file), it is a drop-down list rather than a text box.

## Pages in this chapter

- **[Dashboard](Dashboard)** — The at-a-glance view.
- **[Submit](Submit-the-job-builder)** — Build and launch a job visually.
- **[Pipelines](Pipelines)** — Saved configs and pipeline packages.
- **[Workflows](Workflows)** — Chain pipelines on a canvas.
- **[Navigator](Navigator)** — The whole workspace as one live board.
- **[Jobs & runs](Jobs-runs)** — History, live canvas, reports.
- **[Data Space](Data-Space-explorer)** — Browse, inspect and export tables.
- **[Storage & warehouses](Storage-accounts-warehouses)** — Connections, addresses, engines.
- **[Configure](Configure-LLMs-secrets-CDMs-settings-setup)** — LLMs, secrets, CDMs, settings, setup wizard.
- **[Administration](Administration-users-approvals)** — Users, roles, approvals.
- **[Appearance](Appearance)** — Themes, colours, fonts.

---

← Previous: [Isolation & events](Isolation-events) · Next: [Dashboard](Dashboard) →
