*From nothing to a first successful run — choose the path that matches your environment.*

This chapter takes you from an empty machine to a finished run. Pick the
route that fits your environment; you can do the others later.

- **[0 · Quick test](Quick-test-with-the-installer)** — Run `./install.sh` for a complete Ovid2 in one folder — no Docker — with a real test at the end.
- **[0 · Single-user installation](Single-user-installation-with-the-installer)** — Let the installer set Ovid2 up in your account, start it with `ovid2 launch`, and bring a quick test along.
- **[1 · Install](Install-Ovid2)** — Install the package, create the config tree, and check the host with `ovid2 doctor`.
- **[2a · Local run (no Docker)](First-run-local-no-Docker)** — Run a tiny pipeline in-process on your laptop. Takes about five minutes.
- **[2b · Docker run](First-run-Docker)** — Build the image and run the bundled example pipeline on an isolated Spark cluster.
- **[2c · Web panel run](First-run-web-panel)** — Start the panel and worker, connect storage, and submit from the browser.
- **[Shared server?](Dev-instances-on-a-shared-server)** — Give every developer a private, isolated panel with `ovid2 dev`.

## Requirements at a glance

| Need | For | Notes |
| --- | --- | --- |
| Python 3.11+ | everything | 3.14 is the development and image target. 3.15 is not supported yet. |
| JDK 17 or 21 | Spark runs on the host (`--local`) | Not needed for DuckDB or in-container runs. |
| Docker + Compose | containerised runs, isolated clusters | Not needed for `--local`. |
| Storage credentials | the systems you read and write | Stored in `secrets.d/`, mode 0600. |
| OMOP `CONCEPT` bundle | OMOP pipelines, concept joins | Under `$OVID2_MATERIAL_DIR/omop_cdm/v5.3/`. |

> [!TIP]
> If you only want to *see* Ovid2 work, take the [local run](First-run-local-no-Docker).
> It needs no Docker, no cluster and no cloud account.

## What you will have at the end

- The `ovid2` command on your `PATH`.
- A config tree at `$XDG_CONFIG_HOME/ovid2/`, holding connections,
  addresses, engines, pipeline configs, `settings.json` and `secrets.d/`.
- A finished run with an instance id, an event log and output at the exact
  address you chose.

Next: [Install Ovid2](Install-Ovid2).

---

← Previous: [Glossary](Glossary) · Next: [Quick test with the installer](Quick-test-with-the-installer) →
