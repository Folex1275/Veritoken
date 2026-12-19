# Storage TTL Maintenance Schedule

This document defines the recurring maintenance schedule for Soroban contract storage TTL (time-to-live) on the Veritoken RWA token contracts. It captures the storage tiers, TTL constants, and extension behavior implemented in the contracts, and turns that knowledge into a repeatable operating procedure with cadence, owners, spot-checks, thresholds, and escalation.

> **Scope:** This schedule covers the storage entries defined in `contracts/rwa-token/src/storage_types.rs` and `contracts/rwa-token/src/lib.rs`. It does not cover off-chain databases, frontend caches, or indexer state.

---

## 1. Background: Storage Tiers and TTL Constants

Soroban persists contract data in three storage tiers, each with independent TTL semantics:

| Tier | Persistence | Typical use in this repo | TTL extension API |
| --- | --- | --- | --- |
| **Instance** | Shared with the contract instance; loaded on every invocation | Contract config, admin, token metadata, counters | `env.storage().instance().extend_ttl(threshold, extend_to)` |
| **Persistent** | Survives archival; keyed per entry | Balances, allowances, KYC records, compliance flags, per-account state | `env.storage().persistent().extend_ttl(&key, threshold, extend_to)` |
| **Temporary** | Cheap, short-lived; not archived | Ephemeral scratch values, short-lived locks | `env.storage().temporary().extend_ttl(&key, threshold, extend_to)` |

### 1.1 TTL constants

The canonical TTL constants live in `contracts/rwa-token/src/storage_types.rs`. Treat that file as the **source of truth**; the values below are a snapshot for planning and must be re-verified against the source during every review (see §6).

| Constant (as defined in `storage_types.rs`) | Tier | Purpose |
| --- | --- | --- |
| `INSTANCE_TTL_THRESHOLD` / `INSTANCE_TTL_EXTEND_TO` | Instance | Minimum remaining TTL before extension, and target TTL after extension, for instance storage |
| `PERSISTENT_TTL_THRESHOLD` / `PERSISTENT_TTL_EXTEND_TO` | Persistent | Same semantics for persistent entries (balances, allowances, KYC, compliance) |
| `TEMPORARY_TTL_THRESHOLD` / `TEMPORARY_TTL_EXTEND_TO` | Temporary | Same semantics for temporary entries |

> **Assumption A1:** Constant names above follow the `*_TTL_THRESHOLD` / `*_TTL_EXTEND_TO` convention. If `storage_types.rs` uses different identifiers, update this table and the commands in §4 before relying on them. Do not duplicate the numeric values here — read them from source.

### 1.2 Extension behavior

- Extension is **lazy**: TTL is bumped when a contract entry point touches the relevant storage entry and the remaining TTL is at or below the configured threshold. There is no background job inside the contract.
- `extend_ttl` is a no-op when the remaining TTL is already above the threshold, so calling it on every write is safe but not free.
- **Instance storage** TTL is extended by entry points that call `extend_instance_ttl` (or the equivalent helper in `lib.rs`). If an entry point does not extend instance TTL, the instance can expire even while persistent entries remain live.
- **Persistent storage** TTL is extended per key. A key that is never read or written again will eventually expire and be archived; restoring it requires an explicit restore operation and fees.
- **Temporary storage** is intentionally short-lived. Do not store anything in temporary storage that must survive across long idle periods.

> **Assumption A2:** The exact set of entry points that call `extend_ttl` is defined in `contracts/rwa-token/src/lib.rs`. The spot-check in §4.2 verifies this set has not drifted.

---

## 2. Why a Maintenance Schedule

TTL is not self-maintaining. Two failure modes are common:

1. **Idle-contract expiry** — a deployed contract receives no traffic for longer than its instance TTL, so the instance (and its config) is archived. The next user interaction fails or requires a restore.
2. **Dormant-key archival** — a persistent entry (for example, a KYC record or a large balance holder) is not touched for longer than its persistent TTL and is archived. Reads then require a restore, which costs fees and adds latency.

This schedule exists to detect both before they affect users, and to keep the TTL constants aligned with operational expectations.

---

## 3. Cadence and Owners

| Task | Cadence | Owner | Trigger / notes |
| --- | --- | --- | --- |
| TTL constant review | Quarterly, and on every contract upgrade | Contract maintainer | Cross-check `storage_types.rs` against this doc and `docs/contract-upgrade-decision-checklist.md` |
| Live TTL spot-check (testnet) | Monthly | Operations / release engineer | Run §4.2 against the testnet deployment |
| Live TTL spot-check (mainnet) | Monthly, and before any planned maintenance window | Operations / release engineer | Run §4.2 against mainnet; record results in the ops log |
| Idle-contract watch | Weekly (automated or manual) | Operations | Confirm at least one benign read/write per deployed contract, or schedule an extension |
| Incident-driven check | On any `Error(Contract, #…)` or restore-related incident | On-call engineer | Follow `docs/incident-response.md`; run §4.2 as part of triage |
| Documentation drift check | Monthly | Docs maintainer | Run `scripts/check-drift.sh`; confirm this doc still matches source |

> **Assumption A3:** "Operations / release engineer" and "Contract maintainer" are role labels, not named individuals. Assign named owners in the team's operational tracker; do not commit personal identifiers to this repository.

---

## 4. Procedures

All commands below are **synthetic examples**. Replace placeholders (`<CONTRACT_ID>`, `<NETWORK>`, `<ADMIN_IDENTITY>`) with values from your environment. Never commit real contract IDs, secret keys, or seed phrases.

### 4.1 Pre-flight: confirm constants from source

Run from the repository root:

```bash
# Show the TTL constants as currently defined in source
grep -n "TTL" contracts/rwa-token/src/storage_types.rs

# Show where TTL extension is invoked in the contract
grep -n "extend_ttl\|extend_instance_ttl" contracts/rwa-token/src/lib.rs
```

Compare the output against §1.1 and §1.2. If anything differs, update this document in the same pull request that changed the source.

### 4.2 Live TTL spot-check

Use the repository CLI wrapper (`scripts/veritoken-cli.sh`) so network and identity flags stay consistent. Example for testnet:

```bash
# 1. Confirm the deployment is healthy and matches the expected WASM hash
./scripts/verify-deployment.sh --network testnet --contract <CONTRACT_ID>

# 2. Read a representative persistent entry (synthetic example: a KYC record)
./scripts/veritoken-cli.sh --network testnet --contract <CONTRACT_ID> \
  get-kyc --account <SYNTHETIC_ACCOUNT>

# 3. Read instance-level config (synthetic example: token metadata)
./scripts/veritoken-cli.sh --network testnet --contract <CONTRACT_ID> \
  get-metadata

# 4. Inspect the contract's storage TTL via the Soroban CLI (read-only)
soroban contract storage --network testnet --id <CONTRACT_ID> \
  --key <SYNTHETIC_KEY> --durability persistent
```

Record for each check:

- Date and network
- Contract ID (redacted to first/last 4 characters in shared notes)
- Remaining TTL (ledgers) for instance and at least one persistent key
- Whether the read succeeded without a restore

> **Environment limit:** Step 4 depends on the installed `soroban` CLI version and its `contract storage` subcommand. If your CLI version does not support it, use the SDK read path in `scripts/veritoken-cli.sh` and note the limitation in the ops log. Do not mark the check as verified if the command was not actually run.

### 4.3 Idle-contract watch

Weekly, confirm each deployed contract has received at least one benign interaction within the last instance TTL window. If a contract has been idle:

1. Perform a read-only call (for example `get-metadata`) to trigger lazy extension if the threshold is crossed.
2. If the read fails with an archival/restore error, escalate per §5 and follow `docs/incident-response.md`.
3. Record the interaction in the ops log.

> **Assumption A4:** A read-only call is sufficient to extend instance TTL only if the entry point calls `extend_instance_ttl`. Confirm against §4.1 before relying on this. If it does not, use an admin entry point that does.

### 4.4 Documentation drift check

```bash
./scripts/check-drift.sh
```

Confirm the script reports no drift between this document, `README.md`, and the operations docs listed in §7.

---

## 5. Thresholds and Escalation

| Signal | Threshold | Action |
| --- | --- | --- |
| Instance remaining TTL | Below `INSTANCE_TTL_THRESHOLD` and no traffic in the last 7 days | Schedule a benign interaction; notify operations |
| Instance remaining TTL | Below 10% of `INSTANCE_TTL_EXTEND_TO` | Escalate to on-call; treat as a potential outage |
| Persistent key remaining TTL | Below `PERSISTENT_TTL_THRESHOLD` for a key known to be active | Trigger a read/write on that key; notify the contract maintainer |
| Persistent key archived | Any | Follow `docs/incident-response.md`; restore and record fees |
| TTL constant mismatch between source and this doc | Any | Open a docs PR in the same change window as the source change |
| `verify-deployment.sh` failure | Any | Do not proceed with spot-check; escalate per `docs/incident-response.md` |

Escalation path: **Operations / release engineer → Contract maintainer → On-call engineer**. For security- or compliance-sensitive entries (KYC, compliance flags), involve the subject-matter reviewer named in `docs/contract-upgrade-decision-checklist.md` before changing any TTL constant.

---

## 6. Review Record Template

Copy this block into the ops log or the pull request that performs the check:

```text
Date:            YYYY-MM-DD
Network:         testnet | mainnet
Contract:        <first4>…<last4>
Performed by:    <role label>
Commands run:    §4.1, §4.2 (steps 1–4), §4.4
Instance TTL:    <ledgers remaining>
Persistent TTL:  <ledgers remaining> (key: <redacted>)
Result:          PASS | FAIL | PARTIAL (reason)
Environment:     soroban CLI <version>, <OS>
Limitations:     <e.g. step 4 unsupported by CLI version>
Follow-ups:      <issue links or "none">
```

---

## 7. Related Documents

- `README.md` — repository overview and links to this schedule
- `docs/contract-initialization-prerequisites.md` — pre-deployment setup, including TTL-related configuration
- `docs/contract-upgrade-decision-checklist.md` — upgrade review, including TTL constant changes
- `docs/contract-size-budget.md` — WASM size constraints that interact with storage layout
- `docs/deployment-automation.md` — deployment scripts referenced in §4.2
- `docs/incident-response.md` — escalation and restore procedures
- `scripts/admin/README.md` — admin entry points used for benign interactions
- `scripts/veritoken-cli.sh` — CLI wrapper used in §4.2
- `scripts/verify-deployment.sh` — deployment health check used in §4.2
- `scripts/check-drift.sh` — documentation drift check used in §4.4

---

## 8. Assumptions and Validation Limits

- **A1–A4** above record naming and behavior assumptions that must be re-verified against `contracts/rwa-token/src/storage_types.rs` and `contracts/rwa-token/src/lib.rs` before each review.
- Numeric TTL values are intentionally **not** duplicated in this document; read them from source to avoid drift.
- Network-dependent steps (§4.2, §4.3) are **not** marked verified unless actually exercised. Record the environment and any CLI limitations in the review record (§6).
- All examples use synthetic placeholders. Do not include secrets, private keys, seed phrases, real contract IDs, or personal/KYC data in this document or in review records.
- This schedule does not change contract behavior. Any change to TTL constants or extension logic is out of scope here and must follow `docs/contract-upgrade-decision-checklist.md`.

---

## 9. Validation Evidence

To validate this document itself (no network required):

```bash
# Confirm referenced files exist
for f in README.md docs/contract-initialization-prerequisites.md \
         docs/contract-upgrade-decision-checklist.md docs/contract-size-budget.md \
         docs/deployment-automation.md docs/incident-response.md \
         scripts/admin/README.md scripts/veritoken-cli.sh \
         scripts/verify-deployment.sh scripts/check-drift.sh; do
  test -f "$f" && echo "OK  $f" || echo "MISSING  $f"
done

# Confirm TTL constants referenced in §1.1 exist in source
grep -n "TTL" contracts/rwa-token/src/storage_types.rs

# Confirm extension calls referenced in §1.2 exist in source
grep -n "extend_ttl\|extend_instance_ttl" contracts/rwa-token/src/lib.rs

# Documentation drift check
./scripts/check-drift.sh
```

Record the output of these commands in the pull request that introduces or updates this document. If any referenced file is missing or renamed, update §7 in the same change.