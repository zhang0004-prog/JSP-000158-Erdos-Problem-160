# Erdős Problem #160 — Master Research Inventory and Mathematical Progress Report

**Project:** JSP-000158

**Researcher:** Hongzhao Zhang

**Research Team:** DAZHuzhang Art Team

**Project:** Erdős Problem #160

**Report Version:** V1.0

**Date:** December 16, 2026

**Status:** OPEN / UNRESOLVED

**Prize Eligibility:** NOT ESTABLISHED

## 1. Executive Summary

This document provides a consolidated inventory of the mathematical research, partial results, structural classifications, computational investigations, proof frameworks, and unresolved questions developed in connection with Erdős Problem #160.

The research has produced several substantial mathematical subprojects, including:

- Finite combinatorial results for restricted three-color configurations.
- M-STRONG finite four-color classifications.
- Pair-Union structural classifications.
- An independent three-block offset model with a locked mathematical proof.
- Conditional analytical results along Path A.
- Local rigidity and joint-energy investigations.
- K9–S4 phase-transition lower-bound research.
- Literature and dependency audits involving Raghavan and related work.
- Finite computational investigations and formalization planning.

An essential distinction must be maintained:

> Proving a restricted combinatorial theorem is not equivalent to solving the general Erdős problem.

The general problem remains **OPEN / UNRESOLVED**. A complete mathematical solution and a complete Lean formalization have not yet been established.

This report separates established results, conditional results, computational evidence, reconstruction frameworks, and unresolved research obligations.

## 2. Overall Project Status

| Component | Current Status |
|---|---|
| Erdős Problem #160 | OPEN / UNRESOLVED |
| Restricted finite combinatorial results | Multiple results established |
| Q34 / A3 restricted theorem | PROVED, subject to stated scope |
| GC-04-03 complement decomposition | Locally closed |
| M-STRONG finite classification | PAPER-PROVED — LOCKED |
| Pair-Union classifications | Multiple restricted classifications locked |
| Independent Three-Block Offset Model | PAPER-PROVED — LOCKED |
| CA1 mathematical reconstruction | MATHEMATICALLY COMPLETE |
| Path A | CONDITIONALLY ESTABLISHED — FROZEN |
| K9–S4 phase-transition lower bound | UNCLOSED |
| Raghavan T1.4 | FINAL RECONCILIATION OPEN |
| Pair-Union joint rigidity | OPEN / SOURCE GAP RETAINED |
| Complete Lean proof | NOT ESTABLISHED |
| Justin Sun Prize eligibility | NOT ESTABLISHED |

The project maintains two independent evaluation axes:

1. **Mathematical progress:** What mathematical statements have actually been proved?
2. **Prize eligibility:** Has the original problem been completely solved under the official submission requirements?

Progress on the first axis does not automatically establish the second.

## 3. Established Finite Combinatorial Results

### 3.1 Q34 / A3 Restricted Three-Color Theorem

A finite combinatorial result has been established within a restricted three-color setting.

| Audit ID | Result | Status |
|---|---|---|
| X3-13-01 | Three-color structural exclusion | PROVED |
| 15-POSITIONS-02 | Fifteen-position structural audit | PROVED |
| 554-COMPLEMENT-03 | Complement decomposition exclusion | PROVED |
| 3COLOR-BRIDGE-04 | Three-color bridge theorem | PROVED |

The proof structure includes:

1. Exclusion of two-sided four-element hitting configurations.
2. A pigeonhole-principle bridge producing disjoint four-element hitting configurations and a contradiction.
3. Exclusion of a restricted fourteen-point three-color structure.

These results constitute finite mathematical achievements.

**Scope limitation:** The theorem is restricted to its specified finite configuration and three-color assumptions. It does not establish an asymptotic lower bound for arbitrary \(N\), nor does it independently solve Erdős Problem #160.

The equivalence between the restricted formulation and the original problem must retain the relevant assumptions on arithmetic progressions and coloring conditions.

### 3.2 GC-04-03: Eight Complement Decompositions

**Status: LOCALLY CLOSED**

The recorded result consists of:

- Four representative inputs.
- Four corresponding mirror inputs.
- Eight complement decompositions.
- Independent manual proof records.
- Completed mirror-symmetry transfer.

One recorded local argument produces the constraints

\[
1\ne 7,\qquad 7\ne 9,\qquad 1\ne 9.
\]

These form an odd-cycle constraint incompatible with the corresponding two-color configuration.

This result provides supplementary evidence for the restricted three-color bridge theorem.

It is not a necessary premise of that theorem, and it must not be interpreted as closure of all Erdős #160 evidence.

## 4. M-STRONG: Finite Four-Color Classification

**Status: PAPER-PROVED — LOCKED**

The Phase I M-STRONG classification is a completed and frozen finite combinatorial research component.

Recorded results include:

- \(h(N)=3\) for \(4\leq N\leq12\).
- \(h(N)=4\) for \(13\leq N\leq22\).
- The corrected result \(h(23)=5\).
- The associated root classifications.
- The thresholds \(N_{\max}=12\) and \(N_{\min-\text{unsat}}=13\).

These conclusions belong to the finite classification framework in which they were established.

**Research boundary:** Phase I must remain separate from Phase II. Finite classifications cannot automatically be promoted to general asymptotic theorems.

## 5. Pair-Union Structural Classifications

**Status: PAPER-PROVED — LOCKED, WITH RESTRICTED MODEL SCOPE**

A separate line of research studies special three-color configurations involving three sets:

\[
C_1,\ C_2,\ C_3.
\]

Define

\[
A_{ij}=C_i\cup C_j.
\]

The restricted model investigates configurations in which the three pairwise unions satisfy the required 4-AP-free conditions.

Recorded classifications include:

- \((2,3,2)\): twelve primitive families.
- \((3,2,3)\).
- \((2,3,3)\).
- \((3,3,2)\).

These classifications are preserved as independent results within the Pair-Union model.

They do not automatically establish a reduction from the special three-color model to the general \(k\)-color Erdős problem.

## 6. C4: Four-Term Arithmetic Progression Window Analysis

**Status: PARTIAL RESULTS — TARGET LOWER BOUND NOT ESTABLISHED**

The C4 investigation studies local window structures and their possible modifications.

| Component | Recorded Result |
|---|---|
| Original violating windows | 45 |
| Maximum pairwise-disjoint window family | 5 |
| Capacity upper bound | \(\lfloor22/4\rfloor=5\) |
| EXACT5 candidate space | \(4^5\cdot3^5=248832\) |
| Zero-coverage skeletons excluded | 12 |
| Remaining open skeletons | 23 |
| Established unconditional lower bound | At least 5 |
| Target lower bound | At least 6 — NOT ESTABLISHED |

Two remaining skeletons of particular interest are:

\[
\mathrm{SKEL\_02}=(1,4,17,12,13),
\]

\[
\mathrm{SKEL\_03}=(1,4,20,12,13).
\]

An earlier argument suggesting an unconditional lower bound of six was subsequently withdrawn.

The current valid statement is the weaker lower bound of at least five within the recorded framework.

No stronger conclusion should be published without completing the remaining proof obligations.

## 7. Independent Three-Block Offset Model

**Status: PAPER-PROVED — LOCKED**

This is an independent mathematical model with a relatively complete proof structure.

### 7.1 Main Result

Within the fixed \((E,W)\) Independent Three-Block Offset Model, the established multiplicity bound is

\[
M(E,W)\leq2.
\]

The proof framework includes:

- Non-C cases: L1–L10.
- C-type cases: CA1–CD2.
- The theorem `caType_multiplicity_le_two`.
- A counterexample analysis concerning cross-\(E\) interactions.

The result is restricted to the model and hypotheses specified in the paper.

### 7.2 Paper and Reproducibility Records

Recorded paper artifacts:

- `main.tex`
- `main.pdf`
- `APPENDIX-A-MAIN.backup.tex`

The main TeX source was recorded as:

- 872 lines.
- 35,526 bytes.

The PDF was recorded as:

- 16 pages.

Two XeLaTeX compilation passes completed successfully.

Successful compilation establishes document reproducibility, not independent verification of every mathematical claim.

### 7.3 CA1 Mathematical Reconstruction

**Status: MATHEMATICALLY COMPLETE**

The recovered mathematical structure includes

\[
W/E=\{1,2,3,4\},
\]

\[
\{x,y\}/E=\{3,4\},
\]

\[
(m_x,m_y)=(2,2),
\]

\[
x=3E=2D_1,\qquad y=4E=2D_2,
\]

\[
2\mid E,\qquad k=E/2.
\]

Consequently,

\[
(E,D_1,D_2)=(2k,3k,4k)
\]

and

\[
W=\{2k,4k,6k,8k\}.
\]

An important distinction remains:

- The CA1 mathematical reconstruction is complete.
- Its original historical source material has not been recovered.
- CA2–CD2 and Non-C historical source verification remain separate obligations.

### 7.4 Lean Formalization Status

| Component | Status |
|---|---|
| Part I | FROZEN |
| Part II | FROZEN — DESIGN |
| Part III | READY FOR REVISION |
| Lean Stage 0 | NOT STARTED |
| Complete Lean implementation | NOT GENERATED |

The locked mathematical paper must not be confused with a completed Lean proof.

## 8. Path A: Conditional Analytical Proof Route

**Status: CONDITIONALLY ESTABLISHED — FROZEN**

Path A has a completed A.5 proof chain, subject to three explicit clarifications.

First, for Definition A.2 with

\[
\kappa=\delta-\rho,
\]

one must state

\[
|\kappa|=|\delta-\rho|\leq\rho+\delta<\frac{1}{100d}.
\]

Second, positivity must be explicitly recorded:

\[
1+\delta-\rho>0.
\]

Third, all subsequent uses must preserve the original measure, support-radius, and invocation-site alignment.

### 8.1 A.7 Measure and Rank Alignment

The following items have been recorded as closed:

- \(B_{A7}=B'\).
- \(t=0\).
- The relevant small sets \(B''\) and \(B'''\).
- \(\operatorname{rank}(B')=\operatorname{rank}(B)=d\).
- Translation errors V-02/V-03 are controlled using actual support radii.
- The e1/e2 invocation sites and measure alignment have been closed.

### 8.2 Lemma A.8 Boundary

The prerequisites of Lemma A.8 and its three downstream branches must remain separate.

Completion of the preliminary dichotomy does not automatically establish all downstream branches.

Path A therefore remains conditional and cannot be promoted to an unconditional solution of Erdős Problem #160.

## 9. Pair-Union Joint Rigidity and Energy Budget

**Status: OPEN / UNRESOLVED — ORIGINAL SOURCE GAP RETAINED**

This research direction investigates how local restrictions on pairwise unions can produce a stronger joint structural or energy inequality.

A recorded identity is

\[
d_{12}+d_{13}+d_{23}=3r_4(M)-2S.
\]

Writing

\[
D=3R-2S,
\]

the target inequality

\[
D\geq2\delta R
\]

is equivalent to

\[
S\leq\left(\frac32-\delta\right)R.
\]

These are relations within the restricted model and do not by themselves prove the general Erdős problem.

### 9.1 Joint Energy Budget

The central unresolved question is:

> How can the local energy restrictions from all three pairwise unions be combined into a sufficiently strong joint energy budget?

A historically recorded expression is

\[
E_D(X;J_i)=\sum_{d=1}^{D}\nu_X(d;J_i),
\]

with a reported bound

\[
E_D(X;J_i)\leq\frac23 k_iD.
\]

These expressions must not be treated as substitutes for the missing original definitions and derivations.

### 9.2 Missing Original Definitions

The principal source-recovery targets are:

- B6.1–B9.
- Equations (30)–(33).
- The formal definition of \(C_{\mathrm{adj}}\).
- Adjacent Block Capacity.
- Pair-Union 3-set configuration.
- Distance Map.
- Exceptional/Anomalous Point Criterion.

**Current active work package:** E160-PAIR-UNION-JOINT-RIGIDITY-DERIVATION-01

**Active subtask:** ADJACENT-BLOCK-CAPACITY-AUDIT-01

**Status:** WAITING FOR ORIGINAL DEFINITIONS / SOURCE GAP RETAINED

No reconstructed formula may be presented as an original historical definition.

## 10. K9–S4 Phase-Transition Lower-Bound Research

**Status: UNCLOSED**

This is one of the major ongoing research directions.

The first parameter segment is

\[
\rho\in\left[\frac29,\frac13\right].
\]

The historical branch inventory contains sixteen branches, with twelve recorded as covered.

The figure 12/16 describes historical audit coverage. It does not establish that all twelve branches have complete original-source verification.

### 10.1 Branch 9

\[
\sigma_9=(y,x,x,x).
\]

**Work package:** E160-K9-S4-BRANCH09-LP-RECOVERY-TEMPLATE-V0.1

**Status:** STRUCTURAL TEMPLATE CONFIRMED — ORIGINAL LP SOURCE GAP RETAINED

The recovery template is accepted as an audit framework.

The original LP and its complete certificate have not been recovered.

### 10.2 Branch 10

\[
\sigma_{10}=(y,x,x,y).
\]

**Work package:** E160-BRANCH10-RECONSTRUCTION-PACKET-V0.1

**Status:** STRUCTURAL SKELETON CONFIRMED — ORIGINAL LP NOT RECOVERED

Outstanding materials include:

- Original LP objective function.
- Original constraints E01–E18.
- Complete primal and dual certificates.
- Independently reproducible historical computation report.

A reconstruction framework is not a substitute for the original LP evidence.

### 10.3 Remaining K9–S4 Obligations

1. Recover the original records for all sixteen branches.
2. Verify each branch’s parameter interval.
3. Recover the original LP objectives and constraints.
4. Recover exact rational certificates.
5. Verify primal/dual feasibility and optimality.
6. Reconcile the complete logical chain leading to the phase-transition lower bound (19).

The first parameter segment remains UNCLOSED.

The phase-transition lower bound must not be declared proved until the complete evidence chain is established.

## 11. Raghavan T1.4: Literature Dependency and Proof Audit

**Status: CONFLICT CONFIRMED — FINAL RECONCILIATION OPEN**

The Raghavan research line is maintained separately from K9–S4.

**Research reference:** arXiv:2603.27045

The historical archive records multiple paper versions, including v1, v2, and v3.

Reported recovery work has identified:

- Proposition 4.2.
- Lemmas 4.4–4.10.
- Appendix A.5–A.8.
- Relevant theorem dependency relationships.

However, recovery of paper versions and identification of dependencies do not establish a complete independent reproduction of T1.4.

| Item | Status |
|---|---|
| Original paper versions | Recovery reported |
| Key dependency identification | Recovery reported |
| Version-difference reconciliation | Requires sealed reproduction |
| Final T1.4 proof reproduction | NOT COMPLETED |
| Independent audit report | NOT COMPLETED |

Version discipline is essential:

- A corrected version must not overwrite the original version.
- A proof in a modified version must not be attributed to an earlier version without verification.
- R1-PATCH must remain separate from original R1.
- External computational reports cannot replace original theorem proofs.

**Current work package:** E160-RAGHAVAN-T14-SEALED-DEPENDENCY-REPRODUCTION-01 / ROUND-3

**Latest recorded status:** TARGETED ARCHIVE SEARCH COMPLETED — SEALED REPORT NOT LOCATED — HISTORICAL RECOVERY OPEN

## 12. Other Research Components

The broader research archive also contains the following investigations.

| Component | Current Status |
|---|---|
| F3 single-point 2-adic extension lower bound | Historical result; source-level grading required |
| F3 two-point odd-distance extension lower bound | Historical result; source-level grading required |
| Four-color cyclic structures | Independent research records |
| Behrend certificate | Finite evidence requiring audit |
| Center Independence Certificate | Partial structure |
| Pure norm approach | Conditional derivations |
| F4-2 G1 independent reconstruction | Proof connections incomplete |
| 29-witness global SAT/UNSAT | OPEN |
| \(c_{23}\) | UNDETERMINED |
| SOURCE-01 | Original source not located |
| SOURCE-02 | NOT ESTABLISHED |
| 61 cross-side AP records | Original transcription not recovered |
| 154 association records | Historical records; not fully verified |

### 12.1 Computational and Formal Evidence Standards

The project distinguishes six separate evidence levels:

1. A computational record exists.
2. A SAT solver produced a result.
3. A complete DRAT certificate exists.
4. An independent checker verified the certificate.
5. The encoded proposition was proved equivalent to the mathematical proposition.
6. A complete Lean proof of the intended mathematical theorem exists.

These levels must never be conflated.

For example, a recorded script write operation does not prove that a certificate was completely read, assembled, or independently verified.

Likewise, a finite SAT result does not establish the general mathematical theorem.

### 12.2 External Literature

Relevant literature includes:

| Reference | Research Role | Limitation |
|---|---|---|
| Shi–Dong, arXiv:2607.20752 | Upper-bound research | Independent proof audit required |
| Raghavan, arXiv:2603.27045 | Lower-bound research | T1.4 dependency reproduction incomplete |
| Deng–Tidor–Zhao, arXiv:2307.06914 | ABBA/ABAB structural methods | Does not automatically establish the original coloring requirement |
| Ruzsa (1993), Theorem 2.3 | Related literature | Original proof details require verification |

External literature is part of the research foundation, not automatically an original contribution of this project.

## 13. Evidence Classification Framework

The project uses six evidence categories.

| Grade | Meaning | Examples |
|---|---|---|
| A | Explicit mathematical proof with defined scope and audit | Q34, 3COLOR-BRIDGE-04 |
| B | Local structural proofs and finite classifications | GC-04-03, C4 partial results |
| C | Literature-based derivations and external references | Shi–Dong, Raghavan |
| D | Conditional mathematical results | Path A |
| E | Reconstruction frameworks and unverified candidates | Branch 9/10 templates |
| F | Missing original sources or unresolved proof obligations | B6.1–B9, K9–S4 gaps |

These grades describe evidence status, not mathematical importance.

A single research branch may contain an A-grade local theorem while its global objective remains unresolved.

## 14. Major Outstanding Mathematical Problems

The consolidated research program has five major objectives.

### Objective 1: Establish the General Growth Result

Determine the required growth behavior of \(h(N)\) for the original Erdős problem.

Existing finite results are insufficient to establish the general asymptotic theorem.

### Objective 2: Develop a Stronger Lower-Bound Mechanism

The principal research directions include:

- Pair-Union joint energy budget.
- K9–S4 phase-transition lower bound.
- Raghavan T1.4.
- New structural combinatorial inequalities.

### Objective 3: Improve the Upper Bound

A literature-reported upper-bound direction is

\[
h(N)\leq N^{1/4+o(1)}.
\]

Its complete proof must be independently audited before it is adopted as a verified project dependency.

Further improvements remain an open research objective.

### Objective 4: Recover Missing Original Evidence

Priority source-recovery targets:

1. Branch 9 original LP.
2. Branch 10 original LP and E01–E18.
3. Complete K9–S4 branch evidence.
4. Pair-Union B6.1–B9.
5. Raghavan T1.4 sealed reproduction report.

### Objective 5: Establish a Complete Lean Proof

The final formalization must include:

- A precise formal statement of the original problem.
- A complete mathematical proof.
- An equivalence audit between the mathematical statement and the Lean proposition.
- Fully verified dependencies.
- No `sorry`, `admit`, or unproved axioms.
- Independent compilation and verification.

## 15. Research Priority Roadmap

### P0 — K9–S4 Original LP Recovery

Highest current priority.

- Recover Branch 9 original LP.
- Recover Branch 10 original LP.
- Audit all sixteen branches.
- Recover and verify exact rational certificates.
- Reconcile phase-transition lower bound (19).

### P1 — Pair-Union Joint Rigidity

- Recover B6.1–B9.
- Recover Adjacent Block Capacity definitions.
- Establish the three-set joint energy budget.
- Preserve the distinction between original definitions and reconstructed models.

### P2 — Raghavan T1.4

- Reconcile paper versions.
- Audit Proposition 4.2 dependencies.
- Reproduce Lemmas 4.4–4.10.
- Complete the sealed independent audit report.

### P3 — Consolidate Established Results

- Preserve the locked Path A results.
- Preserve the Independent Three-Block Offset Model.
- Maintain CA1 mathematical reconstruction separately from historical source recovery.
- Prepare the formalization architecture.

### P4 — Complete Solution and Lean Formalization

- Establish the general mathematical theorem.
- Close all proof dependencies.
- Complete Lean formalization.
- Conduct independent verification.
- Prepare the official prize submission.

## 16. Official Prize Status

Project identifier:

\[
\text{JSP-000158}
\]

Public attribution:

\[
\text{Hongzhao Zhang}
\]

Official project status recorded in the project baseline:

| Official Field | Status |
|---|---|
| Problem | OPEN |
| Lean proof | NO |
| Eligible to claim | NO |
| Solver claim | UNAVAILABLE |

**Official references:**

- [Justin Sun Prize](https://github.com/TheJustinSunPrize/awards)
- [Erdős Problem #160](https://www.erdosproblems.com/160)
- [Project repository](https://github.com/zhang0004-prog/JSP-000158-Erdos-Problem-160)

The original problem requires that every nontrivial four-term arithmetic progression use at least three distinct colors.

No claim of prize eligibility is made in this report.

## 17. Master Research Archive Structure

The following structure is proposed for maintaining the complete research archive.

```text
JSP-000158-MASTER-RESEARCH-ARCHIVE/
├── 00_MASTER_STATUS/
│   ├── MASTER_RESEARCH_INVENTORY.md
│   ├── STATUS_LEDGER.md
│   └── EVIDENCE_REGISTER.md
├── 01_PROVED_RESULTS/
│   ├── Q34_A3/
│   ├── GC-04-03/
│   ├── M-STRONG/
│   ├── PAIR-UNION-CLASSIFICATION/
│   └── THREE-BLOCK-OFFSET-MODEL/
├── 02_CONDITIONAL_RESULTS/
│   └── PATH-A/
├── 03_K9-S4_PHASE-TRANSITION/
│   ├── BRANCH-01-TO-16/
│   ├── BRANCH-09/
│   ├── BRANCH-10/
│   └── LOWER-BOUND-19/
├── 04_PAIR-UNION-RIGIDITY/
│   ├── A1-A3/
│   ├── B1-B9/
│   ├── ADJACENT-BLOCK-CAPACITY/
│   └── JOINT-ENERGY-BUDGET/
├── 05_RAGHAVAN-T14/
│   ├── ORIGINAL-VERSIONS/
│   ├── DEPENDENCY-AUDIT/
│   └── SEALED-REPRODUCTION/
├── 06_FINITE-COMPUTATION/
│   ├── THREE-COLOR/
│   ├── FOUR-COLOR/
│   ├── C4/
│   └── SAT-DRAT/
├── 07_LEAN/
│   ├── FORMAL-SPECIFICATION/
│   ├── PROOF-PLAN/
│   └── FINAL-PROOF/
└── 08_JSP-SUBMISSION/
    ├── MATHEMATICAL-PAPER/
    ├── LEAN-EVIDENCE/
    └── ELIGIBILITY-AUDIT/
```

## 18. Research Integrity and Evidence Preservation Policy

All future research updates should follow these principles.

1. Original source files must be preserved.
2. Historical versions must not be overwritten.
3. Reconstructed definitions must never be presented as original definitions.
4. Local theorems must not be promoted to global results without proof.
5. Computational results must not be treated as independently verified certificates without the relevant evidence.
6. Conditional theorems must retain their hypotheses.
7. Missing source material must remain explicitly marked as missing.
8. A closed proof branch must not be reopened without a specific mathematical or evidential reason.
9. Mathematical proof status and prize eligibility must remain separate.
10. Every status change must have an identifiable supporting source or proof artifact.

The archive follows an append-only preservation principle: new evidence may supplement or correct earlier records, but historical records must remain traceable.

## 19. Final Assessment

The research on Erdős Problem #160 has produced several independent and potentially valuable mathematical contributions.

The strongest established components include:

- Restricted finite three-color combinatorial theorems.
- The M-STRONG finite four-color classification.
- Pair-Union primitive-family classifications.
- The Independent Three-Block Offset Model.
- The conditional Path A proof chain.
- Local structural and computational investigations.

The most important remaining obstacles are:

- The general mathematical bridge from restricted structures to the original problem.
- The K9–S4 phase-transition lower-bound proof.
- The Pair-Union joint energy inequality.
- The final Raghavan T1.4 dependency reconciliation.
- The recovery and verification of original historical evidence.
- The complete Lean formalization.

The project should therefore be understood as an ongoing mathematical research program with multiple established partial results, rather than a completed solution.

The ultimate objective remains:

\[
\boxed{
\text{Complete Mathematical Solution}
\Longrightarrow
\text{Complete Lean Formalization}
\Longrightarrow
\text{JSP-000158 Eligibility}
}
\]

**Current final status: OPEN / UNRESOLVED.**

**Researcher:** Hongzhao Zhang

**Project:** JSP-000158

**Research Team:** DAZHuzhang Art Team

**Report:** Master Research Inventory V1.0
**Date:** December 16, 2026
