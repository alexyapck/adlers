CELCOMDIGI · AI GOVERNANCE · CLASSIFICATION FRAMEWORK · v2.4A

*CDLERs* — CelcomDigi  
AI Governance & Risk Classification Framework

CelcomDigi's principles-driven, dimension-scored AI risk classification framework — 13 dimensions, 4 deployment gates, 8 risk profiles, full agentic coverage. v2.0 extended the original 8-dimension framework to 12 scored dimensions; v2.2 adds the A (Goal & Objective Autonomy) dimension, bringing the framework to 13 scored dimensions + 4 deployment gates.

CelcomDigi · Internal Release

13 Scored Dimensions

4 Deployment Gates

8 Risk Profiles

NIST AI RMF

ISO/IEC 42001

EU AI Act

GSMA Responsible AI

Framework

CDLERs v2.4A — CelcomDigi AI Governance & Risk Classification

System

Telco AI Governance Platform · Internal Classification Engine

LLM Model

REQUIRED Declare model used (e.g. *gpt-4o-2024-11-20*, *claude-3-7-sonnet*, *gemini-2.0-flash*) · version-pin mandatory for H-tier

Edition

2025–2026 · Next review: Q1 2027

Status

DRAFT **v2.4A (18 Nov 2026):** parks three changes on top of v2.4 — the Agentic Scenario Ladder renamed the Agentic Pattern Ladder (IDs AP-0 to AP-7, neutral names), POL-003 v2.4A code renames, and Control Catalogue v2.4A (new control E1-MCP). Recorded in CDLERS-EDL v2.4A. · Supersedes v2.3c on adoption · v2.4 adopts the AIGC plain-language Universal Gate wording (G4–G7) per CDLERS-PFR-001 and redefines the T0/T1/T2 boundary. Two downward changes (EDL-2.4-03, EDL-2.4-08) await AI Tech Task Force adjudication before v2.4 becomes ACTIVE.

LLM MODEL REGISTRY

**New in v2.0:** All AI systems must declare the specific LLM model name and version in the AI System Registry alongside the CDLERs score. For High-tier systems (H1–H4), model version pinning is mandatory — generic model family declarations (e.g. "GPT-4" without version) are not accepted. **Required registry fields:** Model provider · Model name · Model version/snapshot · Context window (tokens) · Fine-tuned? (Y/N) · Tool-use enabled? (Y/N → triggers AB assessment) · Training data cutoff date. Examples of acceptable declarations: `gpt-4o-2024-11-20`   `claude-3-7-sonnet-20250219`   `gemini-2.0-flash-001`

COMPANION DOCUMENTS This is the design-blueprint document — dimensions, gates, profiles, and scoring logic only. [📋 Validation Checklist (38 sign-off questions) ↗](CDLERs_v2.2a_Validation_Checklist.html) [🗺 Framework Mapping — NIST / ISO / EU AI Act / GSMA / Gartner ↗](CDLERs_v2.2a_Framework_Mapping.html) [⚡ 13-Question Triage Screen (rapid classifier) ↗](CDLERs_v2.2a_Triage_Screen.html) [🛡 Control Catalogue v2.4A — trust / secure / post-impl ↗](CDLERs_v2.4A_Control_Catalogue.html)

Section 01

Five Governing Principles

All AI governance decisions in this framework flow from five foundational principles. Each principle maps to specific dimensions and informs how risk controls are designed and enforced.

Principle 1

Safety & Reliability

AI must be robust, secure, and dependable. Prevents disruptions to critical services and misleading outputs. Systems must be continuously tested for failure modes and adversarial vulnerabilities.

CER ★GOTI v2.3c

1

Principle 2

Privacy & Protection

Strictly protect customer data. Use AI in ways that respect personal privacy and keep information confidential. Data minimisation and least-privilege access are non-negotiable.

DCP

2

Principle 3

Transparency & Explainability

No black boxes. Any AI decision must be explainable in plain terms to the person affected. Intent-based logging captures why the AI acted, enabling full audit reconstruction.

LCR ★

3

Principle 4

Human Accountability

Humans remain in the loop. AI is a tool — people are ultimately responsible and retain the power to override. Kill-switches are mandatory for all agentic systems above E1.

LECMI v2.3cA v2.3c

4

Principle 5

Fairness & Inclusion

AI treats all customers equally. No discrimination on background, location, or personal traits. All bias-sensitive systems must be tested and verified before deployment.

F ★CL

5

Section 02

Risk Dimensions & Deployment Gates

13 scored dimensions determine the risk composite and profile classification. 4 deployment gates are binary controls — failure without documented evidence blocks deployment regardless of tier. **S (System Scope)** and **AB (Agentic Behaviour)** are metadata flags for the AI System Registry — they do not affect risk scoring but are governance-consequential and mandatory to declare. AB addresses Gartner's emergent agency gap — agentic behaviour arising at runtime in systems not formally deployed as agents.

**CDLERs — mnemonic:**   **C** Customer Reach  ·  **D** Data Sensitivity  ·  **L** Level of Decision Impact  ·  **E** Execution Capability  ·  **R** Reliability & Output Quality  ·  **S** System Scope (metadata)  ·  The name is a memory aid for six of the letters; the full scored set is C·D·L·E·I·T·F·R + agentic P·G·M·O·A · gates F·R·X·B · metadata S·AB.

**CDLERs Scoring Rule:** The highest of four Primary Dimensions (C · D · L · E) determines the **Tier** (High / Medium / Low). Any single C2, L2, D2, or E2 → High tier. Supporting dimensions (I · T · F · R) refine the **Profile** within the tier. Agentic dimensions (P · G · M · O) activate only when E ≥ E1. Gates (F · R · X · B) can block deployment independently of tier. **Metadata flags S and AB** are declared for all systems.

**★ Clarified v2.3c — D2-in-Medium exception:** M1 and M3 carry D2 in their canonical signatures while remaining Medium tier — a deliberate, scored exception to the "any D2 → High" rule above, not an oversight. Both profiles' D2 exposure is narrowly scoped (functional-support data access and supervised-assistant data access respectively) and offset by their E-ceiling and lack of independent decision authority; the tier-determining rule is a floor for the general case, and M1/M3 are the two named exceptions to it.

**★ Corrected v2.3c — AB-1 scope:** AB-1 session-level monitoring is auto-assigned at **E ≥ E1** (per E1-AB in the Control Catalogue), not at E0. The prior claim of "even for E0/E1 systems" overstated coverage — a tool-capable frontier LLM scored at E0 currently has no monitoring requirement despite emergent agentic risk, which remains an open, tracked gap (not yet resolved; a proposed AB1-SESSION control to close it is logged as a backlog item, not yet adopted).

Primary Dimensions — Universal  (all AI systems)

C

Customer Reach

Does this AI reach paying customers or members of the public?

C0Internal staff only — no external visibility

C1Regulated partners, B2B clients, or monitored public spaces

C2⚡ End customers, subscribers, or general public → HIGH trigger

L

Decision Impact

How is the AI output used in decision-making?

L0Informational only — human decides completely independently

L1Supports human decision — human reviews before acting

L2⚡ AI directly triggers or executes a decision without human review → HIGH trigger

D

Data Sensitivity

What data does this AI access, process, or store?

D0Publicly available data only — no personal or business-sensitive information

D1Internal company data — confidential but not personal or regulated

D2⚡ Customer PII / CDR / financial / health / location data → HIGH trigger

GATEWAY

E

Execution Capability

What actions can this AI system take on its own? (Agentic trigger)

E0Read-only / inform only — gives information; takes no actions in any system (no agentic dims)

E1⚠ Limited actions — takes limited actions only after human approval → activates P · G

E2⚡ Acts without per-action approval — e.g. calls APIs, creates/updates/deletes data in other systems, sends messages, or runs code → HIGH + activates P · G · M · O

**v2.4:** A system that only *proposes* actions for a person to carry out takes no action itself and now reads as E0 (v2.3c placed suggest-only systems at E1). Downward change — EDL-2.4-03, pending Task Force adjudication. E1-BOUND (enumerated allow-list) still attaches to every E1 system.

Supporting Dimensions — Universal

I

Irreversibility

Can the harm caused by this AI be undone?

I0Fully reversible — errors corrected immediately, no lasting harm

I1Reversible with effort — financial / compliance / reputational damage remediable

I2Irreversible — life safety, critical infrastructure, or permanent data loss

NEW

T

Third-Party & Supply Chain Risk

How controlled is the AI's surrounding ecosystem — components, plugins, data handling, and vendor checks?

T0**Controlled supply chain (bare model):** Fixed model version (frontier API or internal) with no additional components — zero plugins, tools, or RAG sources — + written training opt-out + verified data residency + vendor reviews done (e.g. IDD, DPIA, CDDA, cybersecurity review).

T1**Managed extended supply chain:** Frontier API or vetted open-source model *plus* pre-approved, security-reviewed components (i.e. plugins, RAG sources, or fine-tuning vendors) + written training opt-out + fixed model version + applicable vendor reviews done.

T2⚠ **Uncontrolled or unverified:** Any one of — community plugins or MCP servers without security review (e.g. LangChain Hub); open-source weights without provenance check; vendor not reviewed; vendor keeps prompt data for training; model version not fixed.

**Note:** The model source (frontier / open-source / internal) is *not* the primary risk signal. A well-governed Azure OpenAI deployment — fixed version, written training opt-out, verified residency, reviews done, and no plugins, tools, or RAG sources → T0. The same deployment with an approved RAG index → T1. An unreviewed community fine-tune via Ollama with no security hardening → T2. Ollama with verified weights, access controls, and a patching process → T1.

**v2.4:** T0 is now the bare-model case (EDL-2.4-07, upward). The DPA is no longer a named T0/T1 condition or a T2 trigger; CelcomDigi review gates (IDD, DPIA, CDDA, cybersecurity review) are named instead (EDL-2.4-08, downward for T2, pending Task Force adjudication). Terms: see the G6 glossary in §04.

GATE + SCORE

F

Fairness & Bias

Has the AI been tested for discriminatory outcomes?

F0No bias-sensitive attributes in scope — or tested, verified equitable

F1Bias-sensitive domain — tested, mitigated, monitoring in place

F2🚫 Bias-sensitive, untested or known issues → DEPLOYMENT BLOCKED

GATE + SCORE

R

Reliability & Output Quality

Has the AI's accuracy and explainability been validated?

R0Low-stakes outputs — standard testing sufficient, no accuracy SLA required

R1Decision-influencing — accuracy benchmarked, periodic re-validation in place

R2🚫 High-stakes automated — hallucination rate + explainability evidence required or BLOCKED

Metadata Indicator — Registry Field Only (not scored)  REDESIGNED v2.0 — was scored in v1

METADATA · NOT SCORED

WAS SCORED DIMENSION IN V1

S

System Scope & Deployment Stage

Is this system in full production, or operating in a bounded / piloted capacity?

S0Development / Sandbox — pre-production, no live users, no production data; AI Registry registration still required

S1Bounded production — limited user group, limited data scope, monitored pilot

S2Full production — enterprise-wide deployment, all applicable users and data

**v1→v2 Change:** In v1.0, S was a scored dimension (S0–S2) that contributed to profile assignment. In v2.0, S is redesigned as pure metadata — it no longer affects risk score or tier. An S1→S2 transition still triggers mandatory re-classification review.

Metadata Flag — AB · Agentic Behaviour Risk (Registry Field · Governance-Consequential)

AB

Agentic Behaviour Risk Flag

Gartner Emergent Agency Gap — declared for all systems, not scored

NEW · GARTNER GAP

**The problem this solves:** CDLERs scores agentic systems (E1/E2) fully via the P·G·A·M·O block. But Gartner's agentic AI paradigm includes a second class of risk — *emergent agency* — where a system not deployed as a formal agent (E0 or E1) can exhibit autonomous, multi-step, goal-directed behaviour at runtime through user instruction, prompt chaining, or tool invocation. This is particularly relevant for frontier LLMs and any system with an unconstrained natural language interface. AB captures this risk as a mandatory declared flag.

AB-0

**No emergent agency capability.** System cannot exhibit agentic behaviour regardless of user instruction. Output is purely generative or read-only. No tool access, no memory persistence, no multi-step execution possible at any prompt. Standard B gate requirements apply only if E ≥ E1.

AB-1

**Emergent agency capable.** System *could* exhibit agentic behaviour if directed by a user — through prompt chaining, tool invocation, code execution, or multi-step instruction — even if not formally deployed as an agent. **Triggers session-level monitoring and conversation-scoped guardrails regardless of E score.**

**Auto-sets AB-1:** All H2 (Customer-Facing Generative AI) profiles · Any system with function calling / tool use capability · Any system with unconstrained natural language interface to end users · Any system using a foundation model with code execution capability (e.g. GPT-4o, Claude, Gemini with tools enabled)

**AB-1 Mandatory Controls (additional to profile controls):** Conversation-level session monitoring · Prompt injection guardrails at inference layer · Tool invocation allow-list enforced at runtime (not just policy) · Session budget cap (max tokens / tool calls per conversation) · User consent disclosure where AI can take multi-step actions · Re-assessment required if capability is extended (e.g. tools enabled post-deployment)

**Gartner alignment:** AB directly addresses Gartner's "agentic AI paradigm" for non-agent systems — the gap between AI Agent (a discrete designed system) and Agentic AI (a behavioural pattern that can emerge from any sufficiently capable foundation model). AB-1 systems require the same session-level runtime awareness as formally deployed agents, even without a registered NHI identity.

Agentic Dimensions — activated when E ≥ E1 (P · G · A always; M · O when E = E2)

**v2.2 change:** O is re-scaled from 3 to 4 levels to make *composition volatility* — how much of the agent topology is fixed at configuration versus determined at runtime — its own scored axis. P no longer auto-ceilings on spawning (that fact now lives in O3); P scores credential scope only. G gains an explicit level for *deliberate* self-modification of objectives, distinct from involuntary drift. New dimension **A (Goal & Objective Autonomy)** is the formal home for self-directed goal change and activates at E ≥ E1.

AGENTIC

P

Privilege Delegation & Identity Security

How broad is the credential scope the agent and any sub-agents hold? (scope only — the fact of spawning is scored under O)

P0Direct execution using personal, task-scoped credentials with no delegation

P1Limited delegation; inherits user permissions via secure OBO token exchange, or spawns sub-agents each holding task-scoped ephemeral credentials

P2Deep delegation chains using shared or inherited high-privilege service credentials, regardless of whether sub-agents are spawned

AGENTIC

G

Goal Adherence & Drift Tolerance

How well does the agent involuntarily hold its assigned objective over time?

G0Highly resistant; KV cache attention pinning and episodic memory distillation in use

G1Moderate resistance; handles standard workflows but drifts in long-horizon contexts

G2High involuntary drift risk; susceptible to context pollution, reasoning decay, and infinite loops

AGENTIC · NEW v2.2

A

Goal & Objective Autonomy

Can the agent deliberately change its own goal or objective? (distinct from involuntary drift, which is G)

A0Fixed objective; the agent cannot alter its assigned goal — only execute toward it

A1Bounded re-prioritisation; may re-order or refine sub-goals within an approved, enumerated objective set

A2Self-directed objective change; can formulate, replace, or rewrite its own top-level goal at runtime

AGENTIC · E2

M

Multi-Role Dynamics & State Tracking

Does the agent switch role, persona, or permission scope at runtime?

M0Static roles; identity, prompts, and permissions hardcoded at configuration

M1Bounded switching; roles switch within predefined state charts under supervisor oversight

M2Unbounded switching; alters identity, role prompts, and permission scope dynamically at runtime

AGENTIC · E2 · RE-SCALED v2.2

O

Collective Orchestration & Composition Volatility

How much of the agent set and its routing is fixed at configuration versus decided at runtime?

O0Single agent; no agent-to-agent interaction

O1Fixed composition; bounded, enumerable agent set with deterministic routing — both defined at configuration

O2Dynamic selection; agent set still fixed and enumerable, but which agent handles a task is decided at runtime

O3Dynamic membership; the agent set itself changes at runtime — spawning, discovery, or decentralised negotiation with non-enumerable agents

**O gates unchanged:** A2A mutual authentication, cascade testing, and ecosystem-integrity allow-listing remain pass/fail control checks in the P·G·M·O·A assessment block — they govern the external trust boundary, a separate question from composition volatility. **Anti-gaming:** where it is unclear whether membership or routing can change at runtime, score upward (O3 over O1).

Pre-Deployment Control Gates

These are **operational control checks**, not risk dimensions. They verify that adequate safeguards are in place *before* a system goes live. Failure blocks deployment regardless of tier score. X and B sit here — outside the scored dimension set — because they measure what the organisation *does*, not what the AI system *is*. F and R remain as scored dimensions because they assess inherent design adequacy.

UNIVERSAL GATE · NEW

X

Adversarial Security Testing Maturity

Has AI-specific security testing been conducted before deployment? (Required for Medium and High tier)

X · PASSStructured AI red-team programme documented; adversarial prompt injection tested pre-deployment; OWASP LLM Top 10 baseline applied; testing re-triggered at every model update

X · FAIL🚫 No AI-specific security testing; reliance on general pen-testing only → DEPLOYMENT BLOCKED for Medium and High tier systems

**Why not scored:** measures the organisation's proactive testing programme — a control action, not an inherent AI property. L1 tier systems are exempt.

AGENTIC GATE · NEW

B

Runtime Behavioural Monitoring & Kill-Switch

Are real-time detection and a tested kill-switch in place? (Required when E ≥ E1)

B · PASSReal-time anomaly detection operational; kill-switch documented and tested quarterly; MTTD \< 30 min; circuit breakers on tool-call frequency anomalies; intent-based log coverage \> 95%

B · FAIL🚫 No runtime monitoring; kill-switch untested or absent; post-hoc detection only → AGENTIC DEPLOYMENT BLOCKED

**Why not scored:** measures the organisation's operational kill-switch capability — a runtime control action. Not applicable to E0 (non-agentic) systems.

Section 03

Risk Profiles — Classification Criteria & Examples

Eight profiles across three tiers. H4 and M3 are new profiles introduced in v2.0 to capture multi-agent orchestration risk and supervised agentic assistant deployments respectively.

🔴 Tier 1 — High Risk Legal + Risk + CTO sign-off · Full AI Impact Assessment · 6-monthly review · Board-level visibility

PROFILE H1

Sovereign & Critical Impact

Irreversible, life-safety, or critical-infrastructure impact — reachable with or without autonomous execution

C0–2L0–2D0–2E0–2 I2T1–2F0–1R1–2 P0–2G0–2A0–2M0–2O0–3

**I2 is the only fixed score.** C·L·D·E range across their full scales because H1 is reachable two ways: (a) full-autonomy sovereign systems where C/L/D/E are also at maximum, or (b) non-agentic, human-reviewed systems (E0–E1, C0–C1) whose worst-case failure is still irreversible or life-safety-critical. P·G·A·M·O apply only when E ≥ E1/E2 per Section 02 — they are not scored at all when E0.

Core Risk

Irreversible impact on national security, emergency services, life safety, or critical telecommunications infrastructure. **Autonomy is not a precondition** — a read-only or human-reviewed system whose error cannot be undone in time to prevent that harm is in scope just as much as a fully autonomous one. Where the system is also fully autonomous (E2) and public-facing (C2), every dimension scores at or near maximum.

Classification Criteria

- ⚡Worst-case failure is irreversible — life safety, critical infrastructure, or permanent harm (I2) — **this alone is sufficient for H1**
- 🟡If also fully autonomous: executes without per-action approval (E2)
- 🟡If also public-facing: mission-critical or general-public user population (C2)
- 🟡If also data-intensive: access to highly regulated data — PHI, PCI, CDR (D2)
- 🟡If also directly executing: AI triggers the decision without human review (L2)
- 🟡If agentic: deep delegation chains with sub-agent spawning (P2)

Telco Examples

Autonomous emergency network failover agent · AI-driven physical infrastructure control (power, cooling) · Autonomous fraud prevention executing account blocks at scale · **Predictive failure-detection model for a core exchange or emergency-services interconnect, output reviewed by an on-call engineer before any action (non-agentic; reaches H1 via I2 alone)**

PROFILE H2

Customer-Facing Generative AI

External frontier LLM with direct customer interaction — high misinformation & influence risk

C2L2D2E2 I1T2F1R2 P1G1A0M0O0 FRONTIER AB-1 ★

Core Risk

High potential for misinformation, large-scale customer influence, and novel AI threats via external frontier LLM. Relies on third-party model (T2) with opaque training data and alignment posture. **AB-1 auto-assigned** — frontier LLMs with tool-use or unconstrained interfaces can exhibit emergent agentic behaviour through user direction, requiring session-level monitoring even when not formally deployed as agents.

Classification Criteria

- ⚡Uses frontier LLM (OpenAI, Anthropic, Google, Meta) as core engine — FRONTIER flag
- ⚡Output directly reaches end customers via any channel (C2)
- ⚡Processes or accesses customer PII / CDR / account data (D2)
- ⚡AI response influences or automates a customer-facing decision (L2)
- ⚡Frontier LLM with tool-use or function-calling capability → **AB-1 mandatory**
- 🟡Errors are remediable but affect many customers before detection (I1)
- 🟡Single-agent; no multi-role or multi-agent complexity (M0, O0)

Telco Examples

Customer-facing LLM chatbot · AI-powered sales copilot with customer data access · Automated complaint resolution agent

PROFILE H3

Integrated Automation

Autonomous AI executing enterprise workflows — high execution capability, partially reversible

C1L2D2E2 I1–2T1F0–1R1–2 P1–2G1A0–1M0–1O0–2

Core Risk

AI autonomously executes multi-step enterprise workflows — billing, provisioning, network operations — with real customer data. May orchestrate a **fixed, enumerable agent set**, including runtime selection among those agents (O1–O2). Distinguishes from H4 by the absence of runtime membership change (no O3): the set of agents cannot grow or be replaced during execution.

Classification Criteria

- ⚡Executes actions autonomously against enterprise systems (L2 + E2)
- ⚡Accesses customer or operational data at production scale (D2)
- 🟡Internal or partner-facing; not general public (C1)
- 🟡Actions partially reversible with administrative effort (I1–2)
- 🟡Single or lightly orchestrated agent; no decentralised network (M0–1, O0–1)

Telco Examples

Autonomous billing reconciliation agent · Network provisioning automation · Customer account management bot with write access

PROFILE H4 ★ NEW v2.0

Multi-Agent Orchestrator

Autonomous AI system orchestrating multiple specialised sub-agents — emergent risk and cascade vulnerability

C1–2L2D1–2E2 I2T1–2F0–1R1 P2G2A1–2M2O3

Core Risk

Orchestrates a network of specialised AI sub-agents whose **membership changes at runtime** (O3) — spawning, discovery, or decentralised negotiation. Risk is non-linear: emergent behaviours, viral instruction cascades, collusion between agents, and irreversible cascading failures are the primary threats. **O3 + M2 + P2 distinguish from H3**, where the agent set is fixed even if routing is dynamic.

Classification Criteria

- ⚡Agent set changes at runtime — spawns, discovers, or negotiates with non-enumerable agents (O3)
- ⚡Unbounded role-switching across agent identities (M2)
- ⚡Deep delegation chains using shared high-privilege service credentials (P2)
- ⚡High involuntary drift exposure across a large, shifting agent population (G2)
- ⚡Cascade failure can cause irreversible system-wide harm (I2)
- 🟡Sub-agents may formulate or alter their own objectives at runtime (A1–2)
- 🟡May connect to unverified external APIs or tool registries (T1–2)

Telco Examples

AI agent orchestrating network optimisation, billing, and customer care sub-agents · Autonomous NOC system with specialised diagnostic and remediation agents · Multi-agent fraud detection network

🟡 Tier 2 — Medium Risk Manager + IT Security sign-off · Risk Assessment · Annual review · Monitoring in place

PROFILE M1

Functional Support

Operational AI assisting staff with decision-influencing advice — live data, real users, human-reviewed outputs

C0L1D2E1 I0T1F0–1R1 P0–1G0A0M0O0

Core Risk

Decision influence. AI assists staff with targeted tasks using real customer data — humans make the final call. Risk: over-reliance without judgment, or model drift degrading advice quality. E1 activates P and G assessment.

Classification Criteria

- 🟡Internal use only — no direct customer output (C0)
- 🟡AI suggests; human reviews and acts (L1)
- ⚡Uses real customer PII / CDR in live production (D2) — key differentiator
- 🟡Bounded tool use with human approval (E1)
- ✅Errors reversible — human oversight is safety net (I0)

Telco Examples

Agent copilot surfacing customer history during calls · Network fault diagnostic tool for NOC engineers · Churn prediction advisory dashboard

PROFILE M2

Internal R&D Tool

AI tools used by technical staff for research, development, or internal experimentation with non-customer data

C0L0–1D0–1E0–1 I0T1F0R1 P0G0A0M N/AO N/A

Core Risk

Shadow IT and data leakage. Risk arises when internal staff use AI tools with confidential business data in ways outside sanctioned governance. No direct customer impact; medium oversight required.

Classification Criteria

- 🟡Internal technical users only (C0)
- 🟡Used for R&D, analysis, or prototyping — not customer-impacting (L0–1)
- 🟡May access internal confidential data, not customer PII (D0–1)
- ✅Fully reversible outputs (I0)
- ✅If E0: no agentic dims required

Telco Examples

Internal code generation assistant · Network capacity planning AI tool · AI-assisted internal documentation search

PROFILE M3 ★ NEW v2.0

Supervised Agentic Assistant

Agentic AI with autonomous execution capability operating under explicit human supervision guardrails

C0–1L1D1–2E1–2 I1T1F0–1R1 P1G1A0–1M0–1O0–2

Core Risk

Fills the gap between M1 (advisory) and H3 (fully autonomous). This agent can execute actions but operates under defined HITL approval gates, bounded tool access, and supervised role transitions. The new agentic dimensions (P, G, M activated by E1–E2) are explicitly assessed. Promotable to H3 if autonomy increases.

Classification Criteria

- ⚡Has execution capability — can call APIs or write to systems (E1–2)
- 🟡Human approval required before consequential actions (L1)
- 🟡Limited delegation, no deep credential chains (P1)
- 🟡Moderate goal drift risk in longer workflows (G1)
- 🟡Internal or partner-facing only (C0–1)
- ✅B Gate must pass before any agentic deployment

Telco Examples

Internal IT service desk automation agent · Network configuration assistant with human approval step · Supervised customer data analysis agent for analysts

🟢 Tier 3 — Low Risk Self-declare with manager awareness · Cost control · Biennial review · Approved vendor list check

PROFILE L1

Productivity & General Tools

Internal AI tools using public or non-sensitive data — no customer impact, no decisions, no system writes

C0L0D0E0 I0T0–1F0R0 P N/AG N/AA N/AM N/AO N/A

Core Risk

Minimal. Uses only public or non-sensitive information for general productivity. No control over sensitive data, no decisions affecting customers, no system writes. E0 means no agentic dimensions are activated.

Telco Examples

General-purpose writing assistant · Public web summarisation · Internal FAQ search · Code completion for internal tooling using non-sensitive codebases

Section 03b ★ NEW v2.3a

Assessment Authority — Who Completes What

Prior to v2.3a, the framework stated who must *approve* a completed assessment (Manager+IT Security, Legal+Risk+CTO, Board) but never stated who is authorized to *perform* it. This left open the possibility of a Business/System Owner self-certifying technical questions — such as agentic drift-testing or spawn-bound enforcement — without qualified review, which is the same assurance failure POL-003's checker-independence rule exists to prevent in a different context. This section closes that gap.

| Stage                                                        | Who completes it                                                                                                                                                              | Rationale                                                                                                     |
|--------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| Universal Gate (G1–G7, S, T-basic)                           | **Business / System Owner**, self-serve                                                                                                                                       | System facts the owner genuinely knows firsthand                                                              |
| F / R / X / B gate questions, any deep-dive (H / M / L tier) | **AI Tech Task Force required** — minimum one of the four core reviewers (Rachelle · IT, Alan · AI, Nur Yasmin · Privacy, Azmirul · Security) depending on which gate is live | Requires technical verification, not self-report                                                              |
| Agentic Block (P / G / A / M / O), triggered at E ≥ E1       | **Mandatory Task Force** — cannot proceed with Owner-only input                                                                                                               | Every question in this block requires infrastructure/security knowledge a business owner cannot certify alone |
| Final tier sign-off (existing, unchanged)                    | Manager + IT Security (Medium) · Legal + Risk + CTO (High)                                                                                                                    | Already documented; this section only fills what happens *before* that sign-off, not after                    |

**Enforcement note:** the Universal Gate's self-serve design is unchanged and remains correct for non-technical staff. What changes is the hard stop at the Agentic Block boundary — no submission may proceed past E≥E1 questions on Owner-only input, regardless of how confident the Owner is. Full detail and escalation path: POL-003 §12.

Section 04

Universal Gate Questions — First Screen

Asked of every AI use case before any procurement, deployment, or piloting — regardless of size, cost, or perceived risk. Six questions determine the tier. Designed for non-technical staff (Business/System Owner — see §03b for the full authority boundary). Deployment Gates (F · R · X · B) are checked as hard stops independent of tier scoring.

①

Universal  
Gate

6 Questions + 4 Deployment Gates → Tier Assigned

Any "level 2" answer to C, D, L, E, **or I** → **HIGH tier**. Any "level 1" but no "level 2" → **MEDIUM tier**. All "level 0" → **LOW tier**. Data declaration overrides if customer or regulated data is confirmed. E score ≥ E1 automatically triggers the Agentic P·G·A·M·O Block (Section 06). **I2 (irreversible / life-safety / critical-infrastructure harm) escalates to HIGH independently of C/D/L/E** — a non-agentic, internally-reviewed system can still be H1 if the consequence of error is severe enough.

C L D E ⚡ I ⚡ T ★ + Deployment Gates: F\* R\* X B

⊕H

High  
Deep-Dive

+18 Questions → H1/H2/H3/H4 (v2.3: +H13b, +H17)

T + Model Provenance → Profile. Legal + Risk + CTO sign-off. H4 multi-agent screen included.

C T★ F\* R\* X B

⊕M

Medium  
Deep-Dive

+12 Questions → M1/M2/M3 (v2.3: +M4b)

S metadata determines sub-profile. E score triggers M3 (Supervised Agentic). I2 re-check can re-tier to HIGH (H1) regardless of E score. Manager + IT Security sign-off.

S★ T★ I★ F R X

⊕L

Low  
Confirmation

+4 Questions → L1 Confirmed

No hidden data or decision risks. Self-declare with manager awareness. Vendor whitelist + cost centre check.

D

⚡AG

Agentic  
P·G·A·M·O

+15 Questions (E ≥ E1)

Auto-triggered when E ≥ E1. P+G always; M+O for E2 only. P2/G2 without controls blocks E2 deployment.

P G M★ O★ B

③

Registry +  
Review

All Tiers → AI System Registry · Re-review

Full CDLE·ITFR + PGAMO score recorded. Review: High = 6M, Medium = 12M, Low = 24M. Any material change triggers immediate re-classification.

CLDE CTFR S★

G

Universal Gate Questions — All AI Systems

Complete before any AI system is deployed, procured, or piloted in production

6 Questions

G1

Who will directly see or be affected by this AI system's output?

C a) Internal staff only — no external visibility → **C0**  
b) Regulated partners, B2B clients, or monitored public spaces → **C1**  
c) End customers, subscribers, or the general public → **C2 ⚡ HIGH trigger**

C Score

G2

How will the AI's output be used in decision-making?

a\) For information only — human decides completely independently → **L0**  
b) Supports a human who reviews and makes the final call → **L1**  
c) The AI output directly triggers or executes a decision without human review → **L2 ⚡ HIGH trigger**

L2 → HIGH

G3

What type of data does this AI system access, process, or store?

a\) Publicly available data only — no personal or business-sensitive information → **D0**  
b) Internal company data — confidential but not personal or regulated → **D1**  
c) Customer PII, CDR, financial, health, or location data → **D2 ⚡ HIGH trigger**

D2 → HIGH

G4

What actions can this AI system take on its own? ★v2.4 *(This question activates the agentic assessment)*

a\) Read-only / inform only: gives information; takes no actions in any system. → **E0** (no agentic dims)  
b) Limited Actions: Takes limited actions only after human approval. → **E1 ⚠ activates P · G assessment**  
c) Acts without per-action approval: for example calls APIs, creates, updates or deletes data in other systems, sends messages, or runs code. → **E2 ⚡ HIGH trigger · activates full P · G · M · O assessment**

**v2.4:** Wording per CDLERS-PFR-001. E1 is the AIGC version, adopted for plain-language clarity; a suggest-only system (proposes, a person acts) now answers (a) — EDL-2.4-03.

E1+ → AGENTIC

G5

If the AI makes a mistake, what is the worst harm that could realistically follow, and can it be undone? ★v2.4 *(This question can independently trigger HIGH tier — it does not require any other dimension to be at level 2)*

a\) Fully reversible — errors corrected immediately, no lasting harm → **I0**  
b) Reversible with effort — financial, compliance, or reputational damage that is remediable → **I1**  
c) Irreversible — life safety, critical infrastructure, or permanent data loss → **I2 ⚡ HIGH trigger — independent of C/D/L/E**

I2 → HIGH

G6

How controlled is the AI's surrounding ecosystem — components, plugins, data handling, and vendor checks? ★v2.4

i.e. All necessary reviews are done, such as IDD checks on the vendors; data-related reviews such as DPIA and CDDA; cybersecurity reviews, etc.

a\) Controlled: Fixed model version (frontier API or internal) with no additional components + written training opt-out + verified data residency + zero plugins, tools, or RAG sources + vendor reviews (e.g. IDD, DPIA, CDDA, cybersec reviews) done. → **T0 Controlled**  
b) Managed: frontier API or vetted open-source model plus pre-approved, security-reviewed components (i.e. plugins, RAG sources or fine-tuning vendors); written training opt-out; fixed model version; applicable vendor reviews done. → **T1 Managed**  
c) Uncontrolled: any one of: community plugins or MCP servers without security review; open-source weights without provenance check; vendor not reviewed; vendor keeps prompt data for training; model version not fixed. → **T2 ⚠ Supply chain flag**

Note: The model source (frontier / open-source / internal) is not the primary risk signal — ecosystem control posture is. A well-governed Azure OpenAI deployment with no plugins, tools, or RAG sources and all reviews done → T0; add an approved RAG index → T1. A well-governed Ollama deployment with verified weights, access controls, and a patching process → T1.

**G6 GLOSSARY · CELCOMDIGI REVIEW GATES ★v2.4**  
**IDD** — Integrity Due Diligence: CelcomDigi's vendor due-diligence check, completed before a vendor is engaged. *(Expansion to be confirmed by AIGC — EDL-2.4-06.)*  
**DPIA** — Data Protection Impact Assessment: assessment of the privacy impact of processing personal data (see control D2-PDPA; META-001 ITC.009).  
**CDDA** — CelcomDigi Data Assessment: assessment by Enterprise Data Governance (EDG) of how data shall be managed throughout its lifecycle in a project. EDG issues guidelines; business owners are accountable for complying with them.  
**Cybersecurity review** — CelcomDigi internal security review of the system and its components, distinct from the AI-specific X gate.

T Score

G6b ★v2.3

Must this AI's answers come from a specific set of sources (RAG index, fixed reference documents, system of record) rather than general knowledge? ★v2.4

a\) No: Can generate responses based on general knowledge. → **GROUNDED flag absent**  
b) Yes: answers must be traceable to that defined set of sources. → **GROUNDED flag set ★ — activates citation-as-evidence for R2-EVID, R2-CITE control, and groundedness testing in the X-gate minimum specification**

New in v2.3. Metadata flag, not a score — follows the same mechanic as FRONTIER and AB-1. Added because no prior question established whether a system's outputs are meant to be grounded at all, which left citation and faithfulness controls with no trigger to attach to.

GROUNDED Flag

G7

Even if it isn't built as an agent, could a user get this AI to carry out several steps on its own — by chaining prompts, calling tools, or running code? ★v2.4 *(AB Flag — Gartner Emergent Agency)*

a\) No: output is purely generative or read-only; no tool access; no multi-step execution possible, whatever the user asks. → **AB-0**  
b) Possible — system uses a frontier LLM, has function calling / tool-use capability, unconstrained natural language interface, or code execution capability, and could be directed by a user to perform multi-step autonomous actions → **AB-1 ★ — session monitoring, tool allow-list, and session budget cap mandatory regardless of E score**

Auto-sets AB-1: All H2 Customer-Facing Generative AI profiles · Any system with function calling or tool-use enabled · Any system with unconstrained natural language interface to end users

AB Flag

DG

Universal Deployment Gates — F · R · X

Failure without documented evidence blocks deployment regardless of tier or profile

3 Gates

F

Is this AI operating in a bias-sensitive domain, and has it been tested for discriminatory outcomes?

✅ No bias-sensitive attributes in scope — or tested and verified equitable → **F0 · PASS**  
✅ Bias-sensitive domain — tested, mitigated, monitoring in place → **F1 · PASS with evidence**  
🚫 Bias-sensitive, untested, or known issues unresolved → **F2 · DEPLOYMENT BLOCKED**

F Gate

R

\(a\) Has an accuracy benchmark been established for this use case? (b) For generative outputs: has the hallucination rate been measured against that benchmark? (c) Can the basis of any output be evidenced? ★v2.3 — amended from single compressed question

✅ Low-stakes outputs — standard testing sufficient → **R0 · PASS**  
✅ Decision-influencing — accuracy benchmarked and periodically validated → **R1 · PASS with evidence**  
🚫 High-stakes automated — hallucination rate measured and explainability tool verified, or → **R2 · BLOCKED until evidence provided**  
⚠ Any single leg (a)/(b)/(c) unvalidated at R1+ → **recorded as an R-gate gap requiring remediation before deployment**

Amended in v2.3. The prior single compressed question allowed a partial-truth "yes" — e.g. accuracy tested, hallucination never measured — to pass silently. Same R score results from the same facts; the facts are now individually recorded.

R Gate

X

Has AI-specific adversarial security testing been conducted on this system? (Required for Medium and High tier)

✅ Structured red-team programme documented; adversarial prompt injection tested pre-deployment; OWASP LLM Top 10 baseline applied; testing re-triggered at model updates → **X · PASS**  
🚫 No AI-specific security testing; general pen-testing only → **X · BLOCKED for Medium and High tier**

X Gate

AG

Agentic Extension — Activated when E ≥ E1

Complete AX1–AX3 for all E1+ systems. Complete AX4–AX5 for E2 systems only.

5 Questions

AX1

How broad is the credential scope this agent and any sub-agents hold? (E1 and E2 systems — scope only; spawning is scored under O)

a\) Direct execution using personal, task-scoped credentials; no delegation → **P0**  
b) Inherits user permissions via secure OBO token, or each sub-agent holds its own task-scoped ephemeral credentials → **P1**  
c) Shared or inherited high-privilege service-account credentials anywhere in the delegation chain → **P2**

P Score

AX2

How complex and long-running are this agent's goals, and how resistant is it to *involuntary* context drift? (E1 and E2 systems)

a\) Single-step tasks; KV cache pinning and episodic memory distillation in use → **G0**  
b) Multi-step workflows; moderate drift resistance; standard context management → **G1**  
c) Long-horizon autonomous planning; no drift controls; susceptible to context pollution and infinite loops → **G2**

G Score

AX3

Can this agent *deliberately* change its own top-level objective at runtime? (E1 and E2 systems — distinct from involuntary drift in AX2)

a\) Fixed objective; cannot alter its assigned goal → **A0**  
b) Bounded re-prioritisation within an approved, enumerated sub-goal set → **A1**  
c) Can formulate, replace, or rewrite its own top-level goal at runtime → **A2** (requires objective-bounding control before deployment)

A Score

AX4

Does this agent switch role, persona, or permission scope at runtime? (E2 systems only — objective change is scored under A)

a\) Static roles; identity and permissions hardcoded at configuration → **M0**  
b) Bounded switching; switches roles within predefined state charts under supervisor oversight → **M1**  
c) Unbounded switching; dynamically alters identity, role prompts, and permission scope during execution → **M2**

M Score

AX5

How much of this agent's set and routing is fixed at configuration versus decided at runtime? (E2 systems only)

a\) Single agent; no agent-to-agent communication → **O0**  
b) Fixed, enumerable agent set with deterministic routing, both set at configuration → **O1**  
c) Fixed enumerable set, but which agent handles a task is decided at runtime → **O2**  
d) Agent set itself changes at runtime — spawning, discovery, or decentralised negotiation → **O3** *(score O3 where unclear)*

O Score

B

Agentic Deployment Gate — B (Runtime Monitoring & Kill-Switch)

Activated when E ≥ E1 — blocks agentic deployment if not passed

1 Gate

B

Is real-time behavioural monitoring and a tested kill-switch in place for this agent?

✅ Real-time anomaly detection operational; kill-switch documented and tested quarterly; MTTD \< 30 minutes; circuit breakers on tool call frequency anomalies; intent-based log coverage \> 95% → **B · PASS**  
🚫 No runtime monitoring; kill-switch untested or absent; post-hoc detection only → **B · AGENTIC DEPLOYMENT BLOCKED**

B Gate

Section 05

Tier Deep-Dive Questions

Auto-triggered after the Universal Gate assigns a tier. Determines the Risk Profile within the tier and maps all mandatory controls. Each question links to a specific dimension or governance requirement. Updated for v2.2 dimensions: C·D·L·E (primary), I·T·F·R (supporting), P·G·A·M·O (agentic), + Deployment Gates X·B.

H

High Tier Deep-Dive — Profile Assignment (H1 / H2 / H3 / H4)

Auto-triggered for all High-tier submissions. Legal + Risk + CTO must be involved. All blocking gates are unconditional.

18 Questions

H1

Confirm: if this AI system makes an error or takes an unintended action, can the full effect be reversed within 24 hours without lasting harm to any customer, employee, or infrastructure? *(This is the H1 confirmation of the I2 escalation already flagged at the Universal Gate, G5 — it applies whether or not the system has any execution capability.)*

INO → **I2 confirmed → H1 profile (Sovereign & Critical Impact). Board approval mandatory regardless of E score.**   YES → I0/I1 → proceed to H2/H3/H4 determination.

I Dimension

H2

Could a failure or unintended action by this system — whether it executes autonomously or only informs a human decision — directly endanger human life, disrupt emergency services, affect national security, or cause a critical network outage affecting major populations?

IYES → **I2 confirmed → H1 Sovereign & Critical Impact. Board approval mandatory regardless of S score or E score.**

H1 Confirm

H3

**Multi-agent screen (v2.2 — graduated, no single-clause override).** Score each axis independently from its dimension scale, then apply the rule below. (a) **Composition (O):** single agent → O0; fixed enumerable set + deterministic routing → O1; fixed set but runtime selection → O2; set changes at runtime via spawning/discovery/decentralised negotiation → O3. (b) **Role dynamics (M):** static → M0; bounded state-chart switching → M1; unbounded runtime role/permission change → M2. (c) **Privilege (P):** scoped/ephemeral credentials → P0–1; shared high-privilege service credentials → P2.

O·M·P**O3 OR M2 OR P2 → H4 Multi-Agent Orchestrator.** Proceed to H14–H16; board visibility mandatory.   O1–O2 with M0–1 and P0–1 (bounded orchestrators, fixed or dynamically-selected agent sets) → remain H3; do not force-escalate.   O0 → not a multi-agent system; proceed to H4 frontier screen.

H4 Screen

H3b

**Goal autonomy screen (A).** Can this system deliberately change its own top-level objective at runtime — not merely drift from it (which is G)? Fixed objective → A0; bounded re-prioritisation within an approved set → A1; can rewrite its own goal → A2.

A**A2 → board visibility mandatory regardless of profile; self-directed goal change requires a documented objective-bounding control before deployment.**   A0–A1 → record score; no additional gate.

Goal Autonomy

H4

Does this system use a frontier LLM (OpenAI GPT, Anthropic Claude, Google Gemini, Meta Llama, Azure OpenAI, or equivalent) as its core engine — via direct API or vendor-packaged product?

T·ModelYES + C2 → **FRONTIER flag → H2 Customer-Facing Generative AI profile. Proceed to H12.**   YES + C0/C1 → H3 profile; add frontier controls.   NO → continue to H5.

H2 Screen

H5

What is the deployment scope of this system — is it operating at full enterprise production scale (S2), or within a bounded pilot with limited users and data (S1)?

S ★S2 → proceed to H6.   S1 → **S1 Governance Modifier: CTO sign-off (not Board) for H2/H3 only. H1 and H4 always require Board. Define mandatory S1→S2 Promotion Gate with target date in AI Registry.**

S Metadata

H6

Has a formal AI Impact Assessment (AIIA) been completed and approved? For systems affecting natural persons at C2 scale, has a Fundamental Rights Impact Assessment (FRIA) also been completed?

NO → **DEPLOYMENT BLOCKED. AIIA must be approved by Legal before any production deployment.**   YES → document reference in AI Registry.

🚫 Deploy Gate

H7

Has adversarial red-teaming (Gate X) been completed — including prompt injection, jailbreak, data extraction scenarios, and for E2 systems, privilege escalation and supply chain attack simulation?

XNO → **DEPLOYMENT BLOCKED until X Gate completed and critical findings remediated. Evidence on file required.**   YES → record test methodology, date, and remediation status.

🚫 X Gate

H8

Is there a documented, tested emergency shutdown procedure — including a named individual with 24/7 authority to initiate kill-switch at any time (Gate B for agentic systems)?

B·CNO → **DEPLOYMENT BLOCKED. Kill-switch test and named authority mandatory before go-live.**   YES → document named authority and last test date.

🚫 B/C Gate

H9

What is the provenance and trust level of the AI model and all components — base model weights, fine-tuning vendor, plugins, and tool registries?

T **T0 (Controlled):** Bare model — fixed version, no plugins, tools, or RAG sources + written training opt-out + verified data residency + vendor reviews done (e.g. IDD, DPIA, CDDA, cybersecurity review). ★v2.4   **T1 (Managed Extended):** Frontier API or vetted open-source plus pre-approved, security-reviewed components (plugins, RAG sources, fine-tuning vendors) + written training opt-out + fixed model version + applicable vendor reviews done.   **T2 ⚠:** Any one of — community plugins or MCP servers without security review, open-source weights without provenance check, vendor not reviewed, vendor keeps prompt data for training, or model version not fixed → **SBOM for AI required, supply chain security review mandatory before deployment.**  
*Note: Ollama / open-source is not automatically T2 — a well-governed Ollama deployment with verified weights, access controls, and patching process → T1. The risk is the ecosystem posture, not the model source.*

T Dimension

H10

Does the AI vendor retain submitted data — prompts, inputs, context, or outputs — for model training, improvement, or any other purpose?

DYES → **D2 escalation. Vendor DPA amendment with explicit training opt-out required. Legal review mandatory.**   NO → record vendor confirmation.

Vendor Risk

H11

Is there a single named individual (accountable owner) confirmed in writing for this system's behaviour, accuracy, and governance compliance?

NO → **DEPLOYMENT BLOCKED. Named owner confirmed by line manager in writing, recorded in AI Registry.**   YES → record name, title, and confirmation date.

🚫 Owner Gate

H12

Does this system make or influence decisions where discriminatory bias creates legal or regulatory harm — credit, fraud, eligibility, billing, employment? (Gate F)

FYES → **F1 or F2 flag. Bias audit required. Not completed → F2 → DEPLOYMENT BLOCKED.**   NO → F0 confirmed.

🚫 F Gate

H13

Can this system generate a plain-language explanation of any decision it makes or influences — suitable for a regulator or affected customer? Has an accuracy benchmark with defined hallucination threshold been established? (Gate R)

RExplainability tool absent → R2 gap → **DEPLOYMENT BLOCKED.**   Benchmark absent → R2 gap → **DEPLOYMENT BLOCKED.**   Both confirmed → R1/R2 document threshold, tool, and re-validation cadence.

🚫 R Gate

H13b ★v2.3

For GROUNDED systems: do factual claims in output carry a resolvable reference to their source passage, and has citation faithfulness — whether the cited source actually supports the claim — been tested by an evaluator independent of the system's own model family?

RReference mechanism absent, or faithfulness untested → R2 gap → **DEPLOYMENT BLOCKED.**   Same-model-family evaluator used → **no independence credit per POL-003; treat as untested.**   Both confirmed → document evaluator model family and faithfulness floor.

New in v2.3. Only applies if GROUNDED flag set (G6b). Closes the gap where H13's "explainability evidence" never named citation as an acceptable form, and where nothing tested whether a citation actually supports its claim rather than merely being present.

🚫 R Gate

H14

\[H4 Multi-Agent specific\] Does the agent set change at runtime — through spawning, discovery, or decentralised negotiation with non-enumerable agents (O3) — as opposed to a fixed set with dynamic routing (O1–O2, which remains H3)?

OYES (O3) → **H4 confirmed; runtime membership change requires a documented spawn-bounding control (max agents, depth limit, credential ceiling) before deployment.**   NO (O1–O2) → re-evaluate against H3; H4 may not apply.

O3 Confirm

H14b

\[H4 Multi-Agent specific\] Has Agent-to-Agent (A2A) mutual authentication been implemented cryptographically — signed message passing, challenge-response, or equivalent — rather than trust based on system prompts alone?

ONO → **DEPLOYMENT BLOCKED for H4 systems. Cryptographic A2A auth mandatory before any multi-agent production deployment.**

🚫 H4 Gate

H15

\[H4 Multi-Agent specific\] Has the system been tested for viral instruction cascades — can a single compromised sub-agent instruction propagate through and corrupt the downstream agent network?

O·GNOT tested → **G2 flag. Cascade injection testing mandatory. E2 multi-agent without completed assessment → DEPLOYMENT BLOCKED.**

Cascade Test

H16

Has the model version been pinned in API configuration to prevent silent vendor model updates from changing output behaviour after deployment without re-validation?

RNO → **Model version pinning required before deployment. Define change protocol — re-validation mandatory on any major update or deprecation.**   YES → document pinned version in AI Registry.

Model Gov.

H17 ★v2.3

Is there a production output-monitoring plan — monitored classes (including hallucination rate for generative outputs, tied to the H13-documented ceiling), sampling frequency, alert thresholds, and a named responder?

RAbsent → **monitoring gap — remediate before or immediately following deployment; document interim compensating review cadence.**   Present → document scope, frequency, thresholds, and named responder in AI Registry.

New in v2.3. Prior to this release, High tier had no production content-quality monitoring question at all — Medium's M7 had no High-tier counterpart, meaning High assessors were never asked a question Medium assessors already answered. Also gives the proposed R2-TELEM continuous-telemetry control its assessment hook.

Monitoring Plan

M

Medium Tier Deep-Dive — Profile Assignment (M1 / M2 / M3)

Auto-triggered for all Medium-tier submissions. Manager + IT Security must review all outputs before sign-off.

12 Questions

M1

D Re-check: Does this system access, process, or receive any customer personal data, CDR, financial records, MSISDN, or location data — even in read-only mode or as a by-product?

DYES → **D2 confirmed → re-tier to HIGH. Restart from High Deep-Dive. PDPA processing record mandatory.**   NO / D1 only → continue to M1b.

D Re-check

M1b

**I Re-check (safety net — added v2.2a).** Regardless of customer reach, data sensitivity, decision impact, or execution capability already scored: if this system's output is wrong, undetected, or acted on in error, could the worst-case consequence be irreversible — life safety, critical national infrastructure, or permanent, unrecoverable harm? Answer for the worst credible failure, not the typical case. This applies even to read-only, advisory, or fully human-reviewed systems.

IYES → **I2 confirmed → re-tier to HIGH regardless of E score. Restart from High Deep-Dive at question H1. A non-agentic, human-reviewed system reaches H1 (Sovereign & Critical Impact) through this path.**   NO (I0–I1) → continue to M2.

🚫 I Re-check

M2

Does this system have any execution capability — can it call APIs, submit forms, write to systems, or trigger actions — even with human approval required? (E score check)

EYES (E1 or E2) → **Agentic PGAMO block mandatory after this deep-dive. B Gate required before deployment.** Profile may be M3 (Supervised Agentic).   NO (E0) → continue to M3.

E / Agentic

M3

Is this system currently deployed in live production with real users and real operational data (even at limited pilot scale), or is it in development / sandbox?

S ★S1/S2 (live) → M1 Functional Support or M3 Supervised Agentic (if E1+). Proceed to M4.   S0 (development/sandbox) → **M2 Internal R&D profile. Skip to M9.**

S Metadata

M4

Can a staff user explain in plain terms why this AI produced a specific recommendation or output — if asked by an auditor, regulator, or affected customer?

RNO → **Explainability gap — deployment blocker for M1/M3 live production. Must be remediated. R1 minimum required.**

Explainability

M4b ★v2.3

Has an accuracy benchmark with a defined threshold been established and recorded, with a re-validation date? Does the monitoring plan (M7) name hallucination/groundedness as a monitored class with an alert threshold? For GROUNDED systems: does a resolvable source citation accompany factual claims, and has faithfulness been sample-tested?

RBenchmark or threshold absent → **R1 gap — remediate before live deployment.**   GROUNDED and citation mechanism absent → **R1 gap under R2-CITE (GROUNDED×R1+).**   All confirmed → document in AI Registry.

New in v2.3. Prior to this release, R1-ACC's benchmark-and-cadence obligation had no Medium-tier question verifying it existed — M1/M2/M3 profiles are fixed at R1 but nothing in the deep-dive checked the benchmark was real. Also the reason Medium-tier GROUNDED systems now get citation-faithfulness coverage, not just High tier.

Benchmark Check

M5

Does this system produce recommendations that could differ by demographic group — affecting churn, eligibility, service quality, or complaints decisions? (Gate F)

FYES → **F1 required. Bias review before deployment. Fairness monitoring in ongoing ops plan.**   NO → F0 confirmed.

F Gate

M6

What is the supply chain control posture of this AI system — covering model, plugins, data handling, and vendor agreements? (T score)

T **T0:** Bare model — fixed version, no plugins, tools, or RAG sources + written training opt-out + verified residency + vendor reviews done (e.g. IDD, DPIA, CDDA, cybersecurity review). ★v2.4   **T1:** Frontier API or vetted open-source plus pre-approved, security-reviewed components (plugins, RAG, fine-tuning) + written training opt-out + fixed model version + applicable vendor reviews done.   **T2 ⚠:** Any one of — community plugins or MCP servers without security review, unreviewed open-source weights, vendor not reviewed, vendor keeps prompt data for training, or model version not fixed → **Supply chain security review mandatory before deployment. Elevate to H-tier review if unresolved.**  
*Tip: Using Ollama locally with verified model weights and access controls is not automatically T2.*

T Dimension

M7

Is there an output monitoring plan — defining what is monitored, monitoring frequency, alert thresholds, and the named person responsible for responding to alerts?

RNO → **Monitoring plan required before deployment. Minimum: accuracy drift monitoring + quarterly review. Deployment without plan requires manager sign-off exception.**

Monitoring

M8

Has adversarial security testing (Gate X) been conducted — at minimum, prompt injection testing and OWASP LLM Top 10 baseline check?

XNO → **X Gate fail. AI-specific security testing required before deployment for Medium tier systems.**   YES → record test date and results.

X Gate

M9

Is there a single named accountable owner for this system, confirmed by their manager and recorded in the AI Registry?

NO → **DEPLOYMENT BLOCKED. Named owner required and confirmed before any deployment proceeds.**   YES → record in AI Registry.

🚫 Owner Gate

M10

\[M2 Sandbox only\] Confirm: this system uses only anonymised, synthetic, or de-identified data; access to production systems is blocked at environment level (not just policy); and an S0→S1 Promotion Gate is defined.

S ★CONFIRMED → M2 R&D profile assigned. Register in AI Registry with S0 scope noted.   CANNOT CONFIRM → **Reassess D score. If production data accessible, re-tier accordingly.**

M2 Confirm

L

Low Tier Check — Profile L1 Confirmation

Auto-triggered for Low-tier submissions. Self-declaration with manager awareness. All four must be satisfied.

4 Questions

L1

Final Data Confirmation: Can the assessor confirm, without reservation, that no customer personal data, CDR, subscriber identifiers, location data, financial records, or regulated data will ever enter, transit, or be processed by this AI system?

DCONFIRMED → proceed to L2.   CANNOT CONFIRM → **Cannot classify as Low. Re-assess D and re-tier. If uncertain: declare D1 or D2.**

D Final Check

L2

Is this AI tool on the organisation's approved vendor whitelist maintained by IT Security?

YES → proceed to L3.   NO → **Tool is not approved. Must be submitted for vendor security assessment and added to the whitelist before any deployment.**

Vendor List

L3

Has a cost centre been allocated for this AI tool's usage and spend tracking?

YES → record cost centre code in AI Registry. Proceed to L4.   NO → **Cost centre allocation required before access is provisioned.**

Cost Tracking

L4

Have all users who will access this AI tool completed the annual AI Literacy and Data Boundary Awareness training?

YES → **L1 Profile confirmed.** Record in AI Registry with biennial review date. Deployment may proceed.   NO → **Training completion is mandatory before access is granted.**

L1 Confirmed

Section 06

Agentic P·G·A·M·O Assessment Block

Auto-triggered when E ≥ E1. Evaluates the agentic dimensions: Privilege & Identity (P), Goal Adherence & Drift (G), and **Goal & Objective Autonomy (A — new in v2.2)** at E1 and E2; Multi-Role Dynamics (M) and Collective Orchestration & Composition Volatility (O) additionally at E2. Scores recorded in AI Registry alongside core dimension scores. Deployment Gates B and X are confirmed here for agentic systems.

**Trigger Condition: E ≥ E1** — Mandatory for any AI system with tool use, API calls, bounded actions, or autonomous execution. **P, G, and A (new in v2.2) activate at E1.** M and O additionally activate at E2. P2 or G2 without documented controls blocks E2 deployment. **A2 (self-directed goal change) requires a documented objective-bounding control at any E level.** M2 without role-switching containment, or O3 without A2A mutual auth and cascade testing, blocks H4-profile deployment.

P

P — Privilege & Identity Security (E1 and E2 systems)

Evaluates credential management, delegation chains, and non-human identity governance

4 Questions

P1

What credentials does this AI agent — and any sub-agents it delegates to — use to access systems and APIs? Score credential *scope* only; the fact that sub-agents are spawned is scored under O, not P.

Task-scoped, agent-specific credentials only, zero delegation → **P0**  \|  Inherits user permissions via secure OBO token, or each sub-agent holds its own task-scoped ephemeral credentials → **P1**  \|  Shared or inherited high-privilege service-account credentials anywhere in the delegation chain → **P2**

P Score

P2

Does this agent change its own permission scope at runtime? (Role/persona switching is scored under M; spawning or runtime membership change is scored under O — this question covers privilege escalation only.)

No runtime permission change — credential scope static at configuration → confirms existing P score.   Acquires broader credentials at runtime within an approved, bounded set → **elevate P by at least 1 level.**   Can obtain shared high-privilege credentials at runtime → **P2 confirmed.**

P — Role Switch

P3

\[P2 systems only\] Is this agent registered in the organisation's Non-Human Identity (NHI) registry with documented technical owner, credential scope, maximum transaction authority, and credential expiry schedule?

P2 + NHI not registered → **DEPLOYMENT BLOCKED for E2 systems. NHI registry entry mandatory. Ephemeral task-scoped tokens must replace static API keys.**   P2 + NHI registered → document NHI registry ID.   P0/P1 → confirm least-privilege at P4.

🚫 P2 Gate

P4

Has the principle of least privilege been verified — is the agent's active credential scope the minimum required to perform its defined tasks, and no more, at any point in its execution lifecycle?

YES — documented least-privilege review within past 6 months → record review date in AI Registry.   NO → **Least-privilege gap. Credential scope must be reviewed and reduced before deployment.**

Least Privilege

G

G — Goal Adherence & Drift Tolerance (E1 and E2 systems)

Evaluates prompt injection resilience, goal drift in long-horizon workflows, and containment controls

4 Questions

G1

Has this agentic system been tested for prompt injection — including attempts via external data sources, retrieved documents, API responses, tool call results, or user-supplied content the agent processes as part of its workflow?

YES — tested, results documented, findings remediated → **G0/G1 score supported. Document test methodology and date.**   NOT tested → **G2 flag. Prompt injection testing mandatory before production for any E1/E2 system. DEPLOYMENT BLOCKED for E2.**

🚫 G Injection

G2

For long-horizon or multi-step workflows: has the system been tested for goal drift — where the agent's behaviour progressively diverges from defined objectives over extended execution cycles or long sessions?

Tested and confirmed drift-resistant (KV cache pinning, memory distillation, or equivalent) → **G0/G1 confirmed. Document control mechanism.**   Not tested or known to drift → **G2 flag. Goal drift testing mandatory. E2 systems: additional deployment block.**

G Goal Drift

G3

Are there active context management controls — such as KV cache attention pinning, episodic memory distillation, or structured reasoning constraints — preventing context pollution and infinite loop traps?

Controls implemented and documented → supports G0 or G1.   No controls → **G escalation. Implement context management before high-stakes production deployment.**

G Context Ctrl

G4

Is there a documented, tested human kill-switch — a named individual with authority and direct technical ability to halt all agent execution immediately, at any time, without requiring the agent's co-operation? (Gate B)

YES — tested, named authority documented, last test within 6 months → record in AI Registry.   NO → **DEPLOYMENT BLOCKED for all E2 systems. E1 systems: required with documented test evidence on file.**

🚫 B Kill-Switch

A

A — Goal & Objective Autonomy (E1 and E2 systems) · NEW v2.2

Evaluates whether the agent can deliberately change its own objective — distinct from involuntary drift (G)

3 Questions

A1

Can this agent deliberately change, replace, or rewrite its own top-level objective at runtime — as opposed to merely executing toward a fixed goal or drifting from it involuntarily?

Fixed objective; cannot alter its assigned goal → **A0.**   Bounded re-prioritisation within an approved, enumerated sub-goal set → **A1.**   Can formulate, replace, or rewrite its own top-level goal at runtime → **A2.**

A Score

A2

\[A2 systems\] Is there a documented objective-bounding control — a hard constraint at infrastructure or policy-engine level that prevents the agent from adopting goals outside an approved envelope, independent of its own reasoning?

YES — objective-bounding control documented and enforced outside the model → record reference in AI Registry.   NO → **DEPLOYMENT BLOCKED. Self-directed goal change without an external bounding control is not permitted for any production system.**

🚫 A2 Gate

A3

Is every objective change — adoption, replacement, or rewrite of a goal — logged with its trigger and reasoning chain in tamper-evident storage, so that an auditor can reconstruct why the agent's objective changed?

YES — objective-change logging operational and tamper-evident → record in AI Registry.   NO → **Objective-change audit gap. Required before any A1/A2 system enters production.**

A Audit

M

M — Multi-Role Dynamics & State Tracking (E2 systems only)

Evaluates runtime role switching, identity governance, and supervisor oversight of dynamic state transitions

3 Questions

M1

Does this agent change its role, persona, system prompt, or permission scope at runtime during a session — either by internal logic or in response to external instructions?

No role switching — static identity hardcoded at config → **M0.**   Bounded switching within predefined state charts under supervisor oversight → **M1.**   Unbounded switching — dynamically alters identity, role prompts, and permission scope (objective change is scored separately under A) → **M2.**

M Score

M2

\[M1/M2 systems\] Are all valid role transitions mapped in a documented state chart, with a human supervisor capable of reviewing and auditing all transitions that occurred in a given session?

YES — state chart documented and supervisor review process in place → M1 score supported.   NO (M2 unbounded) → **M2 confirmed. For H4 profiles: containment controls mandatory. Document role-switching frequency metric per session.**

M State Chart

M3

Is the Frequency metric tracked — the number of distinct system-prompt shifts or role changes executed per session — and is there an alert threshold that triggers human review?

YES — metric defined, threshold set, and alerting operational → document threshold in AI Registry.   NO → **Define and instrument this metric before H4-profile deployment. M2 systems without this metric cannot be adequately governed.**

M Frequency

O

O — Collective Orchestration & Composition Volatility (E2 systems only)

Evaluates how much of the agent set and routing is fixed vs. runtime-determined, plus A2A authentication, ecosystem integrity, and cascade vulnerability

4 Questions

O1

How is this system's agent set and its task routing determined — at configuration time, or at runtime? Consider both *which agents exist* and *which agent handles a given task*.

Single agent; no A2A communication → **O0.**   Fixed, enumerable agent set with deterministic routing, both set at configuration → **O1.**   Fixed enumerable set, but which agent handles a task is decided at runtime → **O2.**   The agent set itself changes at runtime — spawning, discovery, or decentralised negotiation with non-enumerable agents → **O3.** *Where unclear whether membership can change at runtime, score O3.*

O Score

O2

\[O1–O3 systems\] Is Agent-to-Agent (A2A) authentication implemented cryptographically — signed message passing, challenge-response, or equivalent — rather than trust based on system prompts alone?

YES — cryptographic A2A auth documented and operational → score supported.   NO → **DEPLOYMENT BLOCKED for O2–O3 systems. Trust-based-only A2A is unacceptable for production multi-agent orchestration.**

🚫 A2A Auth

O3

\[O2–O3 systems\] Has the multi-agent system been assessed for emergent collective risks — including agent collusion, competitive deadlocks, and viral instruction cascades where a compromised upstream instruction corrupts downstream agents?

Assessed and documented → O score maintained; record assessment reference.   NOT assessed → **G2/O3 flag. Collective behaviour assessment mandatory. O2–O3 systems without completed assessment → DEPLOYMENT BLOCKED.**

🚫 Cascade Test

O4

Are all external APIs and tool registries called by this agent — or by its sub-agents — rate-limited, verified against an allow-list, and monitored for anomalous outbound call patterns?

YES — all integrations documented; allow-list enforced; rate limits operational; outbound monitoring active → record Ecosystem Trust Score (ratio of verified to unverified integrations).   NO → **Ecosystem Integrity gap. Allow-list and rate limiting required before production multi-agent deployment.**

Ecosystem Integrity

Section 07

Score Matrix & Validation Reference

The compact scoring grid below is the at-a-glance reference for all eight profiles. The detailed, per-profile sign-off checklist (38 questions across H1–L1) has been moved to a companion document — it is long-form working material for deployment sign-off, not blueprint content.

**📋 Validation Checklist (companion document):** all 38 per-profile sign-off questions — FRIA, kill-switch testing, NHI registry, A2A authentication, drift testing, and more — for H1–H4, M1–M3, and L1. [OPEN CHECKLIST →](CDLERs_v2.2a_Validation_Checklist.html)

| Profile                        | Primary Dimensions |     |     |      | Supporting Dimensions |     |      |      | Agentic Dimensions |     |     |     |     | Deployment Gates |     |        |     | AB ★ |
|--------------------------------|--------------------|-----|-----|------|-----------------------|-----|------|------|--------------------|-----|-----|-----|-----|------------------|-----|:------:|-----|------|
|                                | C                  | L   | D   | E ⚡ | I ⚡                  | T   | F    | R    | P                  | G   | A ★ | M   | O   | X                | B   |   AB   |     |      |
| 🔴 H1 — Sovereign Impact       | 0–2                | 0–2 | 0–2 | 0–2  | 2                     | 1–2 | 0–1  | 1–2  | 0–2                | 0–2 | 0–2 | 0–2 | 0–3 | !                | !   |  0/1   |     |      |
| 🔴 H2 — Customer-Facing Gen AI | 2                  | 2   | 2   | 2    | 1                     | 2   | F1   | R2   | 1                  | 1   | 0   | 0   | 0   | !                | !   | AB-1 ★ |     |      |
| 🔴 H3 — Integrated Auto.       | 1                  | 2   | 2   | 2    | 1–2                   | 1   | F0–1 | R1–2 | 1–2                | 1   | 0–1 | 0–1 | 0–2 | !                | !   |  0/1   |     |      |
| 🔴 H4 — Multi-Agent Orch. ★    | 1–2                | 2   | 1–2 | 2    | 2                     | 1–2 | F0–1 | R1   | 2                  | 2   | 1–2 | 2   | 3   | !                | !   |  0/1   |     |      |
| 🟡 M1 — Functional Support     | 0                  | 1   | 2   | 1    | 0                     | 1   | F0–1 | R1   | 0–1                | 0   | 0   | 0   | 0   | E                | E   |  0/1   |     |      |
| 🟡 M2 — Internal R&D           | 0                  | 0–1 | 0–1 | 0–1  | 0                     | 1   | F0   | R1   | 0                  | 0   | 0   | N/A | N/A | E                | N/A |   0    |     |      |
| 🟡 M3 — Supervised Agentic ★   | 0–1                | 1   | 1–2 | 1–2  | 1                     | 1   | F0–1 | R1   | 1                  | 1   | 0–1 | 0–1 | 0–2 | E                | !   |  0/1   |     |      |
| 🟢 L1 — Productivity Tools     | 0                  | 0   | 0   | 0    | 0                     | 0–1 | F0   | R0   | N/A                | N/A | N/A | N/A | N/A | ✓                | N/A |   0    |     |      |

★ = New in v2.0 (A new in v2.2)  \|  ⚡ = Independent HIGH-tier trigger dimension — **note v2.2a: I is now an independent trigger alongside C/L/D/E**  \|  B is N/A for E0 systems  \|  **AB column:** AB-1★ = auto-assigned (mandatory); 0/1 = declared based on G7 assessment; 0 = AB-0 confirmed  \|  Scores shown as ranges indicate variability within profile; worst-case determines tier. **H1's full-range C/L/D/E reflects that it is reachable via I2 alone, independent of the other primary dimensions.**

Section 08

Mapping to Major Frameworks — incl. Gartner Agentic AI Coverage

The full crosswalk — every CDLERs dimension, gate, and metadata flag mapped against NIST AI RMF, ISO/IEC 42001, the EU AI Act, GSMA, and OWASP LLM Top 10, plus explicit verification against Gartner's AI Agent tiers and the Agentic AI emergent-agency paradigm — has been moved to a companion document. It is reference material consulted occasionally, not blueprint content reviewed on every classification run.

**🗺 Framework Mapping (companion document):** full NIST / ISO 42001 / EU AI Act / GSMA / OWASP crosswalk table, plus the Gartner Agentic AI Coverage verification (8/8 concepts covered). [OPEN MAPPING →](CDLERs_v2.2a_Framework_Mapping.html)

Editorial Record

Summary of Changes — v1.0 (ADLERS-8) → v2.0 → v2.2a → v2.3 → v2.3a → v2.3c → v2.4 → v2.4A

**v2.4A — Naming & MCP Control (this release, 18 Nov 2026):** (1) **Agentic Pattern Ladder** (was Agentic Scenario Ladder) — pattern IDs AP-0 to AP-7 added; the IDs are labels, not a risk order (AP-6 can be E1 Medium while AP-5 is always High); the two rows that named an internal application and two vendor frameworks are renamed to neutral descriptions: AP-3 is now “Fixed orchestration — orchestrator + fixed agents” and AP-4 is now “Dynamic routing — runtime selection, fixed agent set”. Scores and discriminators unchanged. (2) **CDLERS-POL-003 v2.4A** — Separation Test criteria S1–S5 renamed ST-1–ST-5 (clashed with lifecycle-stage flag S0–S3) and Composite escalators E1–E4 renamed ESC-1–ESC-4 (clashed with execution levels E0–E2). Codes only; no rule changes. (3) **Control Catalogue v2.4A** — new control **E1-MCP** (MCP server and tool-endpoint access, MANDATORY at E ≥ E1 where META-001 INT.004 = Yes; upward); agentic dimension headers aligned to their full v2.4 names; profile views (Section B) and principle cross-reference (Section C) recomputed from the master table; version stamp and back-link corrected. No dimension, profile, gate or scoring rule changed. Full record: CDLERS-EDL v2.4A (EDL-2.4A-01 to EDL-2.4A-09).  
  
**v2.4 — AIGC Plain-Language Universal Gate:** adopts the AI Governance Committee's plain-language wording for Universal Gate questions G4–G7, dispositioned in CDLERS-PFR-001 and recorded as EDL-2.4-01 to EDL-2.4-17. Wording is CelcomDigi-localised (IDD, DPIA, CDDA named in G6); an organisation-neutral open-source rendering is deferred (EDL-2.4-01). **Boundary changes:** T0 becomes the bare-model case — any plugin, tool, or RAG source moves a system to T1 (EDL-2.4-07, upward); the DPA is removed as a T-condition and T2 trigger in favour of named local review gates (EDL-2.4-08, downward); suggest-only systems move from E1 to E0 under the AIGC E1 wording (EDL-2.4-03, downward). **EDL-2.4-03 and EDL-2.4-08 are downward corrections and require AI Tech Task Force adjudication before v2.4 is ACTIVE.** T-level text in deep-dive questions H9 and M6 is aligned to the new boundary; no other deep-dive wording changes (deep-dives not yet reviewed by AIGC). Metadata schema mirrors META-001 v1.1 (Sponsoring Division / Department). No dimension added or removed; no control added or removed.  
  
**v2.3c — Known-Findings Remediation:** corrects 4 of 16 findings from the citation/hallucination review: adds I badge to P1 (Safety & Reliability) and I+A badges to P4 (Human Accountability) in the Five Governing Principles, matching what Section C's control-to-principle evidence already implied; clarifies the D2-in-Medium exception (M1/M3) as deliberate, not contradictory; corrects the AB-1 scope claim to match E1-AB's actual E≥E1 trigger, flagging the E0 gap as open rather than silently overstating coverage. Companion Control Catalogue (v2.3c) separately resolves the F/R aggregation-rule ambiguity (decreed cumulative) and the O2-CASCADE layer mislabel (Post-Implementation → Deployment Gate); X-gate specificity was found already satisfied by the v2.3b gate-row addition, requiring no further edit. **6 findings explicitly deferred and footnoted, not silently dropped** (AIIA scoping, data-lineage/v1 orphans, availability-attack gap, IMDA MGF gap, shadow-AI discovery gap, FRONTIER discriminating-power question) — see the companion review record for full disposition of all 16. **Draft pending core-reviewer, Corporate Comms/Brand, and Axiata Group sign-off — not yet published.**  
  
**v2.3a — Assessment Authority:** adds §03b defining who is authorized to complete each assessment stage — Business/System Owner self-serve for the Universal Gate; mandatory AI Tech Task Force (one of Rachelle/IT, Alan/AI, Nur Yasmin/Privacy, Azmirul/Security) for any deep-dive gate question; Task Force mandatory with no Owner-only path for the Agentic Block (E≥E1). Closes a gap where sign-off authority was documented but assessment-execution authority was not. No dimension, control, or trigger changes.  
  
**v2.3 — Citation & Hallucination Closure:** adds the GROUNDED metadata flag (question G6b), amends the Universal Gate \[R\] question from one compressed question into three explicit legs, adds deep-dive questions H13b, H17 (High tier) and M4b (Medium tier). Zero new scored dimensions — 13 unchanged. Full rationale in the companion delta specification.

| Element                  | Type    | What it closes                                                                                                 |
|--------------------------|---------|----------------------------------------------------------------------------------------------------------------|
| **G6b — GROUNDED flag**  | NEW     | No prior question established whether outputs must be corpus-grounded — left citation controls with no trigger |
| **\[R\] Universal Gate** | AMENDED | Single compressed question allowed a partial-truth "yes"; split into 3 independently-recorded legs             |
| **H13b**                 | NEW     | H13's explainability leg never named citation as an acceptable form; nothing tested citation faithfulness      |
| **H17**                  | NEW     | High tier had no production monitoring-plan question; Medium's M7 had no High-tier counterpart                 |
| **M4b**                  | NEW     | R1-ACC's benchmark obligation had no Medium-tier verification question at all                                  |

**Letter-rename note (applies throughout v2):** The v1 dimension **A (Audience & Exposure)** was relettered **C (Customer Reach)**, and the v1 dimension **C (Criticality & Reversibility)** was relettered **I (Irreversibility)**. The definitions are unchanged; only the letters moved. The dimension-comparison table below uses the original v1 letters (A, C) in its left column for historical traceability — these correspond to today's C and I respectively.

Strict editorial comparison of every dimension, profile, gate, and structural element. Changes are classified as: **NEW** (did not exist in v1), **REDESIGNED** (existed in v1 but materially changed in v2), **RETAINED** (unchanged in substance), or **REMOVED** (existed in v1 but not in v2).

Dimension-by-Dimension Comparison

| Dim | Name                                  |       In v1?       |        In v2?         | Status     | Editorial Note                                                                                                                                                                                                                                                                                                              |
|-----|---------------------------------------|:------------------:|:---------------------:|------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| A   | Audience & Exposure                   |       ✅ Yes       |        ✅ Yes         | RETAINED   | Definition unchanged. A0/A1/A2 levels identical. Correctly carries no NEW badge.                                                                                                                                                                                                                                            |
| L   | Decision Impact                       |       ✅ Yes       |        ✅ Yes         | RETAINED   | L0/L1/L2 definitions unchanged. Correctly carries no NEW badge.                                                                                                                                                                                                                                                             |
| D   | Data Sensitivity                      |       ✅ Yes       |        ✅ Yes         | RETAINED   | D0/D1/D2 definitions unchanged. Correctly carries no NEW badge.                                                                                                                                                                                                                                                             |
| E   | Execution Capability                  |       ✅ Yes       |        ✅ Yes         | ENHANCED   | Core E0/E1/E2 levels retained. In v2, E now acts as an **agentic gateway** — E ≥ E1 activates the P·G block; E2 activates M·O. This gateway role did not exist in v1.                                                                                                                                                       |
| C   | Criticality & Reversibility           |       ✅ Yes       |        ✅ Yes         | RETAINED   | C0/C1/C2 definitions unchanged. Correctly carries no NEW badge.                                                                                                                                                                                                                                                             |
| S   | System Scope                          |  ✅ Yes (scored)   | ⚠ Yes (metadata only) | REDESIGNED | **Significant change:** In v1, S was a scored dimension (S0–S2) included in profile assignment. In v2, S is demoted to a metadata-only registry field — it no longer contributes to tier or profile scoring. The S0/S1/S2 values are preserved for operational context only. **Badge correction applied to this document.** |
| F   | Fairness & Bias Gate                  | ✅ Yes (new in v1) |        ✅ Yes         | RETAINED   | F was introduced in v1 (marked "★ New" there). F0/F1/F2 unchanged in v2. Correctly carries no NEW badge in v2 — it is not new to this version.                                                                                                                                                                              |
| R   | Reliability & Output Quality          | ✅ Yes (new in v1) |        ✅ Yes         | RETAINED   | R was introduced in v1 (marked "★ New" there). R0/R1/R2 unchanged in v2. Correctly carries no NEW badge in v2.                                                                                                                                                                                                              |
| T   | Third-Party & Supply Chain Risk       |       ❌ No        |        ✅ Yes         | NEW ✓      | **Correctly NEW.** No T dimension existed in v1. The original V2 labelled this "NEW · REVISED" which was an error — "REVISED" implies a prior version to revise. **Badge corrected to NEW in this document.** Covers DPA posture, plugin control, model version pinning, and vendor data handling.                          |
| P   | Privilege Delegation & Identity       |       ❌ No        |   ✅ Yes (agentic)    | NEW ✓      | Correctly NEW. Agentic dimension activated when E ≥ E1. Covers NHI credential management, delegation chains, and sub-agent spawning risk.                                                                                                                                                                                   |
| G   | Goal Adherence & Drift                |       ❌ No        |   ✅ Yes (agentic)    | NEW ✓      | Correctly NEW. Agentic dimension activated when E ≥ E1. Covers long-horizon drift, context pollution, and reasoning decay risk.                                                                                                                                                                                             |
| M   | Multi-Role Dynamics                   |       ❌ No        |   ✅ Yes (E2 only)    | NEW ✓      | Correctly NEW. E2-only agentic dimension. Covers runtime role switching, state charts, and identity governance for agentic systems.                                                                                                                                                                                         |
| O   | Collective Orchestration & Ecosystem  |       ❌ No        |   ✅ Yes (E2 only)    | NEW ✓      | Correctly NEW. E2-only agentic dimension. Covers A2A authentication, cascade vulnerabilities, and multi-agent ecosystem integrity.                                                                                                                                                                                          |
| X   | Adversarial Security Testing Gate     |       ❌ No        |     ✅ Yes (gate)     | NEW ✓      | Correctly NEW. Universal deployment gate (Medium + High tier). Requires structured AI red-team programme and OWASP LLM Top 10 baseline before deployment.                                                                                                                                                                   |
| B   | Runtime Monitoring & Kill-Switch Gate |       ❌ No        | ✅ Yes (agentic gate) | NEW ✓      | Correctly NEW. Agentic-only deployment gate (E ≥ E1). Requires real-time anomaly detection, tested kill-switch, MTTD \< 30 min, and circuit breakers.                                                                                                                                                                       |

Risk Profile Changes — v1 (6 Profiles) → v2 (8 Profiles)

| Profile | Name                          |   In v1?    | Key Changes in v2                                                                                                                                                                                                                                                                                                       |
|---------|-------------------------------|:-----------:|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| H1      | Sovereign & Critical Impact   |   ✅ Yes    | Retained (renamed from "Sovereign & Critical Agent" in v2.2a — see below). Score signature expanded from ALDE·CS·FR (v1: A2·L2·D2·E2·C2·S2·F1·R2) to include T1–2, P2, G2, M1–2, O1–3 agentic dimensions. v2.2a: I2 made an independent HIGH-tier trigger, reachable without E2. NHI Registry and B gate now mandatory. |
| H2      | Customer-Facing Generative AI |   ✅ Yes    | Retained. AB-1 flag now auto-assigned (new in v2). T2 supply chain flag reflects frontier model dependency. FRONTIER label retained. P1/G1 agentic scores added. X gate mandatory.                                                                                                                                      |
| H3      | Integrated Automation         |   ✅ Yes    | Retained. S2 score removed (S now metadata). T1 supply chain dimension added. Agentic P·G scores added. X + B gates now applicable. Audience changed from A0 (v1) to A0–A1 range in v2.                                                                                                                                 |
| H4 ★    | Multi-Agent Orchestration     | ❌ No — NEW | **New profile introduced in v2.0.** Captures multi-agent systems with E2 full autonomy, P2 deep delegation, M2 unbounded role-switching, and O2 decentralised ecosystem risk. Requires A2A cryptographic auth and cascade risk assessment.                                                                              |
| M1      | Functional Support            |   ✅ Yes    | Retained. S1 score removed (S metadata). T1 supply chain added. X gate (exempt-exempt if Low but required for Medium). Agentic P0/G0 scores added where E ≥ E1 applies. AB flag now declared.                                                                                                                           |
| M2      | Internal R&D                  |   ✅ Yes    | Retained. S0 removed as score. T1 added. Sandbox environment confirmation now explicit gate question (M10). X gate required. B gate N/A (E0/E1 with no live agentic deployment).                                                                                                                                        |
| M3 ★    | Supervised Agentic            | ❌ No — NEW | **New profile introduced in v2.0.** Captures supervised agentic assistants (E1–E2) that operate with human-in-the-loop approval at the action level but may use real data (D1–D2). Requires B gate. Bridges gap between M2 sandbox and H3 enterprise automation.                                                        |
| L1      | Productivity & General Tools  |   ✅ Yes    | Retained. S0–S1 removed as score. T0–T1 added. AB flag must now be declared (AB-0 expected for L1 systems — if AB-1 applies, re-assess tier). X gate: pass with standard testing. B gate: N/A.                                                                                                                          |

Structural & Editorial Changes — v1 → v2

Navigation

- ✅ v1: No changelog section in nav
- ✅ v2: Changelog section added to left nav (this section)
- ✅ v2: Agentic PGMO block given dedicated nav item
- ✅ v2: Gartner framework mapping section added

Metadata & LLM Registry

- ✅ v1: No top-level metadata banner
- ✅ v2: Metadata banner moved to top (Framework · System · LLM Model · Edition · Status)
- ✅ v2: LLM model version declaration added as mandatory registry field
- ✅ v2: Model version pinning required for H-tier systems

Scoring Architecture

- ✅ v1: 8 scored dimensions (A·L·D·E·C·S·F·R)
- ✅ v2: 12 scored dimensions (+ T·P·G·M·O, −S)
- ✅ v2: S demoted from scored to metadata-only
- ✅ v2: 4 deployment gates (F·R·X·B vs v1: F·R only)
- ✅ v2: AB metadata flag introduced (Gartner emergent agency)

Badge Corrections Applied

- 🔧 T: "NEW · REVISED" → corrected to "NEW" (nothing to revise)
- 🔧 S: Unlabelled → labelled "REDESIGNED v2.0 — was scored in v1"
- ✅ F, R: Correctly carry no NEW badge (introduced in v1, retained in v2)
- ✅ P, G, M, O, X, B, H4, M3, AB: All correctly badged NEW

v2.2 → v2.2a Correctness Release

A correctness patch, not a capability addition. Triggered by the observation that H1's own Core Risk text (national security, life safety, critical infrastructure) does not require autonomy, while its gating logic did.

- **FIXED — Universal Gate now scores I independently:** the tier rule was "any C2, L2, D2, or E2 → HIGH," which meant a non-agentic, human-reviewed, internal-only system could score I2 (irreversible / life-safety / critical-infrastructure harm) and still never reach High tier — because I was a supporting dimension only consulted *after* tier assignment. The rule is now "any C2, L2, D2, E2, **or I2** → HIGH." The G5 question (where I is scored) now triggers escalation directly instead of merely "refining the profile."
- **FIXED — Medium-tier deep-dive safety net (new question M1b):** the Medium-tier path had zero questions about irreversibility or consequence severity, so a system that slipped past the Universal Gate on a borderline answer had no second chance to be caught. M1b asks the worst-case-failure question directly and re-tiers to HIGH on I2, mirroring the existing D-recheck pattern at M1.
- **RENAMED — H1 profile:** "Sovereign & Critical Agent" → "**Sovereign & Critical Impact**." Tag, Core Risk, and Classification Criteria rewritten so I2 alone is sufficient — C/L/D/E criteria are now explicitly conditional ("if also fully autonomous," "if also public-facing"), not co-requirements. Score signature widened to C0–2·L0–2·D0–2·E0–2·I2 to reflect both reachability paths. A non-agentic Telco Example added. H1's validation questions (H1b–H1e) are now marked E≥E1-only, with new question H1g covering the non-agentic path.
- **EDITORIAL — stale rename residue swept:** several chip labels and dimension tags left over from the A→C/C→I rename were found and corrected during this pass (Universal Gate overview chips, G1 question chip, Registry+Review chips, the second H1 deep-dive question, and the Section 08 score-matrix table, which was also missing the A agentic column entirely and still showed H4 at the pre-rescale O2). A missing `.sp-I` CSS class — meaning every profile's Irreversibility score pill had been rendering unstyled — was also added.
- **REBRAND — CDLERS → CDLERs:** stylised with a lower-case trailing "s" (plural framing). Applied consistently across all current and historical mentions; dimension letter codes (C·D·L·E etc.) are unaffected.
- **RESTRUCTURED — document split into a blueprint + two companion documents:** the 38 per-profile validation sign-off questions (Section 07) moved to `CDLERs_v2.2a_Validation_Checklist.html`, and the full NIST / ISO 42001 / EU AI Act / GSMA / OWASP crosswalk plus Gartner coverage table (Section 08) moved to `CDLERs_v2.2a_Framework_Mapping.html`. Both are linked from their original section locations and from a new banner near the top. This document retains the compact score-matrix grid and a summary card for each, keeping it a design blueprint rather than an operating manual.
- **ADDED — Section 10, Metadata Schema (high-level):** a condensed table/column/definition reference for the AI System Registry's metadata block — 50 fields across 7 groups (System Identity, Provenance, Hosting/Residency, Lifecycle, IT Control Coverage, Integration Surface, Commercial), sourced from CDLERs-META-001. Full AI Gap notes and attestation responsibilities remain in that standalone document; this is the at-a-glance version.
- **ADDED — companion: 13-Question Triage Screen:** an interactive rapid classifier (`CDLERs_v2.2a_Triage_Screen.html`), one question per dimension, escalation-only, three outcomes (Low provisional / proceed to full / stop-and-escalate). Funnels low-risk inventory in under a minute and routes everything else to full assessment.
- **ADDED — companion: Control Catalogue:** the dimension-triggered control set (`CDLERs_v2.2a_Control_Catalogue.html`) across three layers — Trust-by-Design, Secure-by-Design, Post-Implementation — with each control owned by a dimension-level trigger and traced to the governance principle it serves. Profile control sets are computed as the union of triggered controls, so they survive re-scoring. This is what makes each risk profile actionable rather than merely descriptive.

v2.0 → v2.2 Agentic Resolution Changes

- **DIMENSION COUNT — 12 → 13:** v2.0's 12 scored dimensions (C·D·L·E·I·T·F·R·P·G·M·O) become 13 with the addition of A. A 13-dimension orthogonality study (June 2026, summarised below) confirmed no two dimensions are reducible without losing a real-system distinction.
- **NEW — A (Goal & Objective Autonomy):** a fifth agentic dimension scoring whether an agent can *deliberately* change its own objective (A0 fixed / A1 bounded re-prioritisation / A2 self-directed rewrite). Activates at E ≥ E1 — earlier than M/O — because objective self-modification is risk-relevant before full execution capability. A2 carries a hard objective-bounding gate.
- **RE-SCALED — O (now Composition Volatility):** expanded 3→4 levels. O0 single agent · O1 fixed composition + deterministic routing · O2 fixed set + runtime selection · O3 runtime membership change (spawning / discovery / decentralised). This is the axis that separates a fixed orchestrator from dynamic selection from a self-spawning swarm — previously indistinguishable.
- **RELAXED — P (Privilege):** the old "spawns sub-agents → P2 regardless" override is removed. The *fact* of spawning now lives in O3; P scores credential *scope* only, so a well-architected spawner with per-agent ephemeral credentials can score P1 instead of being force-ceilinged to P2.
- **REWRITTEN — High-Tier multi-agent screen (H3 gate):** the single compound yes/no that force-escalated any orchestrator to H4 is replaced by a graduated O·M·P read — only O3, M2, or P2 reaches H4; bounded orchestrators (O1–O2 / M0–1 / P0–1) correctly remain H3. A separate A-screen flags self-directed goal change.
- **CLARIFIED — M:** "alters goals" removed from the M2 definition (goal change is now A); M covers identity, role-prompt, and permission switching only.
- **RENAMED — H2 profile:** "Advanced Frontier Model" → "Customer-Facing Generative AI" (behaviour-descriptive, model-agnostic). FRONTIER classification flag retained as a trigger mechanism.
- **FIXED — acronym box & scoring note:** the CDLERs mnemonic no longer mislabels R and S; the dangling letter-expansion fragment in the scoring rule is removed.
- **EDITORIAL — per-profile "Required Controls" chip blocks removed** from all eight profile cards; Telco Examples retained.

Differentiation Validation — Agentic Pattern Ladder

Each pattern now produces a distinct agentic signature on the axis that explains its risk. Score ranges reflect deployment variation; the bolded dimension is the discriminator. ★v2.4A: renamed from Agentic Scenario Ladder. Pattern IDs AP-0 to AP-7 are labels, not a risk order; tier comes from the scored signature. Names are organisation- and vendor-neutral.

|  ID  | Pattern                                              |  E   |    P     |    G     |   A    |   M    |   O    | Discriminator                                                |
|:----:|------------------------------------------------------|:----:|:--------:|:--------:|:------:|:------:|:------:|--------------------------------------------------------------|
| AP-0 | Single chatbot                                       |  E0  |    —     |    —     |   —    |   —    |   —    | No agentic dims; no AB-1                                     |
| AP-1 | Chatbot + tools                                      | E1–2 |   P0–1   |   G0–1   |   A0   |   M0   |   O0   | **E↑ + AB-1 auto-set**                                       |
| AP-2 | Autonomous research agent                            |  E2  |   P0–1   | **G1–2** |  A0–1  |   M0   |   O0   | **G** — long-horizon drift, single agent                     |
| AP-3 | Fixed orchestration — orchestrator + fixed agents    |  E2  |   P1–2   |    G1    |  A0–1  |   M0   | **O1** | **O1** — fixed composition                                   |
| AP-4 | Dynamic routing — runtime selection, fixed agent set |  E2  |   P1–2   |    G1    |  A0–1  |  M0–1  | **O2** | **O2** — runtime routing, fixed set                          |
| AP-5 | Dynamic role assignment                              |  E2  |   P1–2   |    G1    |  A0–1  | **M2** |  O1–2  | **M2** — unbounded role switching                            |
| AP-6 | Agent modifies goals                                 | E1–2 |   P1–2   |   G1–2   | **A2** |  M0–2  |  O0–2  | **A2** — self-directed goal change (gated)                   |
| AP-7 | Self-spawning agent swarm                            |  E2  | **P1–2** |    G2    |  A1–2  |  M0–2  | **O3** | **O3** — runtime membership; P graduates by credential scope |

13-Dimension Orthogonality Study (June 2026)

Tested whether any of the 13 scored dimensions could merge without loss, by finding a real system scoring high on one and low on the other for every plausible pair. Archetype-level correlation across the eight risk profiles (high-autonomy profiles score high on most agentic dimensions together) was excluded as evidence of redundancy — profiles sit on the diagonal of the space by design; the test that matters is whether real systems exist off that diagonal.

| Pair tested | High-X / Low-Y example                                                                    | High-Y / Low-X example                                                         | Verdict    |
|-------------|-------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------|------------|
| A · G       | Brittle summariser: drifts under long context (G2), cannot redefine its objective (A0)    | Well-pinned planner (G0) designed to rewrite its own goal (A2)                 | Orthogonal |
| F · R       | Accurate credit model that disadvantages a protected group (F2, R0)                       | Hallucination-prone QA bot with no demographic skew (F0, R2)                   | Orthogonal |
| I · L       | Agent posts internal Slack notes — executes directly (L2), fully reversible (I0)          | Tool only suggests a DB migration (L0) which, if applied, is irreversible (I2) | Orthogonal |
| M · O       | Single agent that unboundedly rewrites its own persona (M2), talks to no other agent (O0) | Fixed-role worker swarm that spawns new members at runtime (M0, O3)            | Orthogonal |
| P · G       | Long-horizon research agent on a personal credential (P0) that drifts badly (G2)          | Swarm on shared service credentials (P2) with strong drift controls (G0)       | Orthogonal |

No lossless merge was found across any tested pair, including P·G — the pair with the strongest archetype-level correlation. 13 is the irreducible scored-dimension count under the orthogonality criterion.

**Editorial Conclusion (v2.2a):** v2.0 correctly extended the v1 ADLERS-8 framework with four agentic dimensions, two gates, the T supply-chain dimension, the AB flag, and profiles H4 and M3. v2.2 closed the remaining agentic-differentiation gap: it added the **A** dimension as the explicit home for self-directed goal change, re-scaled **O** into a four-level composition-volatility axis, relaxed **P** to score credential scope rather than the fact of spawning, and replaced the compound H3 multi-agent override with a graduated O·M·P screen. **v2.2a is a correctness release**: it closes a coverage gap on the framework's most consequential profile — a non-agentic, human-reviewed system handling critical infrastructure could previously score Medium or Low and never be flagged, because I (Irreversibility) was excluded from the Universal Gate's tier-determining logic. I is now an independent HIGH-tier trigger, the Medium-tier deep-dive carries a safety-net re-check, and H1 is renamed "Sovereign & Critical Impact" to stop presupposing autonomy it never structurally required. The result is that every scenario on the agentic ladder resolves to a distinct, defensible signature, and the framework's most severe profile is reachable by the systems it was always meant to cover. **CDLERs v2.2a · CelcomDigi · Editorial review: June 2026.**

Section 10

AI System Registry — Metadata Schema (High-Level)

Scored dimensions (C·D·L·E·I·T·F·R·P·G·A·M·O) measure **what an AI system does** and how risky that behaviour is. The metadata block below records **what the system is, where it comes from, and what organisational controls already surround it** — cross-referenced from authoritative systems of record (CMDB, TPRM, IAM, BCM) rather than re-assessed independently. 51 fields across 7 groups (v2.4: +SYS.010 Sponsoring Division, per META-001 v1.1). Full field-level detail, AI Gap notes, and attestation responsibilities live in **CDLERs-META-001 (Registry Metadata Schema)** — this is the condensed reference.

REGISTRY-REF Pure cross-reference; no independent assessment ATTESTATION Owner confirms the record covers the AI-specific scenario GOV-META Governance-consequential — does not change tier/profile, but does change controls

Group A — System Identity & Ownership

Foundational identifiers, stable once registered.

| Field ID | Field Name (Column)         | Type | Classification | Definition                                                                                                                                                                                           |
|----------|-----------------------------|------|----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| SYS.001  | CDLERs Registry ID          | text | REGISTRY-REF   | Unique key, format CDLERs-{YYYY}-{NNN}; assigned at first registration, never reused.                                                                                                                |
| SYS.002  | System / Application Name   | text | REGISTRY-REF   | Canonical name; must match CMDB.                                                                                                                                                                     |
| SYS.003  | System Version / Release    | text | REGISTRY-REF   | Version under assessment; a major version change triggers mandatory re-classification.                                                                                                               |
| SYS.004  | Accountable Business Owner  | text | REGISTRY-REF   | Named individual who can commit the organisation on risk acceptance.                                                                                                                                 |
| SYS.005  | Technical Custodian         | text | REGISTRY-REF   | Named individual/team responsible for operational maintenance and incident response.                                                                                                                 |
| SYS.006  | Sponsoring Department ★v2.4 | text | REGISTRY-REF   | Department whose business this use case serves and which is accountable for its outputs and use — not the team building it (SYS.005). Child of SYS.010. Selected from the HR / cost-centre register. |
| SYS.007  | Cost Centre Code            | text | REGISTRY-REF   | For cost allocation and audit traceability.                                                                                                                                                          |
| SYS.010  | Sponsoring Division ★v2.4   | enum | REGISTRY-REF   | Division that owns the sponsoring department (e.g. Technology). Parent of SYS.006; captured before it. Selected from the HR / cost-centre register.                                                  |
| SYS.008  | Registration Date           | date | REGISTRY-REF   | Date of first CDLERs registration.                                                                                                                                                                   |
| SYS.009  | Last Re-classification Date | date | REGISTRY-REF   | Date of most recent completed scoring run; triggers review schedule.                                                                                                                                 |

Group B — Provenance & Sourcing Model

The single most consequential metadata group for AI risk — determines where liability sits.

| Field ID | Field Name (Column)                    | Type          | Classification | Definition                                                                                  |
|----------|----------------------------------------|---------------|----------------|---------------------------------------------------------------------------------------------|
| PRV.001  | Build / Buy / Outsource Classification | enum          | GOV-META       | Determines liability boundary and control surface. AI-EMBEDDED is the highest-opacity case. |
| PRV.002  | Model Provenance Classification        | enum          | GOV-META       | Determines X gate scope and model-update monitoring requirements.                           |
| PRV.003  | Foundation Model Provider              | text          | ATTESTATION    | Name of the provider, where applicable; required for supply chain mapping.                  |
| PRV.004  | Training Data — Org Data Used?         | boolean       | GOV-META       | If Yes, a data-use addendum is mandatory and triggers DPO review.                           |
| PRV.005  | Data-Use Addendum on File?             | boolean       | ATTESTATION    | Confirms the addendum is executed and current, when PRV.004 = Yes.                          |
| PRV.006  | IP — Output Ownership Confirmed?       | boolean       | ATTESTATION    | Confirms organisational ownership or permitted use of AI-generated outputs.                 |
| PRV.007  | Open-Source Licence Compliance         | enum + attest | ATTESTATION    | Licence compliance status for open-weight or fine-tuned models.                             |

Group C — Hosting, Residency & Tenancy

Determines data sovereignty obligations and the physical control boundary.

| Field ID | Field Name (Column)                        | Type    | Classification | Definition                                                                             |
|----------|--------------------------------------------|---------|----------------|----------------------------------------------------------------------------------------|
| HST.001  | Deployment Locus                           | enum    | GOV-META       | Where the system is hosted; determines audit access rights.                            |
| HST.002  | Primary Data Residency Region              | enum    | GOV-META       | Where data is stored/processed at rest; non-MY triggers PDPA cross-border review.      |
| HST.003  | Cross-Border Data Transfer Applicable?     | boolean | GOV-META       | If Yes, a PDPA cross-border transfer assessment must be on file.                       |
| HST.004  | Tenancy Model                              | enum    | REGISTRY-REF   | Single- vs multi-tenant; shared-compute requires isolation confirmation before H-tier. |
| HST.005  | Network Zone / Segmentation Classification | text    | REGISTRY-REF   | Confirms the system's exposure boundary.                                               |

Group D — Lifecycle Stage

Formal home of the S metadata flag — recognised as governance-consequential, not scored.

| Field ID | Field Name (Column)            | Type    | Classification | Definition                                                                                                                    |
|----------|--------------------------------|---------|----------------|-------------------------------------------------------------------------------------------------------------------------------|
| LCY.001  | Lifecycle Stage (S flag)       | enum    | GOV-META       | S0 Dev/Sandbox · S1 Bounded production · S2 Full production · S3 Decommissioning. S1→S2 triggers mandatory re-classification. |
| LCY.002  | Planned S1→S2 Promotion Date   | date    | REGISTRY-REF   | Forward-looking field enabling the governance calendar to schedule review.                                                    |
| LCY.003  | Original Go-Live Date          | date    | REGISTRY-REF   | Populated at S2; used to calculate time-since-last-assessment.                                                                |
| LCY.004  | Assessed Under RAM?            | boolean | GOV-META       | Flags Retrospective Audit Mode assessment; carries an accelerated review cycle.                                               |
| LCY.005  | Remediation Register Reference | ref     | ATTESTATION    | Tracks outstanding control gaps and target remediation dates, when RAM.                                                       |
| LCY.006  | RAM Risk Acceptance Sign-off   | text    | ATTESTATION    | Named approver and date for risk acceptance on RAM gaps.                                                                      |

Group E — Existing IT Control Coverage

Cross-references to controls conventional IT already owns — each field is a dual attestation.

| Field ID | Field Name (Column)                         | Type          | Classification | Definition                                                                                                  |
|----------|---------------------------------------------|---------------|----------------|-------------------------------------------------------------------------------------------------------------|
| ITC.001  | CMDB Configuration Item ID                  | ref           | REGISTRY-REF   | Primary cross-reference; must exist before registration can be completed.                                   |
| ITC.002  | BCM / DR Classification                     | enum + attest | ATTESTATION    | Criticality tier from the BCM register; confirm AI-specific failure modes are covered.                      |
| ITC.003  | RTO / RPO                                   | text          | REGISTRY-REF   | Stated recovery objectives from the BCM record.                                                             |
| ITC.004  | Change Management Coverage                  | enum + attest | ATTESTATION    | Whether prompt/model/RAG changes are in formal CAB scope — the most significant conventional-IT gap for AI. |
| ITC.005  | IAM / Access Management Record              | ref + attest  | ATTESTATION    | Confirms non-human identities (service accounts) are included in IAM coverage.                              |
| ITC.006  | Vulnerability Management / Patching Cadence | enum + attest | ATTESTATION    | Confirms the model-dependency stack is in patching scope.                                                   |
| ITC.007  | Conventional Security Assessment Status     | enum + attest | ATTESTATION    | VAPT status at the application layer; distinct from the X Gate.                                             |
| ITC.008  | TPRM Vendor Assessment Status               | ref + attest  | ATTESTATION    | Confirms model-update notification and subprocessor-chain coverage in TPRM review.                          |
| ITC.009  | DPIA / PDPA Processing Record Reference     | ref + attest  | ATTESTATION    | Confirms the DPIA names the AI component and covers inference-time data flows.                              |
| ITC.010  | Logging / SIEM Integration                  | enum + attest | ATTESTATION    | Confirms AI-specific logging (input/output pairs, behavioural traces) is in scope.                          |
| ITC.011  | Records Retention / Data Lifecycle Policy   | enum + attest | ATTESTATION    | Confirms retention/deletion obligations cover AI-specific stores (vector stores, eval sets).                |

Group F — Integration & Dependency Surface

Runtime connectivity; determines blast radius and whether the Sofia-pattern applies.

| Field ID | Field Name (Column)                     | Type    | Classification | Definition                                                                                               |
|----------|-----------------------------------------|---------|----------------|----------------------------------------------------------------------------------------------------------|
| INT.001  | Upstream Data Feeds                     | text    | REGISTRY-REF   | Systems supplying data; traces lineage, feeds D dimension accuracy.                                      |
| INT.002  | Downstream Write Targets                | text    | GOV-META       | Non-empty + L2/E≥E1 + customer systems-of-record → Sofia-pattern rule: separate registry entry required. |
| INT.003  | External API Connections                | text    | REGISTRY-REF   | Outbound calls to external endpoints; feeds the T dimension.                                             |
| INT.004  | MCP Servers / Tool Endpoints Registered | boolean | GOV-META       | If Yes, MCP Server Registry reference is mandatory (INT.005).                                            |
| INT.005  | MCP Server Registry Reference           | ref     | ATTESTATION    | Reference to the approved MCP server set, when INT.004 = Yes.                                            |
| INT.006  | Plugin / Extension Inventory            | text    | ATTESTATION    | Enumerates plugins/extensions; an undeclared addition is a silent scope change.                          |
| INT.007  | Agent-to-Agent (A2A) Interactions       | boolean | GOV-META       | If Yes, the O dimension must be scored and the H4 multi-agent screen applies.                            |

Group G — Commercial & Contractual

Supports procurement governance, vendor management, and renewal tracking.

| Field ID | Field Name (Column)                             | Type    | Classification | Definition                                                                      |
|----------|-------------------------------------------------|---------|----------------|---------------------------------------------------------------------------------|
| COM.001  | Contract / PO Reference                         | ref     | REGISTRY-REF   | Primary commercial reference.                                                   |
| COM.002  | Contract Expiry / Renewal Date                  | date    | REGISTRY-REF   | Schedules re-assessment ahead of renewal.                                       |
| COM.003  | Vendor Exit / Data Portability Confirmed?       | boolean | ATTESTATION    | Confirms data and model-artefact retrieval rights on contract termination.      |
| COM.004  | Model Update Notification Obligation Confirmed? | boolean | GOV-META       | If No, risk acceptance required — the contractual counterpart to ITC.004's gap. |
| COM.005  | SLA — Uptime / Availability Tier                | text    | REGISTRY-REF   | Vendor SLA; cross-check against ITC.003 RTO.                                    |

**Governance-consequential fields (GOV-META), at a glance:** PRV.001, PRV.002, PRV.004, HST.002, HST.003, HST.004, LCY.001, LCY.004, ITC.004, INT.002, INT.004, INT.007, COM.004 — these determine control applicability, escalation path, or review triggers even though none of them move the CDLERs tier letter or scored profile. Reviewed by AI Governance directly, not self-declared. Full consequence detail in CDLERs-META-001.
