# SAE-GHI-007 — Plugin Isolation and Structural Scaling

*From Qualified Local Evolution to Sustainable Parallel Intelligence Growth*

**Series:** Sustainable AI Engineering and Growing Hybrid Intelligence (SAE-GHI)  
**Version:** v0.1.0 | **Date:** 2026-12-28  
**Status:** Research framework and candidate engineering design; not an experimentally validated architecture.

## Abstract

AI-assisted engineering can accelerate the production of individual software components without proportionally increasing the capacity to integrate, understand, validate and maintain the resulting system. Plugin architectures offer a possible structural response: distribute professional intelligence responsibilities across qualified boundaries, preserve common infrastructure, and permit local evolution without unnecessarily disturbing the rest of the system. This paper develops qualified isolation, structural scaling and boundary learning as complementary mechanisms for a Universal Intelligence Chassis (UIC) populated by Brain Unit (BU) plugins. The 5X Rational Reference is treated as an initial, revisable target for sustainable local engineering productivity, not a ceiling on global system growth. The Market Intelligence Framework (MIF) provides a proposed testbed for measuring change propagation, integration cost, method inheritance and human-masterability. The central hypothesis is that qualified modularity can convert part of the pressure for faster coding into sustainable parallel intelligence growth, provided that coordination and shared-state costs remain controlled.

![Growing BU Plugins and Structural Scaling](../figures/Fig-006-Growing-BU-Plugins-and-Structural-Scaling.png)

## 1. From coding scaling to structural scaling

A team that generates ten times as much code does not necessarily deliver ten times as much useful engineering capability. New functionality creates obligations for integration, semantic alignment, validation, operational support and knowledge inheritance. These obligations can accumulate even when every individual component passes its local tests.

Structural scaling takes a different starting point. It asks whether the system can be organized into responsibilities that can grow partly independently, while preserving the relationships necessary for collective correctness. Its unit of growth is a qualified responsibility and its associated methods, evidence and understanding, rather than a line of code or a count of agents.

Industrial chassis and replaceable modules illustrate the potential of common infrastructure and specialized components. The analogy is conditional: mature industrial systems still contain tightly coupled subsystems, and software interfaces do not automatically confer the physical isolation of hardware. The relevant research question is which boundaries actually reduce the cost of change.

The [Universal Intelligence Chassis](SAE-GHI-005-Industrial-Modularization-and-Universal-Intelligence-Chassis.md) supplies the shared mechanisms; [Growing BU Plugins](SAE-GHI-006-From-Function-Plugins-to-Growing-BU-Plugins.md) supply addressable professional intelligence responsibilities. This paper focuses on their interactions and evolution.

## 2. Qualified isolation

Isolation is a demonstrated property of a particular boundary under specified changes, failures and operating conditions. It is not a consequence of naming a component a plugin.

| Perspective | Required property | Candidate qualification |
|---|---|---|
| Semantic | Stable meanings, units, time conventions and uncertainty | Contract and semantic regression tests |
| State | Explicit ownership and authorized mutation | State-transition and concurrent-write tests |
| Execution | Bounded resource consumption and failure propagation | Timeout, quota and fault-injection tests |
| Dependency | Declared, versioned dependencies | Dependency audit and compatibility tests |
| Evidence | Reproducible results with traceable inputs and methods | Replay and provenance checks |
| Evolution | Controlled replacement and recovery | Migration, rollback and downstream regression tests |
| Security | Least privilege and controlled trust boundaries | Permission and adversarial interface tests |

A boundary may qualify under one perspective but fail under another. For example, a plugin can be isolated in memory yet contaminate a shared market reference through an incorrect timestamp convention. Conversely, two modules in one process may have effective semantic and state isolation without physical separation.

Qualified isolation therefore has a scope, an evidence record and an expiration or requalification condition. It does not promise zero side effects. Intended downstream effects remain part of the system's professional responsibility.

## 3. A minimal boundary contract

Every BU should declare its identity and version, intelligence responsibility, input and output semantics, native encoding, method interface, state ownership, dependencies, resource limits, qualification evidence, evolution boundary and recovery procedure. The detailed contract is developed in [SPEC-002](../specs/SPEC-002-Universal-Chassis-and-Growing-BU-Plugin-Contract.md).

The UIC should provide common identity and discovery, calling, contract checking, observability, version management and authorization mechanisms. It should not absorb domain-specific method selection merely because several BUs require method selection. Shared infrastructure and shared professional methods are distinct reuse opportunities.

For an MVP, enforce these boundaries through typed interfaces, explicit state access and integration tests in a modular monolith. Introduce process isolation, sandboxing or distributed deployment when trust, resource contention, failure containment or performance evidence justifies their additional cost. Untrusted executable plugins require an appropriate security boundary; an interface alone is insufficient.

A calling graph should identify both explicit calls and relevant indirect dependencies, including shared datasets, event subscriptions, caches and configuration. UTN (Universal Type and Name) supports addressability, but neither naming nor a complete graph proves that the system is understood or safe.

## 4. Change impact and controlled local evolution

Let a proposed change delta originate at responsibility node i. Define an observed impact set I(delta) containing nodes whose behavior, contracts, state, evidence or qualification obligations change. Define a weighted impact measure:

$$
J(\delta)=\sum_{j\in I(\delta)}w_j.
$$

Weights reflect predeclared responsibility importance or requalification cost. Report the unweighted set alongside the score. Distinguish intended impacts from unintended impacts; a correct change to a risk reference may legitimately affect many consumers. A smaller impact set is desirable only when the required system behavior is preserved.

A controlled local evolution procedure is:

1. Register the current qualified version, dependencies and evidence.
2. State the residual and proposed change, including intended downstream effects.
3. Identify the affected contract and responsibility nodes.
4. Execute the candidate in an isolated experiment against the mother version.
5. Compare common behavior and bidirectional residuals using Two-Ways CCC.
6. Validate local and affected cross-BU invariants, including negative cases.
7. Authorize a versioned promotion, retain an experimental branch, or reject it.
8. Observe the promoted version and requalify or recover when conditions change.

Rollback must cover state and data compatibility as well as code. Irreversible external actions require prevention, authorization and compensating procedures rather than a promise of automatic reversal.

## 5. Local sustainable growth and global parallel scaling

The [5X governance framework](SAE-GHI-003-5X-Governance-and-Human-Masterable-Software.md) separates high-speed exploration from governed engineering. Each BU team can explore rapidly while accepting only changes that it can understand, validate and inherit. Multiple teams may pursue different responsibilities in parallel.

The following conceptual model illustrates the distinction. Let N comparable teams each have historical qualified delivery rate q0, and let x_i be each team's qualified local rate multiplier before shared integration overhead. Let eta represent the fraction of local output that becomes nonduplicated, qualified system output within the observation window. Then:

$$
Q_{system}=\eta q_0\sum_{i=1}^{N}x_i,\qquad 0\leq\eta\leq1.
$$

For four teams at an illustrative 5X each and eta = 0.75, the system delivers 15 q0 per period, compared with one historical team. Against four historical teams with ideal integration, the rate multiplier is 3.75X, not 15X. This is a hypothetical accounting example, not a prediction. The historical system may have its own integration losses, and teams may differ substantially in responsibility and output units.

The rate model is not a cost-productivity measure. A separate evaluation must include human effort, AI compute, infrastructure, review, integration, rework and maintenance without double counting, as specified in [the governance paper](SAE-GHI-003-5X-Governance-and-Human-Masterable-Software.md).

Parallelism cannot eliminate serial dependencies, shared resource contention, incompatible semantics or architectural bottlenecks. Structural scaling succeeds only when useful system output grows relative to total lifecycle inputs and understanding obligations remain manageable. A higher local multiplier is welcome when it qualifies; 5X is an action anchor, not a quota or a limit.

## 6. Structural learning: boundaries are learning objects

A plugin boundary is a hypothesis about the distribution of intelligence responsibility. As experience grows, the hypothesis may need revision.

Two-Ways CCC provides a candidate comparative procedure: compare two qualified structures under a declared perspective, identify candidate common structure, and retain the residual from each direction. Common structure may be extracted into a shared method family or the chassis when its semantics, costs and applicability qualify. Residuals may motivate specialization rather than forced unification.

For example, several MIF BUs may implement normalization, metric mapping or scoring. A shared normalization method is appropriate only when its assumptions and time semantics are compatible. A trajectory-specific transformation may remain a differential branch even if its code resembles a common implementation.

The reverse direction is equally important. A shared module may accumulate incompatible requirements. Splitting it into specialized variants can reduce coupling and restore local evolutionary freedom. Preserve the qualified common ancestor, record the differences and compare the alternatives under controlled conditions.

Boundary learning should evaluate at least four alternatives: retain the current boundary, extract common structure, specialize a shared structure, or merge responsibilities that cannot be separated economically. Compare migration cost, performance, understanding residual, reuse and future change impact. Minimal Threshold Evolution (MTE) motivates attention to feasible evolutionary paths and threshold costs; it does not establish that the cheapest immediate change is the best long-term decision.

## 7. MIF worked scenario: evolving a Pattern Matching BU

Consider a candidate MIF with Market Data, Metric Intelligence, Pattern Matching, Scoring and Risk Intelligence BUs. The Pattern Matching BU receives a versioned, anchor-relative trajectory representation and returns candidate matches, scores, uncertainty and method provenance. It does not own raw market data or portfolio risk limits.

### Experiment A — parameter adaptation

A distance threshold is adjusted within an existing matching method. The Parameter Learning Sub-Loop evaluates the change on time-ordered training and validation windows. The output contract is unchanged, but score distributions may shift. Downstream scoring and risk assumptions must therefore be checked rather than assumed unaffected.

### Experiment B — method evolution

Persistent residuals across time scales motivate a candidate alignment method. An LLM may propose alternatives; SI structures localize differences and organize mother-child relationships; numerical and domain methods execute the comparisons in situ. The Method Learning Loop records the candidate, its common structure, differential assumptions, evidence and conditional inheritance in a Growing Method Differential Tree.

The candidate is evaluated against the mother method using matched data, resource budgets and predeclared criteria. Financial tests must respect information availability, avoid look-ahead and survivorship biases, and include relevant costs and uncertainty. No live financial action is authorized by a successful research experiment alone.

### Experiment C — boundary evolution

Suppose Metric Intelligence and Pattern Matching both maintain incompatible copies of trajectory normalization. Compare a common versioned normalization method with continued specialization. Measure semantic compatibility, latency, change impact and migration cost. If commonality qualifies, extract it; otherwise retain explicit differential branches. The goal is not to maximize the number of shared components.

All three experiments are proposed scenarios, not reported results. See [MIF architecture guidance](../MIF-ARCHITECTURE-AND-ENGINEERING-GUIDANCE-UPDATE.md), [SPEC-003](../specs/SPEC-003-MIF-Hybrid-Parameter-and-Method-Learning.md) and [EX-001](../examples/EX-001-MIF-Pattern-Matching-BU-Growth.md).

## 8. Human-masterability and organizational scaling

A BU boundary should also be a boundary of understandable responsibility. A qualified owner should be able to explain its purpose, assumptions, dependencies, evidence, failure modes and evolution options. Cross-BU owners must understand the relationships that determine system behavior. Distributed understanding is not permission for gaps in responsibility coverage.

Human and AI contributors may use different internal methods but should satisfy common professional standards for accepted work. Preserve provenance, authorization and review records. A senior engineer can supervise a family of BUs while other contributors qualify at method or code-piece granularity. Succession exercises should test whether a new owner can diagnose and evolve a component, not merely read its documentation.

This makes structural scaling a candidate mechanism for reducing both understanding residual and intergenerational intelligence debt. It may fail if boundaries become organizational silos or if the chassis concentrates knowledge in a single indispensable team. See [Code and Understanding Co-Growth](SAE-GHI-002-Code-and-Understanding-Co-Growth.md) and [Intergenerational Intelligence](SAE-GHI-004-Human-AI-Engineering-and-Intergenerational-Intelligence.md).

## 9. Failure modes and safeguards

| Failure mode | Candidate response |
|---|---|
| Premature modularization | Start with qualified professional workflows; extract common mechanisms after evidence |
| Excessive granularity | Merge nodes when coordination dominates independent evolution |
| Hidden shared state | Explicit ownership, controlled access and state-transition tests |
| Contract drift | Versioned semantic contracts and consumer compatibility checks |
| Chassis bloat | Require demonstrated reuse and lifecycle benefit for new common mechanisms |
| Calling graph explosion | Bound dependencies, observe actual calls and review cycles |
| Local optimization harms global quality | Cross-BU invariants and end-to-end qualification |
| Unsafe autonomous evolution | Separate experimental candidates from authorized production versions |
| Performance loss | Benchmark native in-situ execution and justified tighter coupling |
| Knowledge silos | Cross-boundary review, succession exercises and shared evidence |

The appropriate degree of isolation depends on the professional problem. High-frequency numerical kernels may need tightly coupled execution, while untrusted extensions may need stronger physical isolation. Logical responsibility boundaries need not coincide with deployment boundaries.

## 10. Testable hypotheses and MVP evaluation

Use the common comparison framework in [BASELINES-AND-MVP-VALIDATION](../research/BASELINES-AND-MVP-VALIDATION.md): B0 LLM Only; B1 LLM + Conventional Tools; B2 Conventional Professional Software; B3 LLM + Structured SI BUs; B4 LLM + Growing SI Method Learning. Compare matched tasks, information access, qualification criteria and resource budgets. Record architectural differences rather than attributing all improvements to SI.

| ID | Hypothesis | Candidate measure | Potential disconfirmation |
|---|---|---|---|
| PS-H1 | Qualified isolation reduces unintended change propagation | Impact set, weighted J, escaped regressions | Equal or larger unintended impact at comparable quality |
| PS-H2 | Parallel BU growth improves lifecycle productivity | Qualified output per total cost; integration delay | Coordination costs erase local gains |
| PS-H3 | Evidence-driven boundary learning improves reuse and adaptability | Reuse cost, migration cost, subsequent change impact | Static or conventional boundaries perform as well or better |
| PS-H4 | Explicit responsibility and inheritance improve recovery | Independent handover and repair tasks | No improvement in recovery or understanding at comparable cost |

Begin with a modular MIF workflow and repeated parameter, method and interface changes. Compare alternative boundary arrangements within B2/B3/B4 where feasible to isolate the effect of modularity from method learning. Include deliberate contract violations and resource contention in a controlled test environment. Track local and system-level results over multiple change cycles, not merely initial implementation speed. Report uncertainty, negative results and cases in which tight coupling wins.

## 11. Open residuals and research relay

Important unresolved questions include how to choose boundary granularity, quantify semantic coupling, measure distributed understanding, maintain evidence validity after dependency changes, and learn when a common structure should split. Dynamic calling and heterogeneous encodings introduce additional qualification problems. Cross-domain transfer to AI Geometrics is a candidate experiment, not proof of universality; see [EX-002](../examples/EX-002-Cross-Domain-Intelligence-Chassis-and-Structural-Alignment.md).

The proposed impact and scaling measures are deliberately simple. They do not capture all nonlinear dependencies, unequal team capabilities, feedback delays or the value of newly discovered methods. Their purpose is to make comparative experiments possible and provide growing references for better measures.

## 12. High Water Marks and conclusion

This paper contributes to HWM-07 through HWM-12, especially qualified side-effect isolation (HWM-10), local sustainable growth and global parallel scaling (HWM-11), and plugin boundaries as structural learning objects (HWM-12). It also supports human-masterability and intelligence inheritance (HWM-06) and method-level addressability (HWM-19). See [HIGH-WATER-MARKS](../research/HIGH-WATER-MARKS.md), [GUIDING-PRINCIPLES](../research/GUIDING-PRINCIPLES.md) and [OPEN-RESIDUALS-AND-RELAY](../research/OPEN-RESIDUALS-AND-RELAY.md).

The objective is not maximum modularity, maximum parallelism or maximum code generation. It is qualified, sustainable intelligence growth. A good boundary preserves useful commonality, contains unnecessary side effects, and enables professional intelligence to evolve without imposing disproportionate obligations on the rest of the system.

**Local sustainable growth and global structural scaling should reinforce each other. The boundaries that make this possible must themselves remain open to qualified learning and evolution.**

---

[Repository README](../README.md) · [Research Map](../RESEARCH-MAP.md) · [Glossary](../GLOSSARY.md) · [Next paper: Two Anchors of World Intelligence](SAE-GHI-008-Two-Anchors-of-World-Intelligence-LLM-and-SI.md)
