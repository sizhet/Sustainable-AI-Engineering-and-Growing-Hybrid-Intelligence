# SPEC-001 — 5X Human–AI Engineering Governance

*An Adaptive Governance Protocol for Qualified Engineering Throughput, Human-Masterability and Intelligence Inheritance*

**Repository:** Sustainable AI Engineering and Growing Hybrid Intelligence (SAE-GHI)  
**Version:** v0.1.0  
**Date:** 2026-12-28  
**Status:** Proposed engineering specification; not an empirically validated standard.

![5X Rational Reference and Dual Engineering Spaces](../figures/Fig-004-5X-Rational-Reference-and-Dual-Engineering-Spaces.png)

## 1. Purpose and scope

This specification establishes a minimal governance protocol for human–AI teams developing evolving professional software, initially the Market Intelligence Framework (MIF). It governs the promotion of exploratory intelligence into maintained engineering assets, rather than limiting the rate at which AI may explore.

The 5X Rational Reference is an initial, revisable action anchor for qualified engineering productivity relative to a comparable historical baseline. It is neither a universal optimum nor a release requirement. A team may operate below or above it when evidence, risk and available understanding capacity justify doing so.

The protocol protects three co-growing assets: software, professional method intelligence, and the people capable of understanding, maintaining and evolving both.

Within this proposed specification, MUST denotes a required condition for claiming conformance, SHOULD a recommended default with documented exceptions, and MAY an optional mechanism. These terms do not imply legal or regulatory certification.

## 2. Governance invariants

1. Exploratory output MUST NOT become production authority merely because it was generated quickly or appears plausible.
2. Human and AI contributions MUST satisfy common acceptance standards appropriate to the responsibility and risk, irrespective of their internal working methods.
3. Every maintained responsibility MUST have an identifiable accountable human owner or authorized organizational role. AI may perform delegated work but does not replace accountability.
4. Required evidence, semantic correctness, safety and authorization MUST NOT be traded for throughput.
5. Changes MUST preserve traceability to the affected requirements, methods, interfaces and evidence at an appropriate granularity.
6. Qualified understanding and inheritance MUST be treated as deliverables, not assumed consequences of documentation.
7. Governance itself SHOULD evolve through controlled comparison and qualification.

## 3. Dual engineering spaces

| Space | Purpose | Permitted activity | Promotion boundary |
|---|---|---|---|
| High-Speed Exploration Space | Discover candidates | Alternative algorithms, code, tests, architecture, simulations and counterexamples | No implicit production authority |
| Governed Engineering Space | Maintain qualified assets | Approved implementation, integration, release and observation | Versioned acceptance and accountable authorization |

Exploration MAY operate at any technically and economically appropriate speed. Its outputs MUST be isolated from production credentials, protected data and live side effects according to risk. A candidate may be retained for later study without being accepted into the maintained system.

The qualification gate is a bidirectional learning interface: rejected candidates and failed tests return residuals to exploration; accepted candidates return evidence and applicable conditions to the method registry.

## 4. Common engineering lifecycle

| Stage | Minimum artifact | Acceptance question |
|---|---|---|
| PRD | Problem, users, intended outcome, constraints, acceptance criteria | Are we solving the right problem? |
| ERD | Engineering design, responsibility boundary, alternatives, dependencies, failure modes | Is the proposed structure appropriate? |
| Coding | Versioned change, tests, provenance, relevant method identity | Does implementation conform to the design? |
| Review | Independent challenge proportionate to risk, impact analysis, unresolved issues | What could be wrong beyond local correctness? |
| Validation | Reproducible evidence, baseline comparison where relevant, limitations | Does the change meet its declared conditions? |
| Release and observation | Authorization, version, recovery plan, monitoring and follow-up owner | Can the system safely inherit this change? |

PRD and ERD may be lightweight records for small changes; they need not be separate documents. The team MUST retain the relevant information. AI-generated reviews are useful but MUST NOT be treated as independent evidence merely because a different prompt or agent produced them. Independence may require separately implemented checks, held-out data, or a qualified reviewer.

## 5. Responsibility allocation

The team SHOULD allocate work by comparative advantage rather than by a fixed human-versus-AI division.

| Role | Primary responsibility |
|---|---|
| Domain owner | Professional semantics, applicability, risk and acceptance criteria |
| System architect | Cross-BU contracts, shared reference, integration and architectural intent |
| BU or method owner | Local understanding, evidence, maintenance and evolution |
| Human or AI contributor | Candidate design, implementation, tests and explanations |
| Qualified reviewer | Challenge assumptions, inspect evidence and identify residuals |
| Release authority | Accept or reject promotion and own operational consequences |
| Successor or learner | Demonstrate inheritance through supervised practice |

Small teams MAY combine roles, provided conflicts of interest and necessary independent checks are explicitly addressed. For critical changes, the author MUST NOT be the sole source of acceptance evidence.

## 6. Qualification gate

A candidate MUST be evaluated against seven perspectives:

| Perspective | Required evidence or decision |
|---|---|
| Purpose | Traceable requirement and acceptance criteria |
| Structural fit | BU responsibility, contracts, dependencies and impact scope |
| Comparative advantage | Reason for selection over relevant alternatives, proportionate to cost and risk |
| Correctness | Tests, invariants and domain-specific validation |
| Understanding | Demonstrated mastery by the responsible owner at the required granularity |
| Operational readiness | Resource limits, observability, failure handling and recovery |
| Authorization | Recorded decision by the appropriate accountable role |

Permitted decisions: ACCEPT, REVISE, RETAIN_EXPERIMENTAL, REJECT. Missing mandatory evidence prohibits ACCEPT. A conditional acceptance MUST identify its scope, expiry or requalification trigger, and restrictions; it cannot waive a mandatory safety condition.

## 7. Minimal code-piece qualification record

The following logical record is illustrative, not a mandatory serialization format. It may be represented by a pull request, issue, registry entry or linked evidence bundle.

```yaml
change_id: example-pattern-matching-042
status: proposed
purpose: improve matching under declared time-scale variation
structural_location: MIF.PatternMatching
input_output_contract: contract-reference
method: method-id-and-version
comparative_advantage: pending-controlled-comparison
dependencies: [metric-contract-version]
validation: pending
understanding_owner: assigned-human-role
evolution_boundary: experimental-only
rollback: last-qualified-version
```

The ten substantive fields are Purpose, Structural Location, Input/Output, Method, Comparative Advantage, Dependencies, Validation, Understanding Ownership, Evolution Boundary and Rollback. A team SHOULD reuse inherited evidence for unchanged structure only when its applicability remains established. Qualification granularity SHOULD follow the change impact and risk, not the number of lines or functions.

## 8. Human-Masterability

| Level | Demonstrated capability |
|---|---|
| L1 Readable | Navigate and interpret the relevant implementation |
| L2 Understandable | Explain purpose, semantics and interfaces |
| L3 Explainable | Explain method choice, assumptions, evidence and failure modes |
| L4 Maintainable | Diagnose and safely modify or recover the responsibility |
| L5 Evolvable | Compare alternatives and qualify a new method or structure |

These are proposed assessment anchors, not validated psychometric levels. Mastery may be distributed across owners; no individual must understand every line of a large system. The responsibility map MUST nevertheless cover cross-boundary semantics and integration.

For maintained professional BUs, the default target is L3 for responsible reviewers and L4 for maintenance owners, with L5 demonstrated by the team responsible for evolution. Lower targets may be justified for disposable exploration. Critical systems may require stronger domain-specific demonstrations.

Assessment SHOULD include explanation, prediction of change impact, diagnosis of an unfamiliar failure, and a controlled modification or recovery exercise. AI assistance MAY be used and recorded. Periodic exercises with reduced access to the original assistant can test continuity without implying that AI assistance is undesirable.

## 9. Understanding residual and intelligence debt

For a defined responsibility and observation interval, a candidate bookkeeping model is:

$$R_{t+1}=\max(0,R_t+G_t-A_t)$$

Here G is newly introduced understanding demand, A is qualified resolution of outstanding or new demand, and R is outstanding demand, measured in comparable units. Teams SHOULD maintain a residual register rather than assume that code volume measures understanding demand.

Record semantic, architectural, causal, validation, maintenance and inheritance residuals. Each record SHOULD include responsibility, evidence, severity, owner, next action and closure criterion. Critical unresolved residuals MUST block affected releases. Other residuals MAY be accepted within explicit risk budgets and review dates.

Intergenerational Intelligence Debt concerns future responsibility coverage, not just current understanding. A team SHOULD periodically identify responsibilities without qualified successors and arrange supervised inheritance exercises. The absence of a successor is a continuity risk, not a reason to artificially preserve inefficient manual work.

The residual equation is a simplified accounting anchor. It does not model forgetting, coupling, changing complexity or nonlinear learning; it is not a universal measurement standard.

## 10. Qualified engineering throughput and the adaptive 5X reference

Use a fixed evaluation horizon and comparable outcome definitions:

$$E_Q=\frac{\sum_i w_i q_i}{C_H+C_A+C_O},\qquad X_Q=\frac{E_{Q,AI}}{E_{Q,historical}}.$$

Here q_i is one for an accepted outcome and zero otherwise, w_i is its pre-agreed nonnegative value weight, and C_H, C_A and C_O are human, AI and other attributable costs in a common unit. Count each outcome once; include review, integration, rework and observed maintenance without double counting. Report delayed costs separately if the observation horizon cannot capture them. The ratio requires a positive comparable baseline.

Example (illustrative only): ten qualified outcome units per 100 cost units historically, versus fifty per 100 with AI, yields 5X. If additional attributable maintenance costs fifty units within the same horizon, the ratio becomes approximately 3.33X. Neither figure is empirical evidence.

Teams MUST report mandatory gate failures separately; high output cannot compensate for safety or correctness violations. SHOULD report throughput, total cost, result quality, residual trend, change impact, mastery coverage and recovery performance together.

At each review interval:

- If critical gates fail, suspend affected promotion regardless of X_Q.
- If residuals or maintenance burdens rise, reduce promotion rate or increase qualification capacity; exploration need not stop if safely isolated.
- If quality and understanding remain stable, test a controlled increase in the reference rate.
- If the target is unattainable under justified constraints, revise it rather than distort metrics.

This is a Growing Rational Reference in the sense of ERRI and GRI. The reference learns from practice. Minimal Threshold Evolution (MTE) is a lens for comparing the costs and future freedom of alternative paths, not a justification for choosing the cheapest immediate path.

## 11. Risk-sensitive governance

| Risk class | Default governance |
|---|---|
| Disposable exploration | Isolated execution, resource limits, no production authority |
| Low-impact internal utility | Lightweight contract, tests, owner and recovery path |
| Evolving business software | Full lifecycle traceability, integration tests and mastery coverage |
| Financial decision support | Domain review, temporal validation, uncertainty, auditability and explicit operational limits |
| Safety-critical or regulated system | Applicable external standards, independent assurance and formal authorization as required |

Classification MUST consider actual consequences, data sensitivity, privileges and downstream dependencies. This specification does not replace financial, security, safety or regulatory requirements.

## 12. MIF worked example: governed Pattern Matching evolution

Suppose a Pattern Matching BU uses an anchor-relative distance method. A candidate generated during exploration changes alignment across time scales.

1. Register the existing qualified method and its applicability conditions. Define the residual to be investigated.
2. Use the Parameter Learning Sub-Loop to test whether bounded parameter adaptation resolves the residual without changing method structure.
3. If insufficient, register candidate structural variants in the Method Learning Loop. Use Two-Ways CCC to identify common structure and directional residuals under declared perspectives.
4. Execute controlled delta experiments in the native numerical space. Keep training, tuning and held-out temporal evaluation separate. Control look-ahead, survivorship bias, transaction-cost assumptions where relevant, and repeated selection on test data.
5. Evaluate downstream score semantics, uncertainty, risk interfaces, runtime and state compatibility. A local matching improvement does not establish portfolio-level benefit.
6. Require the BU owner to explain the method, failure modes and recovery procedure. Record evidence and conditional inheritance in the Growing Method Differential Tree.
7. Promote only after authorization; retain the prior qualified version and compatible state recovery plan. Observe drift and downstream effects after release.

The example is a proposed experiment, not a report of actual financial results. Initial MVP deployment SHOULD use offline or simulated evaluation, not autonomous live trading.

## 13. Inheritance and growing responsibility

Every qualified change SHOULD preserve design rationale, method identity, applicability, evidence, known residuals and recovery knowledge. These are reusable intelligence assets rather than documentation for its own sake.

A Growing Responsibility Tree may progress from code-piece responsibility to method, BU, BU family, system and domain intelligence responsibility. Paths may branch; advancement depends on demonstrated capability rather than tenure. AI SHOULD amplify learning through candidate generation, counterexamples, guided experiments and explanation, while learners demonstrate transfer to unfamiliar tasks.

The successor's ability to perform a qualified change or recovery is stronger evidence of inheritance than merely receiving a document. Preserve provenance of human and AI contributions without requiring identical working styles.

## 14. Minimal adoption and conformance checklist

- [ ] Identify one maintained BU, accountable owner and risk class.
- [ ] Establish a comparable historical baseline and observation horizon.
- [ ] Separate exploration from governed promotion.
- [ ] Use common PRD/ERD, coding, review and validation records at appropriate granularity.
- [ ] Apply the seven-perspective qualification gate and record decisions.
- [ ] Maintain residual and responsibility coverage records.
- [ ] Demonstrate required Human-Masterability and recovery.
- [ ] Record qualified throughput and lifecycle costs without double counting.
- [ ] Run at least one controlled inheritance exercise.
- [ ] Review and revise the 5X reference using observed evidence.

A pilot MAY begin with one BU and existing version control, test infrastructure and issue tracking. No new platform is required. Conformance means satisfying applicable MUST requirements; completing the checklist alone is not proof of safety or effectiveness.

## 15. Validation and open research

Compare unrestricted candidate promotion, conventional human–AI review, and risk-sensitive dual-space governance under comparable task and resource conditions. Use the repository-wide B0–B4 architecture baselines where appropriate, but distinguish architecture effects from governance effects through within-architecture comparisons.

Evaluate GOV-H1 through GOV-H4 from SAE-GHI-003 and IG-H1 through IG-H4 from SAE-GHI-004. Record negative results, overhead, reviewer disagreement, delayed failures and task heterogeneity. A governance mechanism that consumes more resources without improving qualified outcomes or continuity should be revised or rejected.

Open residuals include calibrated understanding-demand units, mastery assessment reliability, appropriate review intervals, independent AI-assisted validation, long-horizon cost attribution and the conditions under which different reference rates are beneficial.

## 16. Repository relationships

- [Public 5X rational reference](../AI-CODING-5X-RATIONAL-REFERENCE.md)
- [MIF engineering guidance update](../MIF-ARCHITECTURE-AND-ENGINEERING-GUIDANCE-UPDATE.md)
- [SAE-GHI-002 — Code and Understanding Co-Growth](../papers/SAE-GHI-002-Code-and-Understanding-Co-Growth.md)
- [SAE-GHI-003 — 5X Governance](../papers/SAE-GHI-003-5X-Governance-and-Human-Masterable-Software.md)
- [SAE-GHI-004 — Intergenerational Intelligence](../papers/SAE-GHI-004-Human-AI-Engineering-and-Intergenerational-Intelligence.md)
- [SPEC-002 — UIC and Growing BU Plugin Contract](SPEC-002-Universal-Chassis-and-Growing-BU-Plugin-Contract.md)
- [SPEC-003 — MIF Hybrid Parameter and Method Learning](SPEC-003-MIF-Hybrid-Parameter-and-Method-Learning.md)
- [High Water Marks](../research/HIGH-WATER-MARKS.md)
- [Baselines and MVP Validation](../research/BASELINES-AND-MVP-VALIDATION.md)

Preserves HWM-01 through HWM-06 and connects HWM-10, HWM-11 and HWM-19. Relative links refer to the planned v0.1.0 repository and require release-time verification.

> Let high-speed intelligence expand the space of possibilities, and let qualified human–AI engineering determine what the system can responsibly inherit.
