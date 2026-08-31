# ZNode Agent Ready — Governed AI Operations

**Delegate the work. Keep the authority.**

ZNode v2.84 introduces a substantially expanded **Agent Ready** operating model: an organization can connect an AI or software agent to its ZNode and let that agent assist with day-to-day work and administration **without turning the agent into an invisible superuser**.

The objective is simple:

> **A customer should be able to operate sovereign infrastructure even when it does not have a dedicated system administrator — while still keeping human control over sensitive and destructive decisions.**

This is not a chatbot bolted onto an admin panel. ZNode treats an agent as a first-class operational actor with identity, permissions, policy, confirmation, audit and emergency controls.

**Current canonical release:** ZNode v2.84 · `20260829-znode-v284`

---

## Why Agent Ready matters

Sovereign infrastructure gives an organization control over its data and systems. That control also creates an operational responsibility: somebody has to manage users, permissions, backups, settings, storage, security events, compliance workflows and routine maintenance.

For many smaller organizations, NGOs, professional teams and privacy-focused companies, the choice should not be:

```text
Give up sovereignty
        OR
Hire a full-time infrastructure team
```

ZNode is being designed around a third option:

```text
Customer-controlled infrastructure
        +
Governed operational agent
        +
Human authority for sensitive decisions
```

An Agent Ready ZNode can therefore become **operable by policy rather than by permanent specialist attention**.

The human administrator defines what the agent may see, what it may do automatically, what requires approval, and what it may never do.

---

## The v2.84 capability surface

The current live Agent registry exposes **99 governed tools** across collaboration and administration domains.

That number does **not** mean that every connected agent automatically receives 99 permissions. Tools are independently controlled by integration scope, user role, normal ZNode permissions and the customer's per-tool policy.

### Collaboration and everyday work

Depending on the permissions granted, an agent can assist with tasks such as:

- searching messages and organizational information;
- replying in conversations as its visible Agent account;
- reading relevant calendar and meeting information;
- creating internal calendar events;
- creating basic internal meetings;
- searching workspace content;
- creating folders and organizing workspace structures.

An Agent does not bypass the workspace or conversation model. It acts through the same application services and visibility rules as the delegated ZNode identity.

### Users and access administration

Governed Agent capabilities extend into user and access operations, including selected workflows for:

- creating and managing users;
- changing account status;
- assigning or changing roles where policy permits;
- managing access-panel permissions;
- revoking access;
- performing higher-impact account operations behind confirmation policy.

The important distinction is that **administrative capability is explicit**. An Agent connected for message search does not silently become a user administrator.

### Security operations

ZNode can expose selected security operations to an appropriately authorized Agent, including areas such as:

- security-session visibility;
- login/security challenge context;
- IP enforcement operations;
- security-related state inspection;
- operational alerts relevant to node health or execution safety.

Sensitive values are intentionally minimized or represented through safe references rather than unnecessarily exposed to the Agent layer.

### Settings and node configuration

An authorized Agent can assist with operational configuration, including selected settings for:

- branding and appearance;
- communication and email configuration;
- files and media behavior;
- meeting-related configuration;
- integrations;
- other non-secret node settings.

Higher-impact or secret-sensitive changes remain subject to stronger policy and confirmation boundaries.

### Server operations and backups

ZNode v2.84 moves Agent Ready beyond application-level chat actions into controlled operations.

Depending on policy, an Agent can work with areas such as:

- sanitized server-health information;
- operational jobs;
- alert rules and alert workflow actions;
- backup metadata;
- backup creation;
- retention-related operations;
- selected maintenance workflows.

Critical or destructive server operations are not treated like ordinary reads. They are governed separately and can be forced through human approval.

### Storage administration

Authorized Agents can work with broader storage administration, including selected capabilities for:

- files and shared workspaces;
- workspace templates;
- shared-workspace creation;
- template deployment;
- access-control changes;
- deletion workflows.

Existing ZNode controls still apply. A legal hold or retention rule is not removed merely because the request came from an Agent.

### Audit and evidence

Agent operations can also assist with the evidence layer of the node:

- searching audit events;
- inspecting sanitized export-job metadata;
- preparing supported audit exports;
- dispatching queued export work where policy allows.

Artifact paths and raw export contents are intentionally not exposed merely because an Agent initiated the workflow.

### Communications

With explicit authorization, an Agent can assist with administrative communications, including configured email delivery to existing ZNode users.

The audit model avoids storing raw message bodies simply to prove that an action took place; safe summaries and hashes are used where appropriate.

### Compliance and legal workflows

One of the most important v2.84 expansions is governed Agent participation in compliance operations.

Depending on scopes and policy, an Agent can assist with:

- compliance-case discovery and preparation;
- eDiscovery search;
- case scoping;
- submission workflows;
- approval/rejection workflows where role separation permits;
- evidence-package generation;
- case closure;
- legal-hold management.

Existing separation-of-duties rules remain authoritative. An Agent cannot turn a two-person approval process into a one-actor process simply because it has an administrative role.

---

## The customer decides: Deny, Ask or Allow

Every live tool can be governed independently for each Agent integration.

ZNode exposes three policy states:

| Policy | Meaning |
|---|---|
| **Deny** | The Agent cannot discover or execute the capability. |
| **Ask** | The Agent may propose the action, but a human must approve it. |
| **Allow** | The Agent may execute the action immediately, subject to normal scopes, role, ACL, idempotency, quota and audit controls. |

Convenience profiles such as **Read only**, **Supervised**, **Full access** and **Deny all** make setup faster, but they are editing shortcuts rather than opaque product tiers. The customer can override individual tools.

This means two organizations can run the same ZNode release with very different Agent authority models.

A conservative deployment might allow an Agent to search information and prepare actions but require approval for every mutation.

A more automated deployment might allow routine user, calendar, backup or storage operations while keeping destructive server and compliance actions under human confirmation.

---

## Human approval is part of the execution path

For a capability configured as **Ask**, the Agent does not simply run the action and request forgiveness afterward.

ZNode creates a confirmation request containing a safe description of the proposed action and its expected impact.

Approval can be presented in the operational Agent Center and, for supported conversation-originated actions, directly inside the relevant ZNode chat.

The security model deliberately separates **approval** from **execution**:

1. the Agent proposes an action;
2. ZNode records the proposed operation;
3. an authorized human approves or rejects it;
4. approval alone does not execute the action;
5. the Agent must replay the same approved operation;
6. ZNode verifies that the tool, actor and input still match the approved request;
7. only then is the action executed and recorded.

A modified request cannot reuse approval for a different operation.

---

## The Agent is visible

ZNode separates the technical connection from the visible operational identity.

An Agent integration has a credential and assigned scopes, but it can also be linked to a visible **Agent principal** inside ZNode.

That principal behaves like an accountable application actor:

- it has a name;
- it has a ZNode role;
- it can be disabled;
- its actions are attributable;
- its permissions participate in normal ACL and role checks;
- the technical integration can be revoked independently.

This matters because the audit question should never be only:

> "Did an API token perform this action?"

It should be possible to answer:

> **"Which Agent acted, under which delegated identity, with which authority, on whose request, and under which policy?"**

---

## A powerful Agent is still not root

The Agent Ready design is built around delegated authority rather than a privileged back door.

A granted Agent capability does not automatically bypass:

- conversation membership;
- workspace ACLs;
- user status;
- role restrictions;
- retention rules;
- legal holds;
- compliance separation of duties;
- confirmation policy;
- global Agent runtime controls.

For chat-originated actions, ZNode also binds authority to the human requester. A user should not be able to ask a powerful Agent to perform an operation that the user themselves is not currently authorized to request.

The requester is revalidated when a confirmed action is eventually executed, reducing the risk that stale approval or changed privileges become an escalation path.

---

## Action Ledger — every attempt matters

ZNode maintains an **Agent Action Ledger** for governed execution.

The ledger records successful execution as well as meaningful failure states such as denied access, invalid input, unknown capability, required confirmation and internal execution error.

The public design principle is:

> **Agent activity should be inspectable even when the attempted action did not succeed.**

The ledger is designed to retain useful operational evidence without unnecessarily turning private workspace content into a second data store.

Sensitive payloads such as raw message bodies, file contents, bearer credentials, passwords and similar secrets are not stored in the ledger merely for convenience. Safe summaries, redaction and stable hashes are used to preserve accountability while minimizing sensitive duplication.

---

## Runtime safety controls

v2.84 includes an operational safety layer around Agent execution.

### Idempotency

Write operations require idempotency protection so retries, timeouts or duplicate delivery do not silently execute the same mutation twice.

### Quotas and request limits

Read/write limits and per-tool quotas can bound an integration's operational activity.

### Supervised connector health

A production Agent connector reports heartbeat/health information so ZNode can distinguish healthy, degraded and offline Agent operation.

The connector is designed to fail closed when the surrounding safety conditions are not satisfied.

### Global kill switch

The Agent runtime can be disabled at the node level. When disabled, Agent discovery and execution are denied until an authorized administrator restores the runtime.

### Per-Agent emergency controls

v2.84 also adds lifecycle controls that can be operated from the Agent conversation experience:

- **Pause** — temporarily deny the Agent connection;
- **Resume** — restore a paused Agent;
- **Cancel** — cooperatively stop an active long-running Agent action;
- **Kill all** — disable the Agent runtime for all connectors until an administrator explicitly restores it.

These lifecycle controls are covered by browser-level regression testing in the v2.84 Agent Ready CI path.

---

## What the model is allowed to decide

ZNode treats model output as an **untrusted proposal**, not as authority.

A connected model or local/external Agent connector may interpret a request and propose a response or tool action. ZNode remains responsible for validating the actual execution boundary:

```mermaid
flowchart LR
    H["Human request"] --> A["Agent / model"]
    A --> P["Proposed response or action"]
    P --> G["ZNode governance gate"]
    G -->|Deny| D["Rejected"]
    G -->|Ask| C["Human confirmation"]
    G -->|Allow| E["ZNode service execution"]
    C --> E
    E --> L["Agent Action Ledger"]
```

The model does not receive direct database authority merely because it can call a tool.

This separation allows ZNode to evolve independently from any one model provider: intelligence can change while the node's governance model remains under customer control.

---

## A practical example

Imagine a 30-person organization running its own ZNode without a dedicated infrastructure administrator.

Its Agent could be configured to:

- answer routine staff questions from information the requester may access;
- create internal calendar events and meeting rooms;
- create user accounts when requested by an administrator;
- prepare and run routine backups;
- inspect server health and alerts;
- organize workspace structures;
- prepare audit or compliance material;
- ask for approval before changing access, deleting data, sending administrative email or performing a critical maintenance operation.

The organization receives much of the operational convenience associated with managed SaaS **without handing permanent administrative control of the node to an external SaaS operator**.

That is the Agent Ready proposition.

---

## Current boundary — broad coverage, not magic

The v2.84 registry provides broad operational coverage, but ZNode does not claim that every control in every Admin screen is already Agent-executable.

Some administrative mappings remain catalog-only until their scope, confirmation behavior, execution handler, audit semantics and rollback expectations are explicit.

This is intentional. ZNode promotes capabilities into Agent execution individually rather than treating "AI access" as a single master permission.

---

## What Agent Ready is not

Agent Ready does **not** mean:

- an Agent receives administrator rights by default;
- an LLM can query the ZNode database directly;
- sensitive actions bypass human approval;
- a model can ignore legal holds or ACLs;
- the Agent can silently escalate its own scopes;
- the connected provider becomes the owner of the node;
- every deployment must enable an Agent.

A customer can operate ZNode with Agent functionality disabled, read-only, supervised, or more deeply automated according to its own risk model.

---

## Why this fits sovereign infrastructure

The usual AI-assistant pattern is to send organizational data into an external service and grant the assistant broad application permissions.

ZNode reverses the trust relationship:

> **The Agent comes to the customer's governed node; the node does not surrender its governance to the Agent.**

The result is a model where sovereignty and automation are complementary rather than contradictory.

---

## Public evidence boundary

This document describes the Agent Ready architecture and capabilities at a level suitable for customers, partners, technical evaluators, security teams and investors.

It intentionally does not publish:

- proprietary production source code;
- internal schemas and implementation details unnecessary for evaluation;
- credentials or secret-management internals;
- exploit-relevant defensive details;
- customer-specific topology;
- private provider configuration.

For related evidence, see:

- [`RELEASE_V2_84.md`](RELEASE_V2_84.md)
- [`ARCHITECTURE.md`](ARCHITECTURE.md)
- [`SECURITY_AND_TESTING.md`](SECURITY_AND_TESTING.md)
- [`OPERATING_MODES.md`](OPERATING_MODES.md)
- [`COMPLIANCE_CENTER.md`](COMPLIANCE_CENTER.md)

---

**Zetako S.à r.l. · Luxembourg · [zetako.ai](https://zetako.ai/) · contact@zetako.ai**
