*Run Ovid2 as a service for a team — deployment, configuration, SSO and roles, secrets, the image, logs and upgrades.*

- **[Deployment](Deployment)** — systemd units, the reverse proxy, the host layout.
- **[Configuration](Configuration)** — Every file and directory, and what lives where.
- **[Settings profiles](Settings-profiles)** — Save, compare and switch the whole installation's settings.
- **[System check & true test](System-check-and-true-test)** — One report on the whole installation, and a real run of the sample pipeline.
- **[Authentication & roles](Authentication-roles)** — Google / Microsoft SSO, four roles, break-glass.
- **[Secrets](Secrets)** — secrets.d, scoped executors, warn → enforce.
- **[The Docker image](The-Docker-image)** — What it contains, and when to rebuild it.
- **[Logs & monitoring](Logs-monitoring)** — Journals, event logs, archives, audit.
- **[Maintenance](Maintenance)** — Backups, upgrades, retention, clean-up.

## Production checklist

- [ ] The panel binds to **loopback** and a TLS reverse proxy fronts it.
- [ ] **Authentication enabled**, with at least two `system_admin`s and a
      break-glass password set.
- [ ] Every file in `secrets.d/` is mode **0600** and owned by the service
      user (`ovid2 doctor`).
- [ ] `OVID2_SECRETS_SCOPE_MODE=enforce` once the warn-mode logs are clean.
- [ ] Raw-feed storage accounts mounted **read-only** (`mount_mode: ro`).
- [ ] The image rebuilt from the deployed commit (`ovid2 image build`).
- [ ] The worker running as a service, with `--max-parallel` sized to the
      host.
- [ ] Backups of `$XDG_CONFIG_HOME/ovid2/` (including `secrets.d/` and the
      pipeline salts) and of `scheduler.db`.
- [ ] Retention set to match your policy (*Settings → Retention*).

---

← Previous: [Approvals](Approvals) · Next: [Deployment](Deployment) →
