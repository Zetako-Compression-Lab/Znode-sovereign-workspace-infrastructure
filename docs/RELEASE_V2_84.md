# ZNode v2.84 — Public Release Evolution

**Canonical build:** `20260829-znode-v284`  
**Evolution window:** v2.80 → v2.84  
**Engineering delta:** **186 commits beyond the v2.80 marker**  
**Release character:** governed Agent operations, stronger workspace/mobile experience, simplified deployment and platform hardening

ZNode v2.84 is the release where **Agent Ready moves from an architectural foundation into a broad operational capability**.

The platform can now support a much stronger form of delegation: an organization may connect an Agent that can assist with collaboration, administration, security, server operations, storage, audit and compliance — while the customer remains in control of permissions, confirmations and emergency shutdown.

The release also continues the wider product-maturity work across Workspace, PWA/mobile behavior, authentication, meetings, media and onboarding.

> **The key v2.84 idea:** sovereign infrastructure should not require permanent specialist attention. Routine operation can be delegated; authority does not have to be.

---

## 1. Agent Ready becomes a real operational layer

Earlier releases established the Agent foundations: visible principals, scoped integrations, read capabilities, an action ledger and confirmation infrastructure.

v2.84 substantially expands that model.

The current live registry exposes **99 governed Agent tools** across collaboration and administrative domains.

Depending on the scopes and policies selected by the customer, Agents can now assist with areas including:

- messaging and information search;
- calendar and meeting operations;
- workspace and storage operations;
- user lifecycle and access management;
- security/session/IP operations;
- settings and branding administration;
- server health, jobs, alerts and backup workflows;
- audit searches and export workflows;
- administrative communications;
- compliance cases, eDiscovery and legal holds.

This should not be read as "99 automatic permissions". Each integration receives only the scopes and policies selected for it.

For the full public capability and governance model, see [`AGENT_READY.md`](AGENT_READY.md).

---

## 2. Deny / Ask / Allow — customer policy per capability

v2.84 gives the customer direct control over the Agent execution model.

Every live capability can be configured independently:

| Policy | Operational behavior |
|---|---|
| **Deny** | The capability is unavailable to the Agent. |
| **Ask** | The Agent can propose the operation, but a human must approve it. |
| **Allow** | The Agent can execute immediately, subject to normal ZNode permissions and runtime safeguards. |

Profiles such as **Read only**, **Supervised**, **Full access** and **Deny all** make setup faster while preserving per-tool control.

This is a major product distinction: Agent authority is not represented by one global "AI enabled" checkbox.

---

## 3. Human confirmations move into the workflow

Sensitive Agent actions can now be presented as confirmation requests with a safe action summary and expected impact.

For supported conversation-originated actions, approval can appear directly inside the ZNode conversation, while the Agent Center provides a synchronized administrative view.

Approval remains separate from execution. The Agent must replay the approved operation, and ZNode verifies that the approved identity, action and request still match before execution.

This protects against a common automation failure mode: using approval for one operation to execute a modified operation later.

---

## 4. Agent authority is delegated, not inherited from a hidden superuser

Agent integrations can be linked to visible ZNode Agent principals.

The Agent therefore participates in the application identity model rather than sitting outside it.

Normal controls continue to matter:

- role;
- account status;
- conversation membership;
- workspace ACL;
- ownership;
- participant validation;
- retention;
- legal hold;
- compliance separation of duties.

For conversation-originated execution, v2.84 also scopes authority to the human requester. A user cannot simply route a request through a more powerful Agent to gain privileges they do not possess.

---

## 5. Runtime safety becomes operationally visible

v2.84 adds or strengthens the controls required for real Agent operation:

- durable idempotency protection for write operations;
- read/write request limits;
- daily per-tool quotas;
- connector heartbeat and health reporting;
- online / degraded / offline Agent status;
- deduplicated operational alerts;
- a node-level Agent runtime kill switch;
- fail-closed connector behavior;
- browser-tested Agent lifecycle controls.

The Agent experience also includes emergency controls for:

- **Pause**;
- **Resume**;
- **Cancel** of a cooperative long-running action;
- **Kill all** Agent connectors until an administrator explicitly restores the runtime.

This changes Agent Ready from an API permission model into an **operational control model**.

---

## 6. Action auditing expands with Agent capability

The Agent Action Ledger remains a central part of the design.

Successful actions are recorded, but so are denied, malformed, confirmation-required and failed attempts.

The public design intentionally avoids duplicating sensitive workspace content into the Agent audit system. Raw secrets, bearer credentials, message bodies and file contents are not retained merely because an Agent touched them; safe summaries, redaction and stable hashes preserve useful evidence with lower data exposure.

---

## 7. Administration coverage becomes much broader

v2.84 promotes a significant portion of the previously mapped Admin surface into live governed Agent capabilities.

Examples of the resulting operational coverage include:

- user and access administration;
- security and session operations;
- settings administration;
- server and backup operations;
- storage administration;
- alert workflows;
- audit export operations;
- administrative communications;
- compliance and legal-hold workflows.

Some Admin mappings remain intentionally catalog-only. ZNode does not promote an operation into Agent execution until its scope, confirmation model, audit behavior and failure boundary are defined.

---

## 8. Quick Setup lowers the operational barrier

v2.84 also adds a clearer first-run Quick Setup experience.

The onboarding path guides a new operator through core node decisions such as:

- node identity;
- sensitive-operation PIN setup;
- optional email configuration;
- communication and backup-related setup context;
- user/default configuration;
- review before launch;
- transition into the Admin environment.

The goal is consistent with Agent Ready: reduce the amount of specialist knowledge required to bring a sovereign node into useful operation.

---

## 9. Workspace continues its desktop and mobile redesign

Between v2.80 and v2.84, Workspace receives another substantial UI and behavior pass.

The evolution includes work around:

- clearer navigation and file-browser structure;
- richer file/folder property presentation;
- stronger desktop interaction patterns;
- improved mobile navigation and subfolder behavior;
- upload handling and optimistic UI;
- shared-file presentation;
- controlled previews;
- broader responsive polish.

The product direction remains to make local organizational storage feel like a modern collaborative workspace rather than a raw file tree.

---

## 10. PWA/mobile behavior keeps moving toward native expectations

The v2.84 evolution includes continued work on installed-PWA behavior across Android and iOS.

Publicly relevant areas include:

- Android share-to-ZNode workflows;
- stronger application installation flows;
- PWA update handling;
- application lifecycle improvements;
- iOS standalone/navigation fixes;
- call and microphone resilience;
- media capture and upload improvements;
- local protected-media caching;
- better viewer/download behavior;
- notification and application-state refinement.

ZNode continues to pursue a practical middle ground: native-like behavior without giving up the deployment independence of a customer-controlled web application.

---

## 11. Authentication and sensitive operations continue to harden

The Passkey/WebAuthn work introduced in the earlier release line continues to mature in v2.84.

This includes continued step-up behavior and regression coverage around security-sensitive account and passkey operations.

The broader principle remains that higher-impact operations should be able to demand stronger proof of user presence rather than depending only on an old authenticated browser session.

---

## 12. Messaging, calls, meetings and media continue to mature

The v2.84 commit window also contains continued product work around everyday collaboration:

- message presentation and compact bubble behavior;
- shared-file access from conversations;
- emoji and formatted-text presentation;
- voice recording;
- mobile image/media upload behavior;
- call/microphone lifecycle improvements;
- meeting UX and guest-link handling;
- RTC/browser interoperability and resilience;
- media cache and protected media behavior.

These changes matter because Agent Ready is not developed as a separate product. It operates inside the same collaboration environment used by human users.

---

## Release facts vs measured engineering evidence

Zetako separates **release facts** from **measurement snapshots**.

The following are directly tied to the v2.84 release line:

| Release fact | v2.84 evidence |
|---|---:|
| Canonical version | **v2.84** |
| Canonical build | **`20260829-znode-v284`** |
| Commits beyond v2.80 marker | **186** |
| Governed live Agent tools | **99** |
| Per-tool Agent policy | **Deny / Ask / Allow** |
| Agent lifecycle emergency controls | **Pause / Resume / Cancel / Kill all** |

The repository also retains previously validated engineering measurements such as active-line counts, automated-test counts and route counts. Those figures are not automatically relabeled as v2.84 measurements unless they are re-measured against that release.

This distinction is intentional: public evidence should remain inspectable rather than cosmetically updated.

---

## Why v2.84 matters

The major product shift can be summarized as:

```text
Sovereign workspace
        +
Agent identity
        +
99 governed capabilities
        +
customer-controlled Deny / Ask / Allow policy
        +
human confirmation
        +
action audit
        +
emergency lifecycle control
        ↓
Delegated sovereign operations
```

ZNode is no longer only asking:

> "Can an organization own its collaboration infrastructure?"

v2.84 adds a second question:

> **"Can that organization operate its own infrastructure without needing a specialist to perform every routine action?"**

Agent Ready is Zetako's answer: delegate the operational burden while keeping the important decisions, data boundary and authority with the customer.

---

## Public evidence note

This document intentionally describes capabilities and design boundaries without publishing proprietary source code, internal schemas, secrets, exploit-enabling configuration or customer-specific deployment details.

For related evidence, see:

- [`AGENT_READY.md`](AGENT_READY.md)
- [`ARCHITECTURE.md`](ARCHITECTURE.md)
- [`SECURITY_AND_TESTING.md`](SECURITY_AND_TESTING.md)
- [`OPERATING_MODES.md`](OPERATING_MODES.md)
- [`COMPLIANCE_CENTER.md`](COMPLIANCE_CENTER.md)
- [`PRODUCT_EVOLUTION.md`](PRODUCT_EVOLUTION.md)

---

**Zetako S.à r.l. · Luxembourg · [zetako.ai](https://zetako.ai/) · contact@zetako.ai**
