# Security Policy

## Disclaimer

Community-maintained open-source project. **Not affiliated with, endorsed by, or
sponsored by Nutanix, Inc.** Product and trademark names (Nutanix, Prism, AHV)
belong to their owners. Source is publicly auditable under the MIT license.

## Reporting Vulnerabilities

Report privately via a GitHub Security Advisory on
[github.com/AIops-tools/Nutanix-AIops](https://github.com/AIops-tools/Nutanix-AIops/security/advisories)
or email zhouwei008@gmail.com. Please do not open public issues for security
reports.

## Security Design

### Credential Management
- Per-target Prism Central passwords live **encrypted** in
  `~/.nutanix-aiops/secrets.enc` (Fernet/AES-128 + scrypt-derived key; chmod
  600), never in `config.yaml` and never in source. The master password is
  never stored — only a per-store random salt and the ciphertext are on disk.
- A legacy plaintext env var `NUTANIX_<TARGET_NAME_UPPER>_PASSWORD` is still
  honoured as a fallback with a deprecation warning (migrate with
  `nutanix-aiops secret migrate`).
- The password is used for HTTP Basic auth at request time and held only in
  memory. It is never logged or echoed; the config file holds only host, port,
  username, and TLS settings. Note: the Prism Central account needs REST API
  rights, not just WebUI access.

### Governed Operations
Every MCP tool runs through the bundled `@governed_tool` harness
(`nutanix_aiops.governance`):
- **Audit** — calls logged to a local SQLite DB when storage is available under `~/.nutanix-aiops/`
  (relocatable via `NUTANIX_AIOPS_HOME`), agent-attributed, secret-redacted.
- **Token/runaway budget** — hard ceilings (`NUTANIX_MAX_TOOL_CALLS` /
  `NUTANIX_MAX_TOOL_SECONDS`) plus an on-by-default guard that trips a tight
  poll/retry loop, preventing unbounded API consumption (e.g. polling a slow
  session).
- **Risk-tier labeling** — every audit row carries a descriptive tier derived
  from the tool's declared `risk_level`; it labels the row for a reviewer, it
  does not gate the call. Whether a write is permitted is the agent's
  judgement or the connecting account's permissions, not the skill's.
- **Undo-token recording** — reversible writes capture the entity's BEFORE state
  and record an inverse descriptor (e.g. `vm_power_on`→re-power to prior state,
  `vm_update`→restore prior CPU/memory, `vm_migrate`→migrate back to the prior
  host) so the change can be rolled back.
- **Automatic ETag / If-Match** — every mutation first fetches the entity's
  current ETag and sends it back as `If-Match`, preventing lost-update (mid-air
  collision) races the v4 API would otherwise reject.

### State-Changing Operations
Destructive writes — `vm_delete`, `vm_migrate`, `storage_container_delete`,
`subnet_delete`, `image_delete`, `snapshot_delete`, `snapshot_restore`,
`pd_failover`, `lcm_update` — are `risk_level=high`, accept a `dry_run` preview,
and are tagged tier `review` on the audit row; `NUTANIX_AUDIT_APPROVED_BY` +
`NUTANIX_AUDIT_RATIONALE` optionally annotate who authorized the call and why —
they are never required and never block. The CLI additionally double-confirms
`vm delete` and `vm migrate` and supports `--dry-run`. Reversible medium/low
writes capture before-state and, where a safe inverse exists, record an undo
token.

### SSL/TLS Verification
`verify_ssl` defaults to true; trust the issuing CA and keep verification enabled.

### Prompt-Injection Protection
All server-returned text (VM/cluster names, alert titles, extIds, event fields)
is passed through a `sanitize()` truncate + control-character strip before
reaching the agent.

### Network Scope
No webhooks, no telemetry, no outbound calls beyond the configured Prism Central
REST API endpoint (HTTPS :9440). No post-install scripts or background services.

## Static Analysis

```bash
uvx bandit -r nutanix_aiops/
uv run ruff check .
```

## Supported Versions

The latest released version receives security fixes. This is a preview (0.x);
pin a version in production.

## Audit availability and telemetry

Real writes first commit a `pending` audit intent. If audit storage is unavailable,
the upstream write does not start. If finalization fails after an upstream call,
the intent stays visible and further writes in that process are blocked. Check
that the process is no longer executing and verify server state before calling
`AuditEngine.reconcile_pending(audit_id)` to mark the intent `unknown`.

Reads and dry-run previews continue when audit storage fails, with a warning
rather than a durable row. New audit rows store outcome summaries instead of
full business responses; older rows and rotated archives are not rewritten
automatically. Parameter redaction still follows each tool's
`sensitive_params`. `AIOPS_WORKFLOW_ID` supplies a correlation ID, and optional
`AIOPS_TELEMETRY=1` emits metadata-only JSON logs. `AuditEngine.health()`
reports availability, write blocking, failure count, and pending intent count.
On POSIX the rotation lock spans processes; on Windows it is process-local.
