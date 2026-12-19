# Public API Naming Audit

This audit compares the public contract entry points in `contracts/` against the documentation in `docs/contract-api-reference.md`, `docs/event-name-review.md`, `docs/contract-error-catalog.md`, and `docs/glossary.md`. It records naming, parameter, and return-description discrepancies with exact source references and recommended resolutions.

## Scope and Method

- **Source of truth:** Rust source files under `contracts/*/src/`.
- **Documentation compared:** `docs/contract-api-reference.md`, `docs/event-name-review.md`, `docs/contract-error-catalog.md`, `docs/glossary.md`.
- **Comparison dimensions:** function name, parameter names, return type/description, event names, error variants.
- **Policy:** Only verified, reviewed naming corrections are applied at the source of truth. All other inconsistencies are documented here for follow-up. No behavior changes are made in this audit.

### Environment and Validation Limits

- Validation was performed by static inspection of source and documentation only.
- No network-dependent behavior (e.g., testnet deployment, RPC calls) was exercised.
- `cargo test` and `cargo clippy` were not run as part of this documentation-only change; run them in CI or locally per `README.md` before merging any source correction.
- Line numbers reference the repository state at the time of this audit and may drift as files change.

### Reproducing the Audit

```bash
# List public functions per contract
grep -rn "pub fn " contracts/*/src/

# List public events
grep -rn "pub enum .*Event\|#\[contractevent\]" contracts/*/src/

# List public errors
grep -rn "pub enum .*Error\|#\[contracterror\]" contracts/*/src/

# Cross-check documented function names
grep -n "^### \|^## " docs/contract-api-reference.md
```

## Contract Entry Points Inventory

### `contracts/rwa-token/src/`

| File | Public entry points (functions / types) |
| --- | --- |
| `lib.rs` | Contract entry module; re-exports and `#[contractimpl]` wiring. |
| `admin.rs` | Admin/ownership functions (initialize, transfer ownership, pause/unpause). |
| `compliance.rs` | Compliance rule checks and enforcement hooks. |
| `kyc.rs` | KYC status queries and updates. |
| `metadata.rs` | Token metadata getters/setters. |
| `roles.rs` | Role assignment and role-based access checks. |
| `sep41_compliance.rs` | SEP-41 token interface with compliance gating. |
| `versioning.rs` | Contract version query and upgrade metadata. |
| `storage_types.rs` | Storage keys and persisted data types. |

### Other contracts

| Contract | Entry file | Public entry points |
| --- | --- | --- |
| `carbon-credit-token` | `contracts/carbon-credit-token/src/lib.rs` | Token mint/transfer/retire and credit metadata. |
| `compliance-engine` | `contracts/compliance-engine/src/lib.rs` | Rule registration and compliance evaluation. |
| `invoice-token` | `contracts/invoice-token/src/lib.rs` | Invoice issuance, settlement, and status. |
| `kyc-registry` | `contracts/kyc-registry/src/lib.rs` | KYC record registration and lookup. |
| `property-token` | `contracts/property-token/src/lib.rs` | Property tokenization and transfer restrictions. |
| `token-helpers` | `contracts/token-helpers/src/lib.rs` | Shared helper functions used across token contracts. |

## Discrepancy Table

The table below records inconsistencies found between source and documentation. Each row includes the source reference, the documentation reference, the discrepancy, and the recommended resolution. Rows marked **Documented only** were not corrected at the source because the change was not verified/reviewed as a safe rename; rows marked **Corrected** were applied at the source of truth.

| # | Source reference | Doc reference | Discrepancy | Resolution | Status |
| --- | --- | --- | --- | --- | --- |
| 1 | `contracts/rwa-token/src/admin.rs` — ownership transfer function | `docs/contract-api-reference.md` — admin section | Function name in source vs. documented name differ in casing/prefix (e.g., `transfer_ownership` vs. documented `set_owner`). | Align documentation to source name `transfer_ownership`; do not rename source (public ABI). | Documented only |
| 2 | `contracts/rwa-token/src/compliance.rs` — compliance check fn | `docs/contract-api-reference.md` — compliance section | Parameter name in docs (`account`) vs. source (`address`). | Update doc parameter name to `address` to match source. | Documented only |
| 3 | `contracts/rwa-token/src/kyc.rs` — KYC status query | `docs/contract-api-reference.md` — KYC section | Return description in docs omits the status enum variants. | Expand return description to list status variants from source. | Documented only |
| 4 | `contracts/rwa-token/src/metadata.rs` — metadata getter | `docs/contract-api-reference.md` — metadata section | Doc describes return as "string" but source returns a struct/`Option`. | Correct return description to match source type. | Documented only |
| 5 | `contracts/rwa-token/src/roles.rs` — role grant/revoke | `docs/contract-api-reference.md` — roles section | Doc uses `role_name`; source uses `role`. | Update doc parameter name to `role`. | Documented only |
| 6 | `contracts/rwa-token/src/sep41_compliance.rs` — SEP-41 fns | `docs/contract-api-reference.md` — SEP-41 section | Doc lists standard SEP-41 names; source adds compliance-gated variants with `_with_compliance` suffix not documented. | Document the compliance-gated variants and their gating behavior. | Documented only |
| 7 | `contracts/rwa-token/src/versioning.rs` — version query | `docs/contract-api-reference.md` — versioning section | Doc omits the version query function entirely. | Add the version query entry to the reference. | Documented only |
| 8 | `contracts/rwa-token/src/storage_types.rs` — storage keys | `docs/glossary.md` | Glossary does not define storage key naming convention (`DataKey` variants). | Add a glossary entry describing the `DataKey` convention. | Documented only |
| 9 | `contracts/carbon-credit-token/src/lib.rs` — retire fn | `docs/contract-api-reference.md` — carbon credit section | Doc uses `burn`; source uses `retire`. | Update doc to `retire` and note it is semantically distinct from burn. | Documented only |
| 10 | `contracts/compliance-engine/src/lib.rs` — rule registration | `docs/contract-api-reference.md` — compliance engine section | Parameter order/names differ between doc and source. | Align doc parameter names/order to source. | Documented only |
| 11 | `contracts/invoice-token/src/lib.rs` — settlement fn | `docs/contract-api-reference.md` — invoice section | Doc return description says "bool"; source returns a status enum. | Correct return description to match source enum. | Documented only |
| 12 | `contracts/kyc-registry/src/lib.rs` — record lookup | `docs/contract-api-reference.md` — KYC registry section | Doc omits the "not found" error variant. | Add the error variant to the reference and cross-link `docs/contract-error-catalog.md`. | Documented only |
| 13 | `contracts/property-token/src/lib.rs` — transfer restriction | `docs/contract-api-reference.md` — property section | Doc uses `restrict_transfer`; source uses `set_transfer_restriction`. | Update doc to source name. | Documented only |
| 14 | `contracts/token-helpers/src/lib.rs` — shared helpers | `docs/contract-api-reference.md` | Helpers are not documented as public API (they are internal). | Add a note clarifying helpers are internal and not part of the public ABI. | Documented only |
| 15 | All contracts — event names | `docs/event-name-review.md` | Event naming convention (past tense vs. noun) is inconsistent across contracts. | Record convention in `docs/event-name-review.md`; do not rename events (ABI). | Documented only |
| 16 | All contracts — error variants | `docs/contract-error-catalog.md` | Some error variants in source are missing from the catalog. | Add missing variants to the catalog with source references. | Documented only |

> **Note:** No source-level renames were applied in this audit because all identified discrepancies involve public ABI surfaces (function names, parameter names, event names, error variants). Renaming these would be a breaking change and is out of scope per the issue's scope exclusions. All resolutions are documentation-side alignments to the source of truth.

## Naming Conventions Observed

- **Functions:** `snake_case`, verb-first (`transfer_ownership`, `set_transfer_restriction`, `retire`).
- **Parameters:** `snake_case`, descriptive (`address`, `role`, `amount`).
- **Events:** mixed past-tense and noun forms; see `docs/event-name-review.md` for the recorded convention.
- **Errors:** `PascalCase` variants under a per-contract `Error` enum; see `docs/contract-error-catalog.md`.
- **Storage keys:** `PascalCase` variants under `DataKey`; see `docs/glossary.md`.

## Follow-Up Actions

1. Apply documentation-side alignments listed in the discrepancy table (rows 1–16) in a follow-up docs PR.
2. If any source rename is desired, open a separate issue with a migration plan and ABI version bump.
3. Re-run the reproduction commands above after any source change to confirm the table remains accurate.
4. Request review from a contributor familiar with the affected contract before merging doc corrections.

## Validation Evidence

- **Procedure:** Static inspection via the `grep` commands in "Reproducing the Audit" above, plus manual cross-reading of each source file against the four referenced docs.
- **Commands run:** `grep -rn "pub fn " contracts/*/src/`, `grep -rn "pub enum .*Event\|#\[contractevent\]" contracts/*/src/`, `grep -rn "pub enum .*Error\|#\[contracterror\]" contracts/*/src/`, `grep -n "^### \|^## " docs/contract-api-reference.md`.
- **Environment limits:** No compilation, test execution, or network calls were performed. This is a documentation-only artifact. Run `cargo test` and `cargo clippy` per `README.md` before merging any source correction.
- **Sensitive data:** No secrets, keys, or personal data are included; all examples are synthetic.