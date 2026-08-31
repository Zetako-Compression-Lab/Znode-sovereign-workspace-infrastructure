# ZNode Agent Ready — Governed AI Operations

**Delegate the work. Keep the authority.**

ZNode v2.84 turns Agent Ready into a real operating model for sovereign infrastructure.

An organization can connect an AI or software Agent to ZNode and delegate everyday work, administration and operational tasks **without turning that Agent into an invisible superuser**.

> **A customer should be able to operate sovereign infrastructure even without a dedicated system administrator — while keeping human control over sensitive and destructive decisions.**

This is not a chatbot bolted onto an admin panel. ZNode treats an Agent as a first-class operational actor with identity, permissions, policy, confirmation, audit and emergency controls.

**Current canonical release:** ZNode v2.84 · `20260829-znode-v284`

---

## The v2.84 capability surface

The current live Agent registry exposes **103 governed tools** across collaboration and administration domains.

The governed Admin Agent catalog is now **fully promoted**:

> **0 `catalog_only` mappings remain.**

Every capability represented in the mapped Admin Agent catalog has a corresponding live governed tool path.

That does **not** mean every connected Agent automatically receives 103 permissions. Authority remains independently constrained by integration scopes, Agent role, normal ZNode permissions, requester authority where applicable and the customer's per-tool policy.

---

## What an Agent can actually do

Depending on the authority granted by the customer, a v2.84 Agent can operate across the following areas.

### Collaboration

- search messages and organizational information;
- reply in conversations as its visible Agent identity;
- inspect relevant calendar and meeting information;
- create internal calendar events;
- create internal meetings;
- cancel governed calendar events where authorized.

### Workspace and storage

- search workspace content;
- create folders;
- list files and shared workspaces;
- create shared workspaces;
- deploy workspace templates;
- update shared-workspace access;
- perform governed file/folder deletion workflows.

Retention and legal-hold rules remain authoritative.

### Users and access

- list and create users;
- issue and revoke invitations;
- update user profiles and status;
- assign roles under policy;
- terminate sessions;
- force password-change/reset workflows;
- grant/revoke delegated Admin panel access;
- revoke broader access where explicitly authorized.

### Security

- inspect security status;
- inspect sessions, privileges, enforcement state and IP rules;
- revoke sessions or tokens;
- block/unblock IPs through governed actions.

### Settings

- read settings summaries;
- update branding and company theme;
- update theme policy;
- configure email delivery and run delivery tests;
- update file/media/meeting settings;
- update integrations;
- perform governed secret rotation.

### Server operations

- inspect server/runtime/maintenance state;
- inspect jobs and backups;
- run/cancel/retry governed jobs;
- inspect and update backup targets;
- create backups;
- preview and execute prune workflows;
- restore backups under confirmation policy;
- run governed maintenance actions.

### Alerts

- inspect alerts and alert rules;
- create/update/delete rules;
- acknowledge, mute and evaluate governed alerts.

### Audit

- search audit evidence;
- inspect export-job metadata;
- create and dispatch governed audit export work.

### Communications

- inspect the administrative communications context;
- send explicitly authorized email to existing ZNode users.

### Compliance

- list and create cases;
- update case metadata and scope;
- search eDiscovery;
- submit, approve or reject cases according to separation-of-duties rules;
- generate governed evidence packages;
- close cases;
- enable, disable and inspect legal holds.

---

## The customer decides: Deny, Ask or Allow

Every live tool can be governed independently for each Agent integration.

| Policy | Meaning |
|---|---|
| **Deny** | The Agent cannot discover or execute the capability. |
| **Ask** | The Agent may propose the action, but a human must approve it. |
| **Allow** | The Agent may execute immediately, subject to the remaining ZNode authorization and safety controls. |

Convenience profiles — **Read only**, **Supervised**, **Full access** and **Deny all** — make setup faster, but they are editing shortcuts rather than fixed tiers.

The customer can override individual capabilities at tool level.

This is the central design difference between Agent Ready and a generic “AI admin” switch: **authority is explicit and granular.**

---

## Human approval is part of the execution path

For a capability configured as **Ask**, the Agent proposes the operation before it runs.

The confirmation flow is designed so approval cannot be reused for a changed request:

1. the Agent proposes an action;
2. ZNode records a safe representation of the proposal;
3. an authorized human approves or rejects it;
4. approval alone does not execute the action;
5. the Agent replays the approved operation;
6. ZNode revalidates tool, actor, requester and input identity;
7. execution occurs only when the approved request still matches.

Supported conversation-originated operations can surface their confirmation directly inside ZNode chat, with Agent Center providing the administrative view.

---

## The Agent is visible and attributable

ZNode separates the technical connection from the visible operational identity.

An Agent integration can be linked to a visible **Agent principal** inside the normal ZNode user model.

That principal:

- has a name;
- has a ZNode role;
- can be disabled;
- is subject to application permissions;
- is attributable in audit history;
- can have its technical integration revoked independently.

The audit question is therefore not simply “which API token acted?” but:

> **Which Agent acted, under which identity, with which authority, on whose request and under which policy?**

---

## A powerful Agent is still not root

The Agent Ready model uses delegated authority, not a privileged back door.

Agent execution does not automatically bypass:

- conversation membership;
- workspace ACLs;
- account status;
- role restrictions;
- retention rules;
- legal holds;
- compliance separation of duties;
- per-tool confirmation policy;
- node-level Agent runtime controls.

For supported chat-originated actions, ZNode also binds execution authority to the human requester. A user cannot use a more powerful Agent as a shortcut around permissions they do not possess.

---

## Action Ledger — successful or denied, the attempt matters

ZNode maintains an **Agent Action Ledger** for governed execution.

It records meaningful execution states such as:

- successful execution;
- denied access;
- invalid input;
- confirmation required;
- execution failure.

The ledger is designed to provide accountability without creating an unnecessary duplicate store of sensitive workspace content.

Raw bearer credentials, passwords, message bodies and file contents are not retained merely to prove that an Agent action occurred. Safe summaries, redaction and stable hashes are used where appropriate.

---

## Runtime safety controls

v2.84 includes an operational safety layer around Agent execution.

### Idempotency

Write actions are protected against accidental duplicate execution caused by retries, timeouts or redelivery.

### Limits and quotas

Read/write request limits and per-tool quotas can bound an Agent integration's operational activity.

### Connector health

A production connector reports heartbeat and health state so ZNode can distinguish healthy, degraded and offline operation.

The connector is designed to fail closed when required safety conditions are not satisfied.

### Emergency controls

Administrators can:

- **Pause** an Agent;
- **Resume** it;
- **Cancel** a cooperative long-running action;
- **Kill all** Agent connectors at node level until an administrator explicitly restores the runtime.

These lifecycle controls are covered by browser-level regression tests.

---

## What the model is allowed to decide

ZNode treats model output as an **untrusted proposal**, not as authority.

```mermaid
flowchart LR
    H["Human request"] --> A["Agent / model"]
    A --> P["Proposed response or action"]
    P --> G["ZNode governance gate"]
    G -->|Deny| D["Rejected"]
    G -->|Ask| C["Human confirmation"]
    G -->|Allow| E["ZNode execution"]
    C --> E
    E --> L["Agent Action Ledger"]
```

The model does not receive direct database authority simply because it can call a governed capability.

This also keeps ZNode model-provider independent: intelligence can change while the governance contract remains controlled by the customer.

---

## Why this matters commercially

Imagine an organization that wants sovereign collaboration infrastructure but does not want to hire a specialist just to perform routine administration.

A governed Agent can handle much of the operational workload:

- users and access;
- routine settings;
- calendar and meetings;
- workspace organization;
- health and alerts;
- backups and maintenance;
- audit and compliance preparation.

The customer can allow routine actions, require confirmation for sensitive operations and retain direct control over destructive decisions.

That means ZNode can offer much of the operational convenience associated with managed SaaS **without requiring the organization to surrender ownership of the node or permanent administrative authority to an external provider**.

> **Own the infrastructure. Delegate the workload. Keep the authority.**

---

## What Agent Ready is not

Agent Ready does **not** mean:

- an Agent receives administrator rights by default;
- an LLM can query the database directly;
- sensitive actions bypass policy;
- legal holds or ACLs can be ignored;
- the Agent can escalate its own scopes;
- the connected provider becomes the owner of the node;
- every deployment must enable an Agent.

A customer can operate ZNode with Agent functionality disabled, read-only, supervised or deeply automated according to its own risk model.

---

## Public evidence boundary

This document explains capabilities and governance at a level suitable for customers, partners, technical evaluators, security teams and investors.

It intentionally does not publish proprietary production source code, implementation details unnecessary for evaluation, credentials, secret-management internals, exploit-relevant defensive details, customer-specific topology or private provider configuration.

Related evidence:

- [`RELEASE_V2_84.md`](RELEASE_V2_84.md)
- [`ARCHITECTURE.md`](ARCHITECTURE.md)
- [`SECURITY_AND_TESTING.md`](SECURITY_AND_TESTING.md)
- [`OPERATING_MODES.md`](OPERATING_MODES.md)
- [`COMPLIANCE_CENTER.md`](COMPLIANCE_CENTER.md)

---

**Zetako S.à r.l. · Luxembourg · [zetako.ai](https://zetako.ai/) · contact@zetako.ai**
