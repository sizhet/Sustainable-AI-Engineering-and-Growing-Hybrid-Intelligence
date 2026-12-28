# MIF Architecture and Engineering Guidance Update

**Universal Intelligence Chassis, Growing BU Plugins and Governed Hybrid Method Learning**

SAE-GHI Research Relay Piece · v0.1.0 · 2026-12-28

**Status:** Proposed engineering guidance and research reference; not an implemented or validated system specification.

## 1. Purpose and inheritance

This document extends the Market Intelligence Framework (MIF) core architecture discussed on December 27, 2026. It preserves the distinction between professional problem solving, local Parameter Learning Sub-Loops and higher-level Method Learning. It adds sustainable Human--AI engineering governance, a candidate Universal Intelligence Chassis (UIC), growing Brain Unit (BU) plugins, heterogeneous native computing spaces and a program of comparative validation.

This is an additive design reference, not a replacement for the earlier core architecture. Exact interfaces and compatibility with that document must be reconciled during implementation. The objective is not maximum code generation or a universal financial prediction engine. It is a professional system whose methods, evidence, software and human understanding can grow together.

Read alongside [AI-Coding and the 5X Rational Reference](AI-CODING-5X-RATIONAL-REFERENCE.md).

## 2. Architecture at a glance

![Universal Intelligence Chassis](figures/Fig-005-Universal-Intelligence-Chassis.png)

The proposed architecture separates common infrastructure from professional intelligence responsibilities.

``` text
Human–AI engineering governance and authorization
                    |
Method intelligence: discovery, comparison, qualification, inheritance
                    | methods / evidence
Professional BUs: market data, events, metrics, patterns, scoring, risk,
                  portfolio, reference and response intelligence
                    | typed calls / results
Universal Intelligence Chassis: contracts, registry, execution, state,
                  observability, versioning, isolation and rollback
                    |
Native data, numerical engines, SI structures and learned models
```

These are logical responsibilities, not mandatory deployment tiers. A modular monolith is an appropriate initial implementation. Distributed services should be introduced only when measured isolation, throughput or operational requirements justify their cost.

## 3. A lightweight Universal Intelligence Chassis

The chassis is a candidate common backplane, not a container for all domain knowledge. It should provide the smallest stable set of services needed for qualified cooperation among BUs.

  -------------------------------------------------------------------------------------------------------------------------------
  Common service                      Responsibility
  ----------------------------------- -------------------------------------------------------------------------------------------
  Identity and registry               Universal Type and Name (UTN), versions, capability discovery and qualification status

  Calling and contracts               Typed inputs and outputs, semantic references, error handling and dependency declarations

  Execution                           Resource budgets, scheduling, cancellation and bounded retries

  State and data                      Explicit ownership, immutable evidence snapshots, access control and provenance

  Observability                       Calling traces, latency, failures, experiment identifiers and change impact

  Lifecycle                           Compatibility checks, staged activation, version pinning and rollback

  Qualification                       Common evidence interfaces and promotion gates, not a universal domain scoring function
  -------------------------------------------------------------------------------------------------------------------------------

Professional semantics, numerical methods, reference selection and domain-specific qualification remain with the responsible BU. Extract shared mechanisms only after repeated use demonstrates commonality. Two-Ways CCC can guide the comparison of common structures and residual differences; it does not by itself prove that extraction is economical.

## 4. Candidate professional BU map

  -------------------------------------------------------------------------------------------------------------------------------------
  BU                       Primary responsibility                                   Illustrative output
  ------------------------ -------------------------------------------------------- ---------------------------------------------------
  Market Data              Normalize and qualify time-stamped observations          Versioned observation snapshot

  Event Intelligence       Represent events and their temporal context              Event sequence and evidence

  Metric Intelligence      Construct and compare qualified metric perspectives      Metric-space representation

  Pattern Matching         Locate and compare candidate historical patterns         Ranked matches with residuals

  Scoring Intelligence     Evaluate alternatives under explicit criteria            Scores, uncertainty and rationale

  Risk Intelligence        Estimate exposures and stress scenarios                  Risk estimates and limitations

  Portfolio Intelligence   Compare feasible portfolio decisions under constraints   Candidate allocation, not automatic authorization

  Reference Intelligence   Maintain recognitive and generative references           Versioned reference and applicability

  Response Intelligence    Compare observed and reference responses                 Response residuals and candidate explanations

  Method Intelligence      Discover, compare, qualify and inherit methods           Qualified method lineage
  -------------------------------------------------------------------------------------------------------------------------------------

Parameter learning is a reusable responsibility that may be embedded within individual BUs or supplied by a shared service. It need not become a centralized bottleneck. These BU boundaries are provisional and may be split or merged as evidence accumulates.

## 5. From function plugins to growing BU plugins

![Growing BU Plugins and Structural Scaling](figures/Fig-006-Growing-BU-Plugins-and-Structural-Scaling.png)

Three levels of plugin maturity are proposed:

  ---------------------------------------------------------------------------------------------------------------------------------------------------------------
  Level                   Plugin type             Characteristics
  ----------------------- ----------------------- ---------------------------------------------------------------------------------------------------------------
  L1                      Function Plugin         Executes a bounded function under a stable contract

  L2                      Method Plugin           Exposes a method, applicability conditions, parameters and qualification evidence

  L3                      Growing BU Plugin       Maintains a governed method family, discovers residuals, proposes changes and inherits qualified improvements
  ---------------------------------------------------------------------------------------------------------------------------------------------------------------

L3 is a research objective, not a prerequisite for the MVP. Start with L1 and L2. A growing BU is not authorized to promote its own unverified changes into production.

Each BU contract should identify its responsibility, UTN and version, input/output semantics, native encoding and reference, method interface, state ownership, dependencies, qualification evidence, learning permissions and evolution boundaries. See [SPEC-002](specs/SPEC-002-Universal-Chassis-and-Growing-BU-Plugin-Contract.md).

Isolation requires more than a plugin API. Shared mutable state, hidden dependencies, inconsistent time semantics and uncontrolled external calls can defeat modularity. Use explicit ownership, least privilege, versioned contracts, bounded execution and independent integration tests. Measure change impact before claiming that plugins reduce side effects.

## 6. Preserve the two learning loops

![MIF Engineering and Intelligence Evolution](figures/Fig-010-MIF-Engineering-and-Intelligence-Evolution.png)

### 6.1 Local Parameter Learning Sub-Loop

For a fixed method version and qualified task context:

1.  Select an observation snapshot, reference, objective and parameter search space.
2.  Fit or adapt parameters using only authorized training observations.
3.  Evaluate on temporally separated validation observations, including costs and uncertainty where relevant.
4.  Compare against the incumbent parameter configuration and record the delta.
5.  Qualify, reject or defer the candidate configuration; retain reproducible evidence.
6.  Activate only under the applicable promotion policy; monitor and roll back if required.

A parameter update does not automatically constitute a new method. A change to the representation, objective, algorithm or applicability assumptions may instead require method-level qualification.

### 6.2 Method Learning Loop

1.  Observe a persistent performance, applicability or structural residual.
2.  Localize the affected method node, perspective, reference and task conditions.
3.  Retrieve the incumbent method and related qualified lineage.
4.  Generate candidate methods through human expertise, LLM proposals, SI decomposition or numerical discovery.
5.  Apply Two-Ways CCC to identify comparable common structures and directional residuals under explicit mappings.
6.  Run controlled delta experiments with comparable data, budgets and validation criteria.
7.  Qualify the candidate independently; record failures as well as successes.
8.  Inherit validated components conditionally, branch the Method Differential Tree, or retain the incumbent.
9.  Monitor subsequent outcomes and reopen residuals when conditions change.

Method Learning operates over addressable methods, not merely over textual descriptions of methods. A minimal method record should include identity, version, parent relations, applicability, representation, parameter schema, executable reference, evidence, qualification status and rollback target. Multiple inheritance relations may require a graph representation even when a differential tree is used for navigation.

### 6.3 Coordination and recursive growth

Parameter learning supplies evidence to method learning; method learning supplies qualified method versions and search boundaries to parameter learning. Neither loop should silently change the other's evaluation reference. Learning procedures themselves may later become method-learning objects, but recursive automation requires separate budgets, evidence and authorization.

See [SPEC-003](specs/SPEC-003-MIF-Hybrid-Parameter-and-Method-Learning.md) and [Pattern Matching BU Growth](examples/EX-001-MIF-Pattern-Matching-BU-Growth.md).

## 7. Hybrid intelligence and native computing

LLM, SI and conventional professional algorithms should cooperate through qualified responsibilities rather than being forced into one internal representation.

  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Mechanism                       Candidate responsibility                                                          Qualification boundary
  ------------------------------- --------------------------------------------------------------------------------- ---------------------------------------------------------------
  LLM                             Candidate discovery, semantic mapping, explanation, cross-domain transfer         Generated claims and code require evidence and review

  SI                              Structural localization, CCC comparison, residual decomposition, method lineage   Perspective and structural assumptions require validation

  Numerical/statistical engines   Estimation, optimization, simulation and risk computation                         Numerical accuracy, assumptions and out-of-sample performance

  Human specialists               Domain semantics, design intent, acceptance criteria and accountable decisions    Explicit review and documented authority
  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Keep market trajectories, metric spaces, graphs and numerical arrays in their native computing spaces where practical. Language is valuable for coordination and explanation, but translation into language is not a mandatory intermediate step. Cross-space mappings must declare units, time conventions, information loss and applicability.

The distinction between Capability Residual and Structural Residual is diagnostic: a weak candidate generator may need better learning or inference; a missing persistent method registry may need a different architecture. The distinction is not absolute. Future learned systems might internalize some currently explicit structures.

See [Intelligence Structural Misalignment](papers/SAE-GHI-011-Intelligence-Structural-Misalignment.md) and [Hybrid Intelligence and Architecture Evolution](papers/SAE-GHI-012-Hybrid-Intelligence-and-Architecture-Evolution.md).

## 8. Sustainable Human--AI engineering governance

![5X Rational Reference and Dual Engineering Spaces](figures/Fig-004-5X-Rational-Reference-and-Dual-Engineering-Spaces.png)

Adopt 5X as an initial, revisable reference for qualified engineering productivity, not a mandatory quota, measured optimum or limit on AI capability. High-speed exploration may generate many candidate implementations, methods and tests. Governed engineering accepts only qualified changes that the responsible team can understand, maintain and evolve.

Use common PRD, ERD, coding, review and validation standards for human and AI contributions. Preserve provenance even when coding style is indistinguishable. Senior engineers retain architectural responsibility; domain specialists qualify financial semantics; junior engineers receive meaningful learning opportunities; AI contributes according to demonstrated comparative advantage.

For material changes, require a purpose, structural location, contract, method rationale, dependencies, evidence, understanding owner and rollback boundary. Apply these requirements proportionately rather than demanding extensive paperwork for every function.

Track qualified throughput against a comparable historical baseline:

$$E_Q = Q/I, \qquad X_Q = E_{Q,AI}/E_{Q,baseline}.$$

Here Q denotes comparable accepted engineering outcomes and I denotes total engineering input under a declared accounting convention, including human effort, AI resources, review, rework and an appropriate maintenance observation window. Report quality and costs separately when aggregation is not defensible. Do not substitute lines of code for Q.

Understanding Residual is the gap between required and demonstrated understanding. Assess it through design walkthroughs, independent maintenance tasks, incident diagnosis and handover exercises. Persistent unresolved obligations may become Intelligence Debt. These are proposed operational concepts, not established universal metrics.

See [SPEC-001](specs/SPEC-001-5X-Human-AI-Engineering-Governance.md).

## 9. Financial evidence and operational safeguards

MIF must distinguish research results from deployable financial decisions. Record observation availability time, universe membership, corporate actions, missing data, transaction costs and execution assumptions. Prevent look-ahead and survivorship bias. Separate training, method selection and final evaluation; repeated searches over validation data require fresh evaluation or appropriate multiple-testing controls.

Use chronological walk-forward evaluation, regime-sensitive stress tests and uncertainty reporting. A historical improvement does not establish future profitability. Compare against simple domain baselines and document adverse outcomes. Keep live execution disabled in the research MVP. Any later deployment requires separate risk limits, authorization, monitoring, incident procedures and applicable compliance review.

A method may be qualified for one market, horizon or reference without being qualified for another. Qualification must be conditional and revocable.

## 10. Incremental engineering roadmap

  --------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Stage                         Deliverable                                                                    Exit evidence
  ----------------------------- ------------------------------------------------------------------------------ -------------------------------------------------------
  M0 --- Modular MVP            Versioned data, one Pattern Matching BU, simple scoring and evaluation         Reproducible baseline and explicit contracts

  M1 --- Parameter adaptation   Local parameter sub-loop and evidence records                                  Reproducible candidate comparison without leakage

  M2 --- Method learning        Small method registry, residual localization and controlled method branching   Qualified inheritance or documented rejection

  M3 --- Common backplane       Extract repeated registry, calling and lifecycle mechanisms                    Demonstrated reuse and bounded change impact

  M4 --- Qualified plugins      Replace or add a BU under versioned contracts                                  Compatibility, isolation and rollback tests

  M5 --- Growing BU society     Multiple cooperating BUs with bounded learning responsibilities                Longitudinal evidence of useful growth and governance
  --------------------------------------------------------------------------------------------------------------------------------------------------------------------

This sequence is a proposed dependency order, not a calendar commitment. Minimal Threshold Evolution (MTE) favors feasible incremental steps while keeping future alternatives open. Avoid premature framework construction, excessive plugin granularity and irreversible architectural commitments.

## 11. Comparative validation

Use five baseline configurations:

  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  ID                      Configuration                        Question
  ----------------------- ------------------------------------ -----------------------------------------------------------------------------------------------------------
  B0                      LLM Only                             What can the model achieve without external professional execution or persistent learning infrastructure?

  B1                      LLM + Conventional Tools             What does access to ordinary computation add?

  B2                      Conventional Professional Software   What is already achievable with established domain algorithms?

  B3                      LLM + Structured SI BUs              What does explicit structural organization add?

  B4                      LLM + Growing SI Method Learning     What does qualified longitudinal method growth add?
  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Provide comparable information access, task definitions and resource budgets wherever feasible; disclose unavoidable differences. B0 cannot execute every professional task under its strict boundary, so report unsupported tasks rather than inventing results. Use ablations within B3 and B4 to separate the effects of representation, additional tools, persistence and method learning.

Measure result quality, qualified engineering throughput, understanding residual, change impact radius, learning and adaptation cost, method reuse, human masterability and longitudinal intelligence growth. Include negative results, resource consumption and uncertainty. No comparative superiority is claimed before experiments.

See [Baselines and MVP Validation](research/BASELINES-AND-MVP-VALIDATION.md) and [Claims and Testable Hypotheses](research/CLAIMS-AND-TESTABLE-HYPOTHESES.md).

## 12. Cross-domain relay and architecture evolution

MIF and AI Geometrics may share candidate mechanisms for metric representation, structural localization, reference intelligence, scoring and method learning. Compare actual responsibilities and native spaces before extracting shared infrastructure. A successful transfer requires evidence of semantic compatibility and net engineering benefit, not merely similar terminology.

Explicit hybrid structures can also serve as experimental references for future learned operators and architectures. A qualified CCC mechanism, method registry or dynamic calling structure may inspire distillation into learned systems; successful internalization is an open hypothesis. Preserve the comparative advantages of language while investigating other encodings and operators.

See [Cross-Domain Intelligence Chassis](examples/EX-002-Cross-Domain-Intelligence-Chassis-and-Structural-Alignment.md), [Beyond Attention and Language Dependency](papers/SAE-GHI-009-Beyond-Attention-and-Language-Dependency.md) and [Generalized Intelligence Spillover](papers/SAE-GHI-010-Generalized-Intelligence-Spillover.md).

## 13. Architecture decisions and open residuals

  -------------------------------------------------------------------------------------------------------------------------------------------
  Decision                Proposed default                                     Reconsider when
  ----------------------- ---------------------------------------------------- --------------------------------------------------------------
  Deployment              Modular monolith                                     Measured isolation or scaling needs justify distribution

  Plugin granularity      Professional responsibility                          Coupling or overhead outweighs modular benefit

  Learning                Local parameters plus explicit method loop           Evidence supports a different allocation

  Promotion               Independent qualification and versioned activation   Automation is demonstrably reliable within bounded authority

  Reference               Explicit, versioned and revisable                    New evidence reveals reference inadequacy

  Chassis scope           Minimal common services                              Repeated qualified cross-BU reuse justifies extraction
  -------------------------------------------------------------------------------------------------------------------------------------------

Open residuals include method equivalence under different encodings, reference drift, uncertainty-aware method comparison, state migration, long-horizon understanding measurement and the economics of plugin boundaries. These are deliberate research openings rather than missing promises of completed functionality.

## 14. Conclusion

MIF should produce not only market intelligence but also the intelligence required to understand, qualify, inherit and improve its own methods. The Universal Intelligence Chassis is a candidate foundation for heterogeneous professional BUs; the 5X Rational Reference is a candidate governance anchor for their sustainable construction. Neither should become a rigid constraint on future evolution.

**Let high-speed AI exploration serve qualified engineering growth. Let professional structural residuals guide architecture evolution. Let validated methods become inheritable intelligence rather than disposable code.**

## Repository navigation

[README](README.md) · [Research Map](RESEARCH-MAP.md) · [Glossary](GLOSSARY.md) · [High Water Marks](research/HIGH-WATER-MARKS.md) · [Guiding Principles](research/GUIDING-PRINCIPLES.md) · [Open Residuals and Relay](research/OPEN-RESIDUALS-AND-RELAY.md)

All internal references follow the SAE-GHI v0.1.0 planned repository structure. Referenced assets may be pending during production and must be checked before release.
