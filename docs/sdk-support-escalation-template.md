# SDK Support Escalation Template

Use this template when escalating an SDK issue to maintainers or a support channel. Copy the relevant sections into your issue, ticket, or message and fill in each field. Replace all example values with your own **redacted** values.

> **Before you submit:** confirm every field below is populated, and re-check the redaction rules in [Redaction Rules](#redaction-rules). Do not paste raw request/response bodies, credentials, or personal data.

---

## 1. Summary

One or two sentences describing the problem and the impact.

```text
Example: Transaction submission via the SDK fails with a signature error on testnet
after upgrading to the latest SDK release. Mainnet behavior is unverified.
```

## 2. Environment

| Field | Value | Notes |
| --- | --- | --- |
| Network | `testnet` / `mainnet` / `futurenet` / `standalone` / `custom` | Use the network names from the SDK network configuration in [`sdk/README.md`](../sdk/README.md). For `custom`, include the Horizon/RPC URL (redact any credentials). |
| SDK version | `x.y.z` | Copy the `version` field from [`sdk/package.json`](../sdk/package.json). |
| Stellar SDK version | `x.y.z` | Version of the Stellar SDK dependency actually resolved in your environment (e.g. `@stellar/stellar-sdk`). |
| Contract ID | `C...` | The contract address involved, if applicable. |
| Transaction hash | `...` | The transaction hash, if a transaction was submitted. |
| Runtime | `node x.y.z` / browser / other | Language runtime and version. |
| OS | `...` | Operating system and version. |

## 3. Reproduction Steps

Numbered, minimal steps that another contributor can follow.

```text
1. Install dependencies: `npm install` (in `sdk/`)
2. Set network to `testnet` using the configuration described in `sdk/README.md`
3. Call <SDK method> with <redacted inputs>
4. Observe <error / unexpected behavior>
```

## 4. Expected vs. Actual Behavior

- **Expected:** what you expected to happen.
- **Actual:** what happened instead, including the exact error message or status code.

## 5. Redacted Request / Response Details

Include only the fields needed to reproduce the issue. Redact everything else per the rules below.

```text
Request (redacted):
  method: POST
  url: https://horizon-testnet.stellar.org/transactions
  headers:
    Content-Type: application/json
    Authorization: <REDACTED>
  body:
    { "transaction": "<REDACTED_BASE64_XDR>", "network_passphrase": "Test SDF Network ; September 2015" }

Response (redacted):
  status: 400
  body:
    { "status": 400, "title": "Transaction Failed", "detail": "<REDACTED>" }
```

## 6. Redaction Rules

Apply these rules to **every** field, log line, and attachment before submitting:

- **No secrets or credentials.** Remove API keys, bearer tokens, passwords, and signing secrets.
- **No private keys or seed phrases.** Never include secret keys (`S...`), seed phrases, or mnemonics. Public keys (`G...`) and contract IDs (`C...`) are acceptable when needed for reproduction.
- **No personal or KYC data.** Remove names, email addresses, phone numbers, government IDs, addresses, and any KYC/AML records.
- **No full auth headers.** Replace `Authorization`, `Cookie`, and similar headers with `<REDACTED>`. Do not include partial tokens.
- **No raw request/response bodies.** Paste only the specific fields relevant to the issue; replace everything else with `<REDACTED>`.
- **No environment dumps.** Do not attach `.env` files or full process environments.
- **Synthetic values only in examples.** Any example values in this template are synthetic and must not be reused as real data.

If you are unsure whether a value is sensitive, redact it.

## 7. Synthetic Example

A complete, fully synthetic escalation (all values are fake):

```text
Summary:
  SDK transaction submission fails with a signature error on testnet after
  upgrading the SDK. Mainnet is unverified.

Environment:
  Network: testnet
  SDK version: 0.0.0-example   (from sdk/package.json)
  Stellar SDK version: 0.0.0-example
  Contract ID: CEXAMPLE0000000000000000000000000000000000000000000000000000
  Transaction hash: 0000000000000000000000000000000000000000000000000000000000000000
  Runtime: node 20.0.0
  OS: ExampleOS 1.0

Reproduction Steps:
  1. npm install (in sdk/)
  2. Configure network as testnet per sdk/README.md
  3. Call the example SDK method with synthetic inputs
  4. Observe the signature error

Expected:
  Transaction is submitted successfully.

Actual:
  Error: "signature verification failed" (status 400).

Redacted Request / Response:
  Request:
    method: POST
    url: https://horizon-testnet.stellar.org/transactions
    headers:
      Content-Type: application/json
      Authorization: <REDACTED>
    body:
      { "transaction": "<REDACTED_BASE64_XDR>" }
  Response:
    status: 400
    body:
      { "status": 400, "title": "Transaction Failed", "detail": "<REDACTED>" }
```

## 8. Validation / Review Record

Record how this template was checked so another contributor can reproduce the review.

- **Field names cross-checked against:**
  - Network names (`testnet`, `mainnet`, `futurenet`, `standalone`, `custom`) — [`sdk/README.md`](../sdk/README.md) network configuration section.
  - SDK version source — `version` field in [`sdk/package.json`](../sdk/package.json).
- **Commands used to verify version sources:**

  ```bash
  # Confirm the SDK version field exists in sdk/package.json
  node -e "console.log(require('./sdk/package.json').version)"

  # Confirm network names referenced in sdk/README.md
  grep -n -i "testnet\|mainnet\|futurenet\|standalone" sdk/README.md
  ```

- **Link check:** relative links in this document point to `../sdk/README.md` and `../sdk/package.json`; verify both paths exist from `docs/`.
- **Environment limits:** network-dependent behavior (Horizon/RPC responses, transaction submission) was **not** exercised during this documentation review; only static references and file paths were verified.
- **Reviewer:** request review from a contributor familiar with SDK operations to confirm that redaction rules and any operational statements are cautious and technically correct.

---

*Related: [`sdk/README.md`](../sdk/README.md) (network configuration), [`sdk/package.json`](../sdk/package.json) (SDK version).*