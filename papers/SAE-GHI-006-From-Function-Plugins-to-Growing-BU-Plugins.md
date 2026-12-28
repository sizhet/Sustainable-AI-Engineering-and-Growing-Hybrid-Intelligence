# SAE-GHI-006 — From Function Plugins to Growing BU Plugins

*From Replaceable Software Functions to Addressable, Qualified and Evolving Professional Intelligence*

**Research series:** Sustainable AI Engineering and Growing Hybrid Intelligence (SAE-GHI)  
**Version:** v0.1.0 | **Date:** 2026-12-28  
**Status:** Conceptual framework and candidate engineering design; empirical validation pending.

## Abstract

Industrial modularization makes components replaceable, but replaceability alone does not make their intelligence capable of learning. This paper proposes three levels of plugin organization: Function Plugins, Method Plugins and Growing Brain Unit (BU) Plugins. A Function Plugin exposes a callable operation; a Method Plugin makes alternative methods independently addressable and comparable; a Growing BU Plugin assumes a bounded professional intelligence responsibility and maintains qualified mechanisms for parameter adaptation, method discovery, validation, conditional inheritance and structural evolution. The proposed Universal Intelligence Chassis (UIC) supplies common infrastructure without prescribing the internal computational architecture of each BU. The Market Intelligence Framework (MIF), particularly its Pattern Matching BU, provides a concrete candidate testbed. The objective is sustainable intelligence growth rather than maximum plugin count or autonomous code production. All proposed advantages require comparative and longitudinal validation.

![Growing BU Plugins and Structural Scaling](../figures/Fig-006-Growing-BU-Plugins-and-Structural-Scaling.png)

## 1. From modular software to modular intelligence

A conventional plugin architecture separates an application from selected implementations. This is valuable for maintenance, extension and specialization. Yet a callable interface can conceal an implementation whose assumptions, alternatives and evidence remain inaccessible. Replacing that implementation may require rediscovering its entire professional rationale.

Structural Intelligence (SI) asks a further question: can the responsibility, methods, comparative advantages and learning history of a component become independently identifiable objects of engineering and learning?

A Brain Unit is proposed here as a bounded unit of professional intelligence responsibility. Its identity is not reducible to a function name, a model endpoint or a deployment process. It may contain conventional algorithms, numerical solvers, an LLM, SI structures, human expertise or a qualified combination. A BU can be implemented within a modular monolith; network distribution is optional.

The distinction is organizational, not a claim that existing plugin systems lack learning capabilities. A conventional plugin that already meets the proposed higher-level requirements can be classified accordingly.

## 2. Three levels of plugin organization

| Dimension | Level 1: Function Plugin | Level 2: Method Plugin | Level 3: Growing BU Plugin |
|---|---|---|---|
| Primary object | Callable operation | Addressable method | Professional intelligence responsibility |
| Interface | Inputs, outputs, errors | Function contract plus method identity and applicability | Responsibility, methods, references, evidence and lifecycle contracts |
| Alternatives | Usually selected externally | Explicit candidate methods | Qualified method family with evolving selection |
| State | Implementation-dependent | Versioned configuration and method state | Owned operational and learning state |
| Adaptation | Optional configuration | Controlled parameter adaptation | Parameter, method and potentially structural learning |
| Evidence | Tests and execution records | Method-specific validation and comparison | Persistent qualification, residual and inheritance history |
| Evolution | Replace implementation | Replace or select qualified method | Discover, qualify, inherit, branch and retire methods |

These levels are capability profiles, not mandatory maturity stages. A stable deterministic function may remain at Level 1 indefinitely. A Level 3 BU may internally reuse many Level 1 functions. Higher levels impose additional costs and must demonstrate a comparative advantage.

### 2.1 Function Plugin

A Function Plugin provides a bounded operation, for example a distance calculation or a time-series normalization routine. Its minimum contract includes types, units, preconditions, output semantics, error behavior and version. Tests establish its behavior within a declared scope. No autonomous learning mechanism is required.

### 2.2 Method Plugin

A Method Plugin exposes a professional solution strategy as an addressable object. For example, two pattern matching methods may implement the same output contract while using different alignment rules. Each method has a stable identity, assumptions, parameter space, applicability conditions, evidence and lineage. A caller can select a method explicitly or delegate selection to a qualified policy.

### 2.3 Growing BU Plugin

A Growing BU Plugin owns a professional responsibility and a bounded lifecycle for its methods. It can observe residuals, propose or request candidate methods, conduct controlled experiments, compare evidence and retain qualified improvements. It need not modify its own source code, nor may it bypass release authorization. Learning can produce a new parameter version, a method branch, a revised reference or a proposal for structural change.

## 3. Intelligence responsibility and the chassis boundary

The UIC provides common mechanisms: identity and discovery, typed calling, contract validation, resource coordination, provenance, observability, access control, versioning and rollback support. The BU owns the professional meaning of its results, local method selection, domain references, learning objectives and applicability conditions.

The chassis should not silently decide what constitutes a market pattern, a geological anomaly or a valid risk estimate. Those are professional responsibilities. Conversely, each BU should not independently rebuild generic identity, audit and compatibility mechanisms when a qualified common mechanism exists.

The minimum BU contract includes:

- Identity: Universal Type and Name (UTN), version and owner.
- Responsibility: supported questions, scope, exclusions and escalation conditions.
- Input/output: encoding, units, perspective, reference, time semantics and errors.
- Methods: identities, applicability, parameter schema and selection interface.
- State: ownership, persistence, access permissions and side effects.
- Dependencies: required versions, resource budgets and failure behavior.
- Qualification: evidence, tests, acceptance criteria and approval authority.
- Learning: permitted adaptations, experiment boundaries and evidence retention.
- Evolution: compatibility, migration, retirement and rollback conditions.

The detailed candidate contract is defined in [SPEC-002](../specs/SPEC-002-Universal-Chassis-and-Growing-BU-Plugin-Contract.md). Apply it at the granularity justified by risk and reuse; do not require a separate dossier for every trivial function.

## 4. Method-Level Addressability

Method learning requires more than a collection of executable functions. A method must be locatable, comparable and revisable without losing the conditions under which it was qualified.

A candidate method record contains:

| Field | Meaning |
|---|---|
| method_id / version | Stable identity and immutable version |
| parent_method | Mother method or explicit source lineage |
| responsibility | Problem and intended output |
| applicability | Domain, perspective, constraints and exclusions |
| representation | Algorithm, procedure or executable reference |
| parameter_schema | Permitted parameters and adaptation boundaries |
| common_structure / delta | Inherited structure and explicit changes |
| evidence | Dataset, protocol, results and uncertainty |
| qualification | Candidate, experimental, qualified, suspended or retired |
| rollback_target | Prior compatible qualified version, if available |

An LLM-generated description is a candidate representation, not evidence of qualification. A method's identity must remain stable across changes in prompts, runtime providers and documentation where its semantics remain unchanged. Material changes require a new version or branch.

## 5. Internal architecture of a Growing BU

```mermaid
flowchart TD
    I[Interface and Intelligence Responsibility] --> S[Reference and Method Selection]
    S --> E[Method Execution]
    E --> Q[Result and Qualification]
    Q --> O[Qualified Output or Abstention]
    Q --> R[Residual Discovery]
    R --> P[Local Parameter Learning]
    P --> V[Controlled Validation]
    R --> M[Method Proposal and Comparison]
    M --> V
    V --> G[Qualification and Authorization]
    G --> T[Growing Method Differential Tree]
    T --> S
```

This is a logical responsibility graph. It does not require all learning to occur synchronously with a production call. In particular, experimental candidates should not mutate production state. The output path may abstain or escalate when no qualified method covers the input conditions.

A BU can call other BUs for professional assistance. Following the Brain Unit Society and mountain-echo research directions, a caller may map its question to the receiving BU's contract, obtain an echo with evidence and limitations, and decide whether that result is suitable for its own responsibility. A successful call is not automatic qualification of the caller's final result.

## 6. Two distinct learning loops

### 6.1 Parameter Learning Sub-Loop

For a fixed method family m, let theta denote its permitted parameters. A local adaptation experiment seeks a candidate theta' under a declared objective, data partition and resource budget. The method's structural identity remains fixed. Candidate parameters are evaluated against the current qualified configuration and appropriate baselines. Acceptance requires predefined quality, robustness and risk conditions. Rejection retains the existing configuration and records the evidence.

Examples include a distance threshold, normalization window or scoring weight. A parameter change that alters the meaning of an output or violates the method contract must be treated as a method or structural change instead.

### 6.2 Method Learning Loop

Method learning changes the solution strategy, its composition, its applicability or the selection policy. A persistent loop is proposed:

1. Observe a residual relative to a qualified reference.
2. Localize the residual at the relevant structural granularity.
3. Determine whether parameter adaptation is sufficient.
4. Propose candidate methods or controlled structural variations.
5. Compare common structure and bidirectional residuals through Two-Ways CCC.
6. Execute controlled experiments in the native professional space.
7. Qualify the candidate, reject it or retain it as experimental.
8. Inherit qualified structures conditionally into the Growing Method Differential Tree.
9. Update selection and monitor subsequent outcomes under authorized release controls.

The two loops interact but should not be conflated. Repeated parameter optimization may reveal a structural limitation; a newly qualified method may establish a new parameter learning space. Method learning can itself become a subject of learning, but recursive learning is an open research direction, not an MVP requirement.

See [SPEC-003](../specs/SPEC-003-MIF-Hybrid-Parameter-and-Method-Learning.md).

## 7. Two-Ways CCC and conditional inheritance

Consider a qualified mother method A and candidate B. Under a declared perspective and granularity, Two-Ways CCC seeks a qualified common structure C and the respective residuals R_A and R_B. This is a structural comparison, not necessarily a numerical subtraction or an exact set intersection.

The common structure is a candidate for inheritance. The residuals identify what must be independently understood and tested. Inheritance is conditional: a shared normalization procedure may be reusable only under comparable units, missing-data conventions and reference windows. A new candidate cannot inherit evidence for a changed assumption merely because its code resembles its parent.

The Growing Method Differential Tree records method versions, parent-child relations, qualified common structures, differences and applicability. Cross-branch reuse may require typed links beyond a strict tree. The tree is a useful localization and inheritance reference, not a prohibition on graph-like dependencies.

Minimal Threshold Evolution (MTE) motivates seeking a feasible qualified change before undertaking unnecessary replacement. It does not guarantee that the smallest immediate change is the best long-term choice. Repeated patches can create threshold debt; structural replacement should remain an available alternative.

## 8. MIF worked scenario: Pattern Matching BU

The Pattern Matching BU is responsible for retrieving and comparing historical market trajectory patterns under explicit event, anchor, time and metric semantics. It does not independently authorize trades or guarantee future returns.

Suppose an initial method uses a fixed anchor-relative normalized distance. It is qualified only for a declared data universe and observation horizon. A recurring residual appears when similar trajectory shapes unfold at different temporal scales.

| Step | Candidate action | Qualification evidence |
|---|---|---|
| Register | Record the fixed-alignment mother method | Reproducible baseline and applicability |
| Adapt | Tune permitted distance and window parameters | Chronological validation and sensitivity analysis |
| Localize | Identify remaining temporal alignment residual | Error slices by duration and market regime |
| Propose | Add bounded temporal alignment as a candidate method | Explicit assumptions, constraints and lineage |
| Compare | Preserve shared normalization; isolate alignment delta | Two-Ways CCC and controlled ablation |
| Validate | Compare retrieval quality, runtime and stability | Held-out chronological data, leakage checks |
| Inherit | Retain candidate as qualified only within supported conditions | Versioned evidence and authorization |
| Operate | Select methods according to qualified applicability | Monitoring, abstention and rollback readiness |

An LLM can help identify candidate algorithms, explain tradeoffs, generate tests and interpret residuals. SI structures support explicit localization, comparison, lineage and qualification. Numerical algorithms execute the native time-series calculations. Human domain owners define professional meaning and acceptance criteria. No component is presumed sufficient for every responsibility.

Historical retrieval quality is not equivalent to investment performance. Any downstream financial evaluation must account for look-ahead bias, survivorship bias, transaction costs and uncertainty. Repeated experiments must not turn the final holdout into a tuning dataset.

See [EX-001](../examples/EX-001-MIF-Pattern-Matching-BU-Growth.md) for the extended example.

## 9. Local growth and global structural scaling

A Growing BU provides a bounded environment for local Human–AI engineering. The 5X Rational Reference is an initial, revisable anchor for qualified engineering productivity, not a limit on exploration or aggregate system throughput.

Multiple BU teams may develop in parallel if their contracts, dependencies and qualification responsibilities are sufficiently independent. Aggregate productivity is not the sum of nominal coding speeds: integration, shared resources, coordination and cross-BU changes consume capacity. A useful comparison measures qualified output against total lifecycle cost, including those overheads.

Growing BUs can also support intergenerational intelligence by preserving why methods were selected, what failed, and which evidence supports their applicability. A successor should demonstrate the ability to diagnose, modify and validate a method rather than merely read its registry record.

See [Paper 003](SAE-GHI-003-5X-Governance-and-Human-Masterable-Software.md) and [Paper 004](SAE-GHI-004-Human-AI-Engineering-and-Intergenerational-Intelligence.md).

## 10. Qualification, isolation and evolution boundaries

Plugin status alone does not provide security or side-effect isolation. A growing BU requires explicit state ownership, least-privilege access, dependency contracts and resource limits. Candidate execution should use isolated or replayable state where feasible. Production activation requires compatibility checks, independent evidence and authorized promotion. A method rollback may require state migration or restoration; irreversible external effects cannot be undone by switching a version pointer.

A practical lifecycle is Candidate → Experimental → Qualified → Active → Suspended or Retired. Qualification is scoped to an environment, version and applicability region; activation is a separate operational decision. A suspended method can be requalified if new evidence warrants it.

Structural changes crossing BU boundaries require coordinated review. Common mechanisms may be extracted into the chassis only after their comparative value is demonstrated. Conversely, a shared method may branch into specialized variants when its residuals become professionally significant.

See [Paper 005](SAE-GHI-005-Industrial-Modularization-and-Universal-Intelligence-Chassis.md) and [Paper 007](SAE-GHI-007-Plugin-Isolation-and-Structural-Scaling.md).

## 11. MVP and comparative validation

Begin with a modular monolith containing a small number of Function Plugins and at least two addressable Method Plugins for one professional responsibility. Implement a minimal method registry, a reproducible parameter experiment and a manually authorized method promotion. Add persistent residual tracking and conditional inheritance only after the basic loop works. A fully autonomous Growing BU is not required for the first MVP.

Use the repository's common baseline families: B0 LLM Only; B1 LLM + Conventional Tools; B2 Conventional Professional Software; B3 LLM + Structured SI BUs; B4 LLM + Growing SI Method Learning. Within B3 and B4, compare the incremental effects of method addressability and persistent learning. Keep task definitions, data, qualification standards and resource budgets comparable. Report implementation and governance overhead separately.

| Hypothesis | Candidate observation | Potential counterevidence |
|---|---|---|
| BU-H1: Method addressability improves replacement and reuse | Time and cost to substitute a qualified method | Registry overhead exceeds savings or substitution remains equally difficult |
| BU-H2: Separate parameter and method loops improve adaptation | Quality and adaptation cost across changing conditions | Parameter-only baseline matches or exceeds results at lower cost |
| BU-H3: Conditional inheritance improves cumulative learning | Reuse of qualified structures and fewer repeated failures | Inherited assumptions cause regressions or evidence cannot transfer |
| BU-H4: Growing BUs support human mastery and parallel growth | Handover tests, change impact radius and lifecycle productivity | Coordination and learning overhead negate benefits |

Measure uncertainty and report failures, not only successful branches. The proposed IDs and tests are local research candidates to be reconciled with [Claims and Testable Hypotheses](../research/CLAIMS-AND-TESTABLE-HYPOTHESES.md) and [Baselines and MVP Validation](../research/BASELINES-AND-MVP-VALIDATION.md).

## 12. Open residuals and research relay

Important unresolved questions include the appropriate BU granularity, method equivalence across encodings, evidence transfer under distribution shift, the cost of maintaining method trees, selection policy stability, cross-BU learning conflicts and the limits of automatic qualification. The architecture must also be compared with existing adaptive software and AutoML approaches; no claim of universal novelty or superiority is made.

Cross-domain transfer to AI Geometrics may reveal reusable mechanisms for metric spaces, localization, reference construction and method comparison, while preserving domain-specific geometry and evidence. See [EX-002](../examples/EX-002-Cross-Domain-Intelligence-Chassis-and-Structural-Alignment.md).

## 13. High Water Marks and conclusion

This paper preserves HWM-08 through HWM-12 and HWM-19: lightweight common infrastructure, three plugin capability levels, qualified isolation, local sustainable growth with global structural scaling, learnable structural boundaries and method-level addressability with persistent qualification. See [High Water Marks](../research/HIGH-WATER-MARKS.md).

The progression from Function Plugins to Method Plugins and Growing BU Plugins is a proposed path from replaceable execution to inheritable intelligence. Its value depends on whether explicit responsibility, evidence and learning mechanisms improve real professional outcomes at acceptable lifecycle cost.

**A Growing BU should not merely execute a method. It should preserve the conditions under which the method is intelligent, discover where that intelligence is insufficient, and provide a qualified path for its continued evolution.**

## Repository navigation

- [Repository README](../README.md)
- [MIF Architecture and Engineering Guidance Update](../MIF-ARCHITECTURE-AND-ENGINEERING-GUIDANCE-UPDATE.md)
- [5X Rational Reference](../AI-CODING-5X-RATIONAL-REFERENCE.md)
- [Research Map](../RESEARCH-MAP.md)
- [Glossary](../GLOSSARY.md)
- [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md)
