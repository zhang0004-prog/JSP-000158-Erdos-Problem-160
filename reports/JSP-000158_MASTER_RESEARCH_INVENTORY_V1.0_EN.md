# Erdős Problem #160 — Master Research Inventory

Document ID: JSP-000158-MASTER-RESEARCH-INVENTORY-V1.0-EN  
Project: Erdős Problem #160  
Project ID: JSP-000158  
Researcher / Public Attribution: Hongzhao Zhang  
Research Team: DAZHuzhang. Art Team  
Repository: zhang0004-prog/JSP-000158-Erdos-Problem-160  
Proposed Repository Path: reports/JSP-000158_MASTER_RESEARCH_INVENTORY_V1.0_EN.md  
Document Language: English  
Inventory Cut-off: 10 December 2026  
Version: 1.0 — Draft for review  
Document Status: Prepared as a new, additive research record; not yet published.

---

## 1. Executive Summary

This document provides a consolidated inventory of the research work associated with Erdős Problem #160 under project identifier JSP-000158.

The project contains several distinct categories of work:

1. finite extremal results and finite coloring classifications;
2. structural and combinatorial investigations;
3. three-set and pair-union extremal frameworks;
4. orbit-based and periodic structural analyses;
5. algebraic, overlap, and propagation investigations;
6. literature review and theorem-dependency audits;
7. source recovery, evidence classification, and research-governance records.

These workstreams do not all have the same mathematical status. Some are recorded as closed within narrowly specified finite models. Some are proved only under explicit hypotheses. Some are literature results whose source statements or dependency chains have been audited to different degrees. Others remain open, conditional, reconstructed, or blocked by missing original inputs.

The central problem remains **OPEN / UNRESOLVED**.

As of this inventory date:

* A complete mathematical solution of the original Erdős Problem #160 has **NOT BEEN ESTABLISHED**.
* A complete independent Lean formalization has **NOT BEEN ESTABLISHED**.
* Lean work remains on hold until the mathematical inputs and proof obligations are sufficiently complete.
* The project is **NOT ELIGIBLE TO CLAIM** the prize on the presently established record.
* No statement in this inventory should be interpreted as an award claim, a claim of official acceptance, or a claim of independent third-party certification.

The purpose of this inventory is to preserve the research record, clarify the scope of each result, distinguish established conclusions from unresolved claims, and provide a reliable map for future independent examination.

## 2. Research Integrity and Evidence Policy

### 2.1 Evidence categories

The following labels are used throughout this inventory.

| Label | Meaning |
|---|---|
| PROVED | A mathematical argument has been accepted within the explicitly stated scope and hypotheses. |
| SEALED | The project ledger records the item as frozen or closed within its stated scope. |
| ALGEBRAICALLY_CLOSED | The specified algebraic audit has been closed; this does not automatically establish a broader theorem. |
| SOURCE_CONFIRMED | A relevant statement or source detail has been checked against an identified source. |
| SOURCE_LOCATED | A source has been found, but the complete mathematical claim may remain unaudited. |
| PARTIAL | Some components are established, while other required components remain open. |
| CONDITIONAL | The conclusion depends on explicitly stated assumptions or an uncompleted verification condition. |
| OPEN / UNRESOLVED | The mathematical or audit obligation remains incomplete. |
| NOT_ESTABLISHED | The available evidence does not establish the claim. |
| NOT_LOCATED | A particular search did not locate the requested source or artifact. This does not prove that it does not exist elsewhere. |
| SOURCE_GAP_RETAINED | Missing source evidence is deliberately retained as an unresolved gap. |
| NOT_STARTED | The relevant workstream has not been initiated. |
| ON_HOLD | Work is paused pending required inputs or authorization. |

### 2.2 Rules against overclaiming

The project follows these rules:

* A ledger entry is not a substitute for the proof or source artifact to which it refers.
* A historical PROVED label is not, by itself, evidence of current independent verification.
* A finite result does not establish an asymptotic theorem.
* A local structural lemma does not automatically transfer to the original problem.
* A conditional argument must remain conditional until every hypothesis is verified.
* A source summary must not be represented as the original source text.
* A reconstructed document must never be presented as an unmodified original.
* A result in a related model must not be transferred to the original Erdős problem without a proved equivalence or implication.
* A project-level seal does not mean peer review, independent reproduction, Lean verification, or external acceptance.

### 2.3 Original-source priority

The exact original wording of Erdős Problem #160 must be recovered and checked against the original Erdős Problems page and relevant primary literature.

This inventory does not attempt to reconstruct missing original wording from memory, later summaries, or related problem formulations.

The exact domain, progression convention, notation, and target quantity must be taken from the primary statement and the specification of each individual research branch.

## 3. The Original Problem and Its Research Target

The project investigates a strong coloring condition involving nontrivial four-term arithmetic progressions.

The working archive convention describes a coloring in which every nontrivial 4-term arithmetic progression contains at least three distinct colors. However, the exact original statement and its notation must be checked directly against the primary Erdős Problems source before this convention is treated as a verbatim quotation or definitive transcription of the original problem.

The project distinguishes the original target from related formulations, including:

* weaker progression-avoidance conditions;
* ABBA and ABAB pattern restrictions;
* pair-union models;
* finite auxiliary extremal problems;
* modular or multiplicative-scale models;
* models with different numbers of colors or different progression domains.

No equivalence between these models is assumed without a separate proof.

## 4. Current Project-Wide Status

| Item | Current status |
|---|---|
| Erdős Problem #160 | OPEN / UNRESOLVED |
| Complete asymptotic order of the target coloring function | NOT ESTABLISHED |
| Complete independent mathematical proof | NOT ESTABLISHED |
| Independent Lean formalization | NOT ESTABLISHED |
| Lean work | ON HOLD |
| Prize eligibility | NOT ELIGIBLE TO CLAIM |
| Prize claim state | UNAVAILABLE / NOT_ELIGIBLE_TO_CLAIM |
| Official award acceptance | Not claimed |
| Independent third-party certification | Not claimed unless separately evidenced |

The project is not recorded as part of the 50 MathDB pilot. Earlier informal progress estimates, including the former “70% proof / 30% Lean framework” description, are not the current project baseline and must not be reused as a formal progress measurement.

## 5. Finite Extremal Results and Coloring Classifications

This section records finite results separately from the asymptotic problem.

### 5.1 Three-color finite classification

The finite three-color branch records:

* a valid three-color configuration at (N=12), with representative word 221012012100 in the corresponding recorded convention;
* no valid three-color configuration at (N=13) under that specified finite model;
* the resulting finite consequence (h(N)≥4) for (N≥13), by restriction to the first thirteen positions, provided the target definition is the same.

A separate finite record contains the representative word 001210210122. These finite witnesses and classifications must be associated with their own exact model specifications; they should not be silently interchanged.

Scope: finite three-color coloring constraints.  
Status: finite result recorded; raw specifications and associated enumeration artifacts control any detailed reproduction claim.  
Limitation: this does not establish an asymptotic solution.

### 5.2 Four-color finite classification

The project records a four-color witness at (N=23):

```text
00120031123243240014331
```

Under the corresponding recorded coloring convention, this gives a finite obstruction to a four-color solution at that length and supports the lower-bound statement (h(N)≥5) for (N≥23), by restriction.

Earlier archive material also records four-color enumerations at (N=21) and (N=22), including canonical representatives under color permutations and reversal. Those older counts remain tied to their original enumeration specifications and must not be promoted to independently reproduced facts without checking the raw data and hashes.

Current safe conclusion: the project retains the five-color witness at (N=23) as a finite result. Any more detailed count or classification must cite its controlling raw enumeration artifact.

### 5.3 The (N=16) three-term-progression extremal result

Project record: N16_EXTREMAL_PROOF_COMPILATION_V2  
Recorded conclusion: (r₃(16)=8).  
Project status: SEALED_AND_VERIFIED within the researcher’s accepted static proof compilation.

The historical compilation records:

* a balanced (4+4) split;
* 25 legal templates;
* Type-I and Type-II cross-half 3-AP compatibility criteria;
* 50 ordered compatible pairs, partitioned as (25+14+11);
* weight distribution (W=6:8), (W=5.5:34), (W=5:8);
* maximum weight 6.

This is an auxiliary finite extremal result concerning (r₃(16)). It is not itself a solution of Erdős Problem #160.

The original ARCHIVE_A and ARCHIVE_B materials and historical source archives must remain unchanged.

### 5.4 The (N=16) seven-element subextremal audit

Project: N16_7ELEMENT_SUBEXTREMAL_AUDIT  
Recorded stage: Stage 3, Step 2 — CORE-BAND ANALYSIS.  
Project status: accepted and sealed within the research ledger.

The historical record includes:

* 164 global configurations;
* 82 orbits;
* position-frequency accounting for the 16 orbit classes;
* total position occurrences of 1,148;
* reflection symmetry (F(x)=F(17−x)).

This branch is distinct from the proof compilation for (r₃(16)=8). Its parent project and final sealed report are to remain immutable.

### 5.5 Other finite models

The archive includes additional finite enumerations, local classifications, and finite witness searches. Their conclusions are valid only under their respective specifications.

Every such record should be accompanied by:

1. its exact model definition;
2. the finite domain and parameter values;
3. the complete constraint convention;
4. the raw output or proof artifact;
5. the method of verification;
6. the corresponding version and hash, if available.

No unverified count from a summary image or secondary description is treated as a controlling mathematical result in this inventory.

## 6. Three-Set Extremal Theory: (F₃)

The (F₃) workstream studies a three-set extremal model involving pairwise unions and 4-AP avoidance.

The model must be distinguished from the original coloring problem.

The project records the following themes:

* the distinction between (F₃(N)), where empty components may be permitted, and (F₃⁺(N)), where all components are nonempty;
* single-point 2-adic extension constructions;
* two-point odd-distance extension constructions;
* pairwise-union deficit identities;
* comparisons with the one-set 4-AP-free extremal quantity (r₄(N)).

Earlier working records include candidate inequalities of the form

\[
F_3(N)\geq r_4(N)+1
\]

and

\[
F_3(N)\geq r_4(N)+2
\]

under their respective construction hypotheses and parameter ranges.

These statements must remain attached to the precise construction and proof record that establishes them. They are not, without an additional transfer theorem, bounds for the original coloring function (h(N)).

### 6.1 Pair-union deficit identity

A recurring structural object is the sum of pairwise-union deficits. The relevant identity and its variables must be taken from the exact branch specification before reuse.

The inventory therefore records the identity framework as a distinct research asset, rather than reproducing an unqualified formula from a poster or summary.

### 6.2 Current interpretation

The (F₃) program is a related extremal theory. It may provide useful tools or structural comparisons, but it is not interchangeable with the original Erdős #160 problem.

## 7. Pair-Union Theory

The Pair-Union branch studies a separate three-set model.

Its recorded setup is:

\[
U=C_1\sqcup C_2\sqcup C_3,
\]

with pairwise unions

\[
A=C_1\cup C_2,\qquad B=C_1\cup C_3,\qquad D=C_2\cup C_3.
\]

The branch imposes 4-AP-avoidance conditions on the pairwise unions. Under its exact assumptions, every 4-AP in the ambient union has the specified ((2,1,1)) distribution across the three components.

### 7.1 General pair-union averaging bound

A general (k)-color pair-union argument records the bound

\[
h(N)\geq \left\lceil\frac{2N}{r_4(N)}\right\rceil
\]

under the hypotheses of the argument.

The associated consequence is divergence of the lower bound when (r₄(N)=o(N)), using the relevant density theorem.

The argument can exclude a three-color case when the required inequality (r₄(N)<2N/3) holds.

### 7.2 Scope and limitations

The Pair-Union model is not the original Erdős problem statement.

The following distinctions are mandatory:

* Pair-Union is a separate model, not a restatement of the original target.
* A result proved for Pair-Union does not automatically solve the original problem.
* The frozen Pair-Union branch is not to be reopened automatically.
* PU-MULTI-1 is recorded as asymptotically vacuous under its established Szemerédi-based obstruction.
* PU-MAXN remains open.
* PU-LB0 records (F₃(5)=5) with the witness (C₁={1,2,5}), (C₂={3}), (C₃={4}).

The Pair-Union work remains a related structural research program with a carefully limited direct contribution to the original problem.

## 8. Orbit-Based Structural Work

The project includes 3-Orbit and 3-Orbit PLUS investigations, including finite structural classification, symmetry reduction, and extension constructions.

The broader research inventory identifies the following subareas:

* 3-Orbit structural classification;
* 3-Orbit PLUS extension constructions;
* cross-segment 4-AP classification;
* local obstruction and blocking arguments;
* symmetry under color permutations and sequence reversal;
* periodic and short-period pattern analysis.

These workstreams should be documented individually with their original definitions, parameter domains, and proof records.

No general classification theorem is claimed here unless its complete source artifact and proof have been recovered and checked.

### 8.1 Binary modular-period branch

The frozen B6 modular-period record identifies three modes for even (m=2q):

\[
\alpha=1101,\qquad \beta=1011,\qquad \gamma=0110.
\]

The underlying memorandum records modal-count identities and a hand-proof chain connected to the (N=12) extremal bound.

Scope restriction: this result applies only to the specified binary model and hypotheses in the frozen memorandum. It is not a classification of arbitrary colorings or arbitrary scale systems.

### 8.2 Multiplicative-scale compatibility counts

An earlier fixed-endpoint enumeration records 7,566 realizable six-tuples and extension-count statistics for the specified multiplicative-scale model.

Those numerical values are historical enumeration records. The exact input specification and raw enumeration artifact must accompany any reproduction or renewed use of the counts.

### 8.3 Fourteen-scale binary extension identity

The frozen binary-model branch records an identity for a legal twelve-scale prefix, with the resulting value depending on whether the two specified endpoint symbols agree.

This result is deliberately isolated from the unrestricted coloring problem and must not be transferred to the strong coloring model without a separate proof.

## 9. Odd-Side and Overlap Extension Work

The project includes an odd-side Overlap Extension program, including general odd-component formulations and a three-component special case.

The latest addendum records:

* a general (K=2m+1) cardinality identity and one-translation escape bound as proved under the stated disjoint-interval model;
* an equal-length periodic-cluster dilution calculation as proved;
* no relative escape gain from increasing (K) alone;
* full regularity for the five-component model and its general-(m) analogue as not yet established;
* a general-(m) extremal construction overcoming the dilution bound as open.

The exact endpoint functions and integer rounding thresholds must be instantiated and audited before any general-(m) regularity claim is promoted.

These are local geometric and extremal tools. They are not a solution of Erdős Problem #160.

## 10. Four-Symbol and (F₄) Research

The archive includes (F₄) and (F4)-2 research, including four-symbol sequence models and local constraint investigations.

The inventory distinguishes:

* finite four-symbol sequence constraints;
* local repair and violation-window analyses;
* XOR or parity skeletons;
* candidate elimination;
* possible connections to the original coloring problem.

A local four-symbol result is not automatically a theorem about the original problem. The exact transfer statement must be proved separately.

### 10.1 C4 local-repair branch

The historical archive contains a C4 local-repair investigation with baseline violating windows, disjoint-family analysis, candidate spaces, and residual skeletons.

The current corrected project state is conservative:

* the original (h≥5) proof source has not been located in the required form;
* the statement (|S₄(23)|=0) remains unresolved in the current source-recovery state;
* a lower bound of at least 6 has not been re-established;
* the relevant C4 skeletons remain open or quarantined pending source recovery.

No missing original proof is reconstructed from a summary.

Any older numerical C4 inventory must be treated as historical until reconciled with the latest corrected ledger and controlling artifacts.

## 11. Algebraic and Propagation Research

The project contains algebraic modeling, symbolic identities, local energy bounds, and propagation investigations.

The broad inventory includes:

* A1–A3 local structural constraints;
* B1–B6.1 difference-identity work;
* B9 local energy and variance-related investigations;
* B-series propagation and endpoint constraints;
* finite Boolean-function and Fourier-moment calculations;
* T4 finite-kernel and autocorrelation investigations.

These are separate proof obligations. A numerical reconciliation does not by itself establish a complete algebraic theorem.

### 11.1 T4 finite-kernel record

The current T4 research record includes a corrected autocorrelation input

\[
\gamma(\pm 10)=1,
\]

not 2.

For the (r=3) branch, the recorded finite model includes a 16-vertex legal set and 30 deduplicated AP-conflict hyperedges that have passed independent review within the project record.

A weight correction is recorded as

\[
w_3(\pm 7)=6.
\]

The complete weight table remains subject to formal confirmation in the master record. The parity correction to the (I_{\\mathrm{trans}}) and (I_{\\mathrm{center}}) decompositions has been accepted in the project record.

These facts are scoped to the finite T4 model. They do not establish a global theorem.

### 11.2 Boolean-function and Fourier work

A finite Boolean-function sample audit records a Parseval check and fourth-moment calculations for a particular candidate.

Any such result must be tied to the exact function, normalization, Fourier convention, and derivation record. It must not be generalized beyond the audited finite sample.

### 11.3 Propagation work

The propagation branch includes manually audited local constraints and endpoint intersections.

A recorded ROUND-04 Beta-17B audit includes six accepted entries, R04-01 through R04-06. The AP4-15 / AP4-27 joint intersection for (c(24)) is recorded with the stated restriction (a=c(18)∈{1,4}).

This is a local propagation record, not a complete proof of a global coloring theorem.

## 12. Literature and External Theorem Audits

The literature program distinguishes source location, theorem verification, dependency auditing, and transfer to the project model.

### 12.1 Bloom–Sisask lower bound

The project records the lower-bound form

\[
h(N)\geq \exp\!\left(c’(\log N)^{1/9}\right)
\]

as a locked literature-related result in the relevant project record.

The exponent appearing in other summaries or formal-conjectures pages must be checked against the exact source and theorem statement. In particular, a (1/12) exponent appearing in a separate formal-conjectures context must not be silently substituted for the (1/9) record.

The exact source theorem, parameter convention, and transfer to the project’s definition must accompany any formal citation.

### 12.2 Shi–Dong upper bound

Source: Shi and Dong, arXiv:2607.20752v2.  
Recorded bound:

\[
h(N)\leq N^{1/4+o(1)}.
\]

The project’s public-chain audit records the relevant route through Theorem 1.1, Corollary 4.3, Lemmas 5.1–5.3, and Corollary 1.3, with related interface checks.

The audit includes important notation and dependency corrections:

* in Lemma 2.2, the parameter (j) runs from (0) to (L-2);
* Lemma 5.3 is independent of Lemma 2.2;
* the relevant scale is (M=2^k), not (B=4M^2).

The Phase 1 public-chain audit is recorded as closed. This does not mean every possible external dependency or every broader transfer question has been independently settled.

### 12.3 Raghavan Theorem 1.4

Source: Raghavan, Improved Bounds for 3-Progressions, arXiv:2603.27045v3.

The current project state supersedes older archive wording that described the full proof route as incomplete.

The dependency audit E160-RAGHAVAN-T14-DEPENDENCY-AUDIT-01 is recorded as completed and sealed under an independent repair path. The theorem is recorded as established through that audited repair path.

This status must be stated carefully:

* it does not erase the recorded defects in the unmodified manuscript’s direct parameter use of Lemma A.5;
* it does not erase the omitted (η≤1) verification in the original route;
* it does not mean that the unmodified manuscript has been accepted without repair;
* it does not by itself establish the complete Erdős #160 target.

The Raghavan tool-theorem branch is archived as a completed input branch. Automatic reopening is not authorized.

### 12.4 Deng–Tidor–Zhao

Source: Deng–Tidor–Zhao, arXiv:2307.06914v2.

The audit distinguishes ABBA and ABAB conditions and records a condition involving

\[
\gcd(M,24)=1
\]

in the Lemma 7.11 audit.

The exact formulation and use of this condition must remain attached to the corresponding source proof and transfer argument.

### 12.5 Ruzsa (1993)

The project records that the proof of Theorem 2.3, page 263, is suppressed in the article.

The omitted proof is not reconstructed or treated as source-present.

The record distinguishes:

* AUTHOR_PROOF_OMISSION=SOURCE_CONFIRMED;
* PROOF_IN_1993_ARTICLE=ABSENT.

A source’s existence does not imply that an omitted proof has been recovered.

## 13. Original-Source Recovery and Reconstruction Control

Source recovery is a core part of the project, not an administrative afterthought.

### 13.1 MC-B1 original-versus-reconstruction control

The project has established the document:

MC-B1-ORIGINAL-vs-RECONSTRUCTION-DIFF V1.0

Its governing classifications are:

* A — RECOVERED: only after direct word-for-word comparison against the original, with a verified path and hash;
* B — RECONSTRUCTED: material reconstructed from secondary records, summaries, or partial evidence;
* C — NOT RECOVERED: original material not located or not verified.

The current B1 source-recovery state is:

* original registration: NOT_LOCATED;
* mathematical content: NOT_RECOVERED;
* BR1–BR3: NOT_STARTED;
* B2 and B3: blocked by the missing B1 input;
* mathematical auditability: NOT_AUDITABLE — INPUT INCOMPLETE.

No reconstructed B1 content may be presented as the original registration.

### 13.2 Other source gaps

The C4 and J7 source obligations remain subject to their own recovery states. A failed search in one location is not proof that an original source does not exist.

All reconstruction documents must identify themselves clearly as reconstructions and retain their source gaps.

## 14. Frozen, Closed, and Quarantined Work

The project contains workstreams whose status is deliberately frozen or restricted.

Examples include:

* JPU-3A-M2-MINIMALITY: closed within the frozen JPU-3A (m=2) model, with recorded (p_min=37) and witnesses (N_k=210+1539k);
* JPU-3A-L1-AUDIT: algebraically closed within its stated scope;
* N=6 continuous area-matrix audit: closed within its finite rational-matrix model;
* Pair-Union branches explicitly marked frozen;
* the completed Raghavan theorem-tool branch;
* immutable parent reports and historical archives.

The (N=6) continuous area-matrix record includes a rational (6×6) matrix with denominator 432, row sums

\[
(75,129,156,156,129,75)/432,
\]

and total (5/3).

These results remain limited to their exact models.

A frozen branch must not be reopened automatically. A new investigation requires an explicit new scope and authorization.

## 15. Computational Evidence and Reproducibility

The archive includes computational enumerations, scripts, raw outputs, JSON records, execution metadata, and hash manifests.

Computational evidence must be described precisely.

The following are distinct claims:

1. a program was written;
2. a program was executed;
3. a recorded output was produced;
4. an output was checked against the model specification;
5. an independent implementation reproduced the output;
6. an independent reviewer verified the mathematical interpretation;
7. a formal proof was completed.

Evidence for one level does not automatically establish the next.

Where applicable, a reproducibility package should include:

* source code;
* exact input specification;
* software and runtime versions;
* raw output;
* execution logs;
* cryptographic hashes;
* a clear mapping between the code and the mathematical model;
* independent verification records.

The project does not claim Lean verification or third-party certification without the corresponding source evidence.

No new code, SAT, DRAT, checker, or external computation is authorized merely by the existence of an old computational record.

## 16. Lean Formalization Policy

Lean is not a substitute for a missing mathematical argument.

The project’s required order is:

1. recover the original problem statement;
2. establish the exact mathematical definitions;
3. complete an independently auditable paper proof;
4. resolve all required lemmas and source dependencies;
5. specify the formal theorem and its assumptions;
6. develop an independent Lean formalization;
7. verify that no sorry, admit, or unproved axioms are used.

At the present inventory date, the complete mathematical proof has not been established. Lean therefore remains on hold.

No partial formalization should be represented as a completed proof of the original problem.

## 17. Research Assets and Preservation

The research archive contains or refers to:

* mathematical notes and proof manuscripts;
* finite enumeration specifications;
* source code and raw computational outputs;
* local constraint diagrams;
* structural and algebraic analyses;
* proof-audit reports;
* evidence and source registers;
* master result ledgers;
* historical versions and archived branches;
* reconstruction records;
* file hashes and reproducibility materials.

Historical records must remain preserved.

New publications should use additive versioning and new paths. Existing ledgers, reports, announcements, source archives, and frozen proof packages must not be overwritten merely to produce a consolidated English inventory.

The inventory is an index and synthesis document. The controlling mathematical statements remain the original proof manuscripts, exact specifications, source documents, and audit records.

## 18. Outstanding Research Obligations

The following obligations remain relevant to the project-wide objective.

### 18.1 Original problem statement

* Recover the original Erdős Problems page wording.
* Record the exact mathematical objective and notation.
* Verify the progression domain and all conventions.
* Compare the source wording with every working formulation.

### 18.2 Mathematical proof

* Establish a complete proof of the original target.
* Prove every transfer from auxiliary models to the original problem.
* Resolve all remaining global lower- and upper-bound gaps.
* Avoid upgrading local or finite conclusions into global statements.

### 18.3 Literature

* Preserve exact source versions and theorem references.
* Complete outstanding dependency and transfer checks.
* Distinguish source statements from independent repairs.
* Keep omitted proofs and unavailable source material explicitly identified.

### 18.4 Source recovery

* Recover missing original registrations and proof artifacts.
* Compare originals byte-for-byte where required.
* Record file paths, versions, and hashes.
* Keep A/B/C evidence classifications consistent.
* Do not substitute reconstructed material for originals.

### 18.5 Computational reproducibility

* Publish exact model specifications.
* Preserve raw inputs and outputs.
* Record hashes and execution metadata.
* Separate internal verification from independent reproduction.

### 18.6 Formalization

* Keep Lean on hold until the mathematical inputs are complete.
* Formalize the actual original theorem, not a nearby auxiliary model.
* Require a complete proof without unproved placeholders or axioms.

## 19. Prize and Attribution Position

This archive is a public research record, not a prize application or claim of eligibility.

The project does not claim:

* that Erdős Problem #160 has been solved;
* that a complete proof of the original statement has been established;
* that a complete Lean formalization has been completed;
* that the project has been officially accepted by the Justin Sun Prize;
* that the prize has been awarded;
* that all project results have been independently reproduced.

Any future submission must follow the current official rules and identify the solver, contributions, independent verification, and public authorship evidence accurately.

The project recognizes the distinction between mathematical facts, third-party results, original research contributions, and protectable original expression. No exclusive ownership is claimed over mathematical facts, abstract ideas, or third-party works.

## 20. Conclusion

The JSP-000158 archive contains a substantial body of finite, structural, algebraic, computational, and literature-audit work.

Its value depends on preserving the exact scope of each result and maintaining a strict separation between:

* established finite conclusions;
* proved auxiliary lemmas;
* literature results;
* conditional arguments;
* reconstructed material;
* unresolved source gaps;
* open global proof obligations.

The project’s central target remains unresolved.

The next meaningful milestone is not a stronger progress percentage or a broader summary claim. It is a complete, source-grounded, independently auditable mathematical proof of the original Erdős Problem #160, followed by an independent Lean formalization meeting the project’s verification requirements.

The governing principle of this archive is simple: preserve every genuine result, identify every limitation, and never claim more than the evidence establishes.

---

## Appendix A. Key Project Records and References

The following records are identified as relevant archive references. Their exact current contents and version identifiers should be checked before a release is tagged.

### A.1 Repository records

* JSP-000158_MASTER_RESULTS_LEDGER_V2.0.md
* JSP-000158_EVIDENCE_AND_SOURCE_REGISTER_V1.0.md
* JSP-000158_PUBLICATION_CLAIMS_V1.0.md
* reports/erdos-problem-160.md
* announcements/erdos-problem-160.md
* RESEARCH-ARCHIVE-2026-11-16.md

### A.2 Recent audit and addendum records

* JSP-000158_RAGHAVAN_T14_AND_ROUND13_ADDENDUM_2026-12-08.md
* E160-SD-CARRY-UPPER-AUDIT-01
* E160-RAGHAVAN-T14-DEPENDENCY-AUDIT-01
* MC-B1-ORIGINAL-vs-RECONSTRUCTION-DIFF V1.0
* N16_ARCHIVE_BYTE_VERIFICATION_01

### A.3 External literature references

* Bloom–Sisask, relevant 4-AP-free-set lower-bound work.
* Shi–Dong, arXiv:2607.20752v2.
* Raghavan, Improved Bounds for 3-Progressions, arXiv:2603.27045v3.
* Deng–Tidor–Zhao, arXiv:2307.06914v2.
* Schoen, On convex equations, arXiv:2310.09584v1.
* Ruzsa (1993), Theorem 2.3, p. 263.

External references must be cited at the claim level in any final publication, with exact versions and theorem locations.

---

## Appendix B. Publication Checklist

Before merging this inventory into the public repository:

* [ ] Confirm that the original Erdős Problem #160 statement has not been reconstructed from memory.
* [ ] Check all current ledger versions and reconcile any later amendments.
* [ ] Verify every numerical claim against its controlling raw artifact.
* [ ] Ensure that no old status has been copied where a newer correction exists.
* [ ] Ensure that reconstructed material is labeled as reconstruction.
* [ ] Confirm that frozen branches are not described as reopened.
* [ ] Confirm that no Lean completion or prize eligibility is implied.
* [ ] Preserve all existing repository files and historical records.
* [ ] Add this document as a new file on a separate branch.
* [ ] Submit the changes through a pull request for review.

End of document.
