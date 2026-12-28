# SAE-GHI-005 — Industrial Modularization and Universal Intelligence Chassis

*From Industrial Common Infrastructure to Growing Professional Intelligence*

**Series:** Sustainable AI Engineering and Growing Hybrid Intelligence (SAE-GHI)  
**Version:** v0.1.0 | **Date:** 2026-12-28  
**Status:** Research proposal and candidate engineering architecture; not an experimentally validated standard.

![Universal Intelligence Chassis](../figures/Fig-005-Universal-Intelligence-Chassis.png)

## Abstract

Industrial systems frequently become scalable through the separation of reusable infrastructure from specialized responsibilities. Computer backplanes, industrial control platforms and modular telecommunications equipment illustrate this pattern, although their interfaces and degrees of coupling differ substantially. This paper proposes a Universal Intelligence Chassis (UIC) as a candidate architecture for heterogeneous, evolving intelligence systems. Its purpose is to provide a lightweight common environment in which professional Brain Units (BUs) can be located, called, qualified, replaced and evolved without requiring identical internal computational mechanisms. Structural Intelligence (SI), particularly Two-Ways CCC, provides a proposed method for discovering common infrastructure and differentiating specialized responsibilities. The Market Intelligence Framework (MIF) serves as an initial engineering testbed. The proposal connects modularization with sustainable Human–AI engineering, method learning, intelligence inheritance and evolutionary freedom. Universality is treated as an empirical direction of growth rather than an established property.

**Keywords:** Universal Intelligence Chassis, industrial modularization, Brain Unit, Two-Ways CCC, structural learning, plugin architecture, MIF, 5X Rational Reference.

## 1. Industrial modularization as an intelligence problem

An early industrial product often integrates functions tightly because its designers are still discovering the relevant objects, constraints and interactions. As a product family matures, repeated engineering experience can reveal stable common mechanisms and meaningful variation points. Shared power, communication, mounting, control and diagnostic facilities can then support differentiated components.

The relevant analogy is not that software must resemble physical equipment. It is that accumulated engineering intelligence can change the economically useful boundaries of a system.

| Industrial perspective | Candidate intelligence-system counterpart |
|---|---|
| Mechanical chassis and mounting | Component identity, lifecycle and deployment boundaries |
| Electrical backplane | Typed communication and execution services |
| Standard connectors | Versioned input/output contracts |
| Specialized control modules | Professional BU responsibilities |
| Equipment diagnostics | Evidence, observability and failure localization |
| Qualified replacement parts | Compatibility-tested methods and BU versions |

These analogies are illustrative, not evidence that all industries follow a single evolutionary trajectory. Safety-critical control, high-performance computing and other tightly coupled systems may benefit from integration rather than independent deployment. Modularity is a design choice to qualify, not an unconditional objective.

## 2. Common structure and differential responsibility

The SI interpretation begins with two questions: what can be inherited across professional components, and what must remain differentiated to preserve their comparative advantages?

Two-Ways CCC is used here as a candidate comparison procedure. For two qualified components A and B, under a declared perspective P, identify a common structure C and the directional residuals R_A and R_B. The decomposition is conceptual: the common structure need not be a literal set intersection, and its validity depends on semantic alignment, constraints and evidence.

For example, two MIF BUs may both normalize observations, but one normalizes price trajectories relative to an event anchor while another normalizes risk exposures relative to portfolio constraints. The shared numerical operation alone does not establish a shared professional meaning. A reusable normalization service is justified only when its contract preserves the necessary distinctions.

A proposed extraction procedure is:

1. Observe repeated implementations and identify candidate common responsibilities.
2. Align object types, semantics, assumptions and evidence under explicit perspectives.
3. Compare both directional residuals, including resource and failure constraints.
4. Extract the smallest candidate common mechanism with a stable contract.
5. Compare the extracted design against the original implementations using controlled changes and regression tests.
6. Retain, revise, specialize or reverse the extraction according to evidence.

The reverse direction is equally important. When a common component accumulates incompatible requirements, its residuals may justify specialized descendants. A chassis is therefore a growing reference structure, not a permanently fixed decomposition.

## 3. Definition of a Universal Intelligence Chassis

A UIC is a candidate common infrastructure for the governed composition, execution, qualification and evolution of heterogeneous intelligence components.

The chassis owns common coordination mechanisms. Professional BUs own domain semantics, specialized methods, local state responsibilities and the evidence needed to qualify their outputs. A BU may contain deterministic algorithms, statistical models, neural models, SI structures, human workflows or combinations of these.

Universal does not mean that every domain shares one data representation, execution engine or learning algorithm. It means that common mechanisms may be discovered and inherited across an expanding family of systems, while qualified adapters and native computing preserve necessary differences.

### 3.1 Candidate logical layers

| Layer | Minimal responsibility | Explicit boundary |
|---|---|---|
| Identity and discovery | UTN (Universal Type and Name), version, responsibility, registry | Does not infer domain semantics from names alone |
| Intelligence backplane | Typed calling, event envelopes, contract negotiation | Does not impose a universal internal encoding |
| Execution and state | Invocation, resource accounting, state ownership, access control | Does not centralize every BU's private state |
| Evidence and observability | Trace identifiers, provenance, diagnostics, validation hooks | Does not certify correctness merely by collecting logs |
| Evolution governance | Compatibility checks, qualification status, version selection, rollback coordination | Does not autonomously authorize consequential changes |

These are logical responsibilities, not a requirement for five services or a distributed runtime. A small modular monolith may implement all five through ordinary interfaces and local libraries.

### 3.2 The intelligence backplane

A call should identify the requested responsibility, caller, target contract, input encoding, relevant perspective or reference, resource limits and trace context. A response should carry the result, status, method/version identity and applicable evidence or uncertainty. Unsupported requests should fail explicitly rather than silently translate incompatible semantics.

Caller-side mapping can adapt a request to a professional BU. Where mapping is lossy, the residual should be recorded or the request rejected. This preserves the distinction between communication compatibility and intelligence compatibility.

The detailed candidate contract is delegated to [SPEC-002](../specs/SPEC-002-Universal-Chassis-and-Growing-BU-Plugin-Contract.md).

## 4. Professional intelligence belongs in the BU

A professional BU is not simply a callable function. Its responsibility may include choosing a method, executing it in its native representation, evaluating the result against a reference, reporting residuals and participating in qualified learning.

The chassis should not absorb a BU's professional decision logic merely because several BUs use a similar workflow. For instance, a shared validation scheduler can invoke tests, but the Pattern Matching BU must define what constitutes a meaningful pattern match and the Risk BU must define the applicable risk constraints.

A practical maturity sequence is:

- **Function Plugin:** a callable implementation with a declared contract and tests.
- **Method Plugin:** an addressable method with applicability conditions, version, comparative evidence and replacement boundaries.
- **Growing BU Plugin:** a professional responsibility with qualified method selection, parameter adaptation, residual discovery and method inheritance mechanisms.

Not every function needs to become a growing BU. The cost of richer intelligence responsibilities must be justified by repeated adaptation needs. See [SAE-GHI-006](SAE-GHI-006-From-Function-Plugins-to-Growing-BU-Plugins.md).

## 5. Comparative advantages and their qualification

| Candidate advantage | Mechanism | Evidence required |
|---|---|---|
| Side-effect containment | Explicit state ownership, permissions and dependency contracts | Fault injection and change-impact tests |
| Local evolution | Replace a method or BU under a stable interface | Compatibility, regression and rollback exercises |
| Reuse and cost reduction | Extract qualified common infrastructure | Net lifecycle cost including adapter and platform overhead |
| Professional specialization | Allocate distinct intelligence responsibilities | Domain-specific quality and latency comparisons |
| Intelligence inheritance | Preserve methods, rationale, evidence and responsibility | Independent successor performs a maintenance or adaptation task |
| Evolutionary freedom | Maintain alternative methods and reversible transitions | Demonstrated replacement without unacceptable loss or disruption |

Isolation is not guaranteed by the word plugin. Shared mutable state, undocumented dependencies, common resource exhaustion and correlated model errors can propagate failures across apparently separate components. Conversely, a well-structured monolith may provide strong logical isolation. The comparison must measure actual behavior rather than count modules.

## 6. MIF as a candidate chassis testbed

MIF offers a concrete environment in which professional responsibilities can be compared before common infrastructure is generalized.

| Candidate BU | Native responsibility | Example contract output |
|---|---|---|
| Market Data | Time-aligned observations and provenance | Versioned observation window |
| Event Intelligence | Event identification and contextual relations | Qualified event and anchor candidates |
| Metric Intelligence | Metric and perspective construction | Metric representation and assumptions |
| Pattern Matching | Structural localization and trajectory comparison | Ranked matches, residuals and evidence |
| Scoring Intelligence | Multi-perspective evaluation | Scores, uncertainty and applicability |
| Risk Intelligence | Exposure and scenario assessment | Risk measures and constraint violations |
| Portfolio Intelligence | Portfolio-level decision support | Candidate allocations and constraint evidence |
| Reference Intelligence | Reference generation and qualification | Versioned reference and validity conditions |
| Parameter Learning | Controlled local parameter adaptation | Candidate parameter version and evaluation |
| Method Learning | Method comparison, selection and inheritance | Qualified method candidate or unresolved residual |
| CORI Response | Collective response and intervention analysis | Response residual and candidate actions |

This is a responsibility map, not a final deployment topology. Parameter learning can be local to a BU, with shared experiment facilities; method learning can be distributed across professional BUs with coordination at a higher intelligence level. The appropriate placement is an open architectural decision.

### 6.1 Worked example: a Pattern Matching BU replacement

Assume a baseline method compares anchor-relative trajectories using a fixed distance metric. A candidate method introduces a different normalization or a multi-stage localization procedure.

The chassis provides identity, invocation, versioning, experiment tracking and controlled promotion. The professional BU defines the matching semantics, admissible data, evaluation metrics and failure conditions. An LLM may propose candidate algorithms and explain their differences; SI may organize common structures and residuals; numerical computation evaluates candidate results on native time-series representations.

The local Parameter Learning Sub-Loop adjusts admissible parameters while preserving method identity. A Method Learning Loop compares alternative methods, records their lineage and qualifies conditional inheritance. A parameter change must not silently redefine the professional method or its output contract.

Use chronological evaluation windows, point-in-time data and a held-out test period. Record data leakage checks, transaction-cost assumptions where relevant, uncertainty and resource use. A method that improves a historical matching score is not automatically suitable for live financial decisions. Promotion requires independent qualification and appropriate human authorization.

If the candidate fails, retain its evidence without promoting it. If it succeeds only in certain regimes, preserve a conditional branch rather than replacing the baseline everywhere. Rollback must include compatible state and downstream consumers, not merely a code version switch.

See [MIF Architecture Update](../MIF-ARCHITECTURE-AND-ENGINEERING-GUIDANCE-UPDATE.md), [SPEC-003](../specs/SPEC-003-MIF-Hybrid-Parameter-and-Method-Learning.md) and [EX-001](../examples/EX-001-MIF-Pattern-Matching-BU-Growth.md).

## 7. Local sustainable growth and global structural scaling

The 5X Rational Reference proposes an initial, revisable target for qualified engineering productivity rather than a limit on AI capability. A chassis may support multiple Human–AI teams working on different professional responsibilities in parallel, each maintaining its own understanding and qualification obligations.

A simple illustrative scaling model is

$$
Q_{system}=\sum_{i=1}^{n} Q_i-L_{integration}-L_{coordination}-L_{rework}.
$$

All terms must be expressed in comparable qualified-result units over the same observation period; losses must not be double-counted. The expression is an accounting hypothesis, not a predictive law. Parallel teams do not imply linear scaling, and common infrastructure may become a bottleneck.

The engineering objective is to increase qualified system outcomes per total lifecycle resource input, while preserving Human-Masterability. A common contract, understandable ownership map and independently qualified integration are prerequisites for testing this proposition.

See [SAE-GHI-003](SAE-GHI-003-5X-Governance-and-Human-Masterable-Software.md), [SAE-GHI-004](SAE-GHI-004-Human-AI-Engineering-and-Intergenerational-Intelligence.md) and [SAE-GHI-007](SAE-GHI-007-Plugin-Isolation-and-Structural-Scaling.md).

## 8. Bottom-up evolution of the chassis

The proposed engineering sequence follows Minimal Threshold Evolution (MTE): seek feasible incremental transitions while explicitly evaluating longer-term lock-in and qualification costs. It is not a claim that the smallest immediate change is always the best change.

| Stage | Deliverable | Exit evidence |
|---|---|---|
| C0 — Modular MIF MVP | Local interfaces and a working professional loop | Reproducible end-to-end task and understandable ownership |
| C1 — Common Backplane Extraction | Minimal shared identity, calling and evidence mechanisms | At least two justified reuse cases and comparison with duplication |
| C2 — Qualified Plugin Architecture | Versioned contracts, isolation and controlled replacement | Compatibility, fault containment and rollback tests |
| C3 — Growing BU Society | Qualified parameter and method evolution across BUs | Repeated learning cycles, retained lineage and independent validation |

Stages may overlap or be reversed. The first implementation should favor a modular monolith unless measured deployment, security or resource constraints justify stronger physical separation. Avoid building a general marketplace, orchestration platform or universal schema before the professional workloads establish their value.

## 9. Cross-domain relay: MIF and AI Geometrics

Market intelligence and geological intelligence differ substantially in objects, evidence, native computation and validation. They nevertheless provide candidate comparison points: metric spaces, structural localization, reference construction, multi-perspective scoring, controlled experiments and method learning.

For example, market trajectory localization uses time-indexed observations, whereas geological localization may use spatial fields, geometry and uncertain subsurface measurements. A shared experiment registry might be feasible even when their localization algorithms cannot be shared. The comparison should first align responsibility and evidence, then determine which mechanisms can be inherited and which must remain native.

[EX-002](../examples/EX-002-Cross-Domain-Intelligence-Chassis-and-Structural-Alignment.md) will elaborate this cross-domain test. A successful transfer would support a broader SI chassis hypothesis; a failed transfer can still reveal useful structural residuals.

## 10. Research hypotheses and MVP evaluation

| ID | Hypothesis | Potential counterevidence |
|---|---|---|
| UIC-H1 | Qualified common infrastructure reduces lifecycle cost across repeated professional tasks. | Platform and adapter overhead outweigh reuse savings. |
| UIC-H2 | Explicit BU contracts and state ownership reduce change-impact radius. | Equivalent changes affect as many or more unrelated components than a conventional modular baseline. |
| UIC-H3 | Method-level addressability improves controlled replacement and inheritance. | Successor tasks or rollback exercises show no meaningful improvement after accounting for cost. |
| UIC-H4 | Bottom-up extraction produces more useful cross-domain reuse than premature generalization. | An up-front general design achieves equal or better transfer, quality and lifecycle cost under comparable conditions. |

Use the repository's five baseline families: B0 LLM Only, B1 LLM + Conventional Tools, B2 Conventional Professional Software, B3 LLM + Structured SI BUs, and B4 LLM + Growing SI Method Learning. For chassis-specific claims, add matched ablations within B2/B3/B4: duplicated local infrastructure versus extracted infrastructure; ordinary modular interfaces versus richer BU contracts; fixed methods versus qualified growing methods. These are experimental variants, not additional baseline families.

Compare identical task definitions, data access, qualification standards and comparable resource budgets. Measure result quality, qualified engineering throughput, change-impact radius, recovery time, integration cost, method reuse, understanding residual and successor competence. Include unsuccessful experiments and long-term maintenance observations. Do not attribute ordinary software modularization benefits uniquely to SI.

See [Baselines and MVP Validation](../research/BASELINES-AND-MVP-VALIDATION.md) and [Claims and Testable Hypotheses](../research/CLAIMS-AND-TESTABLE-HYPOTHESES.md).

## 11. Open residuals and governance boundaries

Important unresolved questions include the optimal granularity of BUs; how to qualify semantic mappings; when shared infrastructure becomes a single point of failure; how to migrate state across incompatible method versions; and how to allocate compute and validation resources across learning BUs.

Untrusted plugins require provenance checks, least-privilege access, isolation appropriate to risk, and independent validation. An LLM-generated plugin should receive no automatic trust merely because its code compiles or its explanations appear plausible. Observability must respect confidentiality and data rights. Tight native computing paths may be retained when adapter or communication overhead is unacceptable.

The chassis itself must be governed as a growing engineering artifact. Changes to shared contracts can have a larger impact radius than changes to a local BU and may therefore require stronger qualification. Neither a registry nor a Calling Graph guarantees understanding, correctness or safety.

## 12. High Water Marks and conclusion

This paper preserves HWM-07 (industrial modularization through common and differential structures), HWM-08 (lightweight chassis and professional BU responsibility), HWM-09 (plugin maturity), HWM-10 (qualified isolation), HWM-11 (local sustainable growth and parallel scaling), and HWM-12 (structural learning of boundaries). See [High Water Marks](../research/HIGH-WATER-MARKS.md).

The Universal Intelligence Chassis is proposed as an engineering reference for discovering and inheriting common intelligence infrastructure while preserving the diversity of professional intelligence. Its value must be established through working systems, controlled comparisons and reversible evolution, not architectural elegance alone.

**A growing intelligence chassis should inherit what has become common, preserve what remains professionally different, and remain open to the discovery of new intelligence responsibilities.**

---

[Repository README](../README.md) · [Research Map](../RESEARCH-MAP.md) · [Glossary](../GLOSSARY.md) · [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md)
