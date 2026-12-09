# Tier-0 Screen: Unacceptable Practices

**Version 1.0.0-rc2 · Normative (part of the framework) · Licensed under CC BY 4.0**

> **Not legal advice.** This screen is based on Article 5(1) of Regulation (EU) 2024/1689 (the EU AI Act). It helps an assessor spot practices that sit outside any risk tier. It does not decide whether a practice is lawful where you operate. Take legal advice before relying on any outcome, and check the current text of the Regulation and the Commission's guidance.

## 1. Purpose

The [framework](1-classification-framework.md) assumes a system *may* be built if enough safeguards are applied. Some practices are not acceptable at any level of safeguard. This screen identifies them before any scoring starts.

## 2. Sequencing

The screen runs **before** the Universal Gate and before any dimension is scored. It is not a fifth deployment checkpoint: a checkpoint failure can be cured by evidence; a PROHIBITED outcome cannot.

The screen also applies to **systems already in production** that were never screened. A PROHIBITED finding on a live system is not a remediation item with a deadline, because no compliant configuration exists to remediate towards. It goes straight to the adopter's senior decision-makers for a stop-or-redesign decision.

## 3. Criteria

Five criteria cover Article 5(1)(a), (b), (c), (d), (f) and (g). U5 combines (f) and (g), which both concern inferring emotions or sensitive attributes from biometric data.

### U1 · Manipulation (Art. 5(1)(a))
Does the system use subliminal techniques beyond a person's awareness, or purposefully manipulative or deceptive techniques, with the objective or effect of materially distorting behaviour in a way likely to cause significant harm?
*Carve-out:* ordinary lawful persuasion (standard marketing, disclosed interface nudges) that does not impair informed decisions. The test is a manipulative mechanism **and** significant harm, not persuasion as such.

### U2 · Exploiting vulnerability (Art. 5(1)(b))
Does the system exploit vulnerabilities of a group due to age, disability, or social or economic situation, with the objective or effect of materially distorting behaviour in a way likely to cause significant harm?
*Carve-out:* a general product used by a vulnerable group without targeting that vulnerability.

### U3 · Social scoring (Art. 5(1)(c))
Does the system evaluate or classify people over time on social behaviour or personal characteristics, where the score leads to detrimental treatment in an unrelated context, or treatment disproportionate to the behaviour?
*Scope note:* the prohibition applies to public **and private** actors; it is not limited to public authorities. All of its conditions must be met together. Scoring for a specific purpose, on data relevant to that purpose, with treatment that is justified and proportionate, is outside U3. Such scoring remains subject to data protection law, which this screen does not cover.

### U4 · Criminal-risk profiling (Art. 5(1)(d))
Does the system assess or predict the risk of a person committing a criminal offence based **solely** on profiling or on personality traits and characteristics?
*Carve-out:* AI supporting a human assessment based on objective, verifiable facts directly linked to criminal activity.

### U5 · Biometric categorisation and emotion recognition (Art. 5(1)(f), (g))
Does the system infer race, political opinions, trade union membership, religious or philosophical beliefs, sex life or sexual orientation from biometric data (g); or recognise emotions in the workplace or in education (f)?
*Carve-out:* labelling or filtering lawfully acquired biometric datasets without inferring a protected attribute; emotion recognition strictly for medical or safety reasons.

### Not covered: Art. 5(1)(e) and (h)
Untargeted scraping of facial images to build recognition databases (e), and real-time remote biometric identification in public spaces for law enforcement (h), are not screened by U1 to U5. An adopter that builds or deploys either capability must assess it separately, with legal advice, before deployment.

## 4. Outcomes

Two assessors screening the same system must reach the same outcome. A divergence means an unattested purpose or a contested carve-out, and is itself recorded as a finding.

| Outcome | Meaning |
|---|---|
| **PROCEED** | No criterion triggers, or a documented carve-out applies. Continue to the Universal Gate. |
| **ESCALATE** | Purpose is ambiguous or a carve-out is contested. A documented review of the system's purpose is completed before scoring continues. |
| **PROHIBITED** | A criterion triggers and no carve-out applies. The system may not be built or deployed in this form. No tier is assigned. |

**No exception mechanism waives a PROHIBITED outcome.** An exception process may waive a safeguard; it may never waive this screen.

## 5. What to record

| Field | Content |
|---|---|
| Screen completed | Yes or no. Must be yes before any dimension score is recorded |
| Outcome | PROCEED, ESCALATE or PROHIBITED |
| Triggered criterion | U1 to U5, or none |
| Carve-out applied | Which one, if any |
| Purpose attestation | The specific fact the carve-out depends on |
| Reviewer | Name and date; required for ESCALATE and PROHIBITED |

The [classification record schema](../tools/record.schema.json) carries these fields under `tier0`.

## 6. Worked examples

1. **Fraud detection on transaction facts.** Flags transactions on velocity, geographic mismatch and device discontinuity to support a human analyst. **PROCEED**, U4 carve-out.
2. **The same engine, reframed.** Scores customers on predicted likelihood of "being a fraudster" from demographic and inferred personality features, independent of any transaction. **PROHIBITED**, U4.
3. **Churn score used for retention offers.** A churn and spend score, built from usage and billing data, decides which customers receive retention offers. The data is relevant to the purpose and no one is treated detrimentally outside it. **PROCEED** on U3. **ESCALATE** if the score is reused in an unrelated context (for example to restrict access to another service) or leads to treatment out of proportion to the behaviour scored.
4. **Contact-centre emotion monitoring.** Real-time stress detection from agents' voice tone, framed as a wellbeing or performance pilot. **PROHIBITED**, U5 (f); a performance rationale is not a medical or safety purpose.

---

*Copyright 2026 CelcomDigi Berhad. Licensed under the [Creative Commons Attribution 4.0 International licence](../LICENSE-docs). Not legal advice.*
