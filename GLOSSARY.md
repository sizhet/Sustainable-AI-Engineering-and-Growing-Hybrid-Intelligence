# Glossary

**Sustainable AI Engineering and Growing Hybrid Intelligence (SAE-GHI)**  
*From the 5X Rational Reference and Growing BU Plugins to Structural Alignment and Generalized Intelligence Spillover*  
Version: v0.1.0

## 1. Purpose and terminology policy

This glossary provides a shared semantic reference for the research papers, engineering specifications, examples and validation program. Definitions describe their intended use in SAE-GHI, not necessarily universal industry definitions. Proposed mechanisms and hypotheses must not be interpreted as empirically established results. Terms may evolve through qualified evidence, with prior meanings and compatibility conditions preserved.

![SAE-GHI overview](figures/Fig-001-SAE-GHI-Overview.png)

## 2. Sustainable Human–AI Engineering

| Term | Definition and boundary |
|---|---|
| 1X Historical Baseline | Measured reference productivity for comparable historical engineering tasks, resources, quality gates and observation horizons. Not a universal human productivity constant. |
| 5X Rational Reference | Proposed initial action anchor for qualified engineering productivity relative to a historical baseline. Adaptive, conditional and revisable; neither an empirically established optimum nor a limit on AI capability. |
| Action Anchor | A sufficiently concrete reference that enables coordinated action and controlled learning before complete knowledge is available. |
| Collective Overreaction | Candidate process in which collective amplification of a genuine or perceived breakthrough produces responses disproportionate to qualified evidence or absorption capacity. Not synonymous with rapid adoption. |
| Code Generation Speed | Rate of producing candidate code; does not measure accepted engineering outcomes or lifecycle productivity. |
| Qualified Engineering Throughput | Resource-adjusted rate of delivering nonduplicated engineering outcomes that satisfy predefined qualification gates. |
| Code–Understanding Co-Growth | Coordinated growth of software and the distributed intelligence needed to understand, govern, maintain and evolve it. Does not require every participant to understand every component. |
| Understanding Demand | New understanding required by a change, measured in explicitly defined structural units or assessed responsibilities. |
| Understanding Absorption | Qualified resolution of understanding demand through demonstrated understanding, evidence and responsibility coverage. |
| Understanding Residual | Outstanding understanding demand, including semantic, architectural, causal, validation, maintenance and inheritance perspectives. |
| Intelligence Debt | Potential future burden arising from unresolved intelligence responsibilities, including understanding, qualification and inheritance gaps. Broader than technical debt; its magnitude requires validation. |
| Human-Masterable Software | Software for which responsible humans or teams can demonstrate appropriate understanding, maintenance, recovery and evolution capability, with AI assistance where appropriate. |
| High-Speed Exploration Space | Controlled environment for generating and comparing candidate code, methods and architectures without automatically promoting them into operational systems. |
| Governed Engineering Space | Environment in which changes are accepted only through applicable professional, engineering, safety and authorization gates. |
| Human–AI Qualification Gate | Evidence-based decision boundary between candidate exploration and authorized inheritance or release. |
| Understanding Ownership | Explicit responsibility for demonstrating and maintaining understanding of a defined structural scope. |
| Intergenerational Intelligence Inheritance | Transfer of qualified professional understanding, methods and responsibility to future contributors. |
| Intergenerational Intelligence Debt | Potential burden caused by insufficient qualified successor capability relative to future responsibility needs. |
| PRD / ERD | Product Requirements Document / Engineering Requirements Document, as used in this repository. ERD does not mean entity–relationship diagram in this governance context. |

### 2.1 Proposed Human-Masterability levels

| Level | Meaning |
|---|---|
| L1 — Readable | Responsible contributors can inspect and navigate the relevant artifact. |
| L2 — Understandable | They can describe its purpose, interfaces and relevant behavior. |
| L3 — Explainable | They can justify key decisions and explain evidence and limitations. |
| L4 — Maintainable | They can diagnose, modify, validate and recover the component within authorized boundaries. |
| L5 — Evolvable | The responsible team can compare alternative structures and qualify subsequent evolution. |

These are proposed responsibility-sensitive assessment levels, not a validated psychometric scale.

### 2.2 Measurement conventions

For compatible units and observation intervals, an illustrative residual balance is:

`R(t+1) = max(0, R(t) + G(t) - A(t))`

Here G is new understanding demand and A is qualified absorption. This simplified balance omits forgetting, coupling and changing responsibility weights unless explicitly modeled.

Qualified engineering efficiency is `E_Q = sum(w_i q_i) / (C_H + C_A + C_O)`, where accepted outcomes have q_i = 1, rejected or unqualified outcomes have q_i = 0, weights are predefined, and costs are expressed in comparable units. The multiplier `X_Q = E_Q_AI / E_Q_Historical` requires matched scopes and horizons. Mandatory gates cannot be offset by high aggregate scores.

## 3. Growing Professional Intelligence Architecture

| Term | Definition and boundary |
|---|---|
| Brain Unit (BU) | Addressable intelligence unit with a defined professional responsibility, interfaces, methods and qualification boundary. BU means Brain Unit, not Business Unit. |
| Brain Unit Society (BUSI) | Brain Unit Society Intelligence: a research framework for bottom-up cooperation among autonomous or semi-autonomous intelligence units. |
| Universal Intelligence Chassis (UIC) | Candidate lightweight common infrastructure supporting identity, calling, contracts, state, resources, evidence and governed evolution across professional BUs. It does not centralize all professional intelligence. |
| Intelligence Backplane | Logical common mechanisms enabling qualified interaction among BUs, including identity, calling, mapping and contracts. |
| Function Plugin | Replaceable implementation of a defined function under a stable contract. |
| Method Plugin | Addressable professional method with applicability, parameters, evidence and version identity, beyond a callable function alone. |
| Growing BU Plugin | BU capable of persistent, governed method discovery, comparison, qualification, inheritance and evolution. A proposed capability profile, not a claim of autonomous self-improvement. |
| Intelligence Responsibility | Explicit scope of intelligence work, decisions, evidence and accountability assigned to a unit or participant. |
| BU Contract | Versioned agreement covering identity, responsibility, inputs, outputs, encoding, methods, state, dependencies, qualification, learning and evolution boundaries. |
| State Ownership | Explicit authority and responsibility for reading, changing, preserving and recovering state. |
| Qualified Isolation | Demonstrated containment of unintended effects under defined semantic, state, execution, dependency, evidence, evolution and security conditions. |
| Change Impact Radius | Measured scope of intended and unintended consequences of a change across dependencies and responsibilities. |
| Structural Scaling | Expansion of qualified intelligence through organized responsibilities, reusable structures and parallel growth, accounting for integration costs. Not simply increasing plugin count. |
| Structural Boundary Learning | Evidence-driven retention, extraction, specialization or merging of responsibility boundaries and contracts. |
| Modular Monolith | Single deployment architecture with explicit internal modular boundaries; a possible early MIF implementation before distributed plugins become justified. |
| Conditional Inheritance | Reuse of a qualified method or structure only within documented applicability, compatibility and evidence conditions. |
| Rollback / Recovery | Authorized restoration of a qualified operational state, including compatible data, dependencies and evidence; not merely reverting source code. |

## 4. Structural Intelligence foundations

| Term | Definition and boundary |
|---|---|
| Structural Intelligence (SI) | Research approach that makes intelligence addressable through structures, perspectives, commonality, differences, references, methods and qualified evolution. |
| Structural Geometry | Broad organization of relations, distances, topology, trajectories, references and differences for structural reasoning; not restricted to Euclidean geometry. |
| Perspective | Defined way of observing, encoding, measuring or acting on an object or problem. Its suitability is conditional on the task and evidence. |
| Reference | Structure or criterion against which observations, responses, methods or outcomes are compared. |
| Growing Reference | Reference that is revised, extended or branched through evidence and qualified learning. |
| Recognitive Reference | Reference used to recognize, compare or localize observed structures. |
| Generative Reference | Reference used to generate candidate actions, structures or future states. |
| Residual | Difference or unresolved component relative to a specified reference and perspective. A residual is not automatically an error. |
| CCC | Common structure identified through comparison under a specified perspective. This glossary retains the established SI acronym without introducing a new expansion. |
| Two-Ways CCC | Bidirectional comparison that localizes candidate common structure and directional residuals of both compared objects. Commonality requires qualification before inheritance. |
| Differential Tree | Multigranular organization of differences and related structures supporting localization, comparison and branching. |
| UTN | Universal Type and Name: a naming and typing convention for addressable intelligence objects. |
| Calling Graph | Representation of calling relationships among methods or units, including relevant dependencies; traceability alone does not establish understanding. |
| Calling / Echoing | Interaction pattern in which a caller expresses a need and candidate responders return relevant capabilities, results or evidence. |
| In-Situ Computing | Computation performed in the professional representation and environment appropriate to the task, avoiding unnecessary translation into another encoding. |
| MTE | Minimal Threshold Evolution: SI research concept concerning selection among evolution paths under threshold conditions. Not Method Evolution and Transfer, and not a rule to minimize immediate cost regardless of future consequences. |
| MET | Method Evolution and Transfer: research direction concerning method evolution and transfer. Distinct from MTE. |
| Threshold Debt | Potential future constraint or burden inherited from selecting a path that satisfies immediate thresholds while leaving consequential future requirements unresolved. |
| Evolutionary Freedom | Capacity to retain, discover, compare and qualify alternative future evolution paths without unnecessary lock-in. |
| Growing Intelligence Cantilever | Use of inherited qualified structures as support for further intelligence growth, with explicit qualification and recovery boundaries. |
| FIU | An inherited SI research concept for organizing reusable functional intelligence. |

## 5. Comparative and Hybrid Intelligence

| Term | Definition and boundary |
|---|---|
| LLM | Large Language Model: a learned parameterized model of language or token sequences, often capable of broader tasks. Individual parameters are not assumed to correspond to individual objective laws. |
| Two Anchors of World Intelligence | Conceptual comparison of LLM-based implicit parameterized intelligence and SI-based explicit structural intelligence as different, potentially complementary starting points. Not an exhaustive taxonomy of intelligence. |
| Implicit Method Intelligence | Hypothesized or behaviorally observed method capability encoded in learned representations without an explicit, independently addressable method record. |
| Explicit Structural Intelligence | Intelligence represented through inspectable structures, relations, methods and references. Explicitness does not guarantee correctness. |
| Active Structural Distillation | Controlled elicitation, comparison and qualification of candidate explicit structures or methods from another intelligence system. Behavioral extraction does not establish mechanistic equivalence. |
| Structure-Assisted Learning | Use of qualified structural representations, constraints or evidence to support learning in another system. |
| Comparative Advantage | Conditional advantage of a mechanism or responsibility allocation relative to alternatives under specified tasks, resources and qualification requirements. |
| Hybrid Intelligence | Qualified cooperation among heterogeneous intelligence mechanisms, potentially including LLMs, SI, numerical methods, conventional software and humans. |
| Intelligence Structural Misalignment (ISM) | Candidate mismatch between a system's intelligence organization and the structures required by a professional task or learning lifecycle. Distinct from general AI value alignment. |
| Capability Residual | Shortfall in task performance relative to a defined requirement or reference. |
| Structural Residual | Missing or mismatched organization, representation, mechanism or lifecycle support needed for a task. May contribute to a capability residual; the categories can overlap. |
| Structural Alignment | Adaptation of representations, computation, responsibility and learning mechanisms to professional task structures, subject to qualification. |
| Architecture Distillation | Research process of translating a qualified explicit hybrid mechanism into a candidate computational primitive or learned architecture and comparing its behavior and economics. |

### 5.1 Seven ISM diagnostic perspectives

| Perspective | Diagnostic question |
|---|---|
| Encoding | Does the representation preserve professional semantics and relevant relationships? |
| Computing | Are appropriate native computation mechanisms available? |
| Granularity | Are intelligence objects and responsibilities addressable at suitable levels? |
| Reference | Are comparison criteria, anchors and perspectives appropriate? |
| Learning | Can the required parameters, methods or structures be learned? |
| Lifecycle | Can intelligence persist, adapt, inherit and recover across versions and tasks? |
| Qualification | Can results and changes be independently validated and authorized? |

These perspectives are diagnostic candidates, not mutually exclusive measured categories.

## 6. Scaling, encoding and intelligence spillover

| Term | Definition and boundary |
|---|---|
| Attention | Learned relevance-weighted aggregation mechanism, interpreted here as a candidate relational perspective solution. It is not asserted to be identical to CCC or an objective law. |
| Parameter Scaling | Expansion of model parameter capacity. |
| Data Scaling | Expansion or enrichment of training data under defined quality and resource conditions. |
| Operator Scaling | Proposed research direction exploring the variety, composition and expressive power of computational primitives. More operators do not necessarily improve intelligence. |
| Structural Scaling (architecture sense) | Growth of computational or intelligence organization through qualified structures and responsibility allocation; related to Section 3. |
| Encoding Scaling | Expansion and qualified integration of representation systems, including language, geometry, graphs, trajectories and methods. |
| Native Encoding | Representation preserving task-relevant professional structure without unnecessary conversion. |
| Translation Residual | Information loss, distortion or unresolved mapping arising during conversion between encodings or perspectives. |
| Beyond Language Dependency | Reducing unnecessary reliance on language as the sole intelligence carrier while preserving its comparative advantages. |
| Generalized Intelligence Spillover (GIS) | Hypothesis that learning in suitable structured source tasks or encodings can yield transferable capabilities on independently specified target tasks beyond the original learning objective. Requires controls for leakage, direct exposure, resources and negative transfer. |
| Negative Transfer | Degradation on a target task attributable to transferred learning or structure relative to a matched control. |
| Inherited Intelligence Gain | Qualified benefit obtained by inheriting existing experience, methods or structures. |
| Generated Intelligence Gain | Qualified benefit obtained through new observation, intervention, experimentation or learning. |
| Observation Learning | Learning from observed data or experience without the learner necessarily selecting interventions. |
| Intervention Learning | Learning through deliberately selected actions and observation of their consequences under suitable controls. |

## 7. Professional intelligence and method learning

| Term | Definition and boundary |
|---|---|
| Parameter Learning | Adaptation of parameters within a defined method structure and qualified applicability boundary. |
| Representation Learning | Learning an encoding or representation suitable for relevant tasks. |
| Operator Learning (SAE-GHI sense) | Learning to select, construct or compose computational primitives. This broad research usage differs from the conventional neural-operator literature's learning of mappings between function spaces. |
| Method Learning | Persistent discovery, comparison, qualification and conditional inheritance of methods, including structural alternatives rather than parameter tuning alone. |
| Structural Learning | Learning or revising the organization of objects, responsibilities, boundaries, relations or computational structures. |
| Learning Method Learning | Recursive research direction in which the mechanisms used to learn methods themselves become addressable learning objects. |
| Method-Level Addressability | Ability to identify, compare, invoke, version, qualify, inherit and recover a method as a distinct object. |
| Mother Method | Existing method serving as a lineage and comparison reference for candidate variants. |
| Method Differential Tree | Versioned organization of methods by lineage, common structures, differences, applicability and evidence. |
| Method Dispatch | Selection and invocation of an applicable method under defined task conditions and qualification constraints. |
| Parameter Learning Sub-Loop | Local adaptation and validation loop within a selected method. |
| Method Learning Loop | Persistent residual localization, candidate discovery, comparison, experiment, qualification and inheritance cycle. |
| Professional Intelligence Space | First-level logical space containing domain objects, references, selected methods, parameters and native task execution. |
| Method Intelligence Space | Second-level logical space containing addressable methods, lineage, comparison, evidence and persistent method learning. |
| MIF | Market Intelligence Framework: proposed professional engineering testbed for hybrid market intelligence and growing parameter and method learning. Not Market Informetrics in this repository. |
| AI Geometrics | Candidate geological and spatial intelligence research domain used for cross-domain structural comparison. |
| Pattern Matching BU | Professional BU responsible for qualified pattern representation, matching methods, parameters and relevant learning. |
| Controlled Delta Experiment | Comparison designed to isolate a specified change against a frozen reference, with other consequential factors controlled or reported. |

## 8. Research qualification and relay

| Term | Definition |
|---|---|
| Qualification | Evidence-based determination that an object, method or result meets predefined requirements within a specified scope. |
| High Water Mark (HWM) | Current research recognition preserved with its evidence status, consequences and open qualification requirements. Not necessarily an established empirical result. |
| Guiding Principle (GP) | Revisable research or engineering decision rule grounded in current recognitions. |
| Open Residual (OR) | Localized unresolved research question or candidate gap, not necessarily an observed defect. |
| Relay Piece (RP) | Bounded research contribution that another participant can inherit, test, revise or extend. |
| MVP | Minimum Viable Product or experimental prototype sufficient to test a defined mechanism; not necessarily production-ready. |
| Baseline | Explicit comparator with documented capabilities, resources, data access and evaluation conditions. |
| Ablation | Controlled removal or alteration of a mechanism to estimate its contribution and interactions. |
| Falsification Condition | Predefined evidence that would contradict or materially narrow a hypothesis. |
| Longitudinal Intelligence Growth | Change in qualified capability, adaptation cost and inheritance across successive tasks or versions. |
| Evidence Status | Distinction among principles, conceptual frameworks, candidate designs, hypotheses and empirically supported findings. |

### 8.1 Canonical baseline identifiers

| ID | Architecture |
|---|---|
| B0 | LLM Only |
| B1 | LLM + Conventional Tools |
| B2 | Conventional Professional Software |
| B3 | LLM + Structured SI BUs |
| B4 | LLM + Growing SI Method Learning |

The identifiers are not rankings. Comparisons require matched task conditions, explicit resource budgets and independent qualification.

### 8.2 MIF engineering stages

| ID | Stage |
|---|---|
| M0 | Modular MVP |
| M1 | Parameter Adaptation |
| M2 | Method Learning |
| M3 | Common Backplane |
| M4 | Qualified Plugins |
| M5 | Growing BU Society |

Architecture distillation may proceed in parallel when suitable evidence exists. These roadmap identifiers are distinct from local method identifiers such as PM-M0 and PM-M1.

## 9. Research lineage abbreviations

| Acronym | Research title or established concept |
|---|---|
| SAE-GHI | Sustainable AI Engineering and Growing Hybrid Intelligence |
| CORI | Collective Overreaction and Response Intelligence |
| ERRI | Embodied Rational Reference Intelligence |
| GRI | Growing Reference Intelligence |
| DSMEI | Dual-System Mountain-Echo Intelligence |
| BUSI | Brain Unit Society Intelligence |
| NCII | Node CCC Intelligence Inheritance |
| EFI | Evolutionary Freedom of Intelligence |
| SISL | Inherited secondary-structure library research; consult its original repository for canonical expansion. |
| CICWE | Comparative Intelligence of CCC Encoding and Word Encoding |
| GSTFI | Inherited Transformer and structural adaptation research; consult its original repository for canonical expansion. |
| MCPMA-2027 | Inherited market pattern matching algorithm research; consult its original repository for canonical expansion. |

## 10. Terminology maintenance

Prefer the canonical forms **Brain Unit**, **Universal Type and Name**, **Minimal Threshold Evolution**, **Method Evolution and Transfer**, and **Market Intelligence Framework**. Preserve distinctions between an architecture proposal and a demonstrated capability, between a candidate common structure and qualified inheritance, and between an illustrative reference and measured performance.

A proposed terminology revision should record the term, previous definition, proposed definition, triggering residual, evidence, affected documents and compatibility conditions. Avoid silently redefining a term already used in inherited research.

## 11. Related documents

- [README](README.md) and [Research Map](RESEARCH-MAP.md)
- [5X Rational Reference](AI-CODING-5X-RATIONAL-REFERENCE.md)
- [5X Rational Reference (PDF)](AI-CODING-5X-RATIONAL-REFERENCE.pdf)
- [MIF Architecture and Engineering Guidance Update](MIF-ARCHITECTURE-AND-ENGINEERING-GUIDANCE-UPDATE.md)
- [High Water Marks](research/HIGH-WATER-MARKS.md)
- [Guiding Principles](research/GUIDING-PRINCIPLES.md)
- [Claims and Testable Hypotheses](research/CLAIMS-AND-TESTABLE-HYPOTHESES.md)
- [Baselines and MVP Validation](research/BASELINES-AND-MVP-VALIDATION.md)
- [Open Residuals and Relay](research/OPEN-RESIDUALS-AND-RELAY.md)
- [5X Governance Specification](specs/SPEC-001-5X-Human-AI-Engineering-Governance.md)
- [UIC and Growing BU Contract](specs/SPEC-002-Universal-Chassis-and-Growing-BU-Plugin-Contract.md)
- [MIF Hybrid Learning Specification](specs/SPEC-003-MIF-Hybrid-Parameter-and-Method-Learning.md)

> A growing glossary should preserve semantic continuity without freezing the intelligence that gives its concepts meaning.
