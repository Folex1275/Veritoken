# Pre-Deployment Go/No-Go Worksheet

Use this worksheet before any testnet or mainnet deployment of the Veritoken contracts. Complete every section, record the exact commands you ran, and attach the evidence (command output, transaction hashes, or redacted screenshots) to the deployment ticket.

> **Assumptions and scope**
> - This worksheet covers the deployment automation in `deployment/` and the helper scripts in `scripts/` and `deployment/scripts/`.
> - It does **not** replace the contract audit, legal review, or the incident-response runbook.
> - All examples use synthetic values. Never paste real keys, seed phrases, private RPC URLs with API keys, or personal/KYC data into this worksheet or its evidence.
> - Network-dependent checks are marked **[network]**. Only mark them verified if you actually exercised them against the target network. Otherwise record the environment limit in the Signoff section.

---

## 0. Deployment metadata

| Field | Value |
| --- | --- |
| Target network | `testnet` / `mainnet` (circle one) |
| Chain ID | e.g. `84532` (synthetic example) |
| Config file used | `deployment/config.testnet.json` or `deployment/config.mainnet.json` |
| Contract commit / tag | e.g. `v0.1.0` @ `abc1234` |
| Deployer address (public) | `0x0000000000000000000000000000000000000000` (synthetic) |
| Worksheet owner | @handle |
| Date (UTC) | `YYYY-MM-DD` |

---

## 1. Funding checks

Script: `deployment/scripts/check-funded.ts`

- [ ] Deployer address is funded on the target network with enough native token for all deployments plus a safety margin (record the balance and the required minimum from the config).
- [ ] Funding source is documented (e.g. faucet for testnet, treasury transfer for mainnet) and the transaction hash is recorded.
- [ ] No funding transaction is still pending.

Validation command:

```bash
# From repository root; requires RPC_URL and DEPLOYER_ADDRESS in the environment.
RPC_URL="<redacted-rpc-url>" DEPLOYER_ADDRESS="0x0000000000000000000000000000000000000000" \
  npx ts-node deployment/scripts/check-funded.ts
```

Recorded result:

| Item | Value |
| --- | --- |
| Balance observed | `0.00 ETH` (synthetic) |
| Minimum required | `0.00 ETH` (synthetic) |
| Funding tx hash | `0x…` (synthetic) |
| Verified by | @handle |

Environment limit (if any): _e.g. "RPC unavailable in CI; run manually from a workstation."_

---

## 2. Identity checks

Script: `scripts/setup-identity.sh`

- [ ] Identity configuration has been generated or verified with `scripts/setup-identity.sh`.
- [ ] The identity file is stored outside version control and is not committed (confirm with `git status`).
- [ ] The identity corresponds to the intended deployer/operator for this network.
- [ ] Any identity secrets are held in the approved secret store, not in shell history or the worksheet.

Validation command:

```bash
# Review the script's usage before running; do not echo secrets to the terminal.
bash scripts/setup-identity.sh --help
```

Recorded result:

| Item | Value |
| --- | --- |
| Identity file path (not contents) | `~/.veritoken/identity.json` (synthetic) |
| Confirmed untracked by git | Yes / No |
| Verified by | @handle |

Environment limit (if any): _e.g. "Identity generation requires a local keystore; not run in CI."_

---

## 3. Network and configuration checks

Config files: `deployment/config.testnet.json`, `deployment/config.mainnet.example.json`

- [ ] The target config file exists and matches the intended network (chain ID, RPC endpoint, contract addresses/placeholders).
- [ ] For mainnet, `deployment/config.mainnet.example.json` has been copied to the real config and all placeholder values replaced.
- [ ] RPC endpoint responds and reports the expected chain ID **[network]**.
- [ ] No secrets or private RPC URLs are committed in the config file.

Validation commands:

```bash
# Confirm the config parses and inspect non-secret fields.
node -e "const c=require('./deployment/config.testnet.json'); console.log({chainId:c.chainId, rpcUrl: c.rpcUrl ? '<redacted>' : undefined})"

# [network] Confirm the RPC reports the expected chain ID.
cast chain-id --rpc-url "<redacted-rpc-url>"
```

Recorded result:

| Item | Value |
| --- | --- |
| Config file | `deployment/config.testnet.json` |
| Chain ID reported by RPC | `84532` (synthetic) |
| Matches config | Yes / No |
| Verified by | @handle |

Environment limit (if any): _e.g. "RPC check skipped; no network access from this environment."_

---

## 4. Contract artifact checks

Scripts: `scripts/verify-artifacts.sh`, `scripts/check-wasm-size.sh`

- [ ] Contracts are built from the recorded commit/tag.
- [ ] `scripts/verify-artifacts.sh` passes (artifact hashes/ABI match the build).
- [ ] `scripts/check-wasm-size.sh` passes (all WASM artifacts are within the configured size limit).
- [ ] Artifact hashes are recorded below for post-deployment comparison.

Validation commands:

```bash
bash scripts/verify-artifacts.sh
bash scripts/check-wasm-size.sh
```

Recorded result:

| Artifact | Hash (synthetic) | Size | Within limit |
| --- | --- | --- | --- |
| `veritoken.wasm` | `sha256:0000…` | `000 KB` | Yes / No |
| `veritoken.abi.json` | `sha256:0000…` | — | Yes / No |

| Item | Value |
| --- | --- |
| `verify-artifacts.sh` exit code | `0` |
| `check-wasm-size.sh` exit code | `0` |
| Verified by | @handle |

Environment limit (if any): _e.g. "Build artifacts produced locally; CI build not yet available."_

---

## 5. Cross-checks and references

- [ ] Command names and paths in this worksheet match `deployment/scripts/README.md`.
- [ ] Procedure matches `docs/deployment-automation.md`; any discrepancy is recorded below and resolved at the source of truth.
- [ ] Adjacent modules, environment variables, and contract entry points referenced by the config have been reviewed.

Discrepancies found (if any):

| Location | Discrepancy | Resolution |
| --- | --- | --- |
| _none_ | | |

---

## 6. Final go/no-go signoff

All sections above must be complete before signoff. A **No-Go** blocks deployment until the blocking item is resolved and re-verified.

| Check | Status (Go / No-Go / N/A) | Notes |
| --- | --- | --- |
| 1. Funding | | |
| 2. Identity | | |
| 3. Network & config | | |
| 4. Contract artifacts | | |
| 5. Cross-checks | | |

**Overall decision:** `GO` / `NO-GO` (circle one)

| Role | Name / handle | Decision | Date (UTC) |
| --- | --- | --- | --- |
| Deployment owner | @handle | | |
| Reviewer (engineering) | @handle | | |
| Reviewer (security/compliance, if required) | @handle | | |

**Blocking items / follow-ups:**

- _List any No-Go items, owners, and target dates._

**Validation evidence summary:**

- Exact commands run: _list commands from sections 1–4._
- Environment limits: _e.g. "Network checks run manually; CI has no RPC access."_
- Evidence location: _link to redacted logs or ticket attachments._

---

## Appendix: Quick command reference

```bash
# Funding
RPC_URL="<redacted>" DEPLOYER_ADDRESS="0x…" npx ts-node deployment/scripts/check-funded.ts

# Identity
bash scripts/setup-identity.sh --help

# Network/config
node -e "const c=require('./deployment/config.testnet.json'); console.log({chainId:c.chainId})"
cast chain-id --rpc-url "<redacted>"   # [network]

# Artifacts
bash scripts/verify-artifacts.sh
bash scripts/check-wasm-size.sh
```

See `deployment/scripts/README.md` and `docs/deployment-automation.md` for full usage and environment variable requirements.