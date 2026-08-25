# ZNode v2.80 — Public Release Evolution

**Canonical build:** `20260822-znode-v280`  
**Evolution window:** v2.63 → v2.80  
**Release character:** consolidation, platform integration and operational maturity

ZNode v2.80 is best understood as a **platform-maturity milestone** rather than a single-feature release.

Between v2.63 and v2.80, previously separate capabilities — messaging, meetings, workspace, administration, PWA integration, media processing, security and Agent Ready execution — were brought into a more coherent sovereign workspace across desktop, mobile and installed PWA environments.

> The v2.64 marker immediately followed v2.63 and was effectively a version bump. The functional delta is therefore represented as **v2.63 → v2.80**. The current refactor state is **237 commits beyond the v2.64 marker**, and **45 commits separate the v2.79 marker from the current v2.80 state**.

---

## What changed materially

### 1. Identity and security moved closer to platform-native authentication

v2.80 introduces a complete WebAuthn/passkey path with platform-authenticator user verification.

Publicly relevant advances include:

- platform passkey registration;
- discoverable passkey authentication;
- Face ID / Touch ID-backed authentication on compatible Apple devices;
- step-up passkey re-authentication before sensitive operations;
- persisted credential/challenge/counter/device metadata;
- passkey security events integrated into audit flows;
- continued route, permission and administrative hardening;
- protected media kept outside ordinary public PWA caches.

The important change is architectural: stronger authentication is now integrated into normal product workflows instead of existing as a separate security layer.

---

### 2. The PWA behaves more like an installed application

The mobile work in v2.80 goes beyond responsive CSS.

ZNode now includes a broader operating-system integration layer:

- dedicated PWA installation-state handling;
- application shortcuts for core workflows;
- Android Web Share Target support;
- sharing of text, links and supported media/documents into ZNode from the system share sheet;
- application badge synchronization with unread state;
- stronger Push subscription reconciliation;
- improved notification deduplication and destination handling;
- incoming-call notification actions and stale-notification cleanup;
- Declarative Web Push-compatible critical-notification payload support;
- stronger iOS safe-area, viewport, viewer/download and protected-media behavior;
- improved pull-to-refresh and mobile navigation.

The direction is clear: ZNode remains web-deployable while increasingly participating in the host operating system like an installed workspace application.

---

### 3. Meetings and Calendar became an operational hub

Meetings received another major UX and data-model pass.

v2.80 adds or strengthens:

- redesigned Meetings Hub;
- desktop agenda presentation;
- quick actions for instant and scheduled meetings;
- clearer active / upcoming / past grouping;
- more compact meeting cards;
- improved join/live state;
- stronger scheduling receipts and confirmation behavior;
- weekly recurring meeting series;
- persistent recurrence series identifiers;
- explicit occurrence indexes/counts;
- grouping of upcoming events by recurring series;
- Calendar recurrence metadata and recurring-series creation;
- improved RTC reconnect/session behavior;
- meeting quality controls and quality-degradation alerts.

Recurring events are now treated as a series rather than as unrelated calendar entries, which materially improves everyday meeting management.

---

### 4. Messaging and media became more stable and more transparent

A substantial part of the release is about reducing friction during normal communication.

Key improvements include:

- more stable message timeline reconciliation;
- reduced unnecessary timeline movement and DOM recreation;
- better preservation of video/image nodes during live message updates;
- stronger reaction synchronization and ordering;
- improved small-screen message controls;
- voice-recorder and attachment UX fixes;
- better notification integration for media errors.

Video handling also received dedicated work:

- iPhone rotation / Display Matrix metadata recognition;
- preservation of already-correct playback orientation;
- real displayed aspect-ratio detection in inline Safari playback;
- portrait-oriented message cards for portrait video;
- existing-video card correction from browser video dimensions;
- faster standard H.264 processing paths;
- passthrough/remux preserved where transcoding is unnecessary;
- browser-compatible normalization retained where HEVC/iPhone input requires it.

The upload experience now exposes real progress, stages, metadata and cancellation through a richer theme-aware processing card instead of a generic spinner.

---

### 5. Workspace continued evolving from storage into collaboration

Workspace remains one of the largest ZNode product surfaces.

The v2.63 → v2.80 evolution includes:

- redesigned desktop file-browser UX;
- improved list/grid presentation;
- thumbnails and stronger previews;
- direct file opening;
- desktop drag-and-drop upload;
- improved upload fast paths;
- folder sharing;
- internal/public controlled folder-sharing flows;
- read-only previews;
- hardened move/permission behavior;
- stronger retention, cleanup and pruning behavior;
- corrected mobile subfolder rendering and traversal;
- regression coverage for mobile folder navigation.

The product direction is a governed organizational workspace, not only a file repository.

---

### 6. Agent Ready became a governed operational capability

The Agent architecture evolved significantly during this release window.

The foundational public registry remains based on six read-only tools:

- `audit.search`;
- `calendar.list_events`;
- `meetings.list`;
- `messages.search`;
- `storage.search`;
- `users.list`.

v2.80 expands the governance around that foundation through:

- a dedicated Admin Agent Center;
- expanded controlled Agent capabilities;
- clearer separation between low-risk/read operations and operations requiring authorization;
- stronger confirmation workflows;
- visible Agent principals and integrations;
- expanded Agent action auditing;
- context-envelope support;
- Agent typing/status support;
- a local Agent bridge for controlled external/local integration;
- documented connector and conversation-context behavior.

The central principle remains unchanged:

> **An Agent should be a visible, scoped and auditable actor inside ZNode — never an invisible bypass around normal application controls.**

---

### 7. Administration and maintenance became more operationally structured

The Admin interface was substantially reorganized during the release window.

Publicly relevant changes include:

- a dedicated Agent administration surface;
- improved maintenance hierarchy;
- reorganized operations pages;
- cleaner server/security/policy surfaces;
- simplified responsive Admin styling;
- stronger managed-service controls;
- improved prune/recovery/operational feedback;
- clearer Operator vs Admin separation;
- improved pilot support access;
- stronger pilot telemetry/control-plane handling;
- continued separation between Client and Pilot packaging.

Client releases continue to exclude Pilot/Support control-plane capabilities, while Pilot builds retain explicitly scoped enrollment, telemetry, command and remote-maintenance functions.

---

### 8. Product polish and quality continued across the stack

The release includes a large amount of work that is difficult to represent as one headline feature but materially affects product maturity:

- reworked user profile and avatar flow;
- drag/drop and file-based avatar upload;
- upload/processing progress feedback;
- optimized avatar processing;
- consolidated theme registry;
- cleanup of legacy theme CSS;
- theme-aware semantic tokens for newer components;
- accessibility audit and regression coverage;
- improved Operator surface organization;
- Network Feed navigation/performance cleanup;
- lightweight initial Feed summary in Messages;
- broader documentation for security, storage, recovery, deployment, support and operating models.

Testing expanded around Passkeys, Push, badging, PWA install/share target, iPhone video metadata, portrait video sizing, media profiles, recurring meetings, Agent Center/context, Workspace mobile traversal, timeline stability, Feed performance, accessibility and broader authentication/RTC/admin regressions.

---

## Latest validated public engineering snapshot

The following figures are maintained separately from the release narrative and represent the latest validated public engineering snapshot in this evidence repository:

| Metric | Current public evidence |
|---|---:|
| Active product code | **285,103 active lines** across **671 files** |
| Automated test suite | **1,613 tests** |
| Test files | **134** |
| HTTP routes | **327** |
| WebSocket routes | **2** |
| Known Python dependency vulnerabilities | **0 detected** by `pip-audit` against `requirements.txt` at scan time |
| Supported production meeting profile | **10 participants per room** |
| Precompiled deployment example | **3 min 40 sec** — full environment report pending |

These figures should not be interpreted as automatically changing with every version marker. Zetako separates validated measurements from unmeasured release claims so that public evidence remains inspectable.

---

## Why v2.80 matters

The most important change in v2.80 is not any individual feature.

It is the convergence of previously separate capabilities into one governed environment:

```text
secure communication
        +
workspace collaboration
        +
meetings and calendar
        +
platform-native authentication
        +
mobile / PWA integration
        +
administration and governance
        +
controlled Agent execution
        ↓
unified sovereign workspace infrastructure
```

ZNode is therefore moving from **feature maturity toward platform maturity**.

In practical terms, v2.80 is the point where the product increasingly behaves as a complete self-governed organizational environment rather than a collection of secure communication features.

---

## Public evidence note

This page intentionally summarizes product and engineering evolution at a non-sensitive level.

It does not publish proprietary production source code, customer data, credentials, exploit-enabling security details or internal operational implementation that would reduce the security of deployed nodes.

For broader context, see:

- [`PRODUCT_EVOLUTION.md`](PRODUCT_EVOLUTION.md)
- [`ARCHITECTURE.md`](ARCHITECTURE.md)
- [`SECURITY_AND_TESTING.md`](SECURITY_AND_TESTING.md)
- [`DATA_AND_STORAGE_MODEL.md`](DATA_AND_STORAGE_MODEL.md)
- [`ZNODE_OPERATING_MODEL.md`](ZNODE_OPERATING_MODEL.md)
- [`METRICS_AND_BENCHMARKS.md`](METRICS_AND_BENCHMARKS.md)

---

**Zetako S.à r.l. · Luxembourg · [zetako.ai](https://zetako.ai/) · contact@zetako.ai**
