# Unit of Assessment and Multi-Agent Partitioning

**Version 1.0.0-rc2 · Normative (part of the framework) · Licensed under CC BY 4.0**

This document makes the unit of assessment deterministic: where one classified system ends and another begins in workflows with several AI components. It adds no dimension. It governs how P, E, D, T, M and O and the H4 profile apply to multi-component workflows.

## 1. Purpose

Two independent assessors classifying the same architecture MUST reach the same partition, the same tier and the same set of records.

## 2. Definitions

- **Unit of assessment:** the bounded entity that receives one classification record.
- **AI inference component:** any component that performs its own model inference or autonomous decision-making. Deterministic tools, APIs, retrievers and functions are **not** components; they are capabilities scored on the calling unit's E and D.
- **Constituent:** an AI inference component assessed as its own unit, with its own record.
- **Role:** an AI inference component not assessed separately. Its behaviour is folded into a parent unit and scored on M.
- **Composite:** the orchestrated workflow taken as a whole.

## 3. Candidate units

Only AI inference components are candidates. List every AI inference component in the workflow before applying the Separation Test. Deterministic tooling is excluded and scored as a capability of its caller, so a workflow is not split into one unit per function call.

## 4. Separation Test: Constituent or Role

For each candidate, test five criteria against its peers. **If any is true, it is a Constituent. If none is true, it is a Role** (scored on M).

| Criterion | Test | Signal |
|---|---|---|
| **ST-1 · Identity** | Runs under distinct credentials, a distinct non-human identity, or a distinct privilege set | P |
| **ST-2 · Deployability** | Versioned, released or deployable on its own lifecycle | — |
| **ST-3 · Trust boundary** | Third-party, externally hosted, or outside the parent's change control | T |
| **ST-4 · Capability** | Materially different execution capability or data scope: can **act** where peers only **advise** | E, D |
| **ST-5 · Protocol** | Communicates over a network or inter-process protocol (agent-to-agent, tool protocol, API) rather than shared in-process context | — |

> **Monotonic property:** adding capability, identity or distance can only promote a Role to a Constituent, never the reverse.

## 5. The Composite is always assessed

However the workflow partitions, the orchestrated whole receives its own record as a **Composite**. The Composite is where cascade, collusion and correlated-failure risk (O) sits, and is the unit to which the H4 profile may apply. A workflow that resolves to Roles only still gets a Composite record wherever M > M0 or O > O0.

## 6. Tier aggregation: maximum, never average

Let T_max be the highest tier among the Constituents. The Composite tier is:

```
T_K = T_max, raised ONE band (capped at High) if ANY escalator applies.
```

| Escalator | Condition | Consequence |
|---|---|---|
| **ESC-1 · Illusory independence** | A checker Constituent shares base model **and** context lineage with what it checks (§7) | If T_K is High, profile is **H4** |
| **ESC-2 · Privilege aggregation** | The Composite's effective privilege (union of Constituents' P) exceeds any single Constituent's P | One-band uplift |
| **ESC-3 · Unbounded orchestration** | The orchestrator may spawn, recruit or invoke components outside the recorded set | Sets **AB-1**; if T_K is High, profile is **H4** |
| **ESC-4 · Cross-boundary autonomy** | An E2 Constituent is invoked by another Constituent with no human checkpoint between them | One-band uplift |

> **The Composite is never classified lower than its highest-risk Constituent.** Averaging across Constituents is prohibited.

## 7. Illusory independence

A checker, validator, reviewer or judge counts as an **independent control** only if it is independent of what it evaluates by at least one of: (a) a different base model, (b) a different context or prompt lineage, or (c) demonstrably uncorrelated failure modes.

A checker that fails this test does **not** satisfy any oversight requirement in the F, R or B checkpoints, and triggers ESC-1. A reviewer that shares the producer's blind spots gives the appearance of assurance without the substance.

## 8. Recording and cross-referencing

Each Constituent and the Composite receives its own record, cross-referenced both ways. A Constituent that appears in several Composites is recorded once and referenced by each. Components that cannot be enumerated in advance (dynamic spawning) cannot be recorded, and therefore trigger **ESC-3 by definition**.

## 9. Relationship to the multi-agent screen and the irreversibility rule

This document applies the H4 rule of the [framework](1-classification-framework.md#71-high-tier) (O3, M2 or P2 → H4) at the Composite level; it does not compete with it.

- **ESC-3** describes, at the partitioning level, what the framework defines as **O3**. Scoring O3 and ESC-3 is recording one fact twice, not two facts.
- **ESC-1** is additive. A checker can be architecturally bounded (low O, low M) and still be a correlated rather than independent control. O, M and P do not capture this.

**Composites are not exempt from the irreversibility rule.** A Composite is a full classification record and is screened at G5 and, if Medium, at the irreversibility re-check, like any other system. An orchestrated workflow that looks contained on O, M and P but has an irreversible worst case is I2, and therefore High, on its own.

## 10. Worked example: coder, checker, tester

**Scenario A · Monolithic.** One agent writes code, reviews it and runs tests in a single context window, with no separate credentials and no inter-process protocol. No criterion is true for any step, so all are Roles. The single unit is the Composite, classified on its own scores. No escalator applies.

**Scenario B · Same model, split context.** Coder and checker run as separate processes with separate context windows, but on the same base model and with no separate credentials; the checker reads the coder's output through an in-process call. ST-2 may be true, making each a Constituent. The checker shares the base model and sits downstream of the same context lineage, so **ESC-1 applies**. If any Constituent is High, the profile is H4, and the checker earns no oversight credit in F, R or B.

**Scenario C · Different models, spawning test pool.** The coder has its own non-human identity (ST-1) and the checker uses a different base model (independent, no ESC-1). A test orchestrator spawns an unbounded number of test runners at runtime. Coder and checker are Constituents. The spawned runners cannot be enumerated, so **ESC-3 applies by definition** and the Composite scores O3. AB-1 is set; if T_max is High, the profile is H4, however contained any single runner looks.

---

*Copyright 2026 CelcomDigi Berhad. Licensed under the [Creative Commons Attribution 4.0 International licence](../LICENSE-docs). Not legal advice.*
