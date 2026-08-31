# ZNode Operating Modes

ZNode can be deployed under different operational relationships between the customer and Zetako. The purpose of this document is to make those relationships explicit without assuming that every deployment uses the same support or access model.

The guiding principle is:

> **Supportability and automation should not require surrendering sovereignty.**

ZNode v2.84 adds another important dimension to this model: routine operation can increasingly be delegated to a governed Agent while the organization keeps control of the infrastructure, permissions and sensitive decisions.

---

## Client Mode

Client Mode is intended for organizations that want ZNode to operate as customer-controlled infrastructure.

In this model:

- the customer controls the deployment environment;
- Zetako does not assume permanent operational access simply because ZNode is installed;
- administrative authority remains with the customer according to the deployment and contractual model;
- support access, if enabled, should be explicit, scoped and revocable;
- customer data and operational responsibilities remain governed by the customer's own policies and deployment choices.

### Agent-assisted Client operation

A Client deployment can also use Agent Ready capability without handing permanent control to Zetako.

This creates an important operating option for organizations that do not have a dedicated infrastructure administrator:

```text
Customer owns the node
        +
Customer configures Agent authority
        +
Agent handles approved routine work
        +
Human administrators retain sensitive decisions
```

The customer can choose a conservative **Read only** or **Supervised** Agent model, allow selected routine actions, or disable Agent execution entirely.

Per-tool **Deny / Ask / Allow** policy remains under the customer's control.

---

## Pilot Mode

Pilot Mode is intended for evaluation, validation, product feedback, technical measurement and operational learning.

Depending on the pilot agreement, Zetako may perform activities such as:

- deployment and update support;
- diagnostics;
- operational monitoring;
- performance measurement;
- issue investigation;
- agreed pilot telemetry collection;
- product validation and regression investigation.

Pilot access is not presented as equivalent to a production Client deployment. Exact responsibilities and allowed access depend on the pilot agreement and configuration.

Pilot metrics published by Zetako are intended to be anonymized and separated from controlled benchmark results.

Agent Ready may also be enabled in a Pilot to evaluate delegated workflows, but Pilot support capability and Agent authority remain separate concepts.

---

## Integrated Support Mode

Integrated Support Mode is intended for customers that explicitly choose a deeper operational support relationship with Zetako.

The model is that support access should be:

- authorized;
- scoped;
- attributable;
- auditable;
- revocable;
- separated from ordinary end-user activity.

Agent Ready can complement Integrated Support by handling routine work locally under customer-defined policy while human Zetako support is reserved for agreed operational or engineering assistance.

This reduces the need for permanent broad support access.

---

## Agent operating profiles

Agent Ready is not a fourth deployment mode. It is a governed automation layer that can exist inside the customer's chosen operating relationship.

Convenience profiles include:

### Deny all

Agent execution is unavailable.

### Read only

The Agent can assist with approved information retrieval but cannot mutate organizational state.

### Supervised

The Agent can access broader capabilities, while mutations and higher-impact operations can be configured to require human approval.

### Full access

A broad capability profile intended for organizations that want deeper automation.

"Full access" is not equivalent to database root access. Normal ZNode roles, ACLs, legal holds, separation-of-duties rules, runtime controls and individually configured policy continue to apply.

Profiles are setup shortcuts. Individual tools remain configurable through **Deny / Ask / Allow**.

See [`AGENT_READY.md`](AGENT_READY.md).

---

## Why this distinction matters

ZNode separates three questions that are often mixed together:

1. **Who owns the infrastructure?**
2. **Who is allowed to support it?**
3. **What routine work may be delegated to an Agent?**

An organization can therefore choose, for example:

- customer-owned infrastructure;
- no permanent Zetako access;
- a supervised local Agent for routine administration;
- human approval for destructive or sensitive changes.

That is materially different from outsourcing the entire workspace and its administration to a SaaS provider.

---

## Access questions every deployment should answer

A deployment model should make the following points explicit:

1. Who controls the host infrastructure?
2. Who controls ZNode administrative roles?
3. Is Zetako operational access enabled at all?
4. If enabled, who authorizes it?
5. Is access permanent, time-limited or session-specific?
6. What systems and data are in scope?
7. Are support actions recorded in audit logs?
8. How can support access be revoked?
9. What telemetry leaves the customer environment, if any?
10. Is Agent Ready enabled?
11. Which Agent tools are Denied, supervised through Ask, or Allowed?
12. Who can approve sensitive Agent actions?
13. Who can pause, cancel or disable Agent operation?
14. What obligations are contractual rather than technical?

---

## Public documentation principle

This repository documents supported access and automation models accurately rather than implying that all deployments are identical.

Where a mechanism has not been publicly verified, it is described as a design or operating principle rather than as a validated production guarantee.

For current Agent capability and controls, see [`AGENT_READY.md`](AGENT_READY.md) and [`RELEASE_V2_84.md`](RELEASE_V2_84.md).
