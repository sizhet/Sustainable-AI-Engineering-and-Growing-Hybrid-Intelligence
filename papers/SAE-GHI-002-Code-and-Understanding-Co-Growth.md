# SAE-GHI-002 --- Code and Understanding Co-Growth

*Understanding Residual, Intelligence Debt, and Sustainable Human--AI Engineering*

**Series:** Sustainable AI Engineering and Growing Hybrid Intelligence (SAE-GHI)\
**Version:** v0.1.0 \| **Date:** 2026-12-28\
**Status:** Conceptual research paper and proposed validation framework; not an empirical finding.

![Code--Understanding Co-Growth and Intelligence Debt](../figures/Fig-003-Code-Understanding-Co-Growth-and-Intelligence-Debt.png)

## Abstract

AI-assisted coding can accelerate the production of software artifacts without proportionally accelerating the capacity of an engineering organization to understand, validate, maintain, and evolve them. This paper proposes Code--Understanding Co-Growth as a reference for sustainable engineering. Understanding Residual denotes the gap between the understanding required by a system and the qualified understanding available to its responsible participants. Intelligence Debt describes the future obligations created when actionable residuals are allowed to persist. Neither concept implies that every engineer must understand every line of code. Rather, understanding should be distributed across qualified human and artificial intelligence participants, with explicit ownership, evidence, and recoverable knowledge. We propose a multi-perspective measurement framework, a simplified dynamic model, and a controlled validation program using the Market Intelligence Framework (MIF). The 5X Rational Reference is treated as an initial engineering anchor, not an empirically established optimum or a ceiling on AI capability.

**Keywords:** AI coding, understanding residual, intelligence debt, human-masterability, co-growth, structural intelligence, method learning, engineering governance.

## 1. From code production to intelligence production

A software organization produces more than executable artifacts. It also produces design knowledge, operational experience, validated methods, and the ability to respond to future changes. These assets need not grow at the same rate.

An AI-generated implementation may pass its immediate tests while leaving unresolved questions about its assumptions, architectural placement, dependencies, or behavior outside the tested conditions. Conversely, AI can improve understanding by explaining code, comparing alternatives, constructing tests, and helping engineers recover design intent. The imbalance is therefore a conditional risk, not an inevitable consequence of AI adoption.

The central research question is whether an organization can increase qualified engineering throughput while preserving or improving its capacity to govern the resulting system.

## 2. Two coupled growth processes

  -------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Growth process                      Principal outputs
  ----------------------------------- -------------------------------------------------------------------------------------------------------------------------------
  System Growth                       Qualified functionality, code, interfaces, data structures, methods, operational capability

  Understanding Growth                Domain semantics, architectural knowledge, causal explanations, validation competence, maintenance and inheritance capability
  -------------------------------------------------------------------------------------------------------------------------------------------------------------------

The processes are coupled. New functionality creates new understanding requirements; newly qualified understanding can enable safer refactoring, method reuse, and more efficient development. Removing obsolete complexity can reduce the understanding required without adding code.

Code volume is not a reliable proxy for either process. A short change to a shared risk calculation may impose more understanding requirements than thousands of lines of isolated generated code.

## 3. Understanding Residual

Understanding Residual (UR) is the difference between the understanding required for a specified engineering responsibility and the qualified understanding available to fulfill that responsibility.

The reference must identify the system version, responsibility, operating conditions, granularity, and evidence requirements. The observed side must reflect demonstrated competence, not merely the existence of documentation or an AI-generated explanation.

  ----------------------------------------------------------------------------------------------------------------------------------------
  Perspective             Example residual                                      Qualification evidence
  ----------------------- ----------------------------------------------------- ----------------------------------------------------------
  Semantic                An engineer cannot distinguish two market metrics     Explain definitions, units, and boundary cases

  Architectural           Ownership of a shared state is unclear                Locate owner and trace permitted changes

  Causal                  A change in output cannot be explained                Reproduce a controlled intervention and its effect

  Validation              Tests pass but their coverage is unknown              Identify assumptions, counterexamples, and missing tests

  Maintenance             A failure cannot be diagnosed or repaired             Perform a bounded fault recovery exercise

  Inheritance             A replacement engineer cannot recover design intent   Complete a supervised handover and change task
  ----------------------------------------------------------------------------------------------------------------------------------------

A residual is relative to a responsibility. An engineer need not know the internals of a qualified numerical library to use it safely, but the organization must know its contract, applicable conditions, failure modes, and escalation path.

### 3.1 A candidate measurement representation

For responsibility node i and perspective p, let q(i,p) be the required competence and a(i,p) the demonstrated available competence on the same anchored ordinal rubric. Define the candidate deficit as r(i,p) = max(0, q(i,p) − a(i,p)).

A practical rubric can use 0 (absent), 1 (recognition), 2 (explanation), 3 (independent execution), and 4 (qualified adaptation). These are proposed ordinal categories, not calibrated interval measurements. Report the deficit profile and critical unresolved nodes first. A weighted aggregate may be used as a provisional prioritization index only after weights and rubric assumptions are documented; it must not conceal a failed critical responsibility.

Two-Ways CCC can support comparison between the required and available understanding structures: identify qualified common understanding, missing required understanding, and additional available knowledge that may support future growth. This is a proposed application, not a claim that a universal automated understanding metric already exists.

## 4. A simplified co-growth model

For a fixed responsibility scope and a calibrated common unit, let G(t) denote the rate at which new understanding requirements arise and A(t) the rate at which outstanding requirements are resolved through qualified understanding acquisition. A simplified backlog model is:

$$R_{t+1}=\max(0,R_t+G_t-A_t).$$

Here G and A are amounts over the same observation interval. A continuous approximation away from the zero boundary is dR/dt = G − A. When A is positive, the ratio ρ = G/A provides a provisional pressure indicator. Sustained ρ above one suggests backlog growth under the model assumptions; it does not independently establish engineering failure.

A more realistic model includes loss of understanding through turnover, changing dependencies and obsolete knowledge, and reductions in required understanding through simplification or retirement. These effects should be measured separately where possible. Coupling and criticality may make consequences nonlinear.

Illustrative scenario (invented units, not observed data): a team starts with zero backlog, adds 20 qualified understanding obligations per month, and resolves 12. After three months, the simplified backlog is 24. If it subsequently resolves 24 while adding 12 each month, the backlog clears after two months. This example illustrates the dynamics only; it does not estimate AI productivity or prescribe a staffing ratio.

## 5. From Understanding Residual to Intelligence Debt

Not every residual is debt. Exploratory work can deliberately retain uncertainty, and low-risk unresolved questions may be economically acceptable. Debt arises when an unresolved obligation is carried into future engineering activity and creates an expected burden or risk.

**Intelligence Debt** is the accumulated unresolved obligation to recover, validate, transfer, or extend intelligence necessary for a system's responsible operation and evolution.

Technical debt is an established software engineering metaphor; Intelligence Debt is proposed here as a broader lens that includes understanding, method qualification, reference maintenance, and knowledge inheritance. The categories overlap and should not be added mechanically as independent costs.

  ------------------------------------------------------------------------------------------------------
  Debt category                       Potential future burden
  ----------------------------------- ------------------------------------------------------------------
  Understanding debt                  Rediscovery of design intent and system behavior

  Validation debt                     Delayed detection of incorrect assumptions

  Method debt                         Repeated search for methods whose evidence was not retained

  Reference debt                      Reconciliation of incompatible or obsolete reference systems

  Inheritance debt                    Recovery of knowledge lost during personnel or model transitions
  ------------------------------------------------------------------------------------------------------

A debt register should record the affected node, evidence gap, owner, consequence, remediation trigger, and review date. For prioritization, estimated recovery effort and risk exposure should be reported separately rather than combined into a falsely precise monetary value.

## 6. Human-Masterability and distributed understanding

Human-Masterability means that responsible humans, supported by AI and qualified tools, retain the practical ability to understand, authorize, maintain, and evolve the system. It does not require universal line-by-line knowledge or prohibit black-box components.

Five candidate capability levels are:

1.  Readable --- the artifact and its interfaces can be inspected.
2.  Understandable --- purpose, assumptions, and structural placement can be explained.
3.  Explainable --- relevant behavior and failures can be investigated with evidence.
4.  Maintainable --- authorized participants can safely diagnose and modify it.
5.  Evolvable --- participants can compare alternatives, inherit validated intelligence, and qualify changes.

These levels are a governance rubric, not a universal maturity certification. Required levels vary with responsibility and risk. AI assistance may count toward available understanding only when access, reproducibility, provenance, and independent verification are adequate. Human authorization and accountability remain explicit.

UTN (Universal Type and Name), Calling Graphs, documentation, and automated tests are useful structural supports. Their presence alone does not establish understanding. Qualification requires evidence that participants can use them to perform the relevant responsibility.

## 7. The 5X Rational Reference and the two engineering spaces

The 5X Rational Reference proposes an initial target for sustainable qualified engineering productivity relative to a comparable historical baseline. It is not a measured optimum, a mandatory quota, or a restriction on exploration.

Define E_Q = Q/C, where Q is accepted engineering output measured in comparable task units and C is total engineering input over a stated observation window. C should include human effort, AI resources, review, validation, rework, and observed maintenance. If these inputs cannot be defensibly converted to a common cost basis, report them separately. The productivity ratio X_Q = E_Q,AI / E_Q,baseline is meaningful only under comparable scope, acceptance criteria, and accounting.

High-Speed Exploration Space may generate many candidate implementations, tests, and methods. Governed Engineering Space admits only qualified changes. The gate evaluates purpose, structural location, contracts, comparative advantage, evidence, ownership, and rollback where appropriate. Qualification depth should scale with risk and granularity.

A team may exceed 5X if evidence supports sustainable performance, or operate below it when necessary. The reference grows through controlled practice and observed residuals.

See the [public 5X reference article](../AI-CODING-5X-RATIONAL-REFERENCE.md) and [engineering governance specification](../specs/SPEC-001-5X-Human-AI-Engineering-Governance.md).

## 8. Structural scaling through qualified BU boundaries

A lightweight Universal Intelligence Chassis can support multiple professional Brain Units (BUs). Explicit contracts, state ownership, versioning, and dependency boundaries may reduce the understanding burden of a local change and enable parallel development.

Modularity is not sufficient by itself. Shared mutable state, implicit semantic assumptions, and unstable interfaces can propagate side effects across nominal plugin boundaries. A growing BU must qualify its methods and preserve their evidence and lineage, not merely expose a callable function.

Two-Ways CCC can help identify reusable common structures and specialized residuals. Boundary evolution should be driven by evidence of comparative advantage, not by maximizing plugin count. This supports evolutionary freedom in the SI sense while avoiding premature abstraction.

## 9. MIF: a concrete co-growth example

Consider a Pattern Matching BU whose normalization method is changed by an AI-generated patch. The patch improves an internal similarity score on a development sample. This is a hypothetical example, not a reported market result.

The system growth loop proposes, implements, and tests the change. The understanding growth loop establishes what the normalization preserves, which market conditions qualify its use, how downstream scoring and risk calculations interpret its output, and how to reproduce or reverse the change.

A local Parameter Learning Sub-Loop may tune the existing method under a fixed structure. A Method Learning Loop may instead compare alternative normalization methods, retain qualified common intelligence, and create a conditional branch in the Method Differential Tree. The two learning processes must be distinguished in the experiment record.

Before admission, the responsible team should check time alignment, leakage, out-of-sample behavior, downstream contract compatibility, and rollback. A failed candidate may still produce valuable learning evidence without becoming production code. A successful candidate is not evidence of investment profitability unless separately validated under realistic conditions.

See [MIF architecture guidance](../MIF-ARCHITECTURE-AND-ENGINEERING-GUIDANCE-UPDATE.md) and [Pattern Matching BU growth example](../examples/EX-001-MIF-Pattern-Matching-BU-Growth.md).

## 10. Intergenerational intelligence and recovery

AI can shorten the path from novice to competent engineer by providing explanations, feedback, and controlled practice. It can also remove opportunities to acquire diagnostic and design experience if junior engineers are restricted to accepting generated output.

Intergenerational Intelligence Debt arises when an organization consumes inherited expertise without maintaining the conditions for its renewal. Candidate safeguards include supervised ownership of small BUs, explanation and fault-recovery exercises, design decision records, and progressive responsibility. Measure actual handover and independent adaptation capability rather than hours spent reading code.

## 11. Testable hypotheses and validation design

  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  ID                      Candidate hypothesis                                                                                              Potential disconfirming evidence
  ----------------------- ----------------------------------------------------------------------------------------------------------------- ------------------------------------------------------------------------------------------
  CG-H1                   Persistent critical understanding deficits predict higher subsequent recovery and rework costs.                   No association after controlling for complexity, risk, and team experience.

  CG-H2                   Explicit understanding qualification improves longitudinal qualified throughput relative to ungated generation.   Gate costs exceed avoided rework with no improvement in reliability or recovery.

  CG-H3                   Qualified BU boundaries reduce change impact and understanding requirements for local modifications.              Comparable changes show no reduction or increased integration burden.

  CG-H4                   Structured inheritance improves handover and independent adaptation.                                              Replacement participants perform no better under matched training and access conditions.
  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

CG-H1 through CG-H4 refine the related hypotheses in [Paper 001](SAE-GHI-001-AI-Coding-and-Collective-Overreaction.md); they are not independent empirical results.

Use matched engineering tasks and repeated change cycles. Compare historical or conventional professional development, LLM-only proposal generation, LLM with conventional tools, structured SI BUs, and growing SI method learning as appropriate. Define tool access and execution responsibilities explicitly; a pure LLM proposal condition cannot be treated as an operational system without an execution harness. Keep datasets, acceptance criteria, time budgets, and evaluation conditions comparable. Record task quality, defects, rework, change impact, handover success, and resource use. Use independent reviewers where feasible and report uncertainty, failures, and confounders. A factorial or ablation design is needed to separate governance effects from architecture and extra resources.

The full comparison framework belongs in [Baselines and MVP Validation](../research/BASELINES-AND-MVP-VALIDATION.md). No benchmark has been executed for this paper.

## 12. Open residuals and limitations

Understanding is partly tacit and difficult to measure. A checklist can be gamed; a successful explanation may not predict performance under novel conditions. The proposed rubric requires calibration, inter-rater agreement, and prospective validation. The backlog model omits network effects and heterogeneous criticality. Debt may be rational when uncertainty is bounded and explicitly accepted. Highly coupled systems may benefit less from plugin boundaries than expected. AI capabilities and availability may change, requiring reassessment of qualified understanding and responsibility allocation.

The relationship to established technical debt, software comprehension, organizational learning, and human factors research deserves a dedicated literature comparison before claims of novelty are made.

## 13. High Water Marks and conclusion

This paper preserves HWM-01 through HWM-06 of the series: qualified engineering productivity differs from coding speed; code and understanding should co-grow; unresolved actionable residuals may create Intelligence Debt; 5X is a growing anchor; exploration and governed delivery can be separated; and human-masterability and inheritance are engineering outcomes.

The objective is not to slow AI down. It is to convert accelerated generation into durable, qualified intelligence. A sustainable engineering organization should produce both the systems it needs and the intelligence necessary to understand, govern, inherit, and evolve them.

## Related repository assets

-   [Research map](../RESEARCH-MAP.md)
-   [High Water Marks](../research/HIGH-WATER-MARKS.md)
-   [5X Governance and Human-Masterable Software](SAE-GHI-003-5X-Governance-and-Human-Masterable-Software.md)
-   [Human--AI Engineering and Intergenerational Intelligence](SAE-GHI-004-Human-AI-Engineering-and-Intergenerational-Intelligence.md)
-   [Plugin Isolation and Structural Scaling](SAE-GHI-007-Plugin-Isolation-and-Structural-Scaling.md)
-   [Claims and Testable Hypotheses](../research/CLAIMS-AND-TESTABLE-HYPOTHESES.md)
-   [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md)
