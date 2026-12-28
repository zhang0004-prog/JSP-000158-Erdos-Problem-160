# Independent Research Progress on Erdős Problem #160

**Justin Sun Prize Problem:** JSP-000158  
**Project:** Erdős Problem #160  
**Research status:** Ongoing  
**Last updated:** December 28, 2026  
**Research focus:** Combinatorial structures, K9–S4 analysis, joint constraints, exact linear algebra, and formal verification

## 1. Research Objective

The objective of this project is to investigate Erdős Problem #160 and develop a rigorous mathematical solution that can ultimately be formalized and independently verified using Lean 4.

Our approach combines:

- Combinatorial analysis of arithmetic progressions.
- Joint constraints between color classes.
- Difference-set methods.
- Finite combinatorial structures.
- Exact rational linear algebra.
- Certificate-based computational verification.
- Formal proof development in Lean 4.

The project is associated with Justin Sun Prize problem JSP-000158.

The original problem remains open in this research record. No complete solution or prize eligibility is claimed.

## 2. Independently Developed Research Directions

The following results and research frameworks have been developed during this project.

### 2.1 Same-Color Pair Constraints

We derived a useful structural consequence of the original coloring condition:

> Every four-term arithmetic progression contains at most one monochromatic unordered pair.

This converts the original coloring restriction into a pair-incidence constraint. The resulting framework provides a basis for studying the distribution of monochromatic pairs across different colors and arithmetic differences.

### 2.2 Difference-Set Framework

For a color class \(C_i\), define

\[
D_i(s)=C_i\cap(C_i-s).
\]

We developed a joint difference-set analysis based on the exclusion of forbidden monochromatic configurations. A key structural relation investigated is

\[
(D_i(s)\pm 2s)\cap D_j(s)=\varnothing,\qquad i\ne j.
\]

This framework aims to capture interactions between different color classes rather than relying exclusively on single-color density estimates. Further work is required to establish its strongest possible consequences.

### 2.3 K9 Incidence-Matrix Reconstruction

We independently reconstructed a nine-point incidence framework involving nine four-term arithmetic progressions. The corresponding incidence structure is represented by a matrix \(M_9\). This provides a finite algebraic model for investigating local combinatorial restrictions.

The project subsequently developed a restricted-column linear algebra formulation.

### 2.4 Restricted Column-Space Problem

A central algebraic question is

\[
b_9\in\operatorname{span}_{\mathbb Q}(F_9)?
\]

Here, \(F_9\) denotes the selected family of 29 free columns, representing 23 distinct column types. A rank calculation was developed for the associated matrix:

\[
\operatorname{rank}(M_9^F)=9.
\]

The resulting full-rank observation removes the unrestricted linear compatibility obstruction, but does not establish membership in the restricted column span. The restricted representation problem remains open.

### 2.5 Local Combinatorial Exclusions

Several local structural configurations have been investigated, including:

- \(P_3\sqcup P_2\) configurations.
- Modular-three column restrictions.
- Special difference cases, including \(s=3\).
- Support-disjointness contradictions under fixed intersection profiles.
- Finite subset and pair-covering constraints.

These results form a collection of local arguments intended to support the larger K9–S4 analysis. They should not be interpreted as a complete classification of all admissible configurations.

### 2.6 Joint Budget Constraints

We developed a system of nine joint inequalities and a corresponding weighted aggregate inequality. A subsequent coefficient audit checked:

1. The occurrence of each variable in the nine inequalities.
2. The coefficient vector obtained by adding the constraints.
3. Its agreement with the proposed aggregate budget inequality.

The coefficient-level arithmetic was found to be internally consistent.

However, the following questions remain unresolved:

- Whether the complete joint system is feasible.
- Whether the budget inequalities follow from the original K9–S4 combinatorial assumptions.
- Whether the aggregate inequality yields a genuine contradiction.
- Whether the system corresponds to the original historical certificate.

## 3. K9–S4: Current Main Research Direction

The K9–S4 analysis is currently the central internal research direction.

The principal unresolved issue is the mathematical origin of the original budget constraints.

The next objectives are:

1. Reconstruct the budget directly from the combinatorial assumptions.
2. Establish the exact relationship between local configurations and joint inequalities.
3. Solve the restricted rational column-space problem.
4. Determine feasibility using exact rational arithmetic.
5. If infeasible, produce an independently verifiable Farkas certificate.
6. If feasible, identify the precise obstruction to the proposed argument.

No unverified historical LP multipliers or candidate certificates are treated as established evidence.

## 4. Computational and Formal Verification

The project also includes a proof-engineering track.

Current work includes:

- REVISION-03 and REVISION-04 proof interfaces.
- State-transition invariant analysis.
- Search completeness requirements.
- Finite combinatorial certificate verification.
- Exact arithmetic and matrix-rank checks.
- Lean 4 formalization planning.

The REVISION-04 implementation is not yet confirmed as successfully compiled. A complete Lean 4 proof has not been established. The long-term formalization requirement is to provide a proof without `sorry`, `admit`, or unsupported axioms.

## 5. Current Status

| Research component | Status |
| --- | --- |
| Same-color pair structural deduction | Developed |
| Difference-set framework | Developed; further proof required |
| K9 incidence reconstruction | Developed |
| K9 full-rank analysis | Derived; evidence audit required |
| Restricted column-space membership | Open |
| Local combinatorial exclusions | Partial results |
| Nine-constraint coefficient audit | Completed |
| Joint budget feasibility | Open |
| Original K9–S4 budget reconstruction | Open |
| Branch 9 historical certificate recovery | Not established |
| REVISION-04 Lean compilation | Not established |
| Complete Lean 4 proof | Not established |
| Complete Erdős #160 solution | Not established |

## 6. Next Research Objectives

The immediate research priorities are:

**Priority 1 — Exact K9 Linear Algebra**  
Determine whether the target vector belongs to the rational span of the designated free columns.

**Priority 2 — Joint Budget Feasibility**  
Perform exact rational feasibility analysis on the nine joint inequalities and investigate Farkas certificates where appropriate.

**Priority 3 — K9–S4 Budget Reconstruction**  
Establish every budget inequality from the original combinatorial assumptions, without relying on unauthenticated historical data.

**Priority 4 — Global Combinatorial Argument**  
Investigate how the local K9–S4 results can be extended into a rigorous argument for the original problem.

**Priority 5 — Lean 4 Formalization**  
Formalize the established mathematical lemmas and progressively connect them into a complete machine-checkable proof.

## 7. Research Integrity and Reproducibility

This project distinguishes between:

- **PROVED:** A complete mathematical argument is available.
- **VERIFIED:** A computational result has been independently reproduced.
- **CANDIDATE:** A proposed argument or certificate requires further verification.
- **OPEN:** A mathematical question remains unresolved.
- **NOT ESTABLISHED:** Required evidence or proof has not yet been obtained.

Computational consistency is not equivalent to mathematical proof. A candidate LP certificate is not an authenticated historical certificate. A source file is not equivalent to a successfully compiled Lean proof.

All future claims of completion should be supported by reproducible calculations, explicit mathematical arguments, and verifiable proof artifacts.

## 8. Conclusion

This project has developed several independent research directions for Erdős Problem #160, particularly in difference-set analysis, finite incidence structures, restricted rational linear algebra, and joint combinatorial budget constraints.

The K9–S4 framework remains the principal internal research focus. The most important outstanding challenge is to establish the original mathematical source of the budget constraints and connect the resulting local structures to a global proof.

We welcome mathematical feedback, independent verification, counterexamples, and alternative approaches.

**Current conclusion:** Research in progress. Erdős Problem #160 remains unresolved in this project.

---

**Project identifier:** JSP-000158  
**Problem:** Erdős Problem #160  
**Status:** OPEN / UNRESOLVED  
**Complete proof:** NOT ESTABLISHED  
**Lean 4 verification:** NOT ESTABLISHED
