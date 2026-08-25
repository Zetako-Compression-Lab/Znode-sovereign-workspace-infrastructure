# ZNode

**Sovereign workspace infrastructure for organizations that need control over communications, collaboration, data, administration, and operational access.**

> **Current canonical build: ZNode v2.80 · `20260822-znode-v280`**

ZNode is Zetako's self-hosted workspace platform for private organizational communication and collaboration. It combines secure messaging, group spaces, meetings, voice/video, file storage, calendar workflows, administrative controls, auditability, policy enforcement, compliance-oriented governance, native-like PWA integration, and controlled Agent Ready capabilities inside a deployable sovereign infrastructure.

This repository is the **public technical evidence layer for ZNode**.

It does **not** publish the proprietary production source code. Instead, it documents how ZNode is built, deployed, operated, measured, tested, secured, and governed. Public material is intended to give customers, partners, engineers, security teams and investors inspectable evidence of product maturity without exposing implementation details that would weaken security or proprietary boundaries.

**Zetako S.à r.l. · Luxembourg · [zetako.ai](https://zetako.ai/) · contact@zetako.ai**

---

## Current release — v2.80

ZNode v2.80 is a major consolidation milestone. The product has moved beyond broad feature expansion toward a more unified sovereign platform across desktop, mobile and installed PWA environments.

The functional evolution from v2.63 to v2.80 includes **237 commits beyond the v2.64 marker**; v2.64 itself immediately followed v2.63 as an effective version bump. The current v2.80 refactor state is also **45 commits beyond the v2.79 marker**.

### Major advances

- **Passkeys / Face ID / Touch ID** — WebAuthn platform passkeys, discoverable authentication and step-up re-authentication for sensitive operations.
- **Native-like PWA integration** — install flow, application shortcuts, Android share target, application badging, stronger Web Push behavior and improved iOS lifecycle handling.
- **Meetings & Calendar** — redesigned Meetings Hub, recurring weekly meeting series, clearer agenda grouping, stronger scheduling confirmation and improved RTC behavior.
- **Messaging & media** — more stable message timelines, faster video processing, improved iPhone portrait/orientation handling and rich theme-aware upload progress UI.
- **Workspace** — stronger desktop file-browser workflows, folder sharing, previews, drag-and-drop uploads and better mobile subfolder navigation.
- **Agent Ready** — dedicated Agent Center, expanded governed tool execution, confirmation workflows, richer action auditing, conversation-context envelopes and a local agent bridge.
- **Administration & operations** — clearer Admin/Operator separation, stronger maintenance controls, improved pilot/support operations and preserved Client/Pilot packaging boundaries.
- **Product polish** — reworked profile/avatar experience, consolidated theme system, accessibility regression coverage and broader responsive/mobile refinement.

See [`docs/RELEASE_V2_80.md`](docs/RELEASE_V2_80.md) for the public v2.63 → v2.80 engineering summary.

---

## Validated engineering snapshot

These figures are the latest validated public engineering snapshot maintained in this evidence repository. They are intentionally separated from unmeasured release claims.

| Metric | Current public evidence |
|---|---:|
| Active product code | **285,103 active lines** across **671 files** |
| Automated test suite | **1,613 automated tests** |
| Test files | **134** |
| HTTP route surface | **327 routes** |
| WebSocket route surface | **2 routes** |
| Known Python dependency vulnerabilities | **0 detected** by `pip-audit` against `requirements.txt` at scan time |
| Foundational public Agent registry | **6 read-only tools** plus governed operational extensions |
| Compliance export data types | **9 scoped data types** |
| Compliance case states | **6** |
| Supported production meeting profile | **10 participants per room** |
| z-connect HTTP rate-limit default | **60 req/s** |
| z-connect WebSocket rate-limit default | **120 messages/s** |
| Precompiled deployment example | **3 min 40 sec** — full environment report pending |

The active-line count excludes tests, documentation, reports, build output, distribution artifacts, `node_modules`, and caches. The dependency result means that the resolved dependency set had no known vulnerabilities reported by the audit tool at the time of the scan; it is not a blanket claim that the complete application has no vulnerabilities.

The **10-participant meeting figure is a supported production profile**, not a measured concurrency ceiling. Dedicated SFU capacity evidence is tracked separately.

---

## Product evolution at a glance

ZNode started as a private self-hosted communication node and progressively evolved into a governed sovereign workspace infrastructure.

```mermaid
flowchart TB
    subgraph P1["1 · Foundation"]
        direction LR
        A["Local-first node"] --> B["Private messaging<br/>+ file exchange"] --> C["Structured workspace"]
    end

    subgraph P2["2 · Collaboration & Real-Time"]
        direction LR
        D["Group collaboration"] --> E["Voice, video<br/>+ meetings"] --> F["SFU real-time<br/>communication"]
    end

    subgraph P3["3 · Governance & Operations"]
        direction LR
        G["Compliance, policy<br/>+ audit"] --> H["Agent-ready<br/>execution"] --> I["Maintenance<br/>+ pilot operations"] --> J["Client / pilot<br/>release engineering"]
    end

    subgraph P4["4 · Platform Maturity"]
        direction LR
        K["Passkeys +<br/>step-up auth"] --> L["Native-like<br/>PWA integration"] --> M["Unified sovereign<br/>workspace v2.80"]
    end

    C --> D
    F --> G
    J --> K
```

**Communication → collaboration → real-time media → governance → controlled agents → operations → deployment engineering → platform maturity.**

For the broader milestone narrative, see [`docs/PRODUCT_EVOLUTION.md`](docs/PRODUCT_EVOLUTION.md).

---

## What ZNode is

ZNode is designed as a private workspace that an organization can operate under its own infrastructure and governance model.

Current product areas include:

- direct and group messaging;
- private group spaces;
- voice and video communication;
- scheduled and recurring meetings;
- calendar workflows;
- file storage and workspace collaboration;
- folder sharing and controlled previews;
- guest and external-user workflows where enabled;
- administrative roles and policy controls;
- audit and operational event records;
- compliance-oriented governance tooling;
- diagnostics, maintenance and operator tooling;
- controlled support-access models;
- mobile and installed-PWA integration;
- Agent Ready infrastructure with scoped execution, visible principals, action logging, context and confirmation controls.

ZNode is developed as infrastructure rather than as a thin hosted front end. The public evidence in this repository is intended to make that distinction measurable.

---

## Product surfaces

> **Development environment — representative product surfaces.** These screenshots show an active ZNode development node and do not contain customer production data.

### Command Center

![ZNode Command Center](docs/images/command-center.webp)

### Compliance Center

![ZNode Compliance Center](docs/images/compliance-center.webp)

### Workspace

![ZNode Workspace](docs/images/workspace.webp)

### Meetings

![ZNode Meetings](docs/images/meeting.webp)

See [`docs/PRODUCT_SURFACES.md`](docs/PRODUCT_SURFACES.md) for the complete product-surface set, including **Messaging** and **Audit Logs**.

---

## Security & identity

v2.80 materially strengthens the authentication and security model while preserving usability.

### Passkeys and step-up authentication

ZNode now supports WebAuthn platform passkeys with user verification. On compatible Apple devices this allows Face ID / Touch ID-backed sign-in, while compatible platform authenticators can provide equivalent passwordless authentication elsewhere.

Passkeys can also be used as a **step-up re-authentication mechanism** before sensitive actions. Challenges, credentials, counters and device metadata are persisted and authentication events are integrated into security auditing.

### Continued hardening

The broader security model includes:

- protected-route and authentication regression coverage;
- strengthened administrative access boundaries;
- workspace path and permission hardening;
- protected-media caching separated from public PWA caches;
- audit and diagnostic improvements;
- migration coverage for security-sensitive state;
- dependency auditing;
- defensive security documentation and regression testing.

Sensitive exploit paths, credentials, internal secrets and deployment-specific defensive details are not published.

See [`docs/SECURITY_AND_TESTING.md`](docs/SECURITY_AND_TESTING.md).

---

## Mobile & PWA — increasingly native behavior

ZNode's mobile strategy is not limited to making desktop pages responsive. v2.80 expands how an installed ZNode participates in the operating system.

Current integration includes:

- dedicated PWA install-state handling;
- Web App Manifest shortcuts for core workflows;
- Android Web Share Target support for text, links and supported files/media;
- application badge synchronization with unread state;
- stronger Web Push reconciliation, deduplication and navigation behavior;
- Declarative Web Push-compatible payload support for critical notifications;
- incoming-call notification actions and stale-notification cleanup;
- iOS safe-area, viewport, viewer/download and protected-media handling;
- improved pull-to-refresh and mobile navigation behavior.

The objective is a sovereign workspace that behaves increasingly like an installed application without giving up the deployment and governance advantages of the web platform.

---

## Messaging, media & uploads

v2.80 adds meaningful work to perceived performance and media reliability.

- Message timeline reconciliation is more stable and avoids unnecessary media-node recreation.
- Reaction synchronization and live multi-user feedback are more reliable.
- Compatible H.264/AAC media can avoid unnecessary transcoding through passthrough/remux paths.
- Standard H.264 processing uses a faster profile where transcoding is required.
- iPhone rotation/display metadata is handled more accurately.
- Portrait videos can render with portrait-oriented message cards instead of misleading 16:9 previews.
- Video uploads expose real processing percentage, Upload → Compress → Preview stages, progress bars, metadata and cancellation in a theme-aware processing card.
- Protected chat media can use a dedicated authenticated PWA cache with explicit policy checks and bounded cleanup.

---

## Meetings & Calendar

Meetings have evolved from a set of RTC actions into a clearer operational hub.

v2.80 includes:

- a redesigned Meetings Hub;
- desktop agenda presentation;
- quick actions for instant and scheduled meetings;
- clearer active / upcoming / past separation;
- improved meeting cards and join state;
- stronger scheduling confirmation/receipt behavior;
- weekly recurring meeting series with persistent recurrence identifiers;
- occurrence indexing and grouping by series;
- Calendar integration that understands recurring series;
- RTC reconnect/session refinements;
- quality controls and degradation alerts.

The supported production meeting profile remains **10 participants per room**; that figure is a product profile and should not be read as a measured infrastructure ceiling.

---

## Workspace & storage

Workspace is designed as a controlled organizational file environment rather than a generic storage bucket.

Current capabilities include:

- browser-style file/folder navigation;
- list and grid presentation;
- previews and thumbnails;
- direct file opening;
- desktop drag-and-drop uploads;
- improved upload fast paths;
- folder sharing;
- read-only preview flows;
- hardened move/permission behavior;
- better retention, cleanup and pruning behavior;
- corrected mobile subfolder rendering and traversal.

See [`docs/DATA_AND_STORAGE_MODEL.md`](docs/DATA_AND_STORAGE_MODEL.md).

---

## Agent Ready governance

ZNode treats automated agents as **visible, scoped and auditable actors**, not as privileged bypasses around normal application controls.

The foundational public registry exposes six read-only capabilities:

- `audit.search`;
- `calendar.list_events`;
- `meetings.list`;
- `messages.search`;
- `storage.search`;
- `users.list`.

v2.80 expands the surrounding governance model with:

- a dedicated Admin **Agent Center**;
- controlled operational Agent capabilities;
- stronger distinction between low-risk/read operations and operations requiring authorization;
- confirmation workflows for sensitive actions;
- visible agent principals and integrations;
- richer Agent action auditing;
- conversation-context envelopes;
- agent typing/status support;
- a documented local-agent bridge for controlled external/local integration.

These additions do not imply unrestricted write access. The design direction remains explicit authorization, confirmation where appropriate, and auditable execution.

---

## Administration, maintenance & operating modes

A sovereign node must be maintainable as well as independently deployable.

ZNode includes structured Admin and Operator surfaces, maintenance controls, service-health information, operational actions, backup/recovery awareness, audit/debug feedback and controlled support workflows.

The public operating model distinguishes three deployment relationships:

### Client Mode

The organization operates ZNode as its own infrastructure. Zetako does not assume permanent operational access merely because the software is deployed.

### Pilot Mode

Evaluation-oriented deployments can enable explicitly scoped telemetry, command and remote-maintenance capabilities under agreed pilot conditions.

### Integrated Support Mode

Customers can choose an operational support relationship in which support access is authorized, scoped, logged and revocable rather than implicitly permanent.

v2.80 continues to preserve **Client vs Pilot packaging boundaries**, including sanitization of Pilot/Support control-plane capabilities from Client releases.

See [`docs/OPERATING_MODES.md`](docs/OPERATING_MODES.md) and [`docs/ZNODE_OPERATING_MODEL.md`](docs/ZNODE_OPERATING_MODEL.md).

---

## Deployment scope — single-node by design

ZNode is intentionally designed as a **single-node sovereign workspace**.

The supported architecture is optimized for organizations that want one controlled deployment boundary rather than a horizontally distributed, multi-region SaaS platform.

A standard deployment is designed around:

- one customer-controlled node;
- one application runtime;
- local persistent application state;
- local filesystem-backed workspace data;
- SQLite for transactional application state;
- local or co-located communication and media services;
- a reverse-proxy / TLS boundary;
- explicit backup, recovery, maintenance and support workflows.

This architecture is deliberate. ZNode is **not** currently positioned as a horizontally sharded hyperscale SaaS service.

Within the supported single-node model, SQLite provides useful properties for sovereign infrastructure: no external database service dependency, low operational complexity, deterministic local ownership of application state, straightforward backup/recovery and a compact deployment footprint.

> **Capacity figures in this repository apply to the supported single-node architecture unless a report explicitly states otherwise.**

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) and [`docs/REFERENCE_DEPLOYMENT.md`](docs/REFERENCE_DEPLOYMENT.md).

---

## Compliance Center and governance model

Sovereignty answers **where infrastructure and data are controlled**. Governance answers **how that environment is administered, evidenced and reviewed**.

The current Compliance Center model includes **9 scoped exportable data types** covering messages, attachment metadata, file binaries, meetings, calls, calendar data, workspace permissions, audit events and login events.

Compliance cases move through **6 defined states**: draft, pending approval, approved, export ready, closed and rejected. Export generation requires the `admin:compliance` permission and second-administrator approval before scoped data is produced.

```text
Policy
  ↓
Enforcement
  ↓
Evidence
  ↓
Review
```

ZNode does not claim that installing software automatically makes an organization compliant with a regulation or certification framework. Compliance depends on deployment, configuration, procedures, organizational responsibilities, legal context and operational practice.

See [`docs/COMPLIANCE_CENTER.md`](docs/COMPLIANCE_CENTER.md).

---

## Performance & evidence policy

ZNode separates three kinds of public claims.

### MEASURED BENCHMARK

A controlled, reproducible test with named hardware, software version, workload, methodology and measurement boundary.

### PILOT OBSERVATION

An anonymized observation from a real operating environment. Useful for understanding actual behavior, but not presented as a controlled benchmark.

### ARCHITECTURAL TARGET

A design objective or expected scaling direction that has **not yet been validated as a measured result**.

Targets are never presented as validated capacity.

ZNode already exposes request-level observability such as response timing, database query counts/timing, `Server-Timing`, request identifiers and an admin-protected metrics surface. Percentile claims are published from real scenario samples rather than inferred from averages.

See [`docs/LIVE_LATENCY_BASELINE.md`](docs/LIVE_LATENCY_BASELINE.md) and [`docs/METRICS_AND_BENCHMARKS.md`](docs/METRICS_AND_BENCHMARKS.md).

---

## Evidence structure

```text
/
├── README.md
└── docs/
    ├── RELEASE_V2_80.md
    ├── PRODUCT_SURFACES.md
    ├── PRODUCT_EVOLUTION.md
    ├── ARCHITECTURE.md
    ├── REFERENCE_DEPLOYMENT.md
    ├── DATA_AND_STORAGE_MODEL.md
    ├── ZNODE_OPERATING_MODEL.md
    ├── DEPLOYMENT.md
    ├── OPERATING_MODES.md
    ├── COMPLIANCE_CENTER.md
    ├── SECURITY_AND_TESTING.md
    ├── LIVE_LATENCY_BASELINE.md
    └── METRICS_AND_BENCHMARKS.md
```

Future public evidence is expected to continue covering deployment measurements, API/message latency, SFU behavior, storage throughput, pilot telemetry snapshots, reliability observations, security-validation summaries, test-suite evolution and version-to-version engineering changes.

---

## Public vs. private

### Public in this repository

- non-sensitive product architecture;
- deployment model and operating modes;
- benchmark methodology;
- validated performance/capacity reports;
- anonymized pilot metrics where publication is appropriate;
- security-validation summaries;
- test-suite statistics;
- compliance/governance model;
- technical diagrams and evidence;
- product surfaces and development screenshots;
- product evolution and engineering milestones.

### Private / controlled distribution

- proprietary ZNode source code;
- production credentials and secrets;
- customer data;
- customer-specific deployment details;
- sensitive security implementation details;
- internal operational tooling that would weaken security if disclosed;
- unpublished security findings;
- protected commercial and customer information.

---

## Publication principle

> **Measured claims should be inspectable. Unmeasured claims should be labeled as targets. Security evidence should increase trust without reducing security.**

The objective is not to publish every internal implementation detail. It is to provide enough technical evidence to understand what ZNode can do, how it has evolved and how public claims are established.

---

## About Zetako

**Zetako S.à r.l.** is a Luxembourg deep-tech company developing sovereign software infrastructure and proprietary data-compression technologies.

**Website:** [zetako.ai](https://zetako.ai/)  
**Contact:** contact@zetako.ai  
**Location:** Luxembourg

---

<sub>Performance and capacity figures in this repository represent specific environments, product versions, workloads and measurement scopes. They must be interpreted together with their associated methodology. Public documentation does not grant rights to reproduce, reverse engineer or redistribute ZNode's proprietary implementation.</sub>
