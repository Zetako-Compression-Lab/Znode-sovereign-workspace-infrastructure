# ZNode Product Evolution

ZNode did not begin as a public open-source project. The production code remains proprietary. This page reconstructs the product evolution from the private development history and publishes only high-level, non-sensitive engineering milestones.

The objective is to show how ZNode evolved from a self-hosted communication node into a broader **sovereign workspace and operational infrastructure platform**.

**Current canonical release:** ZNode v2.84 · `20260829-znode-v284`

---

## Evolution at a glance

```text
self-hosted local-first node
        ↓
private messaging + file exchange
        ↓
structured workspace
        ↓
group collaboration
        ↓
voice / video / meetings
        ↓
SFU-based real-time communication
        ↓
policy + audit + compliance governance
        ↓
Agent Ready identity + scoped execution
        ↓
human confirmation + action ledger
        ↓
99 governed Agent capabilities
        ↓
customer-controlled delegated operations
        ↓
sovereign workspace infrastructure v2.84
```

The direction has been consistent: **more capability without moving the control boundary away from the organization operating the node.**

---

## Foundation — self-hosted local-first node

The first engineering baseline already described ZNode as a self-hosted, local-first node runtime for organizations that wanted private messaging, file exchange and operator-controlled deployment without depending on an external collaboration transport.

The early foundation included:

- local authentication and protected routes;
- administrator, operator and member roles;
- direct messaging with local transactional persistence;
- a structured Document Workspace;
- file transfer and server-side storage;
- managed runtime lifecycle;
- Linux and Windows deployment foundations;
- reverse-proxy / HTTPS deployment patterns;
- backup and recovery tooling;
- early voice-call integration.

The important architectural choice was already visible: the organization would operate the collaboration state inside its own ZNode boundary.

---

## Collaboration becomes a platform

ZNode then expanded from direct communication into broader organizational collaboration.

Milestones included:

- group chat and presence;
- group creation and administration;
- mentions and media workflows;
- group avatars and branded presentation;
- call invitation and join flows;
- richer user/operator navigation;
- theme and organizational branding systems.

This is where ZNode stopped behaving like a private messenger and started behaving like an organizational workspace.

---

## Workspace evolves from storage toward collaboration

Workspace progressively moved beyond basic file storage.

Engineering milestones include:

- browser-style file/folder navigation;
- list and grid presentation;
- previews and thumbnails;
- desktop drag-and-drop upload;
- read-only preview flows;
- folder and workspace sharing;
- controlled ACL behavior;
- move/permission hardening;
- desktop and mobile interaction redesign;
- property and shared-file presentation;
- continued upload and optimistic-UI improvements.

The product direction is a governed organizational workspace rather than a generic storage bucket.

---

## Meetings and real-time communication mature

Real-time communication evolved from early call integration into a more structured RTC architecture.

Milestones include:

- scheduled and recurring meetings;
- Calendar integration;
- guided meeting creation;
- screen sharing;
- mobile scheduling;
- persistent meeting/call state;
- SFU-based group communication;
- explicit participant/media handling;
- quality diagnostics and degradation alerts;
- continued browser interoperability and reconnect work.

The application plane continues to own identity, authorization and meeting state while dedicated z-connect/SFU components handle real-time communication behavior.

---

## Media processing becomes an operational subsystem

Media handling was progressively separated into bounded execution paths rather than remaining incidental request processing.

Milestones include:

- media inspection and execution planning;
- FFmpeg-backed processing where required;
- managed media workers;
- persistent job state;
- progress and cancellation handling;
- adaptive execution budgets;
- protected-media handling;
- mobile capture/upload refinements.

The architectural principle is to keep expensive media work **bounded, observable and recoverable**.

---

## Governance becomes a first-class product layer

The introduction and continued expansion of the **Compliance Center**, audit tooling, retention and policy systems moved ZNode administration beyond simple configuration.

The public governance model is:

```text
Policy → Enforcement → Evidence → Review
```

The broader direction includes:

- policy visibility and enforcement;
- retention controls;
- audit evidence;
- security policy;
- administrative access controls;
- compliance cases;
- eDiscovery;
- evidence/export workflows;
- legal holds;
- operational policy and alert workers.

ZNode does not claim that software alone makes an organization compliant. The objective is to provide technical controls and evidence that can support the organization's own governance program.

See [`COMPLIANCE_CENTER.md`](COMPLIANCE_CENTER.md).

---

## Agent Ready begins with identity and audit

Agent Ready was not introduced as a broad administrator permission.

The first layers deliberately established control before power:

- scoped Agent integrations;
- a controlled tool registry;
- an execution gateway;
- an Agent Action Ledger;
- visible Agent principals;
- confirmation infrastructure;
- explicit Agent permissions and roles.

The design principle was established early:

> **An Agent should be a visible, scoped and auditable actor inside ZNode — not an invisible bypass around normal access controls.**

---

## Agent Ready moves from read access to operational work

The next evolution added narrow write capabilities through the same governed execution path.

This included operations such as:

- sending a message as the visible delegated Agent identity;
- creating internal calendar events;
- creating basic internal meeting rooms;
- creating workspace folders.

The important architectural choice was not the individual tools. It was that write capabilities reused the existing ZNode services, roles and ACL rules rather than creating an Agent-only shortcut around them.

---

## Human confirmation becomes part of Agent execution

As Agent authority expanded, ZNode added a durable confirmation model.

Sensitive operations can be proposed first, reviewed by a human, and executed only after an approved request is replayed and revalidated.

Supported conversation-originated actions can present confirmation directly in the relevant ZNode chat while Agent Center remains an administrative control surface.

This makes human authorization part of the actual execution state machine rather than a UI convention.

---

## v2.84 — Agent Ready becomes delegated operations

v2.84 represents the largest Agent Ready expansion so far.

The live registry now exposes **99 governed Agent tools** across collaboration and administrative domains.

Depending on customer-selected scopes and policy, operational coverage can include:

- collaboration and messaging;
- calendar and meetings;
- workspace and storage;
- users and access;
- security operations;
- settings and branding;
- server health, jobs, alerts and backups;
- audit workflows;
- administrative communications;
- compliance, eDiscovery and legal holds.

The customer controls each live capability through **Deny / Ask / Allow** policy.

The meaning of Agent Ready therefore changes materially:

```text
Before:
Agent can inspect selected ZNode information

Now:
Agent can perform broad operational work
        +
ZNode determines authority
        +
human confirmation remains available
        +
every execution remains attributable
```

See [`AGENT_READY.md`](AGENT_READY.md).

---

## Agent runtime safety matures with capability

v2.84 also adds the operational controls required for a more capable Agent layer:

- idempotency protection for write actions;
- request limits and per-tool quotas;
- supervised connector heartbeat;
- online / degraded / offline state;
- fail-closed behavior;
- global Agent runtime disable/restore;
- per-Agent pause/resume;
- cooperative cancellation;
- node-wide kill-all emergency control;
- browser regression coverage for lifecycle behavior.

The progression is deliberate: broader automation is accompanied by broader control.

---

## Quick Setup reduces the administration barrier

The v2.84 line also introduces a clearer first-run setup path around identity, security, optional email, communication/backup context, defaults and review.

This matters to the wider product thesis.

A sovereign node becomes more useful when the organization can deploy and operate it without depending on a permanent specialist for every configuration decision.

Quick Setup reduces initial friction; Agent Ready reduces ongoing operational friction.

---

## Mobile/PWA becomes increasingly native

ZNode continues to invest in installed-PWA behavior rather than treating mobile as a smaller desktop layout.

The evolution includes:

- install-state handling and update flows;
- Android share-to-ZNode integration;
- application shortcuts and badges;
- stronger push/notification behavior;
- iOS standalone and viewport handling;
- call and microphone resilience;
- media capture/upload improvements;
- protected local media caching;
- viewer/download improvements.

The goal remains a sovereign application that behaves increasingly like an installed workspace while retaining web-based deployment independence.

---

## Security hardening continues across the stack

Security is not represented as one completed milestone.

The development history contains repeated hardening work around:

- authentication and route protection;
- Passkeys/WebAuthn;
- step-up authentication;
- workspace permissions;
- real-time communication boundaries;
- rate limits;
- deployment boundaries;
- Agent scopes and confirmation;
- requester-scoped Agent authority;
- emergency Agent lifecycle controls;
- browser and regression testing.

See [`SECURITY_AND_TESTING.md`](SECURITY_AND_TESTING.md).

---

## Separate Client and Pilot release engineering

The product also evolved toward explicit Client and Pilot distribution paths.

The important distinction is operational rather than cosmetic:

### Client deployment

Production-oriented, customer-controlled node distribution where Pilot/Support-specific control-plane capability is not assumed.

### Pilot deployment

Evaluation-oriented distribution that can include explicitly agreed Pilot operations, diagnostics or support capability.

### Integrated Support

A controlled support relationship whose authority depends on configuration and agreement rather than an assumption of permanent vendor access.

Agent Ready can operate inside the customer's chosen deployment relationship. An organization can therefore choose ZNode without choosing permanent Zetako administration.

See [`OPERATING_MODES.md`](OPERATING_MODES.md).

---

## From communication product to delegated sovereign infrastructure

The current evolution can be summarized as:

```text
private communications
        ↓
collaboration
        ↓
real-time media
        ↓
workspace
        ↓
governance
        ↓
Agent identity + control
        ↓
delegated operations
        ↓
sovereign infrastructure
```

The v2.84 ZNode proposition is therefore:

> **A customer-controlled workspace that can increasingly operate itself under customer-defined authority.**

The customer owns the node and data boundary. Humans keep the important decisions. Agents can take on more of the routine operational burden.

---

## Publication note

Zetako's public GitHub presence is recent. ZNode's engineering history is not.

This repository publishes selected evidence of maturity and evolution while the proprietary implementation, sensitive security detail and customer-specific configuration remain private.

For current release evidence, see [`RELEASE_V2_84.md`](RELEASE_V2_84.md).
