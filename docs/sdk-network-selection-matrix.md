# SDK Network Selection Matrix

This document describes how the Veritoken SDK selects a Stellar network, which networks are supported, the defaults applied when no network is specified, and the environment variables required for each network. It is intended as a reference for contributors and operators configuring the SDK, scripts, or deployment tooling.

> **Scope note:** This document describes the SDK's network selection behavior as implemented in `sdk/src/network.ts`, `sdk/src/factory.ts`, `sdk/src/index.ts`, and `sdk/src/types.ts`. It does not change SDK behavior. If you find a mismatch between this document and the source, treat the source as the source of truth and open an issue.

## Supported networks

The SDK recognizes four network identifiers. The identifier is a plain string passed to the SDK's network helpers and factory functions.

| Network identifier | Human-readable name | Typical use |
| --- | --- | --- |
| `testnet` | Stellar Testnet | Development, integration testing, CI |
| `mainnet` | Stellar Public Network (Mainnet) | Production |
| `futurenet` | Stellar Futurenet | Early access to upcoming protocol features |
| `standalone` | Local standalone network (e.g. `stellar/quickstart`) | Local development, offline testing |

Network identifiers are case-sensitive and must match the values above. Unknown identifiers are rejected by the SDK's network validation helpers (see `sdk/src/network.ts` and `sdk/src/network.test.ts`).

## Defaults

- When no network is supplied to the SDK factory, the SDK falls back to the default network configured in `sdk/src/network.ts`. Refer to that file for the exact default value; do not hard-code an assumption in downstream code.
- The SDK does **not** read environment variables on its own. Callers (scripts, apps, tests) are responsible for reading environment variables and passing the resolved network identifier into the SDK.
- Network-specific Horizon and Soroban RPC URLs are resolved by the SDK from the network identifier. Callers should not construct these URLs manually unless they are intentionally overriding the defaults.

## Required environment variables by network

The table below lists the environment variables used by the repository's scripts and deployment configuration for each network. Variable names are taken from `env/mainnet.env`, `env/testnet.env`, `deployment/config.mainnet.example.json`, `deployment/config.testnet.json`, and `scripts/load-env.sh`.

| Variable | `testnet` | `mainnet` | `futurenet` | `standalone` | Notes |
| --- | --- | --- | --- | --- | --- |
| `STELLAR_NETWORK` | Required | Required | Required | Required | Network identifier passed to the SDK. Must be one of `testnet`, `mainnet`, `futurenet`, `standalone`. |
| `HORIZON_URL` | Required | Required | Required | Required | Horizon endpoint for the selected network. |
| `SOROBAN_RPC_URL` | Required | Required | Required | Required | Soroban RPC endpoint for the selected network. |
| `NETWORK_PASSPHRASE` | Required | Required | Required | Required | Stellar network passphrase used when signing transactions. |
| `CONTRACT_ID` | Required | Required | Optional | Required | Deployed contract identifier for the target network. |
| `ADMIN_SECRET_KEY` | Required (test only) | Required | Optional | Required (test only) | **Secret.** Never commit real values. Use synthetic values in examples. |

### Synthetic example values

The following values are synthetic and safe to copy into local `.env` files for documentation and testing. They are **not** valid credentials and will not work against any real network.

```dotenv
# Testnet (synthetic example)
STELLAR_NETWORK=testnet
HORIZON_URL=https://horizon-testnet.stellar.org
SOROBAN_RPC_URL=https://soroban-testnet.stellar.org
NETWORK_PASSPHRASE=Test SDF Network ; September 2015
CONTRACT_ID=CAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAD2KM
ADMIN_SECRET_KEY=SAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAD2KM

# Mainnet (synthetic example — replace with real values from your secret manager)
STELLAR_NETWORK=mainnet
HORIZON_URL=https://horizon.stellar.org
SOROBAN_RPC_URL=https://soroban.stellar.org
NETWORK_PASSPHRASE=Public Global Stellar Network ; September 2015
CONTRACT_ID=CAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAD2KM
ADMIN_SECRET_KEY=SAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAD2KM

# Futurenet (synthetic example)
STELLAR_NETWORK=futurenet
HORIZON_URL=https://horizon-futurenet.stellar.org
SOROBAN_RPC_URL=https://rpc-futurenet.stellar.org
NETWORK_PASSPHRASE=Test SDF Future Network ; October 2022
CONTRACT_ID=CAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAD2KM

# Standalone (synthetic example — local quickstart)
STELLAR_NETWORK=standalone
HORIZON_URL=http://localhost:8000
SOROBAN_RPC_URL=http://localhost:8000/soroban/rpc
NETWORK_PASSPHRASE=Standalone Network ; February 2017
CONTRACT_ID=CAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAD2KM
ADMIN_SECRET_KEY=SAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAD2KM
```

> **Security:** Never commit real `ADMIN_SECRET_KEY` values, seed phrases, or private keys. Use a secret manager or CI secret store for mainnet and any shared environment. The values above are placeholders only.

## Network-dependent behavior

The following behaviors differ by network and should be considered when writing tests or operating the SDK:

- **Horizon and Soroban RPC endpoints** are resolved from the network identifier. Testnet, mainnet, futurenet, and standalone each have distinct endpoints. Standalone endpoints are typically local (`http://localhost:...`) and require a running local network.
- **Network passphrase** is used when signing transactions. Signing with the wrong passphrase for the target network produces transactions that are rejected by that network. Always set `NETWORK_PASSPHRASE` to match `STELLAR_NETWORK`.
- **Contract IDs** are network-specific. A contract deployed on testnet has a different ID than the same contract deployed on mainnet. Do not reuse a `CONTRACT_ID` across networks.
- **Funding and balances** differ by network. Testnet and futurenet accounts can be funded via friendbot; mainnet accounts require real funds; standalone accounts are funded by the local network's genesis configuration.
- **Protocol features** may be available on futurenet before they are available on testnet or mainnet. Tests that depend on upcoming protocol features should target futurenet explicitly.
- **Rate limits and availability** differ by network. Mainnet and testnet public endpoints may rate-limit requests; standalone endpoints are only available while the local network is running.

## Validation commands

The following commands were used to validate this document against the repository. Run them from the repository root.

```bash
# Confirm the SDK network helpers and their tests exist and pass
npm --prefix sdk test -- network.test.ts

# Confirm the SDK factory tests pass
npm --prefix sdk test -- factory.test.ts

# Confirm the environment files and deployment configs referenced above exist
ls env/mainnet.env env/testnet.env \
   deployment/config.mainnet.example.json deployment/config.testnet.json \
   scripts/load-env.sh \
   docs/frontend-environment.md docs/docker-environment.md docs/examples/README.md

# Confirm the SDK README and root README link to this document
grep -n "sdk-network-selection-matrix" sdk/README.md README.md
```

### Environment limits

- The commands above validate that the referenced files exist and that the SDK's unit tests pass. They do **not** exercise live network calls against testnet, mainnet, futurenet, or standalone.
- No live network behavior (Horizon queries, Soroban RPC calls, transaction submission) was exercised while preparing this document. Statements about network-dependent behavior are based on the SDK source and repository configuration, not on live runs.
- Standalone network behavior was not exercised against a running local network. The standalone example values are illustrative and assume a default `stellar/quickstart` configuration on `localhost:8000`.
- If you exercise live network behavior, record the network, date, and command used in your pull request or issue so reviewers can reproduce it.

## Related documentation

- [`sdk/README.md`](../sdk/README.md) — SDK overview and usage.
- [`docs/frontend-environment.md`](./frontend-environment.md) — frontend environment configuration.
- [`docs/docker-environment.md`](./docker-environment.md) — Docker environment configuration.
- [`docs/examples/README.md`](./examples/README.md) — runnable examples.
- [`env/mainnet.env`](../env/mainnet.env) and [`env/testnet.env`](../env/testnet.env) — environment templates.
- [`deployment/config.mainnet.example.json`](../deployment/config.mainnet.example.json) and [`deployment/config.testnet.json`](../deployment/config.testnet.json) — deployment configuration examples.
- [`scripts/load-env.sh`](../scripts/load-env.sh) — environment loading helper.

## Assumptions and review notes

- Network identifiers and defaults were read from `sdk/src/network.ts`, `sdk/src/factory.ts`, `sdk/src/index.ts`, and `sdk/src/types.ts`. If those files change, update this matrix.
- Environment variable names were read from the `env/`, `deployment/`, and `scripts/` files listed above. If a variable is renamed, update this matrix and the related docs together.
- This document intentionally avoids asserting specific contract IDs, account balances, or live endpoint availability, because those change over time and are network-dependent.
- A subject-matter reviewer familiar with the SDK and deployment tooling should confirm that the variable names, defaults, and network-dependent notes match current behavior before this document is treated as authoritative.