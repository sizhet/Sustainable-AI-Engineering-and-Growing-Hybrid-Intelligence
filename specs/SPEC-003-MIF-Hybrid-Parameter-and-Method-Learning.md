# SPEC-003 — MIF Hybrid Parameter and Method Learning

*Two Interacting Intelligence Spaces, Controlled Experiments and Growing Method Intelligence*

**Project:** Sustainable AI Engineering and Growing Hybrid Intelligence (SAE-GHI)  
**Version:** v0.1.0 | **Date:** 2026-12-28  
**Status:** Proposed engineering specification; implementation and empirical qualification pending.

![MIF engineering and intelligence evolution](../figures/Fig-010-MIF-Engineering-and-Intelligence-Evolution.png)

## 1. Purpose and scope

This specification extends the Market Intelligence Framework (MIF) engineering guidance with an operational distinction between parameter adaptation and method evolution. It complements, rather than replaces, the MIF core architecture. Its initial implementation target is a Pattern Matching Brain Unit (BU), with later transfer to Metric, Scoring, Risk and other professional BUs subject to qualification.

MUST denotes a requirement for conformance to this proposed specification, SHOULD a recommended practice, and MAY an optional capability. These terms do not imply an established industry standard.

The objective is not autonomous trading or guaranteed financial performance. It is the controlled growth of professional intelligence through reproducible learning, independent qualification, and conditional inheritance.

## 2. Architectural invariants

- A method MUST have an addressable identity, version, responsibility, applicability conditions and evidence record.
- Parameter adaptation MUST NOT silently alter the method's structural definition or output semantics.
- Candidate discovery, experimental execution, qualification and production promotion MUST be distinct responsibilities, even when implemented in one process.
- Production state MUST be protected from experimental writes. A learning BU MUST NOT grant itself promotion authority.
- A qualified method MUST retain its applicability boundaries, unresolved residuals and recovery path.
- Professional computation SHOULD remain in its native representation where conversion to language adds no value.
- Human–AI governance MUST follow [SPEC-001](SPEC-001-5X-Human-AI-Engineering-Governance.md); plugin boundaries MUST follow [SPEC-002](SPEC-002-Universal-Chassis-and-Growing-BU-Plugin-Contract.md).

## 3. Two interacting intelligence spaces

| Responsibility | Professional Task Intelligence | Method Intelligence |
|---|---|---|
| Primary objects | Events, trajectories, metrics, scores | Methods, applicability, lineage, evidence |
| Reference | Domain task and result reference | Method comparison and qualification reference |
| Computation | Native numerical, statistical or structural execution | Residual localization, comparison, selection and inheritance |
| Learning | Parameter Learning Sub-Loop | Method Learning Loop |
| Output | Qualified result or explicit failure | Qualified method candidate or retained research residual |

The distinction is logical, not a requirement for separate physical services. A modular monolith with typed interfaces is sufficient for the first MVP.

```mermaid
flowchart TD
    A[Professional Task and Reference] --> B[Select Qualified Method]
    B --> C[Native Method Execution]
    C --> D[Result Qualification]
    D --> E[Residual Localization]
    E --> F[Parameter Learning Sub-Loop]
    F --> C
    E --> G[Method Learning Loop]
    G --> H[Candidate Method and Two-Ways CCC]
    H --> I[Controlled Experiment]
    I --> J[Qualification and Authorization]
    J -->|Promote| K[Growing Method Differential Tree]
    K --> B
    J -->|Revise or reject| G
```

Both loops operate under explicit budgets and stopping conditions. A result residual is evidence for diagnosis, not automatic proof that either parameters or methods must change.

## 4. Method-level addressability

A method record MUST distinguish the stable method family from its immutable implementation version and parameter snapshot. UTN (Universal Type and Name) provides identification; it does not establish semantic equivalence.

| Field | Required meaning |
|---|---|
| method_id / version | Stable identity and immutable version |
| parent_refs | Qualified or experimental ancestors |
| responsibility | Professional task and output semantics |
| applicability | Conditions, exclusions and known limitations |
| encoding / reference | Native representation, metric and reference versions |
| parameter_schema | Types, domains, constraints and defaults |
| structural_definition | Algorithm, dependencies and executable artifact reference |
| common_structure / delta | Candidate inherited structure and explicit changes |
| evidence_refs | Reproducible experiment and qualification records |
| status / recovery_ref | Lifecycle state and compatible recovery target |

A Growing Method Differential Tree is a navigable view of method lineage. Multiple-parent inheritance MAY be represented by typed graph edges; the underlying graph MUST prevent cyclic ancestry. Shared ancestry does not imply that a child inherits all qualifications.

## 5. Parameter Learning Sub-Loop

For a fixed method structure M, define a candidate parameter vector θ in an admissible domain Θ(M). An illustrative optimization objective is:

$$
\theta^* \in \arg\min_{\theta\in\Theta(M)} L_{\mathrm{train}}(M,\theta;D_{\mathrm{train}}).
$$

The objective, constraints and data partition MUST be frozen for each experiment. The optimizer MAY use grid search, Bayesian optimization, gradient methods or another appropriate numerical procedure. The specification does not require a particular optimizer.

Operational sequence:

1. Identify a parameter-sensitive residual and freeze the method version, reference, data snapshot and baseline parameter snapshot.
2. Declare the search space, objective, constraints, compute budget, seed policy and stopping rule.
3. Execute candidate configurations in isolation; preserve unsuccessful trials as evidence.
4. Select configurations using training and validation data only. Evaluate the selected configuration against a reserved chronological test or prospective protocol.
5. Compare result quality, robustness, resource consumption and downstream contract compatibility.
6. Qualify and authorize a new immutable parameter snapshot, or retain the current snapshot.
7. Monitor drift and rollback conditions after promotion.

Changing a distance threshold within a declared range is parameter adaptation. Replacing the distance definition, changing trajectory alignment semantics or introducing a new representation is method evolution. A hyperparameter that changes the method's structural contract MUST be treated as a method-level change regardless of its implementation name.

## 6. Residual localization and escalation

Residuals MUST be expressed relative to an explicit reference and recorded with scope, evidence, uncertainty and impact. A residual may be caused by data defects, reference defects, insufficient parameters, method limitations, integration problems or changing domain conditions.

| Diagnostic observation | Candidate action |
|---|---|
| Missing or inconsistent data | Repair data or encoding before learning |
| Sensitivity within admissible parameter space | Controlled parameter experiment |
| Persistent residual across qualified parameter trials | Investigate method-level alternatives |
| Incompatible metric or reference semantics | Review reference and perspective mapping |
| Repeated cross-BU duplication or dependency failure | Investigate structural learning |
| Insufficient evidence or budget | Retain unresolved residual; abstain from promotion |

Escalation SHOULD consider the cost and information gain of competing diagnostic experiments. Minimal Threshold Evolution (MTE) motivates selecting a feasible qualified intervention rather than automatically choosing the most complex alternative. A failed parameter search does not prove that all possible parameter configurations are inadequate.

## 7. Method Learning Loop

The method loop MUST preserve the distinction between a plausible candidate and a qualified method.

1. **Localize:** identify the task, reference, residual and affected structural node.
2. **Retrieve:** locate qualified methods, historical experiments and relevant failure evidence.
3. **Propose:** generate candidate methods through human expertise, LLM-assisted discovery, SI structural decomposition or numerical research.
4. **Compare:** apply Two-Ways CCC to identify candidate common structure and directional residuals between the parent and candidate.
5. **Design:** freeze a controlled delta experiment, including comparators, acceptance criteria and resource limits.
6. **Execute:** run native professional computations in an isolated environment.
7. **Qualify:** independently evaluate evidence, applicability, robustness, cost and compatibility.
8. **Inherit:** record the qualified method, conditional inheritance and residuals; authorize promotion separately.
9. **Observe:** monitor the promoted version and reopen residuals when evidence changes.

Two-Ways CCC is a structural comparison mechanism, not a proof of equivalence. Candidate common structure MUST be tested under relevant applicability conditions. Directional residuals SHOULD include both what the candidate adds and what the parent preserves that the candidate may lose.

## 8. Hybrid intelligence responsibility allocation

| Participant | Primary contribution | Boundary |
|---|---|---|
| LLM | Candidate generation, explanation, code proposals, cross-domain associations | Textual plausibility is not independent qualification |
| SI mechanisms | Structural localization, CCC, differential lineage, reference and method organization | Explicit structure is not proof of correctness |
| Numerical/statistical engines | Native computation, optimization, uncertainty and experiment execution | Numerical success depends on valid data and objectives |
| Human professionals | Domain semantics, risk constraints, interpretation and accountable authorization | Human judgment also requires evidence and review |
| UIC | Identity, calling, state isolation, evidence and lifecycle services | Chassis does not own professional method semantics |

Responsibility allocation is itself a learning object. Alternative allocations SHOULD be compared under comparable resource budgets rather than assuming that any participant is universally superior.

## 9. Logical interfaces and lifecycle

The following interfaces specialize SPEC-002 without requiring a new service platform:

```text
invoke(request, method_ref, parameter_ref) -> result_ref
propose_candidate(residual_ref, parent_ref) -> candidate_ref
run_experiment(candidate_ref, frozen_protocol) -> evidence_ref
qualify(candidate_ref, evidence_ref) -> qualification_record
promote(qualified_ref, authorization) -> release_ref
recover(release_ref, recovery_plan, authorization) -> recovery_record
```

A candidate reference MAY identify a parameter snapshot, method version or structural change. Every call MUST carry an immutable reference or resolve a version before execution. Results MUST record the resolved version, data and reference identity, status and provenance. Failed or partial results MUST NOT masquerade as successful results.

Suggested lifecycle: DRAFT → EXPERIMENTAL → EVALUATED → QUALIFIED → PROMOTED → RETIRED. REJECTED and SUSPENDED are explicit alternative states. Qualification and promotion are separate transitions. Changes to evidence or applicability MAY invalidate qualification; history MUST remain auditable.

## 10. Minimal experiment record

The following YAML is illustrative, not a validated schema or executed experiment.

```yaml
experiment_id: mif.pm.exp.001
status: planned
learning_object: method
residual_ref: mif.pm.residual.timescale.001
parent_method_ref: mif.pm.anchor_distance@0.1.0
candidate_method_ref: mif.pm.multiscale_distance@0.1.0-exp.1
reference_ref: mif.pm.reference@0.1.0
controlled_delta: trajectory_time_scale_alignment
preserve:
  - input_availability_semantics
  - output_score_contract
  - baseline_data_snapshot
protocol:
  data_partition: chronological_train_validation_reserved_test
  parameter_budget: predeclared_equal_budget
  metrics:
    - matching_quality
    - robustness_across_regimes
    - latency
    - downstream_score_compatibility
  acceptance_policy_ref: mif.pm.qualification@0.1.0
  stopping_rule: predeclared
qualification:
  status: pending
  evidence_refs: []
  authorization_ref: null
recovery_ref: mif.pm.anchor_distance@0.1.0
```

Before execution, all symbolic references MUST resolve to actual immutable artifacts, and budgets, metrics and thresholds MUST be specified numerically where appropriate. This example deliberately contains no fabricated results.

## 11. MIF worked scenario: Pattern Matching BU

Assume an initial anchor-relative trajectory matching method compares normalized sequences using a fixed distance definition. It exposes parameters for window length, threshold and permitted alignment range.

**Stage A — Parameter adaptation.** The BU observes reduced matching quality in a specified historical regime. It first verifies data availability, anchor identity and metric semantics. It then tests admissible windows and thresholds under a frozen protocol. A qualified configuration can be inherited without changing the method identity.

**Stage B — Method evolution.** Suppose the remaining residual is associated with different trajectory time scales. An LLM and domain expert propose a multiscale alignment candidate. SI comparison localizes the common anchor-relative representation, the new alignment mechanism, and potential losses in interpretability or computational cost. Numerical engines execute the parent and candidate with comparable tuning budgets.

**Stage C — Qualification.** Compare independently labeled or otherwise predeclared matching targets, stability across regimes, latency and downstream scoring semantics. A candidate that improves matching but breaks the score contract MUST NOT be promoted as a compatible replacement. It may remain experimental or require a separately governed contract migration.

**Stage D — Inheritance.** If the candidate qualifies only for a defined regime, register it as a conditional child rather than globally replacing the parent. Method selection can dispatch between the two under validated applicability rules. Preserve the previous method and parameter snapshot for recovery.

**Stage E — Further growth.** If several BUs independently require the same qualified normalization or metric mapping mechanism, consider a controlled common-backplane extraction. This is structural learning, not merely parameter or method adaptation.

See [EX-001](../examples/EX-001-MIF-Pattern-Matching-BU-Growth.md) for the companion worked example.

## 12. Financial evidence and operational safeguards

MIF experiments MUST respect information availability at the decision timestamp, including publication delays, revisions, corporate actions and universe membership. Chronological partitions, appropriate gaps for overlapping labels, and point-in-time datasets SHOULD be used where applicable. Repeated use of a test set for selection invalidates its independence; subsequent confirmation requires new reserved or prospective evidence.

When evaluating investment-related outputs, distinguish matching accuracy from downstream decision utility. Any portfolio evaluation MUST account for relevant transaction costs, liquidity, turnover, exposure and risk constraints. Backtests do not establish future profitability. Experimental methods MUST NOT acquire live execution permissions through learning or promotion alone. Live deployment, if separately authorized, requires operational and risk controls appropriate to the use case.

## 13. Qualification, inheritance and recovery

Qualification MUST include correctness, comparative advantage, applicability, reproducibility, downstream compatibility, human-masterability and operational readiness. Mandatory safety and risk gates are noncompensatory: a higher aggregate score cannot offset a failed mandatory gate.

A qualification record MUST state the comparator, evidence, accepted conditions, rejected conditions, reviewer, decision and recovery plan. Conditional inheritance may preserve a parent's representation or tested component, but changed assumptions and interactions require new evidence.

Recovery MUST restore a compatible combination of method, parameter, contract and state versions. Where irreversible effects exist, recovery requires an explicit compensating procedure rather than a claim that rollback erases prior effects.

## 14. Minimal implementation roadmap

| Stage | Deliverable | Exit evidence |
|---|---|---|
| M0 Modular MVP | Typed Pattern Matching BU and reproducible baseline | Repeatable native execution |
| M1 Parameter Adaptation | Isolated tuning loop and parameter registry | Qualified snapshot and recovery test |
| M2 Method Learning | Candidate registry, CCC comparison and method lineage | One independently evaluated method branch, including rejection if warranted |
| M3 Common Backplane | Evidence-based extraction of shared mechanisms | Compatibility and reuse comparison |
| M4 Qualified Plugins | Versioned replacement and isolation | Fault, migration and recovery tests |
| M5 Growing BU Society | Coordinated learning across professional BUs | Longitudinal evidence of qualified reuse and responsibility coverage |

Architecture distillation MAY proceed in parallel whenever a mechanism has sufficient evidence. The 5X Rational Reference remains an adaptive governance anchor, not a required measured speedup or a ceiling on exploration.

## 15. Comparative validation

Use the common research baselines B0 (LLM Only), B1 (LLM + Conventional Tools), B2 (Conventional Professional Software), B3 (LLM + Structured SI BUs), and B4 (LLM + Growing SI Method Learning). Record exact capabilities and resource budgets; B2 may include conventional optimization and model selection. Compare matched tasks and time horizons.

Recommended ablations: fixed parameters versus adaptation; adaptation versus method evolution; unstructured candidate history versus addressable lineage; with versus without explicit CCC comparison; and alternative human–AI responsibility allocations.

Measure result quality, adaptation cost, qualified engineering throughput, understanding residual, change impact radius, method reuse and recovery success. Longitudinal growth requires repeated independent tasks, not simply an increasing registry size.

Candidate hypotheses: separate loops improve diagnostic efficiency; method-level addressability reduces repeated failed experiments; conditional inheritance improves reuse without unacceptable regression; hybrid responsibility allocation improves resource-adjusted results. Each is weakened or falsified within its tested scope if matched alternatives perform equally or better without the proposed mechanism. Report negative results and uncertainty.

## 16. MVP conformance checklist

- [ ] Versioned method, parameter and reference identities resolve correctly.
- [ ] Native execution is reproducible on frozen data.
- [ ] Parameter search has explicit boundaries and stopping rules.
- [ ] Structural changes are routed to method-level review.
- [ ] Residuals and failed experiments remain addressable.
- [ ] Candidate experiments cannot mutate production state.
- [ ] Independent qualification and authorized promotion are recorded.
- [ ] Conditional inheritance and compatible recovery are demonstrated.
- [ ] Financial temporal integrity and risk boundaries are checked.
- [ ] Human owners can explain, maintain and recover the BU.

## 17. Open residuals and repository relationships

Open research includes reliable residual attribution, method similarity metrics, uncertainty-aware dispatch, optimal learning budgets, reference evolution, multi-parent inheritance, negative transfer, and learning the learning method itself. These are research opportunities, not requirements to solve before M0.

This specification primarily supports HWM-19 and HWM-20, with HWM-04–06 and HWM-08–12 providing governance and architectural constraints.

- [MIF architecture guidance update](../MIF-ARCHITECTURE-AND-ENGINEERING-GUIDANCE-UPDATE.md)
- [Growing BU Plugins](../papers/SAE-GHI-006-From-Function-Plugins-to-Growing-BU-Plugins.md)
- [Intelligence Structural Misalignment](../papers/SAE-GHI-011-Intelligence-Structural-Misalignment.md)
- [Hybrid Intelligence and Architecture Evolution](../papers/SAE-GHI-012-Hybrid-Intelligence-and-Architecture-Evolution.md)
- [Baselines and MVP validation](../research/BASELINES-AND-MVP-VALIDATION.md)
- [Open residuals and relay](../research/OPEN-RESIDUALS-AND-RELAY.md)

> Parameter learning improves a method within its qualified structural space. Method learning discovers and qualifies new spaces in which professional intelligence can continue to grow.
