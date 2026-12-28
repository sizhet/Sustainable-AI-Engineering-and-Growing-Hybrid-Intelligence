# EX-001 — MIF Pattern Matching BU Growth

*From Parameter Adaptation to a Growing Method Differential Tree*

**Repository:** Sustainable AI Engineering and Growing Hybrid Intelligence (SAE-GHI)  
**Version:** v0.1.0 | **Date:** 2026-12-28  
**Status:** Illustrative MVP design; synthetic worked example, not an executed financial experiment.

![MIF engineering and intelligence evolution](../figures/Fig-010-MIF-Engineering-and-Intelligence-Evolution.png)

## 1. Purpose and scope

This example demonstrates how a Market Intelligence Framework (MIF) Pattern Matching Brain Unit (BU) can grow from a reproducible professional method into a governed method-learning system. It implements the conceptual responsibilities of [SPEC-001](../specs/SPEC-001-5X-Human-AI-Engineering-Governance.md), [SPEC-002](../specs/SPEC-002-Universal-Chassis-and-Growing-BU-Plugin-Contract.md), and [SPEC-003](../specs/SPEC-003-MIF-Hybrid-Parameter-and-Method-Learning.md).

The objective is not to maximize the number of matching algorithms or to demonstrate trading profitability. It is to establish a small, observable learning cycle in which the system can improve parameters, identify persistent residuals, propose structural changes, qualify them independently, and inherit the resulting intelligence without losing previously qualified capabilities.

The example uses a simplified anchor-relative trajectory distance as a mother method. It is not a replacement for the richer VIP Sequence search and anchor-selection research in MCPMA-2027. Those mechanisms may later enter the same method ecology as independently qualified candidates.

## 2. BU responsibility and initial contract

The Pattern Matching BU retrieves historical trajectory candidates that satisfy a declared matching perspective. It does not own market data ingestion, portfolio allocation, risk authorization, or execution of trades.

| Contract element | Initial MVP definition |
|---|---|
| Identity | `mif.pattern_matching`, version `0.1.0`, illustrative UTN |
| Responsibility | Retrieve and rank comparable trajectory segments |
| Input | Versioned trajectory reference, anchor, observation cutoff, perspective, candidate universe |
| Output | Candidate IDs, distance, method and parameter versions, coverage, evidence reference, failure status |
| Native encoding | Time-indexed numerical trajectories with explicit units and missing-data masks |
| State ownership | Method registry, parameter snapshots and local experiment records |
| Dependencies | Market Data BU, Metric Intelligence BU, reference and evidence services |
| Qualification | Reproducibility, retrieval accuracy, temporal integrity, robustness and cost |
| Learning | Bounded parameter search and isolated method experiments |
| Evolution boundary | No unapproved change to score semantics, upstream data or downstream contracts |

The owner is a designated human professional or accountable engineering team. The Universal Intelligence Chassis (UIC) provides identity, calling, evidence, permissions and version resolution; the BU retains professional method responsibility. A modular monolith is sufficient for the first trusted-code MVP. Untrusted candidate code requires a stronger execution boundary.

## 3. Register the mother method

Let a positive price trajectory be represented by anchor-relative log prices:

$$
z_i=\log(p_i/p_0),\qquad i=0,\ldots,n.
$$

The anchor and observation interval must be fixed by information available at the query cutoff. Nonpositive values, missing observations and inconsistent sampling are handled explicitly or rejected; they are not silently imputed.

For equal-length, equally sampled trajectories, define the illustrative mother method `PM-M0`:

$$
d_0(q,c;w)=\sqrt{\frac{\sum_{i=1}^{n}w_i(q_i-c_i)^2}{\sum_{i=1}^{n}w_i}},\qquad w_i\geq 0,\quad \sum_i w_i>0.
$$

Smaller distances indicate closer agreement under this particular perspective. The distance is not a probability, a forecast, or a measure of investment value. An anchor-relative representation removes absolute price level but does not remove volatility, sampling, regime or event differences.

The method registry records identity, version, formula, applicability, parameter schema, reference identity, code hash, evidence, owner and recovery target. Initial qualification is pending until tests are actually executed.

## 4. Stage A — Parameter Learning Sub-Loop

Freeze the method structure, data definition, metric semantics and output contract. Candidate parameters include observation-window length, nonnegative weights, retrieval threshold and maximum candidate count. Window changes are permitted only within the registered method's applicability and must not expose future observations.

A bounded search may compare uniform weights with predeclared recency weights and several thresholds. Use chronological development folds and a frozen validation protocol. Optimize retrieval utility subject to minimum coverage, latency and robustness constraints. A threshold that rejects every difficult query must not be rewarded as an improvement.

The loop is:

1. Select a qualified method and immutable parameter baseline.
2. Propose a bounded parameter candidate.
3. Execute the same method on a versioned development dataset.
4. Record utility, coverage, uncertainty, cost and failure cases.
5. Independently qualify the selected snapshot on untouched evaluation data.
6. Promote only with authorization; otherwise retain the baseline and evidence.

A parameter snapshot is a child configuration, not automatically a new method node. Changes to the alignment rule, representation or distance semantics require method-level qualification.

## 5. Stage B — Localize the persistent residual

Consider a synthetic trajectory query and two historical candidates, expressed in log-return units. The values below are constructed for explanation, not taken from market data.

| Index | Query Q | Candidate A | Candidate B |
|---:|---:|---:|---:|
| 0 | 0.00 | 0.00 | 0.00 |
| 1 | 0.02 | 0.01 | 0.02 |
| 2 | 0.04 | 0.02 | 0.03 |
| 3 | 0.02 | 0.04 | 0.01 |
| 4 | 0.00 | 0.02 | 0.00 |

With uniform weights and the anchor excluded, the mother-method distances are approximately 0.01803 for A and 0.00707 for B. B therefore ranks ahead of A under pointwise alignment. A has a later peak and has not returned to its anchor at the end of the observation interval. It may represent a delayed partial pattern, but it is not automatically a better match.

Suppose a separate, predeclared professional perspective values delayed or stretched patterns. A persistent failure to retrieve such patterns after bounded parameter adaptation becomes a candidate time-scale residual. This is a hypothesis about the source of error, not proof of structural insufficiency.

Before escalating, check data integrity, anchor stability, reference mismatch, sampling frequency, label quality, search coverage and parameter-search adequacy. A data defect should be repaired as a data defect. A changed professional objective requires a new reference or perspective rather than a disguised optimization.

## 6. Stage C — Discover candidate methods through Two-Ways CCC

The LLM may propose a bounded monotonic alignment method, a multi-scale resampling method, or a feature-based trajectory comparison. Numerical engines execute the candidates; SI organizes common structure, directional residuals and lineage; human professionals qualify the matching semantics.

Compare mother method `PM-M0` with candidate `PM-M1`, a bounded alignment method:

| Perspective | Candidate common structure (CCC) | M0-specific residual | M1-specific residual |
|---|---|---|---|
| Representation | Anchor-relative log trajectory | Fixed index correspondence | Explicit alignment path |
| Objective | Compare trajectory shape | Timing deviations directly penalized | Timing deviations partly accommodated |
| Constraints | Observation cutoff, valid data, bounded cost | Equal sampling and length | Warp band, slope and endpoint constraints |
| Evidence | Reproducible candidate evaluation | Existing pointwise baseline | New invariance and distortion tests |

This comparison is directional: M1 may recover useful delayed patterns, while M0 may preserve timing distinctions that M1 obscures. The common block is only a candidate for inheritance until its semantic and empirical compatibility is established.

One possible M1 definition is:

$$
d_1(q,c)=\min_{\pi\in\Pi_b}\left[\frac{1}{|\pi|}\sum_{(i,j)\in\pi}(q_i-c_j)^2+\lambda W(\pi)\right]^{1/2}.
$$

Here $\Pi_b$ is a declared set of monotonic, endpoint-constrained paths with a bounded index deviation and slope restrictions. $W$ is a nonnegative dimensionless warping penalty, and $\lambda$ is a nonnegative coefficient in squared log-return units. The exact path constraints, normalization and optimizer must be registered before evaluation. A conventional dynamic-time-warping implementation must not be assumed to optimize this path-normalized objective without verification.

No numerical M1 result is asserted. In particular, a lower optimized distance does not establish improved retrieval: the extra flexibility can create false matches. M1 may be rejected if it erases economically meaningful timing differences.

## 7. Stage D — Controlled delta experiment

Use three comparison arms:

| Arm | Method | Parameter treatment |
|---|---|---|
| A | M0 | Frozen baseline snapshot |
| B | M0 | Qualified bounded parameter search |
| C | M1 | Comparable search budget, separately registered parameters |

Keep the query set, candidate universe, information cutoff, labels, evaluation horizon and resource accounting comparable. Compare B against A for parameter gain and C against B for incremental method gain. A fourth arm with a conventional alignment implementation can help separate SI organization benefits from ordinary algorithmic improvements.

Build synthetic fixtures with known transformations: identical paths, level shifts, delayed peaks, amplitude changes, missing observations and adversarially similar but semantically different paths. Include real historical data only under a point-in-time protocol. Use purged or embargoed chronological splits where overlapping windows or labels could leak information. Fit normalization and parameters on development data only. Do not reuse the final test set for iterative selection.

Measure precision@k or recall@k against independently specified relevance labels, coverage, false-match rate, stability across regimes, runtime, memory, adaptation cost and downstream compatibility. Report uncertainty using a dependence-aware method such as block resampling when appropriate. Matching quality and any subsequent predictive or economic utility are separate outcomes.

An illustrative acceptance policy might require a predeclared improvement margin in the delayed-pattern subset, noninferiority in timing-sensitive cases, minimum coverage, and all mandatory integrity and resource gates. Actual margins must be chosen before observing evaluation results; no universal threshold is proposed here.

## 8. Minimal experiment record

```yaml
experiment_id: PM-EXP-001
status: planned_not_executed
owner: assigned_pattern_matching_owner
baseline_method: PM-M0@0.1.0
candidate_method: PM-M1@0.1.0-candidate
residual: delayed_or_stretched_pattern_retrieval
candidate_ccc:
  - anchor_relative_representation
  - observation_cutoff_contract
method_delta: bounded_monotonic_alignment
protocol:
  data_snapshot: pending
  chronological_splits: pending
  relevance_definition: pending
  search_budget: pending
  acceptance_margins: pending
  independent_evaluator: pending
metrics:
  - retrieval_precision_at_k
  - coverage
  - false_match_rate
  - runtime
  - downstream_compatibility
results: null
qualification: pending
promotion_authorized: false
recovery_target: last_qualified_release
```

The record deliberately contains pending fields rather than fabricated experiment IDs, evidence or performance results. Execution is blocked until required protocol fields are resolved and frozen.

## 9. Stage E — Conditional inheritance and method-tree growth

```text
PM-M0  Pointwise anchor-relative distance
  |-- P0  Baseline parameter snapshot
  |-- P1  Candidate tuned snapshot (parameter branch)
  |-- PM-M1  Bounded alignment (method branch, pending)
  |     |-- Applicability: delayed-pattern perspective
  |     |-- CCC: anchor-relative representation
  |     |-- Delta: bounded alignment path
  |     `-- Evidence: PM-EXP-001 (planned)
  `-- Open residual: amplitude and regime sensitivity
```

The registry distinguishes parameter configurations from structural method branches. A method branch can have multiple parents in a more general lineage graph; the tree above is a minimal presentation, not a restriction on future inheritance.

If M1 passes qualification only for delayed-pattern retrieval, retain M0 for timing-sensitive queries and dispatch M1 only within its qualified applicability. If both fail, retain the residual and investigate another candidate. If evidence is inconclusive, retain M1 as experimental without production authorization. Preserve rejected candidates and failure evidence to reduce repeated exploration.

A qualified child does not inherit all of its mother's qualifications automatically. The inherited common block, changed block and affected dependencies require appropriate regression checks. MTE (Minimal Threshold Evolution) favors a feasible, low-threshold path under the declared constraints; it does not justify bypassing qualification.

## 10. Stage F — Plugin promotion, compatibility and recovery

A promotion changes the active method or parameter reference through an authorized, versioned operation. It does not allow the learning loop to rewrite production state directly.

The Scoring Intelligence BU must know whether the returned distance uses fixed or warped alignment. Raw M0 and M1 distances must not be treated as interchangeable scores merely because their numerical types match. Either retain separate metric identities or independently qualify a common calibration. A changed calibration is itself a versioned method with evidence.

Run contract tests, downstream replay and shadow evaluation before promotion. Record the previous method, parameter snapshot, reference and compatible state version. Recovery restores that qualified combination and checks downstream consistency; irreversible external effects require separate compensation plans. This example authorizes no trading or external financial action.

The Human–AI Qualification Gate requires purpose, structural fit, comparative advantage, correctness, understanding, operational readiness and authorization. The accountable owner must be able to explain the alignment change, reproduce the experiment, identify failure cases and recover the previous release. This is Human-Masterability at the relevant responsibility level, not a requirement that every engineer understand every BU.

## 11. Two interacting learning spaces

```text
METHOD INTELLIGENCE SPACE
Residual -> Retrieve methods -> Propose candidate -> Two-Ways CCC
    ^                    -> Experiment -> Qualification -> Inheritance
    |                                      |
    | evidence and residual                | qualified method reference
    |                                      v
PROFESSIONAL TASK INTELLIGENCE SPACE
Query -> Native trajectory computation -> Result qualification
               ^          |
               |          v
          Parameter Learning Sub-Loop
```

The parameter loop improves a registered method within its allowed structure. The method loop changes the available method ecology. Both preserve evidence and feed the growing reference system. The UIC provides common coordination without forcing native trajectory computation into language encoding.

## 12. Human–AI responsibility and sustainable engineering

| Participant | Example responsibility |
|---|---|
| LLM | Propose alignment alternatives, explain assumptions, draft tests and code |
| SI | Localize residuals, organize CCC and deltas, preserve method lineage |
| Numerical engine | Execute distance calculations, search and independent evaluation |
| Human owner | Define relevance, constraints, acceptance criteria and authorization |
| UIC | Resolve versions, enforce permissions, record evidence and recovery |

High-speed exploration may produce many candidates. Governed engineering admits only qualified outcomes. Track human review time, compute, integration, rework and maintenance alongside accepted deliverables. The 5X Rational Reference is an initial adaptive action anchor, not a demonstrated speedup or a limit on candidate generation.

Record understanding residuals when the owner cannot explain a method change or reproduce its evidence. Resolve material residuals before release. A successor exercise should reproduce one experiment and restore the baseline without relying on undocumented knowledge from the original developer.

## 13. MVP implementation sequence

- [ ] M0: implement a deterministic pointwise matcher and typed BU contract.
- [ ] M1: add immutable parameter snapshots and bounded search.
- [ ] M2: add residual records, candidate methods, independent experiments and conditional inheritance.
- [ ] M3: extract genuinely common registry and evidence mechanisms after observing reuse.
- [ ] M4: qualify plugin replacement, state boundaries and recovery.
- [ ] M5: investigate cross-BU method sharing and coordinated learning.

The first useful MVP ends at a small M2 demonstration. Later stages are conditional research directions, not prerequisites for starting the matcher. Stage labels M0–M5 refer to the engineering roadmap, whereas PM-M0 and PM-M1 refer to methods.

## 14. Comparative validation and falsification

Use the repository baselines B0 (LLM Only), B1 (LLM + Conventional Tools), B2 (Conventional Professional Software), B3 (LLM + Structured SI BUs), and B4 (LLM + Growing SI Method Learning). Provide comparable data access and budgets, record unavailable capabilities rather than silently substituting them, and compare across successive adaptation tasks.

The specific question is whether persistent method identity, residual localization and conditional inheritance improve longitudinal adaptation beyond ordinary parameter tuning and conventional software engineering. Ablate the method registry, Two-Ways CCC guidance and retained experiment evidence separately where feasible.

The proposed approach loses support if conventional alternatives achieve equal or better quality, adaptation cost, recovery and reuse under comparable conditions; if method branching adds excessive maintenance burden; or if the candidate alignment fails independent evaluation. A negative result is useful method-learning evidence, not a reason to change the acceptance criteria retrospectively.

## 15. Open residuals and relay opportunities

Open questions include anchor ambiguity, VIP Sequence integration, metric calibration across perspectives, regime-dependent dispatch, uncertainty-aware scoring, repeated-testing bias, method-tree pruning, and the cost of preserving professional understanding as the method ecology grows. Cross-domain transfer of the alignment and evidence mechanisms should be investigated separately in [EX-002](EX-002-Cross-Domain-Intelligence-Chassis-and-Structural-Alignment.md).

The next research step is a small reproducible implementation and frozen experiment protocol, not a claim of market predictability. This example supports HWM-08 through HWM-12 and HWM-19 through HWM-20, with governance inherited from HWM-01 through HWM-06. It is a candidate engineering design; no implementation, financial backtest or empirical comparative advantage is claimed.

## 16. Conclusion

A Pattern Matching BU becomes a Growing BU not because it accumulates algorithms, but because it can locate the limits of its current intelligence, compare alternatives, preserve qualified common structure, and inherit new methods under explicit conditions.

> The deliverable of method learning is not merely a better method for today's problem. It is a qualified method ecology from which tomorrow's professional intelligence can continue to grow.
