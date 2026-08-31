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

> **An organization should be able to own its infrastructure without needing a specialist to perform every routine administrative task.**

ZNode can connect a governed Agent that assists with everyday work and node administration while the customer keeps control of sensitive decisions.

The Agent is not a hidden root user. It has a visible identity, explicit scopes, normal ZNode permissions, per-tool policy, human confirmation where required, action auditing and emergency lifecycle controls.

**Delegate the work. Keep the authority.**

See [`docs/AGENT_READY.md`](docs/AGENT_READY.md) for the public Agent Ready model.

---

## What this repository is

This repository is the **public technical evidence layer for ZNode**.

It does **not** publish the proprietary production source code. Instead, it gives customers, partners, engineers, security teams and investors an inspectable view of the supported architecture, product evolution, deployment and operating models, data/storage boundaries, security and testing evidence, compliance workflows, performance methodology and Agent Ready governance model.

The goal is to make ZNode technically understandable without publishing implementation details that would weaken security or proprietary boundaries.

**Zetako S.à r.l. · Luxembourg · [zetako.ai](https://zetako.ai/) · contact@zetako.ai**

---

# ZNode v2.84

v2.84 is a major operational milestone. It is **186 commits beyond the v2.80 marker** and expands ZNode from a sovereign collaboration platform with Agent foundations into a system capable of **full governed operational coverage across the mapped Agent administration surface**.

### Release highlights

- **103 live governed Agent tools** across collaboration and administrative domains.
- **0 remaining `catalog_only` mappings** in the governed Admin Agent catalog.
- **Deny / Ask / Allow** capability policy configured per Agent and per tool.
- Human confirmations in Agent Center and supported conversation workflows.
- Visible Agent principals acting through normal ZNode identity and permission rules.
- Requester-scoped authority to reduce privilege-escalation through a more powerful Agent.
- Idempotency, quotas, heartbeat/health state and fail-closed connector behavior.
- Emergency **Pause / Resume / Cancel / Kill all** lifecycle controls.
- Live user, access, security, settings, server, storage, audit, communications and compliance Agent operations.
- New Quick Setup flow to reduce deployment and administration friction.
- Continued Workspace desktop/mobile redesign.
- Continued Android/iOS PWA integration and lifecycle refinement.
- Continued Passkey, RTC, messaging, meeting and media hardening.

See [`docs/RELEASE_V2_84.md`](docs/RELEASE_V2_84.md) for the full public v2.80 → v2.84 evolution.

---

# Agent Ready — what it means in practice

ZNode's Agent model is built around one question:

> **How much operational work can be delegated without giving the Agent ownership of the system?**

The answer is a governed execution layer.

The v2.84 live registry currently exposes **103 governed tools**. The mapped Admin Agent catalog is fully promoted: **no `catalog_only` entries remain**.

That does **not** mean every Agent automatically receives 103 permissions. Effective authority is determined by the Agent integration scopes, the visible Agent principal role, normal ZNode ACL/application rules, the customer's per-tool policy and, for supported chat-originated actions, the authority of the human requester.

## Real capabilities in v2.84

| Domain | Example operational capability |
|---|---|
| Collaboration | Search information, reply in conversations, create calendar events and meetings |
| Workspace | Search and organize files, create folders, manage shared workspaces and governed deletion workflows |
| Users & access | Create/manage users, roles, status, invitations, sessions and delegated panel access |
| Security | Inspect security state, sessions, privileges and enforcement rules; perform governed revocation/IP actions |
| Settings | Manage branding, themes, email, files, media, meetings, integrations and secret rotation under policy |
| Server | Inspect runtime/maintenance state, jobs, alerts, backups, backup targets, prune and restore workflows |
| Audit | Search evidence and manage governed export workflows |
| Communications | Perform explicitly authorized administrative communications |
| Compliance | Work with cases, eDiscovery, scope, approvals, evidence packages and legal holds |

## The customer chooses the authority model

Each capability can be configured independently:

- **Deny** — the Agent cannot use it.
- **Ask** — the Agent can propose it, but a human must approve it.
- **Allow** — the Agent can execute it immediately, subject to the remaining ZNode authorization and safety controls.

Convenience profiles — **Read only**, **Supervised**, **Full access**, **Deny all** — make setup easier, while individual capabilities remain adjustable.

## Human control remains part of the system

For confirmation-required operations, the operation is proposed first, reviewed by a human, then replayed and revalidated before execution.

Existing controls remain authoritative, including role and account status, conversation membership, workspace ACLs, retention policy, legal holds and compliance separation of duties.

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

Direct/group messaging, shared collaboration spaces, attachments, protected media, voice recording, reaction/state synchronization and mobile-oriented conversation workflows.

## Workspace

Governed file/folder navigation, previews, uploads, sharing, ACL-aware operations and desktop/mobile collaboration workflows.

## Meetings, calls and calendar

Scheduled and recurring meetings, internal collaboration workflows, voice/video communication, z-connect signaling and an SFU-oriented real-time media plane.

## Administration and governance

Admin and Operator surfaces cover organizational identity, users, settings, maintenance, security, policy, diagnostics, audit and operational control.

## Compliance

The Compliance Center supports scoped evidence workflows including cases, eDiscovery, approval processes, export preparation and legal holds.

## Security and identity

Protected routes, role/permission boundaries, rate limiting, audit events, Passkey/WebAuthn authentication and step-up behavior for sensitive operations.

See [`docs/SECURITY_AND_TESTING.md`](docs/SECURITY_AND_TESTING.md).

## Mobile and PWA

Install flows, application shortcuts, Android share-to-ZNode behavior, notification/badge handling, iOS standalone/lifecycle improvements, media capture/upload and protected-media workflows.

---

# Operating relationships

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

## v2.84 release facts

| Item | Current release evidence |
|---|---:|
| Canonical release | **v2.84** |
| Canonical build | **`20260829-znode-v284`** |
| Commits beyond v2.80 marker | **186** |
| Governed live Agent tools | **103** |
| Remaining Admin `catalog_only` mappings | **0** |
| Agent policy model | **Deny / Ask / Allow** |
| Agent emergency controls | **Pause / Resume / Cancel / Kill all** |

## Last published measured engineering baseline

These figures remain the most recent validated public measurement snapshot rather than being cosmetically relabeled as v2.84 measurements:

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

A measurement snapshot is not automatically a capacity guarantee. See [`docs/METRICS_AND_BENCHMARKS.md`](docs/METRICS_AND_BENCHMARKS.md).

---

# Evidence map

- [`docs/RELEASE_V2_84.md`](docs/RELEASE_V2_84.md) — current public release evolution
- [`docs/AGENT_READY.md`](docs/AGENT_READY.md) — Agent capability and governance model
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — supported architecture boundary
- [`docs/OPERATING_MODES.md`](docs/OPERATING_MODES.md) — Client / Pilot / Support relationships
- [`docs/SECURITY_AND_TESTING.md`](docs/SECURITY_AND_TESTING.md) — security and validation evidence
- [`docs/COMPLIANCE_CENTER.md`](docs/COMPLIANCE_CENTER.md) — governance and compliance workflows
- [`docs/METRICS_AND_BENCHMARKS.md`](docs/METRICS_AND_BENCHMARKS.md) — evidence and benchmark methodology

---

# Public vs private

This repository is intentionally not a source mirror of the proprietary ZNode production repository.

Public material covers architecture boundaries, operating models, product/release evolution, non-sensitive capability descriptions, measurement methodology, security/testing posture and Agent governance concepts.

Private material includes proprietary production source code, credentials, keys, tokens, exploit-relevant security details, customer-specific configuration and sensitive operational implementation details.

The purpose is **verifiability without unnecessary exposure**.

---

# The ZNode proposition

```text
Private collaboration
        +
Customer-controlled infrastructure
        +
Governed operational automation
```

The result is a workspace that can be owned by the organization, operated under its own policies, and assisted by Agents without transferring ultimate authority away from the customer.

> **Own the node. Control the data. Delegate the routine work.**

---

**Zetako S.à r.l. · Luxembourg**  
**[zetako.ai](https://zetako.ai/) · contact@zetako.ai**
