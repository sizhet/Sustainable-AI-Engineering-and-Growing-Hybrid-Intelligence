# SPEC-002 — Universal Chassis and Growing BU Plugin Contract

*Lightweight Common Infrastructure, Professional Intelligence Responsibility and Qualified Evolution*

**Project:** Sustainable AI Engineering and Growing Hybrid Intelligence (SAE-GHI)  
**Version:** v0.1.0 · 2026-12-28  
**Status:** Proposed engineering specification; not an implemented or empirically validated standard.

![Growing BU Plugins and Structural Scaling](../figures/Fig-006-Growing-BU-Plugins-and-Structural-Scaling.png)

## 1. Purpose and scope

This specification defines the logical contract between a Universal Intelligence Chassis (UIC) and its Brain Unit (BU) plugins. Its initial application is the Market Intelligence Framework (MIF). It preserves the possibility of later cross-domain inheritance without assuming that all professional domains share the same internal computation.

The chassis supplies qualified common mechanisms. Each BU owns a bounded professional intelligence responsibility. A plugin may execute a function, organize alternative methods, or continuously learn and qualify methods within its authorized boundary. The specification does not require distributed deployment, a particular programming language, a neural architecture, or autonomous production updates.

MUST denotes a requirement for conformance to the declared capability profile; SHOULD denotes a recommended practice whose omission needs justification; MAY denotes an optional capability. These terms describe this proposed specification, not an external industry standard.

## 2. Architectural invariants

1. Common infrastructure MUST NOT silently acquire professional decision responsibility.
2. Every production BU MUST have an addressable identity, declared responsibility, accountable human owner, and versioned contract.
3. Native computation MAY remain in its own encoding and execution environment. Language translation is not a mandatory intermediate step.
4. Candidate intelligence MUST remain distinguishable from qualified intelligence.
5. Learning MUST NOT silently alter production methods, state, contracts, permissions, or qualification criteria.
6. Isolation MUST be demonstrated at the relevant semantic, state, execution, dependency, evidence, evolution and security boundaries.
7. Structural evolution MUST preserve evidence, lineage and an appropriate recovery path.
8. Governance MUST be proportional to risk and granularity, consistent with [SPEC-001](SPEC-001-5X-Human-AI-Engineering-Governance.md).

## 3. Chassis responsibilities

![Universal Intelligence Chassis](../figures/Fig-005-Universal-Intelligence-Chassis.png)

| Layer | Common responsibility | Professional responsibility retained by BU |
|---|---|---|
| Identity and discovery | Universal Type and Name (UTN), registry, version resolution | Domain object semantics and responsibility declaration |
| Intelligence backplane | Typed calling, events, contract negotiation, mapping hooks | Professional method selection and interpretation |
| Execution and state | Resource budgets, access enforcement, execution adapters | State meaning, invariants and authorized transitions |
| Evidence and observability | Trace identifiers, evidence references, diagnostics | Domain metrics, reference selection and result qualification |
| Evolution governance | Compatibility checks, promotion, retirement and recovery mechanisms | Method improvement, conditional inheritance and professional approval |

The initial implementation SHOULD be a modular monolith with explicit interfaces. A process boundary MAY be introduced when security, fault containment, resource scheduling or independent deployment justifies its cost. A logical BU boundary is not necessarily a network boundary.

## 4. Capability profiles

| Profile | Required capabilities | Optional extension |
|---|---|---|
| P1 — Function Plugin | Typed invocation, bounded execution, result validation | Alternative implementations |
| P2 — Method Plugin | P1 plus method identity, applicability, parameter schema, selection and comparative evidence | Controlled parameter adaptation |
| P3 — Growing BU Plugin | P2 plus residual discovery, persistent learning records, candidate method qualification, conditional inheritance and versioned promotion | Structural learning and learning-method evolution |

A BU MUST declare its actual profile. P3 is not a requirement for every BU. An immutable, well-qualified P1 plugin may be preferable to a learning plugin where the responsibility is stable. A P3 plugin MUST demonstrate its learning lifecycle rather than merely expose a method named `learn`.

## 5. Minimal plugin contract

| Contract field | Required declaration |
|---|---|
| Identity | UTN, BU identifier, version, capability profile |
| Intelligence responsibility | Scope, exclusions, accountable owner, consumers |
| Input/output | Types, units, temporal semantics, uncertainty, error and abstention semantics |
| Encoding/perspective | Native representation, reference identifiers, permitted mappings and mapping loss |
| Method interface | Method identifiers, applicability, parameter schema and selection policy for P2/P3 |
| State ownership | Owned state, read/write authority, consistency and migration rules |
| Dependencies | Required capabilities, compatible versions, failure policy |
| Qualification | Mandatory gates, evidence requirements, validation reference and authority |
| Learning capability | Allowed learning objects, budgets, experiment isolation and promotion policy |
| Evolution boundary | Compatible changes, breaking changes, rollback or recovery plan |

Fields MAY reference shared records rather than duplicate documentation. A field that does not apply MUST be explicitly marked as such. UTN identifies objects and types; it does not by itself establish semantic equivalence or trust.

### 5.1 Illustrative manifest

The following YAML is a proposed logical record, not a published machine-enforced schema. Identifiers, thresholds and versions are illustrative.

```yaml
bu_id: mif.pattern_matching
utn: MIF.PatternMatchingBU
version: 0.1.0
profile: P2
responsibility:
  scope: anchor-relative trajectory matching
  excludes: portfolio allocation and trade authorization
  owner: designated_pattern_matching_owner
input:
  type: MIF.NormalizedTrajectory
  schema_version: 1
  time_basis: event_time_utc
  reference_required: true
output:
  type: MIF.PatternMatchResult
  schema_version: 1
  score_semantics: declared_distance_to_similarity_mapping
  abstention_supported: true
encoding:
  native: numeric_trajectory
  perspective: anchor_relative
methods:
  registry_ref: mif.pattern_matching.methods
  selection_policy: qualified_applicability_then_comparison
state:
  owns: [method_configuration, local_match_cache]
  reads: [versioned_market_snapshot]
  external_writes: []
dependencies:
  - capability: MIF.MetricNormalization
    compatible_schema: 1
qualification:
  evidence_required: true
  promotion_authority: designated_human_reviewer
learning:
  parameter_adaptation: experimental_only
  method_evolution: candidate_only
  structural_evolution: proposal_only
evolution:
  rollback_target: last_qualified_release
  state_migration: explicit_and_tested
```

## 6. Calling and result contracts

A caller MUST specify the requested responsibility, input reference, contract version and relevant constraints. The chassis MUST resolve a compatible BU and enforce authorization and resource limits before invocation. The BU MUST reject or abstain from unsupported requests rather than invent a compatible interpretation.

A result envelope SHOULD contain request ID, BU and method version, parameter snapshot, input snapshot reference, reference/perspective ID, status, output or abstention reason, uncertainty where meaningful, evidence reference and resource usage. Large native objects SHOULD remain in situ and be referenced by authorized handles.

Recommended result states are `success`, `abstain`, `invalid_input`, `incompatible_contract`, `resource_exhausted` and `execution_failure`. Success denotes successful execution under the declared contract, not universal correctness or authorization to act downstream.

Calling graphs SHOULD distinguish declared dependencies from observed calls. Cycles require explicit termination or iteration budgets. Retries MUST respect idempotency and side-effect semantics. Caller-side mappings SHOULD record their assumptions and loss; an unqualified mapping MUST NOT silently become a shared reference.

## 7. Qualified isolation

| Perspective | Minimum qualification test |
|---|---|
| Semantic | Detect incompatible units, time bases, score meanings and reference versions |
| State | Attempt unauthorized writes; verify state ownership and snapshot consistency |
| Execution | Inject failure, timeout and resource exhaustion; observe containment |
| Dependency | Test supported versions and rejection of incompatible contracts |
| Evidence | Reproduce a result from recorded method, input and reference versions |
| Evolution | Test replacement, migration and recovery on representative state |
| Security | Verify least privilege, untrusted input handling and restricted tool access |

An in-process plugin MUST NOT be represented as a security sandbox merely because it has an interface. Untrusted code requires a suitable isolation mechanism. Shared mutable state SHOULD be minimized; access to external systems MUST be explicitly authorized. Secrets MUST NOT appear in manifests or evidence logs.

A change-impact record SHOULD identify directly changed nodes, reachable dependents, actual observed effects and unresolved risks. The declared dependency graph is an initial reference, not proof of complete containment. Hidden semantic coupling and shared resource contention require separate tests.

## 8. Method-level addressability

P2 and P3 plugins MUST preserve stable method identities distinct from implementation versions and parameter snapshots. A method record SHOULD include parent method, responsibility, applicability, executable representation, parameter schema, candidate common structure, directional residuals, evidence, qualification status and recovery target.

Two-Ways CCC compares a mother method and candidate under a declared perspective. Common structure is a candidate for inheritance; each directional residual identifies what cannot be assumed common. Inheritance MUST be conditional on applicability and evidence. Similar code is not sufficient evidence of equivalent professional behavior.

The Growing Method Differential Tree SHOULD preserve qualified branches, rejected candidates and their failure conditions. Multiple-parent inheritance MAY be represented through explicit lineage links rather than forcing a false tree. A qualified method may be retired without deleting its historical evidence.

## 9. Learning and promotion interfaces

| Learning object | Permitted experimental operation | Production gate |
|---|---|---|
| Parameters | Fit or adapt within declared method structure | Independent evaluation and approved parameter snapshot |
| Methods | Propose, compose, compare or revise method structure | Two-Ways CCC, controlled experiment, applicability and authorization |
| Structure | Propose BU extraction, specialization, merge or responsibility change | Cross-BU contract, integration, ownership and migration qualification |
| Learning methods | Compare candidate learning procedures | Separate research qualification; optional beyond MVP |

The following operations are logical interfaces, not required endpoint names:

```text
invoke(request) -> result
propose_candidate(residual_ref, parent_ref) -> candidate_ref
run_experiment(candidate_ref, frozen_protocol) -> evidence_ref
qualify(candidate_ref, evidence_ref) -> qualification_record
promote(qualified_ref, authorization) -> release_ref
recover(release_ref, recovery_plan, authorization) -> recovery_record
```

A parameter sub-loop MUST distinguish training and evaluation evidence. Method Learning MUST maintain persistent method-level records and compare candidates with a qualified reference. A failed experiment MUST NOT change the active production version. Qualification MUST be independent of candidate generation to the degree required by risk. Production promotion MUST require the declared authority; a plugin MUST NOT grant itself additional privileges.

Detailed MIF learning responsibilities are specified in [SPEC-003](SPEC-003-MIF-Hybrid-Parameter-and-Method-Learning.md).

## 10. Lifecycle and compatibility

The proposed lifecycle is `draft → experimental → qualified → active → retired`, with `rejected` and `suspended` as additional states. Qualification applies to a particular version, evidence set, applicability scope and reference. It is not automatically inherited by a new version.

Compatible changes SHOULD preserve declared semantics and pass consumer contract tests. Breaking changes MUST introduce a new contract version and an explicit consumer migration plan. Promotion SHOULD be atomic with respect to the active method and parameter snapshot. Where state migration cannot be reversed, a tested restore or compensating recovery procedure is required before promotion. External irreversible actions cannot be undone by software rollback alone.

The chassis SHOULD support pinned versions and parallel candidate evaluation. It MUST NOT treat the latest version as necessarily the most qualified version. Evidence and lineage SHOULD survive retirement and recovery.

## 11. Structural learning of the chassis

Common infrastructure SHOULD grow bottom-up from qualified professional practice. Compare two or more BUs using Two-Ways CCC, identify shared mechanisms and directional residuals, and evaluate the economics of extraction against retaining local implementations.

Four candidate operations are Retain, Extract, Specialize and Merge. Each proposal MUST specify affected responsibilities, consumers, semantic mappings, state ownership, compatibility, costs and recovery. A common mechanism that creates excessive coupling SHOULD be reconsidered. MTE (Minimal Threshold Evolution) provides a research perspective on selecting feasible evolutionary steps; the cheapest immediate change is not necessarily the best lifecycle choice.

## 12. MIF worked scenario

Consider a Pattern Matching BU consuming normalized trajectories from a Metric Intelligence BU and supplying match results to a Scoring BU. The existing method uses anchor-relative distance. A candidate introduces multiscale alignment.

1. Freeze the existing qualified method, parameter snapshot, market data and reference versions.
2. Localize the residual and distinguish parameter insufficiency from structural insufficiency.
3. Run parameter adaptation within the existing method as a comparison.
4. Register the candidate method and compare common structure and directional residuals.
5. Evaluate in native numerical space using chronological splits, point-in-time inputs, leakage controls and a predeclared comparison protocol.
6. Test whether score semantics, uncertainty and abstention remain compatible with downstream consumers. If not, introduce a new contract and qualify the migration.
7. Record evidence, applicability and failure cases; obtain authorized promotion only if mandatory gates pass.
8. Observe downstream effects and retain a tested recovery path.

This is an illustrative design, not a completed market experiment or evidence of investment performance. Pattern matching qualification does not authorize trading or establish portfolio suitability.

## 13. Minimal implementation and conformance

Start with a local registry, typed interfaces, versioned configuration, reproducible tests and a small evidence store. Avoid building a general distributed platform before demonstrating professional value.

- [ ] Declare BU identity, owner, profile and responsibility exclusions.
- [ ] Validate input/output semantics and reference compatibility.
- [ ] Enforce state ownership, access and execution budgets.
- [ ] Record invocation provenance and explicit failure/abstention.
- [ ] Test consumer compatibility and fault containment.
- [ ] For P2/P3, register methods and parameter snapshots independently.
- [ ] For P3, demonstrate candidate isolation, qualification and conditional inheritance.
- [ ] Demonstrate authorized promotion and tested recovery.
- [ ] Review Human-Masterability and inheritance readiness under SPEC-001.

A conformance report MUST identify the tested profile, environment, versions, evidence, exceptions and unresolved residuals. Passing this checklist does not establish universal reliability.

## 14. Comparative validation and open residuals

Evaluate B0 LLM Only, B1 LLM + Conventional Tools, B2 Conventional Professional Software, B3 LLM + Structured SI BUs and B4 LLM + Growing SI Method Learning on comparable tasks and resource budgets. Use result quality, qualified engineering throughput, change impact, adaptation cost, method reuse, human mastery and longitudinal growth. Include integration and governance costs. Compare modular and tightly coupled implementations where appropriate.

Open research includes semantic contract inference, mapping loss, hidden dependencies, cross-BU learning coordination, qualification cost, state migration, optimal responsibility granularity and cross-domain CCC. A negative result may justify a simpler architecture. No claim of universal superiority is made.

## 15. Repository relationships

- [MIF architecture guidance](../MIF-ARCHITECTURE-AND-ENGINEERING-GUIDANCE-UPDATE.md)
- [SAE-GHI-005 — Universal Intelligence Chassis](../papers/SAE-GHI-005-Industrial-Modularization-and-Universal-Intelligence-Chassis.md)
- [SAE-GHI-006 — Growing BU Plugins](../papers/SAE-GHI-006-From-Function-Plugins-to-Growing-BU-Plugins.md)
- [SAE-GHI-007 — Isolation and Structural Scaling](../papers/SAE-GHI-007-Plugin-Isolation-and-Structural-Scaling.md)
- [EX-001 — MIF Pattern Matching BU Growth](../examples/EX-001-MIF-Pattern-Matching-BU-Growth.md)
- [High Water Marks](../research/HIGH-WATER-MARKS.md) — HWM-07–12 and HWM-19.

References to planned repository assets are relative paths and require release-time verification.

> A growing chassis should standardize the conditions of qualified cooperation, not the internal intelligence of every professional BU.
