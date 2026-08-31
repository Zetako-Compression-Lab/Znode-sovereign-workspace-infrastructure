# ZNode v2.84 — Public Release Evolution

**Canonical build:** `20260829-znode-v284`  
**Evolution window:** v2.80 → v2.84  
**Engineering delta:** **186 commits beyond the v2.80 marker**  
**Release character:** governed Agent operations, stronger workspace/mobile experience, simplified deployment and platform hardening

ZNode v2.84 is the release where **Agent Ready becomes a complete governed operational layer across the mapped Agent administration surface**.

The platform can now support broad delegation across collaboration, administration, security, server operations, storage, audit and compliance while the customer remains in control of permissions, confirmations and emergency shutdown.

> **The key v2.84 idea:** sovereign infrastructure should not require permanent specialist attention. Routine operation can be delegated; authority does not have to be.

---

## 1. 103 live governed Agent tools

The current v2.84 registry exposes **103 live governed Agent tools**.

The governed Admin Agent mapping catalog is fully promoted:

> **0 `catalog_only` mappings remain.**

The live capability surface covers:

- messaging and information search;
- calendar and meeting operations;
- workspace and storage operations;
- user lifecycle and access management;
- security/session/token/IP operations;
- settings and branding administration;
- server runtime, jobs, maintenance and backup workflows;
- alerts and alert-rule administration;
- audit search and export workflows;
- administrative communications;
- compliance cases, eDiscovery, evidence and legal holds.

This should not be read as “103 automatic permissions.” Each integration receives only the authority selected for it.

For the full capability and governance model, see [`AGENT_READY.md`](AGENT_READY.md).

---

## 2. Deny / Ask / Allow — policy per capability

Every live capability can be configured independently:

| Policy | Operational behavior |
|---|---|
| **Deny** | The capability is unavailable to the Agent. |
| **Ask** | The Agent can propose the operation, but a human must approve it. |
| **Allow** | The Agent can execute immediately, subject to normal ZNode authorization and runtime safeguards. |

Profiles such as **Read only**, **Supervised**, **Full access** and **Deny all** make setup faster while preserving per-tool control.

---

## 3. Human confirmation is part of execution

Sensitive Agent actions can be presented as confirmation requests with a safe action summary and expected impact.

For supported conversation-originated actions, approval can appear directly inside ZNode chat while Agent Center provides the administrative view.

Approval remains separate from execution. The Agent must replay the approved operation, and ZNode revalidates the action, actor, requester and input before execution.

---

## 4. Delegated identity, not hidden superuser access

Agent integrations can be linked to visible ZNode Agent principals.

Normal controls remain authoritative:

- role and account status;
- conversation membership;
- workspace ACLs;
- ownership and participant validation;
- retention;
- legal holds;
- compliance separation of duties.

For supported chat-originated execution, authority is also scoped to the human requester so a user cannot route an unauthorized request through a more powerful Agent.

---

## 5. Runtime safety becomes operationally visible

v2.84 includes:

- durable idempotency protection for writes;
- request limits and per-tool quotas;
- connector heartbeat/health reporting;
- online / degraded / offline state;
- deduplicated operational alerts;
- fail-closed connector behavior;
- a node-level Agent runtime kill switch;
- per-Agent **Pause / Resume / Cancel** controls;
- global **Kill all** control.

Browser-level regression coverage validates the Agent lifecycle control path.

---

## 6. Action auditing scales with capability

The Agent Action Ledger records successful actions as well as denied, invalid, confirmation-required and failed attempts.

The audit model preserves evidence without unnecessarily duplicating raw workspace content. Sensitive payloads such as bearer credentials, message bodies and file contents are not retained merely because an Agent touched them.

---

## 7. Quick Setup lowers the operational barrier

v2.84 adds a clearer first-run Quick Setup flow covering core node decisions such as identity, sensitive-operation PIN setup, optional email configuration, communication/backup context, defaults and final review before entering the Admin environment.

The goal is consistent with Agent Ready: reduce the amount of specialist knowledge required to bring a sovereign node into useful operation.

---

## 8. Workspace, PWA and collaboration continue to mature

The v2.80 → v2.84 window also includes substantial work across:

- Workspace desktop/mobile navigation and file interaction;
- Android share-to-ZNode workflows;
- PWA installation/update behavior;
- iOS standalone, call and media resilience;
- Passkey/WebAuthn and step-up flows;
- messaging presentation and shared-file access;
- voice recording and media upload;
- meetings, guest links and RTC interoperability.

Agent Ready is therefore not a separate product layer: it operates inside the same mature collaboration environment used by human users.

---

## Release facts vs measured engineering evidence

| Release fact | v2.84 evidence |
|---|---:|
| Canonical version | **v2.84** |
| Canonical build | **`20260829-znode-v284`** |
| Commits beyond v2.80 marker | **186** |
| Governed live Agent tools | **103** |
| Remaining Admin `catalog_only` mappings | **0** |
| Per-tool Agent policy | **Deny / Ask / Allow** |
| Agent lifecycle emergency controls | **Pause / Resume / Cancel / Kill all** |

Previously published engineering measurements such as active-line counts, automated-test counts and route counts remain historical measurement snapshots until re-measured against a later release.

---

## Why v2.84 matters

```text
Sovereign workspace
        +
visible Agent identity
        +
103 live governed capabilities
        +
0 catalog-only Admin mappings
        +
customer-controlled Deny / Ask / Allow
        +
human confirmation
        +
action audit
        +
emergency lifecycle control
        ↓
Delegated sovereign operations
```

ZNode is no longer only asking whether an organization can own its collaboration infrastructure.

v2.84 asks a second question:

> **Can that organization operate its own infrastructure without needing a specialist to perform every routine action?**

Agent Ready is Zetako's answer: delegate the operational burden while keeping the important decisions, data boundary and authority with the customer.

---

## Public evidence note

This document intentionally describes capabilities and design boundaries without publishing proprietary source code, internal schemas, secrets, exploit-enabling configuration or customer-specific deployment details.

Related evidence:

- [`AGENT_READY.md`](AGENT_READY.md)
- [`ARCHITECTURE.md`](ARCHITECTURE.md)
- [`SECURITY_AND_TESTING.md`](SECURITY_AND_TESTING.md)
- [`OPERATING_MODES.md`](OPERATING_MODES.md)
- [`COMPLIANCE_CENTER.md`](COMPLIANCE_CENTER.md)

---

**Zetako S.à r.l. · Luxembourg · [zetako.ai](https://zetako.ai/) · contact@zetako.ai**
