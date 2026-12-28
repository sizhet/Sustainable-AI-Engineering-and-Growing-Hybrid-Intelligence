# EX-002 — Cross-Domain Intelligence Chassis and Structural Alignment

*From Market Intelligence and AI Geometrics to Qualified Cross-Domain Intelligence Inheritance*

**Project:** Sustainable AI Engineering and Growing Hybrid Intelligence (SAE-GHI)  
**Version:** v0.1.0  
**Date:** 2026-12-28  
**Status:** Illustrative engineering example and proposed validation protocol; not an implemented or empirically validated system.

![Universal Intelligence Chassis](../figures/Fig-005-Universal-Intelligence-Chassis.png)

## 1. Purpose

This example investigates how two professionally different systems can discover and inherit common intelligence mechanisms without sacrificing their native semantics. The Market Intelligence Framework (MIF) and AI Geometrics are candidate research environments. Their juxtaposition is not evidence that a universal chassis already exists.

The example extends [EX-001](EX-001-MIF-Pattern-Matching-BU-Growth.md) from local method evolution to cross-domain structural learning. It applies [SPEC-002](../specs/SPEC-002-Universal-Chassis-and-Growing-BU-Plugin-Contract.md) and [SPEC-003](../specs/SPEC-003-MIF-Hybrid-Parameter-and-Method-Learning.md), under the sustainable engineering governance of [SPEC-001](../specs/SPEC-001-5X-Human-AI-Engineering-Governance.md).

The central question is not whether two systems can share code, but whether they can inherit qualified intelligence responsibilities, methods and evidence mechanisms at an appropriate granularity.

## 2. Two Native Professional Spaces

| Perspective | MIF | AI Geometrics |
|---|---|---|
| Object | Market event, instrument, trajectory | Geological observation, spatial field, structural body |
| Coordinate | Event time, observation time, trading calendar | Spatial coordinates, depth, survey time |
| Reference | Historical trajectory, regime, anchor | Geological background, survey baseline, spatial anchor |
| Localization | Event sequence, trajectory segment, pattern zone | Spatial neighborhood, anomaly zone, structural boundary |
| Evidence | Time-ordered observations and held-out outcomes | Survey observations, spatial holdouts, independent field evidence |
| Decision | Research or decision-support output | Exploration hypothesis or survey prioritization |

Neither domain is reducible to the other. Market time is not a spatial coordinate in the geological sense. Geological proximity is not market similarity. An anomaly is not automatically a profitable opportunity or a mineral deposit.

## 3. Candidate Common Intelligence Responsibilities

| Candidate BU family | Common responsibility | MIF specialization | Geometrics specialization |
|---|---|---|---|
| Data Intelligence | Provenance and observation qualification | Point-in-time market records | Survey quality and coordinate systems |
| Metric Intelligence | Typed metric evaluation | Trajectory distance | Spatial or field distance |
| Structural Localization | Coarse-to-fine candidate localization | Event and pattern segments | Spatial zones and boundaries |
| Reference Intelligence | Versioned reference and residual | Regime-relative reference | Geological background model |
| Scoring Intelligence | Evidence-aware ranking | Pattern relevance | Anomaly or prospect relevance |
| Method Learning | Candidate, experiment, qualification and lineage | Market method adaptation | Spatial method adaptation |

These are candidate responsibility families, not a mandate to implement six shared services. Common names alone do not establish common semantics or reusable implementations.

## 4. Two-Ways CCC: Discover Before Extracting

For a specified responsibility and comparison perspective, compare domain A (MIF) with domain B (AI Geometrics) in both directions. CCC denotes candidate common structure in the SI framework; it must be qualified rather than assumed from superficial similarity.

1. Identify the responsibility and its boundary independently in each domain.
2. Compare inputs, outputs, invariants, state, methods, references, evidence and failure modes.
3. Propose a common mechanism C and directional residuals R_A and R_B.
4. Test whether C preserves each domain's required behavior when combined with its specialization.
5. Retain separate mechanisms if extraction introduces unacceptable semantic loss, coupling or cost.

The notation A ~ (C, R_A), B ~ (C, R_B) is a conceptual decomposition, not an assertion of exact algebraic subtraction. The comparison perspective and mapping must be recorded. A different perspective may produce a different candidate CCC.

The result may be shared code, a shared contract, a reusable method family, or merely a shared engineering principle. These inheritance levels must not be conflated.

## 5. Worked Example: Reference-Relative Localization

Consider a synthetic market trajectory with anchor-relative values q = [0, 2, 4, 2, 0] in percentage points, and a synthetic geological transect with field values g = [100, 102, 104, 102, 100] in arbitrary survey units. Subtracting the geological anchor gives [0, 2, 4, 2, 0].

The identical numeric sequences illustrate a candidate common operation: compute an observation relative to a specified reference. They do not establish equivalence of the underlying objects, units, causes or decisions.

A minimal common interface might evaluate r_i = x_i - b_i for compatible scalar quantities. With a constant baseline, the example yields the same numeric residual in both domains, but the output retains its original unit and reference identity. More complex baselines may be time-dependent, spatially varying or uncertain. Subtraction is invalid for some encodings; those require a separately qualified residual operator.

The market specialization must preserve event ordering, information availability and the distinction between price changes and returns. The geological specialization must preserve coordinate reference system, survey resolution, measurement uncertainty and spatial sampling. A shared localization routine may consume typed residuals, but domain-specific adjacency and thresholds remain explicit.

### Candidate CCC and directional residuals

| Component | Candidate commonality | Market residual | Geological residual |
|---|---|---|---|
| Reference identity | Versioned baseline | Point-in-time availability | Survey and background-model provenance |
| Residual operator | Compatible subtraction | Return convention and corporate actions | Calibration and field units |
| Neighborhood | Typed neighborhood interface | Temporal order and gaps | Spatial adjacency and anisotropy |
| Localization | Candidate region and evidence | Event window | Spatial region or volume |
| Qualification | Reproducible protocol | Chronological holdout | Spatially separated holdout |

The toy example is deterministic arithmetic, not a test of predictive accuracy. It motivates a contract experiment, not a claim of cross-domain intelligence spillover.

## 6. Minimal Shared Contract

A candidate logical request is shown below. This is illustrative YAML, not a registered schema or an executable implementation.

```yaml
operation: reference_residual
contract_version: '0.1.0'
request_id: example-002-market
object_type: market.anchor_relative_trajectory
encoding: ordered_scalar_sequence
unit: percentage_point
reference_id: synthetic-market-anchor-v1
observation_ref: synthetic-market-sequence-v1
operator_id: compatible_scalar_subtraction-v1
context:
  coordinate_type: event_time
  neighborhood_policy: market_temporal_order-v1
  qualification_policy: market_temporal_holdout-v1
```

A geological request would change the object type, encoding, unit, reference, observation and context. It may reuse the operator only if its applicability conditions are met. UTN (Universal Type and Name) supports stable addressability; it does not prove semantic equivalence.

A result should include the request identity, operator and parameter versions, typed output, reference identity, uncertainty where available, evidence reference, and explicit success or failure status. Missing uncertainty must not be represented as zero. Unsupported units or coordinate semantics must produce a controlled rejection rather than silent coercion.

## 7. Intelligence Structural Alignment Diagnostic

| ISM perspective | Cross-domain diagnostic | Candidate intervention |
|---|---|---|
| Encoding | Are native objects flattened into an unsuitable representation? | Typed native adapters |
| Computing | Does a shared operator preserve domain invariants? | In-Situ Computing or separate operator |
| Granularity | Is the shared responsibility too broad or too narrow? | Split, retain or merge boundaries |
| Reference | Are baseline meanings and validity conditions preserved? | Domain-owned reference policy |
| Learning | Is parameter adaptation confused with method change? | Separate learning loops |
| Lifecycle | Can evidence and lineage survive replacement? | Versioned registry and recovery |
| Qualification | Are domain-specific tests replaced by generic success metrics? | Independent domain gates |

The diagnostic is a candidate localization tool, not a validated scoring instrument. Capability Residual and Structural Residual may coexist. A failed transfer may reflect inadequate algorithms, data, resources or an inappropriate structural boundary.

## 8. A Lightweight Universal Intelligence Chassis

```text
MIF professional BUs             AI Geometrics professional BUs
  native temporal methods          native spatial methods
  market reference policies        geological reference policies
  market qualification              geological qualification
             |                                  |
             +----- Versioned BU contracts -----+
                                |
                Candidate common backplane
        UTN / Registry / Calling / Evidence / Lifecycle
                                |
                 Qualified shared method families
```

The chassis owns common cooperation mechanisms, not the professional interpretation of results. Each domain owns its state, reference policy, native computation and authorization. Large arrays and spatial fields may remain in situ; callers receive typed references and bounded results rather than forcing all data through language or a common serialization pipeline.

Begin with two modular applications and a small shared library only where evidence supports extraction. A distributed runtime is not required. Untrusted plugins require appropriate execution and security isolation beyond logical modularity.

## 9. Cross-Domain Method Learning and Conditional Inheritance

A candidate localization method discovered in MIF may inspire a geological method. The transferable candidate could be a coarse-to-fine search strategy rather than a market-specific distance formula.

The receiving BU records the source method, candidate common mechanism, directional residuals, changed applicability conditions, target baseline and independent validation protocol. It then implements the candidate in its native space and compares it with its own qualified baseline. Source-domain evidence remains provenance, not target-domain qualification.

A possible lineage is:

```text
Localization method family (candidate common strategy)
  |-- MIF temporal localization (domain branch)
  |     |-- parameter snapshots
  |     `-- candidate multi-scale method
  `-- Geometrics spatial localization (domain branch)
        |-- parameter snapshots
        `-- candidate anisotropic neighborhood method
```

Parameter snapshots are distinct from structural method branches. A family node may represent a conceptual relationship rather than an executable method. Multiple inheritance relationships may require a graph; a tree view can still provide a useful localization perspective.

A transfer can be rejected, retained as experimental, or qualified for a restricted target context. Negative transfer evidence should be preserved. Neither domain is required to adopt the other's method.

## 10. Controlled Cross-Domain Extraction Experiment

Freeze a small reference-residual and localization task suite in each domain before comparing architectures.

| Arm | Design | Research question |
|---|---|---|
| A | Separate native implementations | What is the independent baseline? |
| B | Shared contract, separate operators | Does interoperability alone provide benefit? |
| C | Shared qualified operator plus domain adapters | Does common implementation reduce cost without semantic loss? |
| D | C plus persistent method learning and lineage | Does conditional inheritance improve longitudinal adaptation? |

Use comparable tasks, data access, human expertise, compute and evaluation horizons. Record initial implementation cost, adapter cost, integration and maintenance, not only runtime. Apply identical mandatory domain safety and correctness gates. Measure both directions of transfer rather than selecting only the favorable direction.

For market evaluation, enforce point-in-time data, chronological splits, leakage controls and realistic costs where economic outcomes are evaluated. For geological evaluation, use spatially separated holdouts, account for spatial autocorrelation and survey bias, and seek independent evidence where available. A prospect score alone does not establish a mineral resource.

### Metrics and decision rule

Measure domain result quality, resource-adjusted qualified throughput, change impact radius, mapping loss, adaptation cost, method reuse, recovery time and human masterability. Predefine domain-specific noninferiority margins and mandatory constraints. A shared mechanism is eligible for promotion only if both domains pass their gates and the lifecycle comparison supports extraction. Do not average away a failed mandatory gate.

For a common accounting horizon, define illustrative reuse benefit as:

`net_reuse_benefit = separate_lifecycle_cost - shared_lifecycle_cost`

Shared cost includes extraction, adapters, governance, integration, maintenance and recovery. A positive value is not sufficient if quality or professional semantics degrade. Report uncertainty and sensitivity to the chosen horizon.

## 11. Failure Injection and Boundary Evolution

Test incompatible units, stale references, missing provenance, invalid coordinate mappings, unauthorized state writes, dependency version changes and candidate promotion failures. Confirm that a change in one domain does not silently alter the other's results. Verify rollback against a compatible state snapshot and account for irreversible external effects separately.

Use evidence to choose among retaining separate mechanisms, extracting a common mechanism, specializing a common mechanism, or merging redundant implementations. The boundary itself is a Structural Learning object. MTE (Minimal Threshold Evolution) motivates seeking a feasible qualified path under current constraints, not automatically choosing the cheapest immediate change.

## 12. Hybrid Responsibility and Sustainable Engineering

LLMs may propose candidate commonalities, mappings, tests and explanations. SI mechanisms organize CCC, residuals, references and method lineage. Numerical and spatial engines execute native computations. Human professionals establish semantics, risk constraints and authorization. The chassis records cooperation and evidence without taking over domain judgment.

Apply the 5X Rational Reference as an initial revisable governance anchor, not a speed cap or a proven optimum. High-speed exploration can produce many candidate abstractions, but only qualified ones enter the governed engineering space. Each accepted common mechanism must have an understanding owner, documented boundaries and a recovery path. Shared infrastructure that nobody can maintain is not sustainable reuse.

## 13. MVP Sequence and Acceptance Checklist

- [ ] Establish independently reproducible native baselines in both domains.
- [ ] Select one narrow common responsibility, such as typed reference-relative residual evaluation.
- [ ] Record Two-Ways CCC and both directional residuals.
- [ ] Implement a versioned contract and native adapters.
- [ ] Compare separate, contract-only and shared implementations.
- [ ] Test semantic, state, dependency and recovery isolation.
- [ ] Record domain-specific qualification and lifecycle costs.
- [ ] Promote only the qualified common mechanism; retain separate paths otherwise.
- [ ] Conduct one controlled cross-domain method inheritance experiment.
- [ ] Reassess the boundary and preserve failure evidence.

The initial deliverable can be a pair of small test harnesses, a contract, a registry record and an experiment report. No full UIC platform is required.

## 14. Research Hypotheses and Falsification

These example-level hypotheses operationalize the research directions in SAE-GHI-005, 007, 010, 011 and 012; they are not additional established findings.

| ID | Hypothesis | Evidence against |
|---|---|---|
| XD-H1 | Qualified CCC extraction reduces lifecycle cost | No net benefit or unacceptable semantic degradation |
| XD-H2 | Native adapters preserve professional alignment | Mapping loss or domain correctness failures persist |
| XD-H3 | Conditional method inheritance improves adaptation | Equal-budget native learning performs as well or better |
| XD-H4 | Explicit boundaries reduce unintended change impact | Shared dependencies increase failure propagation |

Relate these experiments to the repository baselines B0 (LLM Only), B1 (LLM + Conventional Tools), B2 (Conventional Professional Software), B3 (LLM + Structured SI BUs), and B4 (LLM + Growing SI Method Learning). The extraction arms are additional targeted ablations, not replacements for those baselines. In particular, conventional modular software may already deliver much of the benefit.

## 15. Open Residuals and Research Relay

Open questions include the appropriate granularity of common mechanisms, the economics of adapter maintenance, cross-encoding uncertainty, reference comparability, method lineage across domains, and whether repeated qualified mechanisms can become useful learnable computational primitives. A successful shared library is not itself proof of Generalized Intelligence Spillover; independent transfer experiments are required.

This example supports HWM-07 through HWM-12 and HWM-18 through HWM-20, with a connection to HWM-17. See [High Water Marks](../research/HIGH-WATER-MARKS.md) and [Baselines and MVP Validation](../research/BASELINES-AND-MVP-VALIDATION.md). Planned repository links should be checked at release.

## 16. Conclusion

A universal intelligence chassis should grow from qualified commonality among professional intelligence systems. It should preserve the directional residuals that make those systems professionally intelligent, rather than erase them in pursuit of uniformity.

> Cross-domain intelligence inheritance is not the elimination of professional differences. It is the discovery and qualification of what can be shared while preserving what must remain different.

The proposed experiment is deliberately small. Its value is to make chassis evolution, structural alignment and cross-domain inheritance observable, comparable and revisable before committing to a large platform.
