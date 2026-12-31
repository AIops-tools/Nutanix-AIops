# Changelog

## v0.14.4 — 2026-12-31

- Explain how to inject the master password at launch and protect process environments, legacy files and backups. Recommend trusted certificates and verified TLS for remote connections.
- Documentation and release metadata only. Runtime behavior and governance are unchanged.

## v0.14.3 — 2026-12-29

- Reject empty, null or undecodable JSON reads with an explicit API error. Keep legitimate empty write acknowledgements.
- Route malformed nonempty write responses through the existing uncertain-outcome path.
- Validate each inventory page before aggregation and reject unreadable ETag reads.

## v0.14.2 — 2026-12-29

- Add bounded `secret set --stdin` input, retain hidden prompts and legacy `--value` compatibility, and warn about command-line exposure on stderr. Reject invalid or conflicting stdin before unlocking the credential store.
- Default current setup examples to TLS certificate verification and clarify encrypted-store scope and legacy plaintext cleanup.
- Clarify current audit persistence boundaries and retain historical verification evidence.

- Add layered PR/push CI, weekly full/compatibility runs, and full release checks with verified wheel artifacts.

## v0.14.1 — 2026-12-27

- Fixed execution failures and unknown outcomes being returned with a successful MCP envelope. Governance completes on the original result before one SDK conversion; the operation executes once.
- Explicit legacy list/text failure carriers preserve JSON shapes while recording truthful error/unknown audit summaries and avoiding false undo records. Ordinary business lists, nested item errors and literal text remain successful.
- Added direct and actual stdio regressions for outcome flags, audit results, a single durable intent, one execution, success boundaries and raw value compatibility. Authorization, durable-intent enforcement, budgets and undo policy are unchanged.

## v0.14.0 — 2026-10-30

### Security and observability (BREAKING)
- **BREAKING:** Writes now require a durable audit intent before contacting the upstream platform. If the audit database cannot accept the intent, the write fails closed; a failed final audit update leaves an unresolved `pending` intent.
- Real writes now commit a durable `pending` audit intent before the upstream call. If audit storage is unavailable, the write does not start; a failed final update leaves a visible pending intent and blocks further writes in that process.
- Audit rows retain outcome metadata instead of full business responses. `AIOPS_WORKFLOW_ID` links calls across a workflow; optional `AIOPS_TELEMETRY=1` emits metadata-only JSON events and `AuditEngine.health()` reports audit failures and pending intents.


## v0.13.0 — 2026-10-15

### Fixed
- The MCP server moved from a top-level `mcp_server` package to
  `nutanix_aiops.mcp_server`. Every AIops tool used to ship its own top-level
  `mcp_server`, so installing two of them into one environment merged the two
  into one package: `nutanix-aiops-mcp` could start another tool's server, and
  `nutanix-aiops undo` wrote audit and undo rows into the other tool's home
  directory. Installs through `uvx`, the Claude Code plugin or the OpenClaw
  bundle were isolated and unaffected. The `nutanix-aiops-mcp` command is
  unchanged; only code that imported `mcp_server` directly must now import
  `nutanix_aiops.mcp_server`.

## v0.12.0 — 2026-10-15

### Added
- MCP tool annotations derived from each tool's governance `risk_level`, so
  clients can gate approval from `tools/list` alone. `low` tools advertise
  `readOnlyHint: true`; every other tool advertises `readOnlyHint: false` and
  `destructiveHint: true`. The `medium` tier includes deletes and hard
  power-offs, so a tool is never advertised as non-destructive on the strength
  of its tier. `idempotentHint` only repeats an explicit declaration. The exact
  level is published in `_meta` under `io.github.AIops-tools/riskLevel`. These
  are hints for the client; audit and undo are unchanged.

### Fixed
- `vm_list` / `fleet_overview`: ESXi VMs were never returned and cloned AHV VMs
  were mislabelled. The hypervisor was read from `source.entityType`, which in the
  v4 model names what a VM was cloned from (`VM` / `VM_RECOVERY_POINT`), so every
  clone was reported with hypervisor `VM` and `include_esxi=False` dropped it.
  ESXi VMs are now read from their own endpoint (`/api/vmm/v4.0/esxi/config/vms`)
  and labelled by the endpoint they came from. If the ESXi read fails, the AHV rows
  are still returned with `esxiError` set and `truncated: null`, and
  `fleet_overview` reports it in `errors` instead of counting zero ESXi VMs.
  ESXi rows carry `numCpus`, and their `ipAddresses` is `null` because it is not read.

## v0.11.4 — 2026-09-17

### Fixed
- The "confirm before anything destructive" row said "the CLI adds a double confirmation on
  top" for nine tools; only `vm_delete` and `vm_migrate` have CLI commands. The other
  seven — including `snapshot_delete`, `subnet_delete` and `pd_failover` — are reachable
  only over MCP, where there is no confirmation step. Corrected, and the copyable system
  prompt now asks the model to confirm them itself.

## v0.11.3 — 2026-09-15

### Fixed
- CLI commands that read the engine without calling an MCP tool now write an
  audit row, as every MCP call does: they run through the same `@governed_tool`
  harness, budget and runaway guard included. Before, an operator's CLI reads
  left no trace in `audit.db`, contrary to the documented guarantee that MCP
  and CLI are audited alike. A test fails if any engine command escapes it.

## v0.11.2 — 2026-09-12

### Changed
- **The ClawHub bundle plugin moved from `@aiops-tools/nutanix-aiops` to
  `@zw008/nutanix-aiops`**, matching the publisher the skill has always been under.
  ClawHub cannot move a package between scopes — the scope is the publisher
  identity — so this is a republish under the new name; the old name is
  withdrawn. Install with:
  `openclaw plugins install clawhub:@zw008/nutanix-aiops`. Nothing about the Python
  package, the CLI, the MCP server or the Claude Code plugin changes.

## v0.11.1 — 2026-09-12

### Added
- **The OpenClaw install path is documented.** The ClawHub bundle channel went
  live but neither the README nor this skill said how to install from it:
  `openclaw plugins install clawhub:@aiops-tools/nutanix-aiops`. States the `uvx`
  prerequisite (without it the skill installs but reports `Visible to model:
  no`) and that the MCP server is pinned to this exact release.
- **Where an exported master password lives** is now stated next to the
  instruction to export it: readable by every process the shell starts, and
  kept in shell history.

## v0.11.0 — 2026-09-12

### Added
- **Installable as a Claude Code plugin.** `.claude-plugin/plugin.json` plus a
  root `.mcp.json` make this repo a plugin, so `/plugin install nutanix-aiops@aiops-tools`
  delivers the skill and registers the MCP server in one step. The server is
  pinned to the exact package version the manifest declares, so an audit row
  stays traceable to the code that produced it. Nothing about the tool itself
  changed — the CLI and the standalone MCP server work exactly as before.
- **Installable from ClawHub as an OpenClaw bundle plugin** (`@aiops-tools/nutanix-aiops`): one install delivers the skill *and* its MCP
  server, pinned to this exact release. `clawhub.ai/plugins`.

### Fixed
- **The skill was invisible to the model in OpenClaw.** Its metadata
  declared `requires.config` (OpenClaw reads that as config *keys*, not file
  paths, so it can never be satisfied), `requires.env` and `requires.bins`
  naming our own CLI — which a plugin user never has on PATH — plus a
  `primaryEnv` that turned a config path into an API-key prompt. Measured on
  OpenClaw 2026.6.35: `Visible to model: no`. It now requires
  `anyBins: [nutanix-aiops, uvx]` — either one suffices — with every variable kept
  in `optional.env` (still declared, no longer a load gate), which the same
  command reports as `Visible to model: yes`.
## v0.10.0 — 2026-08-10

### Fixed
- **An undetermined outcome no longer exits as a plain failure.** A write whose response was lost carries *both* `error` and `outcomeUnknown`, and the harness deliberately judges unknown first when writing the audit row — the change may have taken effect, so a blind retry could apply it twice. The CLI guard judged `error` first, so the audit said "may have taken effect" while the exit status told a script it had not happened. The two layers now agree (exit 2, not 1), and a test pins the ordering so it cannot silently flip back.
- **The CLI reported a refused or failed governed write as a success.** 3 write call sites printed the governed twin's payload and exited **0** whatever it said — and `@tool_errors` flattens every refusal, guard rejection and upstream failure into `{"error": ...}` rather than raising, so nothing downstream of a `&&` chain or a CI step could tell a blocked write from a landed one. The dry-run path already exited non-zero, which made the asymmetry worse: the preview was stricter than the write it previews. Results now route through a `checked()` helper — exit 1 on an error payload, exit 2 on an undetermined outcome, unchanged on success. This defect class had been fixed repo-by-repo several times and kept coming back; an audit across the whole line found it live in **18 of the 24 tools at once (87 call sites)**, so each tool now carries an invariant test that fails if any future CLI command prints a governed result without checking it.

## v0.9.0 — 2026-08-03

### Fixed
- **`undo apply` replays against the target the original write ran on.** It dispatched the inverse against whatever target the *caller* named — in practice the config's first entry — while the write's own target sat unused in the undo record. On a multi-target config the inverse therefore ran against the wrong host; it only looks harmless because the resource usually is not there, but two hosts holding the same name and the inverse **succeeds on the wrong one, silently**. An explicitly named target still wins. Line-wide: all 24 copies had the identical defect. Caught live in container-host-aiops, where a stop recorded against a Podman target replayed against a Portainer one.

## v0.8.0 — 2026-08-02

### Changed (BREAKING)
- **Requires MCP SDK 2.0** (`mcp[cli]>=2.0,<3.0`). `mcp.server.fastmcp` no longer exists in 2.0; the server is now built with `MCPServer` and reports its package version in the stdio handshake.

### Fixed
- **`undo apply` works from the CLI.** Every write tool is imported lazily inside its own CLI command, so a CLI-driven undo ran in a process where the inverse tool was never registered and failed with "inverse tool is not registered" — for every write tool. Only the MCP entry point, which imports the whole server, worked. Found while live-verifying against a real cluster.
- **An undetermined outcome is audited `unknown`, not `ok`.** The harness only classified a result as undetermined when the payload *also* carried an `error` key, so a write that looked successful but had not been confirmed was recorded as a success.


## v0.7.0 — 2026-07-21

### Changed
- CLI `--dry-run` previews for the remaining write commands now route through the governed twin (run the guards, land an audit row) instead of a static unaudited banner.

See RELEASE_NOTES.md for detail.


## v0.6.0 — 2026-07-21

### Changed (BREAKING)
- **Removed the authorization layer** — read-only mode, the approver gate, and rules.yaml deny are gone. The skill no longer decides read vs write; that is the agent's judgement or the connecting account's permissions. `<PREFIX>_READ_ONLY` now has no effect (a startup warning is logged); `<PREFIX>_AUDIT_APPROVED_BY`/`_RATIONALE` are optional audit annotations.
- The retained guarantee is **unbypassable audit over MCP and CLI alike** — no unaudited entry point. Harness = audit + runaway safety guard + undo + sanitize; `risk_level` is a descriptive audit label, not a gate.

See RELEASE_NOTES.md for tool-specific changes.


## v0.5.0 — 2026-07-20

### Fixed
- **Power-off, shutdown, delete and snapshot-restore refuse the Prism Central VM.** PC is itself a VM and is returned as an ordinary `vm_list` row; powering it off succeeded and the API that would power it back on ceased to exist, leaving the recorded undo permanently unapplicable.
- `lcm_update` now requires a passed `lcm_precheck`.
- `delete_subnet` captures the full prior state (VLAN id, cluster, IP config, pools) instead of only the name, so the audit row is enough to rebuild it by hand..
- Harness: a write whose response is lost is audited `status=unknown`, not `error` — it may have taken effect. Undo tokens gain `effectVerified` (undo.db migrated in place).
- Harness: a dry-run no longer records an undo token, and no longer requires a named approver. Guards now run on the preview path.
- Truncated strings end in an ellipsis instead of being cut silently; error messages are capped at 800 chars, not 300.

See RELEASE_NOTES.md for the full detail.

## v0.3.0 — 2026-07-17

### Added
- **Undo executor**: `undo list` / `undo apply <id>` (CLI + MCP) — apply a recorded replayable inverse; the dispatched inverse is re-gated by its own risk tier; single-use, dry-run, double-confirm, both wrapper + inverse audited.
- Coverage: ops/CLI/connection layers now near-fully tested.

## v0.2.1 — 2026-07-16

### Fixed
- **`secrets.enc` now follows `NUTANIX_AIOPS_HOME`** (secretstore hardcoded the real
  home directory; config/audit/undo already relocated — found in live verification).
- **Audit fidelity**: failures sanitized into `{"error": ...}` results by the MCP error
  layer are now audited as `status=error` (they previously read as `ok`, hiding failed
  attempts from exception reports), and no undo is recorded for a call that failed.
- **doctor crash fixed**: it referenced a nonexistent `api_key` field and crashed on any configured target.
- Undo replay fix: `create_snapshot` now resolves the REAL snapshot extId (the async task id is not a deletable entity); when unresolved, no undo is recorded.

### Tests
- `doctor` and the `init` wizard are now fully covered (previously ~10–20%); plus a
  regression test for the sanitized-failure audit status.

## v0.2.0 — 2026-07-13

Security-hardening release from a line-wide code review.

### Changed (behavior)
- **Secure by default**: with no `rules.yaml`, high/critical operations now require a
  named approver (`NUTANIX_AUDIT_APPROVED_BY`). A fresh install no longer allows
  destructive writes unattended; `init` seeds a starter `rules.yaml` you can edit,
  and an operator-authored rules file is honoured as-is.
- `__version__` is now single-sourced from package metadata (the previous release
  self-reported a stale version string).
- Sanitize docs no longer overstate scope: it strips control/format characters and
  truncates; semantic prompt-injection resistance must come from the consuming agent.

### Fixed
- Agent-supplied ids are percent-encoded in REST URL paths (path-traversal hardening, 25 sites).
- `init` TLS verification prompt now defaults to ON.
- Docs wording: migration positioning now vendor-neutral ("hypervisor-migration estates").

### Tests
- Governance persistence is now tested against REAL `audit.db`/`undo.db` files
  (write → audit row + inverse undo row with captured prior state).
- The CLI confirmed-write path (dry-run / double-confirm / governed execution) is
  covered end-to-end.
- `pytest-cov` added to the dev dependencies.

## v0.1.1

- Fix: `NUTANIX_AIOPS_HOME` now also relocates `config.yaml` (was hardcoded to `~/.nutanix-aiops`).
- Fix: **CLI writes are now audited + undo-recorded** via the governance path — previously only the MCP tools recorded audit/undo; CLI `manage`/`remediate`/etc. writes now go through the same `@governed_tool` layer (they keep their dry-run + double-confirm). CLI write output is now the governed JSON result. No API/tool changes.


All notable changes to nutanix-aiops are documented here. This project adheres
to [Semantic Versioning](https://semver.org/).

## [0.1.0] — preview

Initial preview release: governed AI-ops for **Nutanix Prism Central** (v4 REST
API) with a bundled governance harness. **Mock-validated only — not yet verified
against a live Prism Central.**

### Added

- **47 MCP tools** (21 read, 26 write), every one wrapped with the bundled
  `@governed_tool` harness (audit, policy, token/runaway budget, undo,
  risk-tiers):
  - **Clusters** (read) — `cluster_list`, `cluster_health`, `host_list`,
    `cluster_utilization`.
  - **VMs** — `vm_list` (AHV + ESXi), `vm_get` (surfaces ETag); `vm_power_on`
    (low), `vm_guest_shutdown` / `vm_power_off` / `vm_reboot` / `vm_create` /
    `vm_update` (med, undo prior CPU/mem) / `vm_clone` (med); `vm_delete` and
    `vm_migrate` (HIGH, dry-run; `vm_migrate` undo → prior host).
  - **Storage** — `storage_container_list`; `storage_container_create` /
    `_update` (med, undo prior); `storage_container_delete` (HIGH, dry-run).
  - **Network** — `subnet_list`, `subnet_get` (ETag); `subnet_create` (med);
    `subnet_delete` (HIGH, dry-run).
  - **Catalog** — `image_list`; `image_delete` (HIGH, dry-run); `category_list`;
    `category_create` (low); `category_assign` (med, bulk-assign to VMs).
  - **Data protection / DR** — `snapshot_list`, `recovery_point_list`,
    `protection_domain_list`; `snapshot_create` (low); `vm_protect` (med);
    `snapshot_delete` / `snapshot_restore` / `pd_failover` (HIGH, dry-run).
  - **Alerts** — `alert_list`, `event_list`, `audit_list`; `analyze_alert`
    (RCA — correlates an alert with related events into a probable-cause +
    suggested-actions summary); `alert_acknowledge` / `alert_resolve` (low).
  - **LCM** — `lcm_inventory`; `lcm_precheck` (low); `lcm_update` (HIGH
    firmware/software update, dry-run).
  - **Capacity** — `task_list`; `capacity_runway` (days-to-full forecast).
- **Automatic ETag / If-Match** handling on every mutation and **automatic
  pagination** on every list tool.
- **Mixed-hypervisor VM listing** — `vm_list` returns both AHV and ESXi guests.
- **Encrypted secret store** — the Prism Central password is stored encrypted in
  `~/.nutanix-aiops/secrets.enc` (Fernet + scrypt); never plaintext on disk.
  Legacy `NUTANIX_<TARGET>_PASSWORD` env var honoured as a fallback.
- **CLI** (`nutanix-aiops`) — `init` wizard, `secret` management, `doctor`
  (connectivity + REST-RBAC preflight), `overview`, `mcp`, and the `cluster` /
  `vm` sub-commands (`vm delete` / `vm migrate` with `--dry-run` + double
  confirm).
- **HTTP Basic-auth REST connection layer** over Prism Central `:9440` with
  centralised teaching error translation.

### Known limitations

- Preview / mock-only: validated against mocked v4 responses; needs live
  verification against a real Prism Central. Self-testable free on Nutanix
  Community Edition (CE) + X-Small Prism Central.
- The **LCM update**, **PD failover**, and **ESXi-VM listing** paths in
  particular are unverified against live systems.
- The Prism Central account needs REST API rights, not just Web UI access.
- Out of scope this release: IAM / users / roles, Files / Objects / Volumes
  services, reports, X-Play playbooks, and anything outside Prism Central v4.
</content>
