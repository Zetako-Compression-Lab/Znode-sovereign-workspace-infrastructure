# ZNode

**Sovereign workspace infrastructure with governed AI operations.**

> **Current canonical release: ZNode v2.84 · `20260829-znode-v284`**

## ▶ Try ZNode — Live Demo

**[Open the ZNode interactive demo →](https://demo.zetako.ai/splash)**

Explore the product directly through a guided public environment, including the ZNode user experience and administration surfaces. The demo is representative of the current product direction and does not contain customer production data.

ZNode is Zetako's self-hosted workspace platform for organizations that want to control their own communications, files, meetings, users, governance and operational infrastructure.

It combines:

- private messaging and group collaboration;
- workspace files and controlled sharing;
- meetings, voice/video and calendar workflows;
- administration, policy and audit;
- compliance-oriented governance;
- Passkeys and modern PWA/mobile integration;
- **Agent Ready operations with customer-controlled authority.**

## Run it yourself — or delegate the routine work

The v2.84 direction is simple:

> **An organization should be able to own its infrastructure without needing a specialist to perform every routine administrative task.**

ZNode can connect a governed Agent that assists with everyday work and node administration while the customer keeps control of sensitive decisions.

The Agent is not a hidden root user. It has a visible identity, explicit scopes, normal ZNode permissions, per-tool policy, human confirmation where required, action auditing and emergency lifecycle controls.

**Delegate the work. Keep the authority.**

See [`docs/AGENT_READY.md`](docs/AGENT_READY.md) for the public Agent Ready model.

---

## What this repository is

This repository is the **public technical evidence layer for ZNode**.

It does **not** publish the proprietary production source code.

Instead, it gives customers, partners, engineers, security teams and investors an inspectable view of:

- the supported architecture;
- product evolution;
- deployment and operating models;
- data/storage boundaries;
- security and testing evidence;
- compliance workflows;
- performance methodology;
- current release capabilities;
- the Agent Ready governance model.

The goal is to make ZNode technically understandable without publishing implementation details that would weaken security or proprietary boundaries.

**Zetako S.à r.l. · Luxembourg · [zetako.ai](https://zetako.ai/) · contact@zetako.ai**

---

# ZNode v2.84

v2.84 is a major operational milestone.

It is **186 commits beyond the v2.80 marker** and expands ZNode from a sovereign collaboration platform with Agent foundations into a system capable of **broad, governed operational delegation**.

### Release highlights

- **99 governed Agent tools** across collaboration and administrative domains.
- **Deny / Ask / Allow** capability policy configured per Agent and per tool.
- Human confirmations in Agent Center and supported conversation workflows.
- Visible Agent principals acting through normal ZNode identity and permission rules.
- Requester-scoped authority to reduce privilege-escalation through a more powerful Agent.
- Idempotency, quotas, heartbeat/health state and fail-closed connector behavior.
- Emergency **Pause / Resume / Cancel / Kill all** lifecycle controls.
- Broader user, access, security, settings, server, storage, audit, communications and compliance Agent operations.
- New Quick Setup flow to reduce deployment/administration friction.
- Continued Workspace desktop/mobile redesign.
- Continued Android/iOS PWA integration and lifecycle refinement.
- Continued Passkey, RTC, messaging, meeting and media hardening.

See [`docs/RELEASE_V2_84.md`](docs/RELEASE_V2_84.md) for the full public v2.80 → v2.84 evolution.

---

# Agent Ready — what it means in practice

ZNode's Agent model is designed around a different question from a conventional AI assistant:

> **How much operational work can be delegated without giving the Agent ownership of the system?**

The answer is a governed execution layer.

## Real capabilities in v2.84

Depending on the authority granted by the customer, an Agent can assist with areas such as:

| Domain | Example operational capability |
|---|---|
| Collaboration | Search information, reply in conversations, create calendar events and meetings |
| Workspace | Search and organize files, create folders and administer selected shared workspace operations |
| Users & access | Create/manage users, account status, roles and selected access operations |
| Security | Inspect selected session/security state and perform governed enforcement actions |
| Settings | Assist with branding, communications, media, meeting and other node configuration |
| Server | Inspect health, work with jobs/alerts and perform selected backup/maintenance workflows |
| Audit | Search evidence and manage supported export workflows |
| Communications | Perform explicitly authorized administrative communications |
| Compliance | Assist with cases, eDiscovery, evidence workflows and legal holds |

The live v2.84 registry currently contains **99 governed tools**.

That does **not** mean every Agent gets 99 permissions.

## The customer chooses the authority model

Each capability can be configured independently:

- **Deny** — the Agent cannot use it.
- **Ask** — the Agent can propose it, but a human must approve it.
- **Allow** — the Agent can execute it immediately, subject to the remaining ZNode authorization and safety controls.

Convenience profiles — **Read only**, **Supervised**, **Full access**, **Deny all** — make setup easier, while individual capabilities remain adjustable.

## Human control remains part of the system

For confirmation-required operations, approval is not a decorative prompt shown after the action.

The operation is proposed first, reviewed by a human, then replayed and revalidated before execution.

Existing controls remain authoritative, including:

- role and account status;
- conversation membership;
- workspace ACLs;
- retention policy;
- legal holds;
- compliance separation of duties.

A powerful Agent is still a delegated application actor — not a database root account.

## Emergency control

v2.84 adds operational lifecycle controls for Agent activity:

- **Pause** an Agent;
- **Resume** it;
- **Cancel** an active cooperative action;
- **Kill all** Agent connectors at node level until an administrator restores the runtime.

These paths are covered by browser-level regression testing.

For the detailed capability, policy and trust model, see [`docs/AGENT_READY.md`](docs/AGENT_READY.md).

---

# Sovereignty first

ZNode is designed as a **single-node sovereign workspace**.

The supported model is intentionally understandable:

```text
Customer-controlled node
        │
        ├── ZNode application
        ├── SQLite transactional state
        ├── local workspace/file storage
        ├── z-connect signaling
        ├── SFU real-time media
        ├── media/operational workers
        ├── audit + compliance state
        └── Agent governance + action records
```

Core workspace operation does not require an external managed database or a mandatory SaaS collaboration backend.

The architecture is optimized for organizations that want one controlled deployment boundary rather than a horizontally distributed hyperscale SaaS service.

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

---

# Product surfaces

> Representative development environment. Screenshots do not contain customer production data.

### Command Center

![ZNode Command Center](docs/images/command-center.webp)

### Compliance Center

![ZNode Compliance Center](docs/images/compliance-center.webp)

### Workspace

![ZNode Workspace](docs/images/workspace.webp)

### Meetings

![ZNode Meetings](docs/images/meeting.webp)

See [`docs/PRODUCT_SURFACES.md`](docs/PRODUCT_SURFACES.md) for additional surfaces including Messaging and Audit Logs.

---

# Core product areas

## Messaging and collaboration

ZNode provides direct/group messaging, shared collaboration spaces, attachments, protected media, voice recording, reaction/state synchronization and mobile-oriented conversation workflows.

## Workspace

Workspace provides governed file/folder navigation, previews, uploads, sharing, ACL-aware operations and desktop/mobile collaboration workflows.

## Meetings, calls and calendar

ZNode includes scheduled and recurring meetings, internal collaboration workflows, voice/video communication, z-connect signaling and an SFU-oriented real-time media plane.

## Administration and governance

Admin and Operator surfaces cover organizational identity, users, settings, maintenance, security, policy, diagnostics, audit and operational control.

## Compliance

The Compliance Center supports scoped evidence workflows including cases, eDiscovery, approval processes, export preparation and legal holds.

ZNode does not claim that installing software automatically makes an organization compliant with a regulation. Compliance depends on configuration, procedures, deployment and legal context.

## Security and identity

Security features include protected routes, role/permission boundaries, rate limiting, audit events, Passkey/WebAuthn authentication and step-up behavior for sensitive operations.

See [`docs/SECURITY_AND_TESTING.md`](docs/SECURITY_AND_TESTING.md).

## Mobile and PWA

ZNode's PWA strategy aims for increasingly native behavior while preserving web deployment independence.

Current work includes install flows, application shortcuts, Android share-to-ZNode behavior, notification/badge handling, iOS standalone/lifecycle improvements, media capture/upload and protected-media workflows.

---

# Operating relationships

ZNode distinguishes the technical product from the operational relationship around it.

### Client Mode

The organization operates ZNode as customer-controlled infrastructure. Zetako does not assume permanent operational access merely because the software is deployed.

### Pilot Mode

Pilot deployments can enable explicitly agreed evaluation/support capabilities such as deployment assistance, diagnostics, measurement or scoped pilot operations.

### Integrated Support Mode

Organizations may choose a deeper support relationship where access is explicit, scoped, attributable, auditable and revocable.

The same principle applies to Agents: **supportability and automation should not require surrendering sovereignty.**

See [`docs/OPERATING_MODES.md`](docs/OPERATING_MODES.md).

---

# Release facts and measured evidence

Zetako deliberately distinguishes release facts from engineering measurements.

## v2.84 release facts

| Item | Current release evidence |
|---|---:|
| Canonical release | **v2.84** |
| Canonical build | **`20260829-znode-v284`** |
| Commits beyond v2.80 marker | **186** |
| Governed live Agent tools | **99** |
| Agent policy model | **Deny / Ask / Allow** |
| Agent emergency controls | **Pause / Resume / Cancel / Kill all** |

## Last published measured engineering baseline

These figures are intentionally retained as the most recent validated public measurement snapshot rather than being cosmetically relabeled as v2.84 measurements:

| Metric | Published evidence |
|---|---:|
| Active product code | **285,103 active lines** across **671 files** |
| Automated test suite | **1,613 tests** |
| Test files | **134** |
| HTTP route surface | **327 routes** |
| WebSocket route surface | **2 routes** |
| Known Python dependency vulnerabilities | **0 detected** by `pip-audit` against the resolved dependency set at scan time |
| Compliance export data types | **9 scoped data types** |
| Compliance case states | **6** |
| Supported production meeting profile | **10 participants per room** |
| z-connect HTTP rate-limit default | **60 req/s** |
| z-connect WebSocket rate-limit default | **120 messages/s** |

A measurement snapshot is not automatically a capacity guarantee. See [`docs/METRICS_AND_BENCHMARKS.md`](docs/METRICS_AND_BENCHMARKS.md) for the evidence policy.

---

# Evidence map

```text
/
├── README.md
└── docs/
    ├── RELEASE_V2_84.md          Current public release evolution
    ├── AGENT_READY.md            Agent capability + governance model
    ├── RELEASE_V2_80.md          Historical release evolution
    ├── PRODUCT_SURFACES.md       Representative UI evidence
    ├── PRODUCT_EVOLUTION.md      Product history and milestones
    ├── ARCHITECTURE.md           Supported architecture boundary
    ├── REFERENCE_DEPLOYMENT.md   Reference deployment profile
    ├── DATA_AND_STORAGE_MODEL.md Storage and persistence model
    ├── ZNODE_OPERATING_MODEL.md  Operational responsibility model
    ├── DEPLOYMENT.md             Deployment evidence
    ├── OPERATING_MODES.md        Client / Pilot / Support relationships
    ├── COMPLIANCE_CENTER.md      Governance and compliance workflows
    ├── SECURITY_AND_TESTING.md   Security and validation evidence
    ├── LIVE_LATENCY_BASELINE.md  Published latency evidence
    └── METRICS_AND_BENCHMARKS.md Evidence and benchmark methodology
```

---

# Public vs private

This repository is intentionally not a source mirror of the proprietary ZNode production repository.

### Public here

- architecture boundaries;
- operating models;
- product/release evolution;
- non-sensitive capability descriptions;
- measurement methodology and published evidence;
- security/testing posture;
- Agent governance concepts;
- customer-relevant technical documentation.

### Kept private

- proprietary production source code;
- credentials, keys and tokens;
- internal schemas where publication is unnecessary for evaluation;
- exploit-relevant security details;
- customer-specific infrastructure/configuration;
- private provider/Agent connector configuration;
- sensitive operational implementation details.

The purpose is **verifiability without unnecessary exposure**.

---

# The ZNode proposition

ZNode combines three ideas that are usually separated:

```text
Private collaboration
        +
Customer-controlled infrastructure
        +
Governed operational automation
```

The result is a workspace that can be owned by the organization, operated under its own policies, and increasingly assisted by Agents without transferring ultimate authority away from the customer.

> **Own the node. Control the data. Delegate the routine work.**

---

**Zetako S.à r.l. · Luxembourg**  
**[zetako.ai](https://zetako.ai/) · contact@zetako.ai**
