# Current status and next work

Last updated: 22 December 2026.

This file is the short operational ledger. `BOOK_CONTEXT.md` records the
history and mathematical architecture; `PROOF_OBLIGATIONS.md` records proved
and open interfaces; `PART_IX_PLAN.md` governs the next part. The TeX source
remains authoritative.

## Completed

- Parts I--VII are complete through Chapter 69.
- Part VIII, **Heisenberg Modules and Modular Geometry**, is complete through
  Chapter 81, **General Finite Approximation of Standard Heisenberg Modules**.
  Its quantitative continuation is now the separate Chapter 82; see the
  local-review note below.
- Chapter 72 constructs the canonical Hermitian connections on standard
  Heisenberg modules, computes their constant curvature and proves the sharp
  curvature-energy minimum.
- Chapters 73--75 construct the metrized modules and prove their continuity
  for the modular propinquity.
- Chapters 76--81 construct the sampled finite modules, repair the connection
  in frame coordinates and prove qualitative finite modular convergence for
  every standard module of positive trace dimension.
- Appendix A contains the functional-analytic background used by the book.
- Appendix B contains the ordinary differential-geometric background used
  in Part IX: forms and Hodge theory, partitions of unity, Stokes' theorem,
  connections and curvature, parallel transport, holonomy and gauge
  transformations.  Its statements are independent of the noncommutative
  torus.
- Part IX has been opened with its introduction and Chapters 83--88.
  Chapter 83, **From Classical Gauge Theory to Projective Modules**, proves
  the first-variation formula, the surface Yang--Mills equation, the smooth
  Serre--Swan passage and the normalization dictionary with Chapters 41 and
  72.  General bundle geometry is developed once in Appendix B rather than
  duplicated throughout the chapter.
- Chapter 84, **The Connes--Rieffel Yang--Mills Functional**, constructs the
  functional on smooth projective right modules, proves gauge invariance,
  derives the Euler--Lagrange equation internally and identifies its
  normalization exactly with the curvature energy of Chapter 72.
- Chapter 85, **Constant Curvature and the Topological Minimum**, proves the
  connection-independence of the trace-curvature charge, the exact
  topological energy decomposition and the Connes--Rieffel minimum theorem.
  It also gives the weighted slope defect for direct sums and the classical
  surface comparison.
- Chapter 86, **The Moduli Space of Minimizers**, proves for an explicit
  finite direct sum of a primitive nonfree Heisenberg block that the moduli
  space of minimizing compatible connections is the symmetric product
  `Sym^d(T^2)`.  The proof includes a smooth finite-multiplicity CCR normal
  form, the exact residual gauge lattice and explicit magnetic holonomies
  proving the quotient parametrization is a homeomorphism.  It deliberately
  does not infer a direct-sum decomposition from equality of K0 classes.
- Chapter 87, **Critical Yang--Mills Connections**, proves cancellation for
  smooth projective modules over the irrational rotation algebra, the
  finite-spectrum curvature lemma, Rieffel's decomposition of every critical
  connection into constant-curvature blocks, the arithmetic formula and
  local finiteness of the critical values, and the product description of
  the nonflat critical strata.
- Chapter 88, **Yang--Mills Theory and Morita Equivalence**, proves the
  tensor-product and dual connection formulas, invertibility and gauge
  equivariance of differential Morita transport, the exact trace and energy
  transformation, Morita covariance of critical points and minima, and the
  symmetric-product moduli theorem for every projective module and every
  critical stratum.  This completes the classical block of Part IX.

## Preserved open questions

These questions remain open but are not the immediate writing task.

- The quantitative Part VII bracket
  `c q_n^(-4/5) <= Lambda_spec <= C q_n^(-2/3)` is proved, but the exponents
  do not match.
- The Hofstadter-butterfly and gap-labelling direction remains parked for a
  later part.
- Arithmetic directions involving real multiplication, integers or primes
  remain parked until a precise theorem and dependency chain are available.

None of these questions is a dependency for Part IX.

## Immediate work: Part IX

The next part is provisionally titled **Curvature, Yang--Mills Theory, and
Finite Approximation**. Its detailed plan is in `PART_IX_PLAN.md`.

The part has two blocks.

1. Develop the classical Connes--Rieffel Yang--Mills theory on projective
   modules: gauge symmetry, first variation, minima, moduli spaces, critical
   points and Morita covariance. Chapter 72 is recalled and reinterpreted;
   it is not moved or duplicated.
2. Develop finite Yang--Mills theory and investigate convergence of
   curvature and energy. First prove that the first-order modular convergence
   of Part VIII does not by itself control curvature; then introduce the
   additional second-order structure actually required.

## Next concrete action

Begin Chapter 89, **First-Order Convergence Does Not Control Curvature**.
Construct and falsification-test the oscillatory family outside the book
before inserting it.  The theorem must distinguish convergence of the
zero-order/module data from the uncontrolled derivative which enters the
curvature, and it must prove that gauge equivalence does not remove the
energy defect.

The finite convergence block must not be announced as proved in advance.
In particular, Gamma convergence and convergence of minimizers become
theorems only after the finite plaquette curvature, liminf inequality and
recovery sequence have each been proved and independently falsification
tested.

## Compilation baseline

The source and PDF currently have uncommitted changes through Chapter 88.
Preserve them.
Before any later commit, compile to stabilized references, inspect the log for
errors and box warnings, and inspect every affected page. Do not infer the
present page count or warning baseline from an older planning document.

## Instructions for a fresh chat

A fresh chat must read `AGENTS.md`, `BOOK_CONTEXT.md`, this file,
`MATHEMATICAL_CONVENTIONS.md`, `PROOF_OBLIGATIONS.md` and, for Part IX,
`PART_IX_PLAN.md`. It must inspect the current TeX and Git state before using
chapter numbers or asserting that a dependency is available.

## Quantitative Part VIII: structure and local correction

The quantitative block is Chapter 82, **Quantitative Modular Approximation**,
with seven sections and automatic equation references. Part IX now starts
at Chapter 83; its written classical block ends at Chapter 88.
The centered-difference estimate uses the derivative bound for `S_R y`
and heat contraction, uniformly under `16R < min(K_j,L_j)`, without
assuming `R epsilon_j -> 0`. This local check is not a new certification
of every dependency of the global quantitative theorem.
