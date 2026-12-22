# Balance Non-Invariance for Degenerate Evolution Algebras (`arXiv:2610.22248`, Question 27, Lean 4)

[![Lean 4](https://img.shields.io/badge/Lean-v4.36.0-blue.svg)](https://lean-lang.org/) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25542669.svg)](https://doi.org/10.5281/zenodo.25542669)
[![Dependencies](https://img.shields.io/badge/Dependencies-Init--only-brightgreen.svg)](EvolutionBalanceQ27.lean)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Unsolved Science PR #4997](https://img.shields.io/badge/Unsolved%20Science-PR%20%234997-purple.svg)](https://github.com/Okidoki9903/unsolved-science/pull/4997)

Machine-checked standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports) negative resolution of the balance-invariance subquestion of **Question 27 (`q:invariants`, Basis-independent graph invariants)** from:

> I. Kaygorodov, C. Martín González, and A. Viruel, *Evolution algebras: a survey of results and a list of open problems*, `arXiv:2610.22248` (October 2026; catalog ID `FORM-20857`).

## Target Problem (Question 27, Balance-Invariance Subquestion)

> Determine the graph-theoretic invariants of $\Gamma(A,B)$ that do not depend on $B$ for non-degenerate evolution algebras. Is there a complete system of such invariants in some natural class? **Is the balance independent of the natural basis for arbitrary (possibly degenerate) evolution algebras?**

The survey explicitly notes:

> Balance is invariant for non-degenerate algebras [ACV]; for degenerate algebras this is not known; strong connectivity and the condensation are not (Remark `rem:condensation`).

This repository completely resolves the third subquestion (**balance invariance for arbitrary, possibly degenerate evolution algebras**) in the **negative**, over **every field** $K$ of arbitrary characteristic, and establishes the **exact dimensional threshold** ($\dim A = 3$). The first two open-ended subquestions of Question 27 (classifying all basis-independent invariants for non-degenerate algebras) remain open.

## Summary of Main Results

All theorems below are formally proved in standalone pure Lean 4 (`v4.36.0`, `Init`-only, 1,723 lines, zero external imports, zero custom axioms) in [`EvolutionBalanceQ27.lean`](EvolutionBalanceQ27.lean):

1. **Theorem 1 (`q27_counterexample_dim3_finite_balance`) — 3-dimensional weakly connected counterexample (finite balance $2 \to 1$):**
   Over every field $K$, the 3-dimensional degenerate evolution $K$-algebra $`A_1`$ with natural basis $`B_1 = \{e_0, e_1, e_2\}`$ and multiplication

   $$
   e_0^2 = e_1 + e_2, \qquad e_1^2 = e_0, \qquad e_2^2 = 0
   $$

   has a weakly connected attached digraph with balance $2$. Changing to the natural basis $`B_2 = \{f_0, f_1, f_2\}`$ given by $`f_0 = e_0 + e_2`$, $`f_1 = e_1`$, $`f_2 = e_2`$ yields

   $$
   f_0^2 = f_1 + f_2, \qquad f_1^2 = f_0 - f_2, \qquad f_2^2 = 0,
   $$

   whose attached digraph contains the triangle $0 \to 1 \to 2 \leftarrow 0$ of balance $|1 + 1 - 1| = 1$, hence has balance $1 \neq 2$.

2. **Theorem 2 (`q27_counterexample_dim3_indecomposable_nilpotent`) — 3-dimensional indecomposable nilpotent counterexample (balance $0 \to 1$):**
   Over every field $K$, the 3-dimensional indecomposable nilpotent evolution $K$-algebra $`A_2`$ with natural basis $`B_1 = \{e_0, e_1, e_2\}`$ and

   $$
   e_0^2 = e_1, \qquad e_1^2 = e_2, \qquad e_2^2 = 0
   $$

   has an acyclic attached digraph (directed path $0 \to 1 \to 2$), so its balance is $0$. Under the natural basis $`B_2 = \{e_0, e_1 + e_2, e_2\}`$, the relations become $`f_0^2 = f_1 - f_2`$, $`f_1^2 = f_2`$, $`f_2^2 = 0`$, giving balance $1 \neq 0$.

3. **Theorem 3 (`q27_counterexample_infinite_family_indecomposable`) — Infinite family of indecomposable counterexamples (finite balance $k \to 1$ for every $k \ge 2$):**
   For every field $K$ and every integer $k \ge 2$, the $(k+2)$-dimensional evolution $K$-algebra $A^{(k)}$ defined by

   $$
   e_i^2 = e_{i+1} \quad (0 \le i < k-1), \qquad e_{k-1}^2 = e_0 + e_k, \qquad e_k^2 = e_{k+1}, \qquad e_{k+1}^2 = 0
   $$

   is degenerate and indecomposable as a direct sum of ideals, with graph balance $k$ in the standard natural basis. Shifting $`f_i = e_i + e_{k+1}`$ for $0 \le i < k$ (and $`f_k = e_k`$, $`f_{k+1} = e_{k+1}`$) produces a natural basis whose attached digraph has balance $1 \neq k$.

4. **Theorem 4 (`q27_dim1_degenerate_invariant` and `q27_dim2_degenerate_invariant`) — Exact sharpness of dimension $3$:**
   Over every field $K$, for every 1-dimensional and every 2-dimensional degenerate evolution $K$-algebra, the balance of $\Gamma(A, B)$ is strictly independent of the natural basis $B$. Hence $\dim A = 3$ is the exact minimal dimension in which balance fails to be basis-independent.

## Repository Contents

- [`EvolutionBalanceQ27.lean`](EvolutionBalanceQ27.lean): Standalone pure Lean 4 formalization (1,723 lines, `Init`-only, standard axioms `[propext, Classical.choice, Quot.sound]` only on all 5 main theorems).
- [`lean-toolchain`](lean-toolchain): `leanprover/lean4:v4.36.0`.
- [`verify_all.py`](verify_all.py): Portable Python 3 stdlib-only computational, hygiene, and live Lean 4 verification harness.
- [`REPORT.md`](REPORT.md): Detailed technical report with theorem inventory and novelty audit.
- [`LICENSE`](LICENSE): MIT License.

## Verification

```bash
lean EvolutionBalanceQ27.lean
python3 verify_all.py
```

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25542669](https://doi.org/10.5281/zenodo.25542669)
- **Concept DOI (all versions):** [10.5281/zenodo.25542668](https://doi.org/10.5281/zenodo.25542668)
- **Zenodo Record:** https://zenodo.org/record/25542669
