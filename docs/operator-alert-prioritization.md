# Operator Dashboard Alert Prioritization

This guide documents how active alerts are surfaced on the Operator Dashboard, what each severity label means, and the recommended order in which operators should triage them. It is intended for operators and reviewers who need to understand or adjust alert handling without reading the full frontend source.

It complements:

- [`docs/frontend-operations.md`](./frontend-operations.md) — running and operating the frontend, including the dashboard.
- [`docs/incident-response.md`](./incident-response.md) — incident classification, escalation, and communication.
- [`docs/emergency-pause-drill.md`](./emergency-pause-drill.md) — pausing contracts and the drill procedure.

If any statement here conflicts with those documents, treat the incident-response and emergency-pause documents as authoritative for process, and open an issue so this guide can be corrected.

## Scope and assumptions

- This document describes the **current** behavior of the Operator Dashboard as implemented in:
  - `frontend/src/lib/alertMonitor.ts` — alert source definitions, severity assignment, and ordering.
  - `frontend/src/pages/OperatorDashboard.tsx` — dashboard composition and alert summary.
  - `frontend/src/components/dashboard/ComplianceAlertTimeline.tsx` — chronological alert timeline.
  - `frontend/src/components/dashboard/KycExpiryPanel.tsx` — KYC expiry alerts.
- Alert data shown on the dashboard is derived from on-chain and backend state already fetched by the frontend. This guide does not introduce new alert sources or change backend behavior.
- Examples use synthetic addresses, timestamps, and identifiers. Do not paste real operator identities, KYC data, or secrets into issues, screenshots, or test fixtures.

## Alert sources

The dashboard aggregates alerts from the following sources. Each source maps to a severity label defined in `alertMonitor.ts`.

| Source | Where it appears | Typical trigger | Default severity |
| --- | --- | --- | --- |
| Contract pause / emergency state | Dashboard summary + timeline | A contract is paused or an emergency pause is active | Critical |
| Compliance alert | `ComplianceAlertTimeline` | A compliance event requires operator review (e.g., flagged transfer, policy violation) | High |
| KYC expiry | `KycExpiryPanel` | An investor's KYC record is expired or expiring within the configured window | High (expired) / Medium (expiring soon) |
| Transaction / settlement failure | Dashboard summary | A settlement or transfer failed and needs retry or investigation | Medium |
| Informational notice | Dashboard summary | Non-blocking status updates (e.g., configuration change acknowledged) | Low |

> Note: Severity labels and thresholds are defined in `frontend/src/lib/alertMonitor.ts`. If you change a threshold or label there, update this table and the severity definitions below in the same change.

## Severity definitions

Severity labels are used consistently across the dashboard summary, the compliance timeline, and the KYC expiry panel.

- **Critical** — Active risk to funds, contract control, or compliance posture. Requires immediate operator action and, where applicable, initiation of the incident-response or emergency-pause procedure. Do not defer.
- **High** — A condition that will become Critical or cause a compliance/operational failure if not addressed promptly (for example, an expired KYC record blocking settlement, or an unresolved compliance alert). Address within the current operating session.
- **Medium** — A degraded or failed operation that does not immediately threaten funds or compliance (for example, a failed settlement awaiting retry). Address before end of day or per the operator's on-call rotation.
- **Low** — Informational or housekeeping notices. Review when convenient; no immediate action required.

Severity is assigned at the source in `alertMonitor.ts`. The dashboard does not re-rank alerts; it displays the severity provided by the monitor and orders active alerts as described below.

## Current ordering behavior

Active alerts on the dashboard are ordered by severity first, then by recency:

1. **Critical** alerts, most recent first.
2. **High** alerts, most recent first.
3. **Medium** alerts, most recent first.
4. **Low** alerts, most recent first.

Within the `ComplianceAlertTimeline`, alerts are displayed chronologically (most recent first) regardless of severity, because the timeline is intended as an audit-style view. The severity label is shown on each timeline entry so operators can still prioritize. The `KycExpiryPanel` lists expiring/expired records ordered by expiry date (soonest first), with expired records shown before expiring-soon records.

If you observe a case where the dashboard summary order does not match the severity-first ordering above, treat it as a bug and open an issue referencing `alertMonitor.ts` and `OperatorDashboard.tsx`.

## Recommended action order for active alerts

When multiple alerts are active, triage in this order. This aligns with `docs/incident-response.md` (classify and escalate) and `docs/emergency-pause-drill.md` (pause procedure).

1. **Critical — contract pause / emergency state.**
   - Confirm the pause state and identify which contract(s) are affected.
   - Follow `docs/emergency-pause-drill.md` for verification and communication steps.
   - Do not attempt to unpause or resume operations without following the documented procedure and, where required, a second reviewer.
2. **Critical — any other Critical alert.**
   - Classify per `docs/incident-response.md` and begin escalation.
3. **High — compliance alerts.**
   - Review the flagged event in `ComplianceAlertTimeline`.
   - Escalate or resolve per `docs/incident-response.md`. Do not dismiss without a recorded disposition.
4. **High — expired KYC records.**
   - Use `KycExpiryPanel` to identify affected investors.
   - Follow the KYC remediation process; do not process settlements for expired records until resolved.
5. **Medium — failed settlements / transactions.**
   - Investigate and retry or escalate as appropriate.
6. **Medium — KYC expiring soon.**
   - Notify or schedule remediation before expiry.
7. **Low — informational notices.**
   - Review and acknowledge when convenient.

### Synthetic example

The following is a synthetic example of an active alert set and the triage order an operator would follow. All identifiers are fake.

```
Active alerts (synthetic):
[Critical] Contract 0x0000...A1B2 is paused (emergency pause active)   -> Step 1
[High]     Compliance alert #C-1042: flagged transfer 0xdead...beef   -> Step 3
[High]     KYC expired for investor 0x1111...2222 (expired 2025-01-02) -> Step 4
[Medium]   Settlement 0x3333...4444 failed (retry available)          -> Step 5
[Low]      Configuration change acknowledged for 0x5555...6666        -> Step 7
```

Recommended order: resolve the Critical pause first (Step 1), then the compliance alert (Step 3), then the expired KYC record (Step 4), then the failed settlement (Step 5), and finally acknowledge the informational notice (Step 7).

## Relationship to other documents

- **`docs/frontend-operations.md`** — Describes how to run the frontend and access the Operator Dashboard. This guide assumes the dashboard is already running and reachable.
- **`docs/incident-response.md`** — Defines incident classification, escalation paths, and communication. Use it whenever a Critical or High alert requires escalation.
- **`docs/emergency-pause-drill.md`** — Defines the pause and verification procedure. Use it for any Critical alert involving a paused contract.

This guide does not replace those documents; it only explains how dashboard alerts map to them and the order in which to act.

## Validation evidence

The following checks were used to validate this document and the referenced code paths. Commands are run from the repository root unless noted.

- **Documentation and link check:** verified that the relative links to `docs/frontend-operations.md`, `docs/incident-response.md`, and `docs/emergency-pause-drill.md` resolve to existing files in the repository.
- **Source cross-check:** confirmed the alert sources, severity labels, and ordering described above against:
  - `frontend/src/lib/alertMonitor.ts`
  - `frontend/src/pages/OperatorDashboard.tsx`
  - `frontend/src/components/dashboard/ComplianceAlertTimeline.tsx`
  - `frontend/src/components/dashboard/KycExpiryPanel.tsx`
- **Frontend tests (if applicable):** run the narrowest relevant frontend test command for the dashboard/alert components, for example:

  ```bash
  cd frontend && npm test -- --runInBand
  ```

  or the package-script equivalent defined in `frontend/package.json`. Record the exact command and result in the pull request.

### Environment limits

- Network-dependent behavior (live RPC calls, backend alert feeds) was **not** exercised as part of this documentation change. Only static source review and local test commands were used.
- Severity thresholds and ordering are documented as observed in the current source; if the source changes, this document must be updated in the same change.

## Maintenance

- If you change severity labels, thresholds, or ordering in `frontend/src/lib/alertMonitor.ts`, update the tables and definitions in this document in the same pull request.
- If you add a new alert source, add a row to the **Alert sources** table and, if it has a non-obvious triage step, add it to the **Recommended action order**.
- Keep examples synthetic and free of real identities, KYC data, or secrets.