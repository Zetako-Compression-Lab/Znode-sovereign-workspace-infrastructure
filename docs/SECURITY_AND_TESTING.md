# ZNode Security and Testing

ZNode's public security documentation is intended to provide evidence of engineering discipline without disclosing information that would weaken deployed systems.

**Current canonical release:** ZNode v2.84 · `20260829-znode-v284`

---

## Published engineering baseline

The latest fully published engineering measurement snapshot in this evidence repository contains:

- **285,103 active product lines** across **671 files**;
- **1,613 automated tests** across **134 test files**;
- **327 HTTP routes** and **2 WebSocket routes**;
- **0 known Python dependency vulnerabilities** reported by `pip-audit` against the resolved dependency set at the time of that scan.

These are measured baseline figures, not numbers that are automatically changed when a version marker moves. Zetako intentionally separates measured engineering evidence from release claims.

v2.84 adds additional Agent Ready, browser lifecycle, PWA, workspace, authentication and operational regression coverage beyond that published baseline. Version-specific execution snapshots can be published separately when re-measured.

---

## Test coverage model

Repository coverage includes:

- backend unit and service tests;
- API and integration tests;
- browser and frontend workflow tests;
- authentication and route-protection tests;
- authorization, ACL and permission tests;
- policy and role regression tests;
- storage and file-operation tests;
- meeting, RTC and media tests;
- Agent registry, scope, execution, ledger and confirmation tests;
- Agent lifecycle and emergency-control browser tests;
- deployment and migration validation;
- security regression tests.

The current test count describes an engineering measurement snapshot. Full-suite pass/fail status, runtime and category coverage are separate forms of evidence.

---

## Dependency security snapshot

A dependency audit was executed against the Python dependency set declared in `requirements.txt` using `pip-audit`.

The published scan reported **0 known dependency vulnerabilities** for the resolved dependency set at the time of the audit.

This does **not** mean that the complete application is guaranteed to contain no vulnerabilities. It means the audit tool did not report a known vulnerability in that dependency set during the scan.

---

## Security controls represented in the product

Current defensive surfaces include evidence of:

- authentication and protected routes;
- session lifetime and active-session limits;
- Passkey/WebAuthn authentication;
- step-up re-authentication for sensitive account operations;
- administrative access controls;
- inter-user and inter-group permission boundaries;
- workspace ACL and preview controls;
- login and mutation rate limiting;
- z-connect HTTP and WebSocket rate limits;
- audit and administrative event records;
- Agent identity, scopes and execution controls;
- Agent confirmation and capability policy;
- Agent idempotency, quotas and runtime controls;
- deployment/runtime hardening;
- regression tests around security-sensitive behavior.

---

## Agent security in v2.84

Agent-capable infrastructure introduces a separate trust boundary. ZNode v2.84 therefore treats Agent authority as something that must be explicitly modeled rather than inherited from a generic API token.

The current live Agent registry exposes **99 governed tools** across collaboration and administrative domains.

This does **not** mean that an Agent receives 99 capabilities by default.

An Agent's effective authority is constrained by several layers:

```text
Agent integration scopes
        ∩
visible Agent principal role
        ∩
normal ZNode ACL / application rules
        ∩
customer per-tool policy
        ∩
requester authority where applicable
```

Only the resulting authority can be executed.

### Visible Agent identity

Agent integrations can be linked to visible Agent principals inside the ZNode user model.

This allows actions to be attributed to an identifiable actor rather than to an anonymous automation credential.

The visible principal can be disabled independently, while the technical integration credential can also be revoked independently.

### Per-tool capability policy

Every live Agent tool can be assigned one of three customer-controlled states:

| Policy | Security behavior |
|---|---|
| **Deny** | The tool is unavailable to the Agent and execution is rejected. |
| **Ask** | The Agent may propose the action but execution requires human approval. |
| **Allow** | The tool may execute immediately, subject to the remaining authorization and runtime controls. |

Mutating and higher-impact capabilities can therefore remain supervised even when the Agent has broad visibility.

### Confirmation integrity

Approval and execution are deliberately separate states.

For confirmation-required actions, ZNode records a safe representation of the proposal. After approval, the Agent must replay the approved action and ZNode verifies that the tool, actor and request still match what was approved.

A changed action cannot silently reuse an earlier approval.

### Requester-scoped authority

For supported chat-originated Agent actions, ZNode binds the request to the human who initiated it.

The human requester's current role/authority participates in the execution decision and is checked again when a confirmed action is executed.

This reduces the risk of using a powerful Agent as a privilege-escalation proxy.

### Action Ledger

Agent execution attempts are recorded in the Agent Action Ledger, including meaningful denied, invalid, confirmation-required, successful and failed states.

The ledger is designed to provide accountability without duplicating unnecessary sensitive content.

Raw bearer credentials, passwords, message bodies, file contents and similar sensitive payloads are not retained merely to create an audit record. Redacted summaries and hashes are used where appropriate.

### Runtime controls

v2.84 includes additional runtime safeguards around Agent execution:

- idempotency protection for writes;
- request limits and per-tool quotas;
- connector heartbeat/health reporting;
- online, degraded and offline operational status;
- fail-closed connector behavior;
- global Agent runtime disable/restore control;
- per-Agent pause/resume;
- cooperative cancellation of active actions;
- global kill-all emergency control.

Browser-level regression coverage validates the Agent lifecycle control path.

### Existing governance remains authoritative

Agent execution does not disable existing ZNode controls.

Depending on the operation, normal protections continue to include:

- conversation membership;
- workspace ACL;
- role boundaries;
- user status;
- retention policy;
- legal holds;
- compliance separation of duties;
- explicit confirmation policy.

A powerful Agent is therefore still a **delegated application actor**, not a database root account.

See [`AGENT_READY.md`](AGENT_READY.md) for the full public Agent Ready model.

---

## Security publication boundary

Zetako will not publish material that would meaningfully reduce the security of real deployments.

Examples of information that remains private include:

- credentials, keys, tokens or secrets;
- deployment-specific IPs or internal hostnames;
- exploit-relevant configuration details;
- unpublished vulnerability reproduction steps;
- sensitive attack paths before remediation;
- customer-specific infrastructure information;
- internal defensive implementation details where disclosure would create avoidable risk;
- private Agent/provider configuration.

---

## Security testing philosophy

### Functional security tests

Tests that confirm expected authorization and security behavior, such as rejecting an unauthorized action or enforcing a role boundary.

### Security regression tests

Tests added after a defect or security weakness is identified so that the same class of failure cannot silently return.

### Browser workflow security tests

End-to-end validation of user-visible security controls and lifecycle behavior, including Agent pause/cancel/kill paths where applicable.

### Adversarial testing

Deliberate attempts to break assumptions, bypass controls, abuse inputs or force incorrect state transitions.

### External assessment

Where independent security reviews or penetration tests can be disclosed, they can be documented separately with scope, methodology and remediation status.

---

## Future public evidence

Public defensive evidence may continue to include:

- authentication behavior;
- session-management rules;
- role and permission boundaries;
- privilege-separation tests;
- guest-access restrictions;
- administrative action auditing;
- rate-limit and abuse-control behavior;
- dependency and package-security posture;
- secure deployment guidance;
- Agent scope, confirmation and lifecycle enforcement;
- security review summaries;
- remediation evidence where appropriate.

---

**Zetako S.à r.l. · Luxembourg · [zetako.ai](https://zetako.ai/) · contact@zetako.ai**
