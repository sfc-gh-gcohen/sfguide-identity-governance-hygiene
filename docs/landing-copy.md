# Identity Governance Hygiene

Identity governance teams often know access quality is drifting, but the evidence is spread across identity, application, entitlement, and authentication inventories. This showcase brings the signals together into an accountable review queue: inspect the evidence, compare the current and proposed state, and record the human decision.

The example uses deterministic synthetic data. It is illustrative logic, not production or regulatory advice.

## What you can see

- **Control room:** open findings, critical work, access assignments, and the use-case signal mix. Snowflake SQL views provide the aggregated numbers.
- **Remediation queue:** ownerless access, stale leaver access, weak authentication, excessive access, and poor descriptions. Each proposal exposes evidence, confidence, owner, severity, and SLA state.
- **Identity 360:** access assignments and authentication methods for one identity, with linked findings.
- **Decision log:** the human review trail for accept, edit, reject, and escalate actions.

## Sample and Live

The hosted example runs in Sample mode in your browser, on bundled synthetic data, with no Snowflake account. Run it yourself against Snowflake in Live mode: the same app then reads Snowflake views and calls a Cortex Agent server-side. Live mode never falls back silently to Sample when a Snowflake call fails.

[Run instructions and prerequisites](../README.md) · [Build and adapt the pack](../BUILD-GUIDE.md)

## Screens

Screenshots are captured from the running Sample app. Replace the placeholder image files with reviewed captures before publication.

- **Overview:** open remediation and signal mix from generated Snowflake-shaped views. `docs/images/overview.png`
- **Remediation queue:** evidence-backed proposals with owner and SLA state. `docs/images/queue.png`
- **Proposal review:** current/proposed values and the decision actions. `docs/images/proposal.png`

## Disclaimer

Synthetic data only. This is an illustrative example, not an official Snowflake product and not supported by Snowflake Support. Review and test before production use.
