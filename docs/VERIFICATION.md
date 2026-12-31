# Live verification — Nutanix Prism Central

## Deployment guidance — v0.14.4 (2026-12-31)

Explain how to inject the master password at launch and protect process environments, legacy files and backups. Recommend trusted certificates and verified TLS for remote connections.

Documentation review only. The examples describe deployment choices. They do not change defaults, enforce access controls or establish new live verification. Runtime and governance code are unchanged.

References include [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html).

## Response integrity — v0.14.3 (2026-12-29)

Reject empty, null or undecodable JSON reads with an explicit API error. Keep legitimate empty write acknowledgements. Route malformed nonempty write responses through the existing uncertain-outcome path. Validate each inventory page before aggregation and reject unreadable ETag reads.

Local regressions in `tests/test_response_integrity.py` exercise HTTPX response decoding with a mock transport. No new live deployment verification is claimed. These checks cover the tested paths and do not validate every upstream response schema.

References include [HTTP 204 semantics](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.3.5), [JSON syntax](https://www.rfc-editor.org/rfc/rfc8259.html#section-2). The decision to require data for a JSON read is a client contract.

`nutanix-aiops` is exercised by a **mock-only test suite** (`uv run pytest`, no
real Prism Central). It has **not** yet been validated end-to-end against a live
Prism Central deployment. This document records that status honestly and defines
exactly what a live verification run must cover, so the result is reproducible
and auditable rather than a subjective "seems fine".

## What the mock baseline already guarantees

- Every module imports; the Typer CLI builds; every MCP tool carries the
  `@governed_tool` harness marker `_is_governed_tool` (`tests/test_smoke.py`).
- The pure diagnostics/RCA heuristics (`ops/diagnostics.py`) are unit-tested
  against synthetic telemetry: every threshold trip, healthy-input cleanliness,
  worst-first ranking, and missing/unparseable-field robustness.
- The ETag-aware connection is tested: `get_with_etag` captures the `ETag`
  header and mutations send it back as `If-Match`.
- `list_all` auto-pagination stops correctly on a partial page.
- Reversible writes capture BEFORE-state into `priorState` and record an inverse
  undo descriptor (tested with a mocked connection).
- Agent-supplied identifiers are percent-encoded before entering a URL path
  (traversal test).

What it does **not** guarantee: that the v4 REST call shapes, field names, ETag
semantics, and async task behaviour match a real Prism Central build.

## Prerequisites for a live run

A reachable Prism Central on HTTPS `:9440`. **Nutanix Community Edition (CE)**
makes this free and self-hostable: a single-node CE cluster plus an X-Small
Prism Central VM is enough for every box below.

Create a **least-privilege Prism Central account with REST API rights** (Web UI
access alone is not sufficient — `doctor`'s REST-RBAC preflight catches this),
and a **throwaway test VM** you are willing to power off, snapshot, update, and
delete. Never verify against production guests.

```bash
uv tool install nutanix-aiops
nutanix-aiops init            # encrypted secret store; TLS verify on by default
                              # (CE self-signed certs may need verify_ssl=false)
```

## Verification checklist

Tick every box. A box that cannot be ticked is a verification gap — record it,
do not silently pass.

### 1. Connectivity (the fastest live gate)
- [ ] `nutanix-aiops doctor` → all green: config, encrypted secret store,
      a real Prism Central call, and the REST-RBAC preflight.

### 2. Reads return real, well-shaped data
- [ ] `nutanix-aiops cluster list` → the actual registered clusters, with
      populated extId / name / AOS version / hypervisor types.
- [ ] `nutanix-aiops cluster hosts` → every node appears, with a real
      `nodeStatus`, core count, and memory.
- [ ] `nutanix-aiops vm list` → both **AHV and ESXi** guests are returned under
      the same Prism Central (the mixed-hypervisor claim).
- [ ] `nutanix-aiops diagnose cluster-health` → the storage percentages match
      what the Prism UI shows; `resiliencyState` matches Prism's fault-tolerance
      panel; no crash on missing fields.
- [ ] `nutanix-aiops diagnose alert-triage` → per-severity counts match the
      Prism alerts page; the oldest unresolved alert is the right one.
- [ ] `analyze_alert <extId>` on a real firing alert → related events on the same
      affected entity are actually correlated.

### 3. A reversible write + its undo (governance closes the loop)
- [ ] `nutanix-aiops vm delete <test-vm-extId> --dry-run` → prints the exact
      `DELETE` call and changes nothing.
- [ ] `vm_update` on the test VM (change vCPU or memory) → the change lands, the
      result carries an `_undo_id`, and a row appears in
      `~/.nutanix-aiops/audit.db`.
- [ ] `nutanix-aiops undo apply <id>` → the **prior** vCPU/memory is restored,
      proving undo captured pre-state rather than guessing it.
- [ ] `vm_migrate` to another host then `undo apply` → the VM returns to its
      original host.

### 4. ETag / If-Match and pagination behave against the real API
- [ ] A mutation succeeds **without** the caller supplying an ETag (the tool
      fetched and sent `If-Match` itself).
- [ ] Force a stale ETag (mutate the entity in the Prism UI between fetch and
      write) → the API returns a precondition failure and it surfaces as a clean
      error, not a traceback.
- [ ] An entity type with **more than one page** (e.g. alerts or tasks on a busy
      estate) returns the full set from `list_all`, not just page one.

### 5. An async task is polled, not re-issued
- [ ] A long operation (`vm_clone` or `lcm_update`) returns a task extId, and
      `task_list` follows it to completion without re-issuing the operation.

### 6. Governance records, it does not gate
- [ ] The harness authorizes nothing — there is no read-only, deny-rule, or
      approver gate to test.
- [ ] A tight poll loop trips the runaway budget guard rather than hammering
      Prism Central.
- [ ] The audit row for each write records tier, and any approver/rationale
      supplied (an optional annotation, not a requirement).

### 7. Cleanup
- [ ] Delete the test VM and any snapshots/recovery points created above;
      confirm each deletion is audited and tagged `high`.

## Least-verified paths

These need live attention first, because the mock suite can say least about them:

- `lcm_update` (LCM firmware/software upgrade) and `lcm_precheck`
- `pd_failover` (protection-domain failover)
- **ESXi**-backed VM listing under Prism Central. Before 2026-10-15 this listing could not have
  worked: only the AHV endpoint was read, and the hypervisor label came from `source.entityType`
  (a clone-source field). It now reads `/api/vmm/v4.0/esxi/config/vms` — path and field names taken
  from Nutanix's own `ntnx-vmm-py-client` (4.0.1 and 4.3.2), not live-verified. Check: ESXi rows
  appear with `hypervisor: ESXi` and `numCpus`; a cloned AHV VM still reads `AHV`; on a PC without
  ESXi the read returns empty rather than `esxiError`.
  ⚠️ **Must check before trusting the default**: `include_esxi=True` is the default, so on a
  pure-AHV Prism Central the ESXi call is made on every `vm_list` / `fleet_overview`. If that
  endpoint answers 404 (no ESXi surface on that PC build) instead of an empty list, every call
  carries `esxiError` and `truncated: null` and the overview lists `vms` as incomplete — a
  permanent false alarm. Do not special-case 404 until a live PC shows which it returns.
- Snapshot / recovery-point restore (`snapshot_restore`)

## Recording the result

Write the run up with the **Prism Central and AOS versions** and the date, note
any field-shape mismatch found (fix it and cover it with a test), and update the
product line's verification ledger so the debt list stays accurate.

## Notes for maintainers

- `doctor` is the single fastest live entry point; always start there.
- `nutanix-aiops diagnose cluster-health` is the best second step: it reads
  clusters, hosts, and storage containers in one shot, so a single command
  exercises three collection paths at once.

## Governance hardening — local synthetic verification (2026-10-30)

The shared governance tests exercise a durable `pending` row before a write, refusal when the audit DB cannot persist that row, a visible pending row after finalization failure, explicit reconciliation to `unknown`, async/preview parity, result minimization, and metadata-only telemetry with `AIOPS_WORKFLOW_ID`. The tests use a temporary SQLite DB and synthetic tools; they do not claim a new live upstream write was performed. Existing audit rows and rotated archives from earlier releases are not automatically scrubbed. A pending intent from another process is never auto-reconciled. On POSIX the rotation/intent lock spans processes; on Windows it currently protects only threads in this process.


## MCP execution outcome consistency — 2026-12-27

The shared adapter now executes the SDK tool callable once without result
conversion, waits for the original governed value to complete audit/undo,
then uses SDK metadata conversion and projects explicit execution errors or
outcomeUnknown into isError=true. Ordinary business lists or strings are not
classified by searching their content. Legacy list/text failures have internal
carriers; JSON shapes are retained. Unknown list failures add outcomeUnknown
and the existing verify-before-retry note to their error item. Audit keeps
summary-only error/unknown metadata and does not record false failure undo.
This corrects implementation of the existing outcome contract; no authorization
switch, approval gate, audit bypass or automatic retry was introduced.

The new test_mcp_execution_outcomes.py regressions fail against this repository's
pre-fix HEAD. They cover explicit unknown without an error field, null and
nested item-error successes, raw value compatibility and real stdio sessions.
A synthetic mutation checks durable pending intent before its one execution,
final audit status and no undo on failure. Synthetic failures use this tool's
own existing exception classification; no production requests or faults are
involved. Read-only previews have no uncertain-exception handler and skip that
specific case while still testing explicit unknown result projection. These
are local protocol tests, not newly claimed live platform acceptance.

Release validation for 0.14.1: 425 passed in 177.29s (0:02:57). Ruff, Bandit (zero Medium+)
and all five root gates passed. Fresh outside-checkout wheel installation with
site-packages imports and the resolved MCP SDK passed the outcome suite;
additional declared-return-schema regressions passed in source and installed
environments. This is local protocol evidence, not new live platform testing.


## CLI input and current documentation — 2026-12-29

The new `test_cli_secure_inputs.py` contract covers encrypted stdin storage,
hidden-prompt compatibility, legacy argv warnings on stderr, whitespace and
line-ending handling, bounded reads, and failure before password resolution
or storage for invalid inputs. These use synthetic credentials and isolated
stores; they add no live platform acceptance or production fault evidence.
The original credential path failed the new regressions before the correction.

Current installation examples and capability claims were reviewed separately
from historical verification records. Vendored governance source, platform
operations, authorization, risk levels, budgets and undo design are unchanged.
Full release validation and actual channel acceptance are recorded separately.

Release-candidate validation after the 0.14.2 bump: the locked full
suite passed (476 collected cases), Ruff passed, and Bandit reported zero
Medium-or-higher findings. A fresh outside-checkout installation of the built
wheel matched all Python source hashes and passed the MCP outcome tests.
All 35 tool suites and all five handbook gates passed for this batch.
