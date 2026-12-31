# Book context

## Author and mathematical direction

The author is Riccardo Moz. His master's work concerned the noncommutative
torus, and continued fractions are an important personal mathematical theme.
The central idea of the book is to make these subjects converge rather than
placing them in unrelated chapters.

The desired progression is increasingly structural:

1. build the operator-algebraic foundations;
2. expose the arithmetic and combinatorial structure of the irrational
   parameter;
3. construct finite-dimensional and circle-algebra approximations;
4. develop convergence and fuzzy noncommutative tori;
5. reach questions at the boundary of current research, ideally including
   original results connecting fuzzy tori and Diophantine approximation.

Riccardo described each later part as a deeper "heart" of the preceding one.
The later research frontier must remain distinct from established results and
must not become a collection of speculative claims.

## Current state

Chapter 6 is corrected and rechecked in source `96c5279`. All C6-01--C6-10
findings are closed; `AUDIT_CAPITOLO_6.md` records the corrected 30-unit
inventory on pp. 143--157. Rordam--Larsen--Laustsen Chapter 2 remains the
primary source. Necessary exercises now have full internal proofs, and
the nonunital spectral and stabilization interfaces are explicit.
The unproved second counterexample was removed from the announced scope;
the first is proved, recalling the unilateral shift already constructed.
The downstream homotopy argument in Proposition 7.1.8 and references in
Chapters 7, 8 and 10 were corrected. The full 895-page build is clean.
The follow-up sharpens the local polar-conjugacy estimate to the exact
norm identity and threshold 1, identifies the additive identity of D(A),
and adds proved Example 6.3.5 on failure of cancellation. No new external
dependency was introduced. Part II now starts on p. 159, Chapter 7 on p. 161.
The author's deletions of old audit files 3--5 were preserved; those reports
remain available in Git history, for example at `a746f82`.

Chapter 5 was corrected and rechecked in source `3affec0`, with all
C5-01--C5-05 findings closed in `AUDIT_CAPITOLO_5.md`. Its 16 numbered
mathematical units, two exercises and 13 proofs occupy pp. 135--142. The universal
construction and inner-average simplicity proof follow Davidson VI.1;
the trace now precedes simplicity. The commuting-unitary universal
property and scalar-centre lemma are proved from internal foundations.
Full build: 893 pages, no warnings or box diagnostics. All original labels
are preserved. This review does not certify later chapters afresh.
From Part III onward, a part-level preaudit will propose coherent chapter
groupings before detailed review; it is not itself a proof audit.

Follow-up `3affec0`: generator spectra are proved from gauge invariance;
two checked exercises cover parameter symmetries and finite-dimensional
representations. Both rational-centre references are explicit. Section
openings were adjusted and the updated 893-page build is clean.

Chapter 1 was corrected and rechecked in source `e0e0e60`: all C1-01--C1-07
findings are closed, including the unitization dependency cycle and missing
proofs. Appendix A.8 supplies general prerequisites. The Chapter 1 audit was
removed at the author's request after the final editorial fixes in `141e857`;
its last version remains in Git history at `eaeebef`. The book must never use subsections or subsubsections;
this rule is recorded in AGENTS.md and AUDIT_PROTOCOL.md.
Follow-up `6712d42` corrects further issues raised by the author: redundant
positivity, projection independence outside finite dimension, the relation
between cyclicity and positivity, and local references. It adds the full
unilateral-shift example and the nonunital real-spectrum criterion.
The final Chapter 1 audit inventory had 87 units; the earlier clean verdict had
not identified these remaining issues.

Chapter 2 was corrected and rechecked in source `6186af8`, following the
44-unit audit of `141e857`. It now has five coherent sections, 46 units and
23 proofs. The duplicate arguments were removed, the three omitted proofs
supplied, and Jordan/GNS/multiplier details expanded against Pedersen,
Putnam and Murphy. Appendix A supplies the general convexity and WOT
prerequisites. The former AUDIT_CAPITOLO_2.md records the closed
C2-01--C2-13 findings in Git history at `49124dd`; it was removed at the
author's request after the editorial follow-up in `f466eed`. That follow-up
preserves the proofs and adds two examples on c0, giving 48 units.
Source `6ac81d6` adds the fully proved non-unital GNS corollary (2.4.4),
fixes scalar-first unitization coordinates and finishes the local style and
notation changes: Chapter 2 now has 49 units and 24 proof environments,
pp. 53--70. The pure-state proof is retained.
Chapter 3 was subsequently corrected: its current 76 units and 48 proof
environments occupy pp. 71--105. The L1(G) GNS, normal-functional,
amenability and Powers interfaces were expanded and rechecked; see the
current corrective-review entry in PROOF_OBLIGATIONS.md. The older
AUDIT_CAPITOLO_3.md describes a superseded source.

Chapter 4 was corrected and rechecked in source `50dac9c`. All C4-01--C4-18
findings are closed in AUDIT_CAPITOLO_4.md, which now records 42 numbered
units and 27 proof environments, pp. 107--134. In particular the universal
construction uses integrated generators in canonical multipliers; the
coefficient-algebra GNS argument is internal; the regular-representation
proof uses amplification; and Takai's stable-isomorphism consequence has
the required separability qualification. Appendix A.10 states general
Bochner, Hilbert-tensor and Fourier prerequisites with sources. The
Pedersen 2018 edition and Williams 2006 draft have accurate separate
bibliography entries. Current full build: 891 pages, without LaTeX
warnings or box diagnostics. This is a scoped review, not certification
of all later chapters.


Follow-up in source `50dac9c`: compact-uniform convolution continuity,
dense-field nondegeneracy (no dominated convergence for nets), explicit
compactly supported normalized amenability coefficients, and a countable
L2-dense family of finite tensor sums. Two exercises were added. Local
page-break controls in Chapters 1--4 were visually checked; Chapter 4 now
ends on p. 134 and Chapter 5 still starts on p. 135.

Parts I--IV are complete through Chapter 35, Part V is complete through
Chapter 45, **Elliptic Parametrices and Regularity**, and Part VI is complete
through Chapter 55, **Local Modular Scalar Curvature**. Part VII is complete
through Chapter 69, **A Dynamical Spectral Lower Bound**. Part VIII is complete
through the qualitative theorem in Chapter 81, followed by Chapter 82,
**Quantitative Modular Approximation**. Part IX is complete through Chapter
101, **Convergence of Yang--Mills Flows**; see the current updates
below for the scope of the statements and their review status.
Appendix A supplies the functional-
analytic background used throughout the book: locally convex and Frechet
spaces, weak and weak-star topologies, Tychonoff and Banach--Alaoglu,
Hahn--Banach, the Baire-category consequences,
the two Riesz representation theorems, compact operators and operator
topologies. Appendix B supplies the differential-geometric background used
in Part IX. The current PDF page count is recorded in OPEN_TASKS.md after compilation.
Part III culminates in the Elliott--Evans AT decomposition of the irrational
rotation algebra. Part IV establishes convergence of fuzzy tori to the
quantum torus for the quantum propinquity and completes the quantitative
analysis with effective height estimates, a proved universal rate, and a
careful separation between limitations of the present majorant and intrinsic
optimality questions.

The architecture of Part VII is now a substantial block, Chapters 56--69,
devoted to differential and spectral
approximation of the quantum torus. Its established central theorem is
Latrémolière's 2026 convergence of the natural two-sided discrete calculus on
fuzzy tori to an amplification of the standard flat spectral triple, in the
spectral propinquity for twisted metric spectral triples. The final chapters
will separate known spectral consequences from candidate extensions involving
zeta functions, heat traces, explicit Diophantine rates and conformal or
curvature approximation. No claim of originality is to be made before the
corresponding theorem and literature search are complete.

Chapter 56 constructs the natural forward and backward differences on the
clock--shift fuzzy tori, proves their exact twisted product rules and
ordinary Leibniz defects, computes their tracial adjoints, and gives a full
proof that all derivations of a matrix algebra are inner. It then proves that
the finite differences cannot be ordinary spectral commutators and that a
connected torus has no nontrivial ergodic action on a finite-dimensional
C*-algebra. A commutative finite-difference example separates the obstruction
caused by discretization from the additional effects of noncommutativity.

Chapter 57 develops the finite Fourier basis and multiplier calculus, proves
explicit forward, backward and centred symbol estimates, diagonalizes the
positive fuzzy Laplacian, and establishes low-frequency convergence in both
tracial L2 and C*-norms. It keeps the differential mesh error separate from
the continued-fraction cocycle error and records the Nyquist obstruction to
global uniform approximation.

Chapter 58 introduces the linearly twisted spectral triples required by the
natural fuzzy calculus. It develops their twisted differential and maximal
domain, proves closedness and lower semicontinuity for bounded linear twists,
identifies the exact multiplicativity defect in the product formula, treats
involution and unitary equivalence carefully, and recovers ordinary spectral
triples when the twist is the identity. The stronger metric conditions and
the spectral propinquity remain deliberately deferred.

Chapter 59 constructs the self-adjoint fuzzy Dirac operator on the
four-dimensional CAR Fock spinors. It proves the square formula, determines
the complete Fourier spectrum and its multiplicities, introduces the
invertible scalar shift, and proves quantitative fixed-window convergence to
the twofold amplification of the flat Dirac operator. It then derives the
bounded linear twist from the ordinary commutator defect and proves that the
twisted commutator is exactly the natural two-sided finite gradient.

Chapter 60 turns this algebraic construction into a metric one. It states
the metric twisted-triple conditions, extracts all four finite differences
from the CAR gradient, proves that the natural seminorm is a Lip-norm and an
`(8,0)`-quasi-Leibniz seminorm, and obtains
`||rho_(p,q)(a)-a|| <= 32 pi L_(p,q)(a)/q`. For
`kappa_2=1/(32 pi)` the displacement penalty is dominated by the commutator
term, so the metric seminorm equals the natural gradient norm exactly. The
chapter also computes `L_(p,q)(W^k)=r_q(k)` and proves the fixed-window
`O(R^2/q)` convergence to Euclidean frequency length.

Chapter 61 develops the abstract comparison machinery required for the
convergence theorem. It turns every metric twisted spectral triple into a
relaxed metrical correspondence by means of the graph norm, proves the
compactness and lower-semicontinuity facts needed for this passage, and
introduces quantum isometries, metrical tunnels, extent, dynamical and twist
separation, magnitude, and the twisted spectral propinquity. It records the
coincidence theorem with exact attribution to Latremoliere, proves the
elementary metric properties and the domination of the underlying quantum
metric geometry, and explains why the Dirac dynamics carry information not
seen by the base Lip-norm.

Chapter 62 constructs the concrete tunnels for the natural discrete
calculus. It proves uniform finite-Fourier smoothing of graph-norm balls,
identifies the common spinor window, imports the gradient tunnel with its
precise source, proves the quotient graph-norm property, and estimates both
Dirac dynamics and twists. The resulting spectral-tunnel magnitude tends to
zero with an explicit comparison constant.

Chapter 63 packages these estimates into Latrémolière's two-dimensional
spectral approximation theorem. It proves local convergence as
q tends to infinity and p/q tends to theta, specializes it to the continued-
fraction convergents, and records separately the four structures controlled
by the spectral propinquity. It does not claim heat-trace, zeta-function, or
individual-eigenvalue convergence without the additional stability arguments
reserved for the following chapters.

Chapter 64 derives the first concrete spectral consequences. It proves
operational convergence of the bounded continuous functional calculi,
including resolvents, bounded transforms and fixed-time heat operators;
proves local Hausdorff convergence of the spectra; and uses the explicit
Fourier formula to prove eventual preservation of the total multiplicity of
every isolated spectral cluster. It explicitly distinguishes operator
convergence of the heat semigroups from convergence of their traces.

Chapter 65 uses the explicit fuzzy Fourier spectrum to supply the uniform
summability missing from spectral propinquity. It proves locally uniform
convergence of heat traces and differentiated heat moments, locally uniform
convergence of reduced zeta functions on the half-plane Re(s)>2, and recovery
of the limiting pole and spectral dimension. It also proves that the finite
and continuum short-time limits do not commute for the scale-dependent
spectral dimension and variance.

Chapter 66 separates the `O(R^2/q_n)` differential
window error from the `O(R^2/(q_nq_(n+1)))` cocycle error, proves the complete
three-regime heat theorem governed by `t_nq_n^2`, derives the explicit
critical crossover functions for spectral dimension and variance, and proves
quantitative reduced-zeta convergence with the threshold at `Re(s)=4`. It
also proves that the unlocalized spectral quantities are blind to the
numerator `p_n`.

Chapters 67--69 close the quantitative spectral problem at the level of a
proved nonmatching bracket. Chapter 67 quantifies the gradient and graph-norm
tunnels, using Jackson and heat smoothing, a quadratic Fourier lift from a
rational fibre, a smooth pivot, and radial graph-norm comparison. The
algebraic tunnel seminorm, its bridge scale, both quotient graph norms, the
module action estimate and the scalar tunnel are all written explicitly.
The two directed reaches are proved separately on the self-adjoint
Lip-unit balls, and the height is proved separately by Jackson density
states supported in the one-level space of the smooth pivot.
Chapter 68 converts the weighted matrix-coefficient estimate into the two
directed Hausdorff bounds in the definition of tunnel separation, for
arbitrary common source and test lifts, and combines this with the resulting
`O(q_n^{-2/3})` metrical tunnel to prove the global spectral upper bound.
Chapter 69 constructs an optimized
mode `m_n` of order `q_n^(2/5)` and a two-time dynamical obstruction, proving
the intrinsic lower bound `cq_n^(-4/5)` directly from the definition of
magnitude, with one common continuous source lift on the full time interval. Thus
`cq_n^(-4/5) <= Lambda_spec <= Cq_n^(-2/3)` for the shift
`epsilon_q=q^(-2)`. Matching the two exponents remains open.
The dynamical comparison in Chapter 68 is sharper than the global tunnel:
it already reaches the scale `q_n^(-4/5)`. The surviving `q_n^(-2/3)`
upper exponent comes from the static algebraic and modular extent.

### Part I: Foundations of C*-Algebras and Dynamics

1. **Basics of C*-algebras**: spectrum, commutative algebras, positivity,
   finite-dimensional algebras, unitization, ideals, quotients, and traces.
2. **Functionals and representations**: positive functionals,
   representations, multipliers, and GNS.
3. **Group C*-algebras**: group representations, discrete and locally compact
   groups, regular representations, amenability, and the free group.
4. **Crossed products**: dynamical systems, covariant representations,
   discrete and general crossed products, regular representations, duality,
   and `C(S^1)\rtimes\mathbb Z`.
5. **The noncommutative torus**: universal generators, crossed-product
   realization, rational and irrational parameters, and the canonical trace.
6. **Projections and unitaries**: homotopy, Murray--von Neumann equivalence,
   and projection semigroups.

### Part II: K-Theory, Crossed Products and Morita Equivalence

7. **The K0-group of a unital C*-algebra**.
8. **The functor K0**: the standard picture, stability, and exactness
   properties.
9. **Inductive limits**: C*-algebraic limits, ordered-group limits, and
   continuity of K0.
10. **The functor K1**: definition, functoriality, the index map, and examples.
11. **Exact sequences in K-theory**: higher K-groups, Bott periodicity, the
    six-term sequence, and the mirror-disc example.
12. **K-theory of crossed products**: mapping torus, Connes--Thom, and the
    Pimsner--Voiculescu exact sequence.
13. **K-theory of the noncommutative torus**: K-groups, the Powers--Rieffel
    projection, traces, and the ordered K0-group.
14. **Classification and Morita equivalence**: Hilbert modules, imprimitivity
    bimodules, full corners, linking algebras, trace scaling, Rieffel's
    equivalence theorem, the modular action, and classification up to strong
    Morita equivalence.

The crucial output of Part II is

`(K_0(A_\theta),K_0(A_\theta)^+,[1]_0)` identified with
`(\mathbb Z+\mathbb Z\theta,(\mathbb Z+\mathbb Z\theta)\cap[0,\infty),1)`,
together with the modular/Morita behavior of the parameter.

### Part III: Arithmetic, Symbolic Dynamics and Finite Models

15. **Continued fractions and Diophantine approximation**: convergents,
    intermediate fractions, Farey geometry, and best approximations of the
    first and second kinds.
16. **Smith and continued fractions**: Henry John Stephen Smith's 1876
    analysis of first-kind records, his P- and Q-points, direct and inverse
    results, successive minima, the borderline intermediate fraction, and
    worked examples. This chapter is personally important to the author.
17. **Christoffel words**: lattice paths, arithmetic coding, standard
    factorization, the Christoffel/Stern--Brocot trees, continued fractions,
    and the Smith--Christoffel correspondence.
18. **Sturmian words and irrational rotations**: Morse--Hedlund complexity,
    mechanical words, balance, Christoffel approximants, the Sturmian
    dynamical system, factor frequencies, and the Fibonacci word.
19. **Ostrowski numeration and return-time towers**: unique Ostrowski
    expansions, orbit coding, Sturmian prefix factorization, the two Rokhlin
    towers, refinement matrices, the arithmetic dimension group, and
    Zeckendorf's theorem.
20. **The Effros--Shen AF algebra**: multiplicity matrices and Bratteli
    diagrams, the explicit finite-dimensional system
    `M_{q_n}(\mathbb C)\oplus M_{q_{n-1}}(\mathbb C)`, simplicity, unique
    trace, periodic diagrams, and comparison with the irrational rotation
    algebra.
21. **Rational rotation algebras and matrix models**: clock-and-shift
    representations and the distinction between a matrix fibre and the full
    rational rotation algebra, including its matrix-bundle realization and
    explicit fibres for parameters `1/2` and `2/5`.
22. **Circle-algebra building blocks**: the passage from the AF arithmetic
    shadow to blocks retaining the missing `K_1` information, organized by
    the convergents `p_n/q_n`.
23. **The Elliott--Evans AT decomposition**: the circle-algebra inductive
    system and the AT decomposition of `A_\theta`, with the tower mechanisms
    isolated as lemmas and worked golden- and silver-mean systems.

The conceptual chain completed by Part III is

`continued fractions -> Christoffel/Sturmian words -> return-time towers ->`
`Bratteli diagrams -> ordered K_0(A_\theta)`.

The Effros--Shen algebra and the irrational rotation algebra have isomorphic
scaled ordered K0-groups and the same trace range, but they are not isomorphic
or strongly Morita equivalent:

- `K_1(\mathcal E_\theta)=0`;
- `K_1(A_\theta)\cong\mathbb Z^2`.

This distinction must never be blurred.

The essential point is that the Effros--Shen AF model records the scaled
ordered `K_0`, whereas the Elliott--Evans system reconstructs the irrational
rotation algebra itself and retains its topological direction.

### Part IV: Metric and Quantitative Approximation

24. **Compact quantum metric spaces**: Lip-norms, Monge--Kantorovich metrics,
    Rieffel's compactness criterion, and explicit Lip-norms of Fourier
    monomials.
25. **Bridges and the quantum propinquity**: height, reach, length, tunnels,
    and the metric framework used for convergence.
26. **Fuzzy tori**: finite clock-and-shift matrix algebras with their dual
    finite-group actions and Lip-norms, including explicit monomial formulas
    and the distinction between full rational tori and matrix fibres.
27. **Explicit bridges for fuzzy tori**: common representations, Fourier
    smoothing, an explicit two-variable Fejer window, pivots, and control of
    height and reach following Latremoliere's construction.
28. **Convergence along continued fractions**: for the convergents
    `p_n/q_n` of `\theta`,
    `\Lambda((M_{q_n},L_{p_n,q_n}),(A_\theta,L_\theta))\to0`, together with
    the explicit fixed-Fourier-window cocycle estimate
    `2\pi R^2/(q_nq_{n+1})` and worked golden, silver, and large-partial-
    quotient examples.

29. **Quantitative Fourier smoothing**: explicit Fejer and Jackson windows,
    including continuous and finite-grid error bounds.
30. **Finite windows and arithmetic defects**: Fourier-energy coefficient
    estimates, `O(R/M)` continuous and finite pivot bounds, collision
    thresholds, and an explicit convergent-dependent multiplication defect.
31. **Dilations and the Haagerup--Rørdam distance**: completely positive
    maps, Arveson's extension theorem, Stinespring dilation, quasicentral
    approximate units, Glimm approximation, Voiculescu absorption, and the
    explicit estimate
    `d_HR(u,v) <= 28 sqrt(1-c^{-2}) <= 56 d_D(u,v)^{1/2}`.
32. **Quantitative perturbations of rotation algebras**: faithful Weyl
    representations, the Gerhold--Pandey--Shalit--Solel Hölder estimate,
    quantitative finite-Fourier-window norm and Lip-norm comparisons, and a
    compressed regular-representation estimate for the fuzzy-torus pivot.
33. **Effective control of height**: uniform and Jackson-weighted state
    realizations, explicit support and rank bounds, and a height estimate of
    order `O(q^{-1})`.
34. **Diophantine propinquity rates**: simultaneous parameter choices and the
    proved universal estimate `O(q_n^{-1/2})` along continued-fraction
    convergents.
35. **Precision of approximation and questions of optimality**: a complete
    parameter ledger, comparison of the two state constructions, proof of the
    `q^{-1/2}` barrier for the present majorant, and precise separation of
    three different lower-bound problems.

Part IV is complete. Its final barrier result concerns the explicit majorant
proved in the book; it is not asserted to be a lower bound for all bridges or
for the propinquity itself.

### Part V: Analysis and Differential Calculus on the Noncommutative Torus

36. **The smooth noncommutative torus**: smooth vectors for the gauge action,
    canonical derivations, the Frechet *-algebra topology, rapidly decreasing
    Fourier series, spectral invariance, and holomorphic functional calculus.
37. **Fourier analysis and distributions**: the strong dual of the smooth
    algebra, polynomial-growth Fourier coefficients, strong Fourier
    reconstruction, bimodule operations, distributional derivations,
    multipliers, and heat regularization, with explicit comparisons to the
    commutative torus.
38. **Sobolev spaces and analytic estimates**: the Hilbertian Sobolev scale,
    Plancherel and duality, derivatives and Poincare's inequality, Sobolev and
    Rellich embeddings, the Banach-algebra estimate above the dimensional
    threshold, and quantitative heat smoothing.
39. **Differential calculi**: the universal differential envelope, the
    canonical two-dimensional calculus, de Rham cohomology, integration and
    Stokes' formula, Cartan identities, and the smooth Hodge decomposition.
40. **Smooth projective modules**: finitely generated projective modules and
    projection models, matrix holomorphic stability, existence and uniqueness
    of smooth representatives, Hermitian completion, trace dimension, and the
    smooth Powers--Rieffel module.
41. **Connections and curvature**: connections for the canonical calculus,
    the Grassmann connection, Hermitian compatibility, gauge transformations,
    curvature and its covariance, and the first Chern number.  For the
    canonical ordered coordinates on `K_0(A_\theta)`, the chapter proves
    `(\tau_*,c_1)(m,n)=(m+n\theta,n)`.
42. **Cyclic cocycles and the Chern character**: continuous Hochschild and
    cyclic cochains, differential cycles, the canonical even and odd
    cocycles of the smooth torus, and their Chern--Connes pairings.  The four
    pairings recover the complete coordinates of both `K_0(A_\theta)` and
    `K_1(A_\theta)`.
43. **Differential operators and principal symbols**: the normalization
    `D_j=-i\delta_j`, matrix differential operators, uniqueness of their
    polynomial expansions, composition and formal-adjoint formulas, Sobolev
    mapping properties, distributional extensions, and elliptic principal
    symbols, with Laplacian, Cauchy--Riemann and flat Dirac examples.
44. **Pseudodifferential symbols and quantization**: standard and classical
    symbol classes, cut-off and asymptotic summation theorems, oscillating
    integrals, quantization and its Fourier formula, smoothing operators,
    and the exact and asymptotic formulas for composition and formal
    adjoints.
45. **Elliptic parametrices and regularity**: order-zero boundedness and the
    full Sobolev mapping theorem, compactness for negative-order operators,
    smooth inversion of principal symbols, recursive construction and
    uniqueness of classical parametrices modulo smoothing operators,
    elliptic regularity, a priori estimates and Fredholmness on the Sobolev
    scale.

Chapters 36--45 are complete.  Their elliptic and cyclic machinery will be
used later in Part VI for spectral geometry and index theory; the first two
chapters of Part VI instead establish the groupoid and foliation viewpoint.

### Part VI: Foliations, Groupoids and Spectral Geometry

46. **Étale groupoids and their C*-algebras**: groupoid identities, topological
    and étale groupoids, open bisections, convolution, full and reduced
    completions, transformation-groupoid crossed products, linking groupoids,
    and the groupoid-equivalence theorem for strong Morita equivalence.

47. **The Kronecker foliation and its noncommutative leaf space**: the linear
    flow and its dense leaves, the indiscrete ordinary leaf space, the
    rational-slope contrast, the complete transversal and its return
    groupoid, the flow foliation algebra, and an explicit application of
    Rieffel's transformation-group theorem proving
    `C^*(T^2,F_theta) ~_M A_theta`.

48. **The canonical spectral triple**: the faithful tracial representation,
    self-adjoint infinitesimal generators, spinor grading and flat Dirac
    operator, bounded commutators and compact resolvent, exact spectrum and
    Weyl growth, spectral dimension two, and the first spectral seminorm.

49. **Connes' spectral distance**: the infinitesimal form of the action
    Lip-norm, the two-sided comparison
    `L_theta <= L_D <= 2L_theta`, the resulting weak-star metric on the
    state space, translation and Fourier estimates, and exact recovery of
    the flat geodesic and Wasserstein distances in the commutative case.

50. **Dixmier traces and the noncommutative integral**: singular values and
    the weak trace ideal, scale-invariant generalized limits, construction
    and traciality of the Dixmier trace, measurability, the computation
    `Tr_omega(|D|^{-2})=2 pi`, and the formula
    `Tr_omega(pi(a)|D|^{-2})=2 pi tau(a)`.

51. **Heat traces, spectral zeta functions and residues**: the abstract heat
    equation, the exact localized heat trace, Poisson summation and its
    short-time asymptotic, the Mellin representation and meromorphic
    continuation of the canonical spectral zeta function, the residue
    `Res_{s=2} zeta_a(s)=4 pi tau(a)`, and the equality of heat, zeta and
    Dixmier notions of noncommutative volume.

52. **Fredholm modules and the analytic index pairing**: even Fredholm
    modules, the normalized phase of the canonical Dirac operator, explicit
    compactness and `L^q` summability for `q>2`, compression by projections,
    and the analytic homomorphism `Ind_D:K_0(A_theta)->Z`.

53. **The local index formula on the noncommutative torus**: projective
    Grassmann--Dirac operators, the projective Lichnerowicz identity, the
    leading projective heat coefficient, McKean--Singer cancellation, and
    the fully normalized formula
    `Ind_D([p])=2 pi i tau(p[delta_1(p),delta_2(p)])=-c_1(p)`.  The residue
    cocycle is identified with `-Phi`, and the Powers--Rieffel generator has
    index `-1`.

54. **Conformal deformations and the Gauss--Bonnet theorem**: arbitrary
    translation-invariant complex modulus, nontracial conformal weights and
    their modular data, conformal transport of the Laplacian, heat
    coefficients under Weyl variation, and a complete variational proof that
    the integrated scalar-curvature coefficient vanishes. The resulting
    zeta value is `zeta_{L_{omega,h}}(0)=-1` for every smooth dilaton.

55. **Local modular scalar curvature**: multivariable modular functional
    calculus, the expansional and rearrangement lemmas, the complete
    resolvent-symbol recursion, the explicit one- and two-variable curvature
    functions, the localized scalar-curvature density, a local proof of
    Gauss--Bonnet, and the cubic order of the first genuinely
    noncommutative correction near the flat metric.

Chapters 46--55 are complete. Chapters 54--55 supply the curved, modular
extension of the preceding flat spectral geometry and give Part VI a natural
endpoint. The next major block is Part VII on approximation of
noncommutative geometry.

### Part VII: Spectral and Differential Approximation of Quantum Tori

The approved provisional sequence is:

56. **The obstruction to finite differential calculus**: failure of the
    ordinary Leibniz rule for natural finite differences and the need for a
    twist.
57. **Fourier calculus on fuzzy tori**: completed; finite Fourier
    multipliers, explicit symbol and Laplacian estimates, low-frequency
    convergence, and the Nyquist obstruction.
58. **Twisted spectral triples**: the specialized framework required for the
    natural discrete calculus.
59. **The fuzzy Dirac operator**: CAR spinors, self-adjointness, the square of
    the operator and its twisted commutators.
60. **Metric twisted spectral triples**: Lip-norms, quasi-Leibniz estimates
    and quantitative convergence of the twists to the identity.
61. **Spectral propinquity**: only the general machinery needed for the
    concrete fuzzy-torus tunnels.
62. **Convergence of the discrete calculus**: smoothing, finite Fourier
    windows, representations, graph norms and unitary dynamics.
63. **The spectral approximation theorem**: the full two-dimensional
    specialization of Latrémolière's 2026 convergence theorem.
64. **Convergence of spectra and functional calculi**: eigenvalues with
    multiplicity, bounded continuous functional calculus, wave and heat
    dynamics.
65. **Zeta functions and heat traces of fuzzy tori**: a direct comparison of
    the selected twisted Dirac operators with the continuum triple.
66. **Diophantine rates and the double-scaling problem**: quantitative
    Fourier-window and zeta rates, the complete heat double-scaling theorem
    with its critical crossover profile.
67. **Effective graph-norm tunnels**: heat-before-quotient comparison,
    quadratic Fourier lifting, a smooth pivot and radial graph-norm control.
68. **A global spectral upper bound**: weighted comparison of Dirac dynamics
    and the bound `Lambda_spec=O(q_n^(-2/3))`.
69. **A dynamical spectral lower bound**: the optimized-mode obstruction and
    the bound `Lambda_spec >= cq_n^(-4/5)`.

The distinction from Part IV is essential: Part IV approximates the compact
quantum metric spaces `(A,L)`, whereas Part VII approximates the richer data
`(A,H,D,rho)`. Heisenberg modules and modular propinquity are deliberately
deferred to a later part rather than mixed into this spectral narrative.

### Part VIII: Heisenberg Modules and Modular Geometry

70. **Weyl operators and Gabor frames**: the Schrodinger time-frequency
    representation, Weyl commutation relations, Schwartz invariance,
    short-time Fourier transforms, the faithful lattice representation of
    `A_theta`, adjoint lattices, Gabor frames and the projection determined by
    a Parseval frame.

71. **Standard Heisenberg modules**: the explicit right modules
    `E_theta^{m,n}` on Schwartz spaces, their `A_theta`-valued inner products,
    Rieffel completion, trace dimension `m+n theta`, ordered `K_0`-class and
    Chern coordinate, together with the commuting torus and the explicit
    Morita equivalence for primitive pairs.

72. **Canonical connections and constant curvature**: the canonical
    Hermitian covariant derivatives on `E_theta^{m,n}`, their constant
    curvature, the direct computation `c_1=n`, holomorphic combinations and
    gauge periods, and the sharp curvature-energy minimum.

73. **Metrized Heisenberg modules**: the horizontal projective Weyl action on
    every standard right Heisenberg module, the associated connection
    `D`-norm, its infinitesimal formula on the Schwartz core, the module and
    inner-product Leibniz estimates, and compactness of the `D`-unit ball via
    a smooth finite Parseval frame. Hence every standard module of positive
    trace dimension is a right metrized quantum vector bundle.
74. **Continuous families of Heisenberg module metrics**: a common Schwartz
    core, continuity of algebra-valued coefficients and module norms, and
    continuity of the canonical connection `D`-norms, uniformly on fixed
    finite-dimensional cores.
75. **Modular convergence of Heisenberg modules**: the required modular
    bridge formalism, uniform smoothing and Hermite--Laguerre compression,
    finite anchor fields, and convergence in modular propinquity as the torus
    parameter varies.

76. **Sampling and periodization of Heisenberg modules**: the three rational
    realizations on the real line, a discrete subgroup and a finite cyclic
    group; exact intertwining of time--frequency shifts; and the
    Jakobsen--Luef theorem carrying Parseval and dual Gabor generators to
    exact finite-dimensional projections and idempotents.

77. **Finite generator approximation of Heisenberg modules**: balanced
    rational presentations along continued-fraction convergents, stability
    of dual Gabor generators, reconstruction from cyclic samples, and
    convergence in the Feichtinger and fixed irrational module norms.  The
    chapter explicitly distinguishes this generator theorem from any
    unproved modular-propinquity convergence of finite metrized modules.

78. **Finite-difference geometry on sampled Heisenberg modules**: the finite
    cyclic gauge calculus and its Leibniz Lip-norm, genuine right module
    `D`-norms on every sampled projective module, exact twisted Grassmann
    identities, and the uniform projection-difference estimate required for
    convergence.  The chapter also proves that unweighted `S_0` convergence
    does not control the connection and identifies the weighted
    `S_0^{(1)}` topology that does.

79. **Weighted reconstruction and uniform connection bounds**: a smooth
    Schwartz-kernel reconstruction of the finite cyclic samples, convergence
    in the weighted `S_0^{(1)}` topology and hence in the continuous
    connection `D`-norm, a Poisson-summation aliasing formula for the finite
    Gabor coefficients, and uniform bounds on the finite idempotents and all
    four of their gauge differences. Consequently the ambient and twisted
    Grassmann finite `D`-norms are uniformly equivalent.

80. **Connection coordinates and finite modular convergence**: the exact
    Parseval-frame formula `p delta_j + omega_j`, explicit finite corner
    potentials, uniform quasi-Leibniz constants, Fourier truncation of the
    full corrected graph balls, the direct fuzzy-torus base bridge, and the
    qualitative modular-propinquity convergence of the corrected finite
    basic module to the irrational module.

81. **General finite approximation of standard Heisenberg modules**: the
    genuine sampling groups for `E_theta^{m,n}`, exact transfer of the general
    finite frames and connections, and the extension of corrected finite
    modular convergence to every standard module of positive trace dimension.

82. **Quantitative modular approximation**: the discrete-Gaussian lift,
    directed graph-ball estimates, parameter transport, and the dimensional
    lower bound, formerly attached as a section to Chapter 81.

Part VIII now replaces the abstract smooth projective modules of
Chapters 40--41 by explicit Schwartz models while keeping right-module
conventions and the coordinates
`(tau_*,c_1)(m,n)=(m+n theta,n)`. Chapter 72 places canonical Hermitian
connections on these modules and computes their constant curvature with the
book's derivation normalization. Chapter 73 integrates those connections to
a horizontal Weyl action and proves the full metrized-quantum-vector-bundle
axioms in the book's right-module conventions. Chapters 74--75 prove
continuity of the resulting metrics and of the complete modules for the
modular propinquity. Chapters 76--77 then construct exact rational cyclic
modules by sampling and periodization and prove generator-level convergence
along the convergents of the irrational parameter.  They do not claim a
finite-dimensional modular-propinquity theorem. Chapter 78 equips those
finite modules with intrinsic difference `D`-norms and isolates the two
remaining uniform estimates. Chapter 79 proves both estimates by smooth
Poisson reconstruction and weighted coefficient control. Chapter 80 adds the
missing connection potentials, proves uniform compactness of the corrected
graph balls and constructs the direct modular bridge for the basic module.
Chapter 81 constructs the genuine sampling spaces for every positive standard
module and extends the corrected finite modular-convergence theorem to general
`(m,n)`. Part VIII is therefore complete at the qualitative
modular-convergence level. The uncorrected Grassmann modules are not claimed
to converge to the canonical connection.

## Principal sources already used

The bibliography and `Biblio/` include or support work from:

- Murphy and Pedersen for C*-algebra foundations;
- Greenleaf and Williams for groups and crossed products;
- Rordam--Larsen--Laustsen and Matthes--Szymanski for K-theory;
- Blackadar for crossed-product K-theory, mapping tori, Connes--Thom, and
  Pimsner--Voiculescu;
- Davidson for examples and the rotation algebra;
- Rieffel, Brown--Green--Rieffel, and Green for Morita equivalence and
  imprimitivity;
- Khinchin and Rockett--Szusz for continued fractions;
- H. J. S. Smith's 1876 paper for first-kind approximation records;
- Christoffel and Berstel--Lauve--Reutenauer--Saliola for Christoffel words;
- Morse--Hedlund and Lothaire for Sturmian words;
- Ostrowski for numeration;
- Bratteli and Effros--Shen for the AF model.
- Elliott and Evans for the AT decomposition of irrational rotation algebras;
- Rieffel for compact quantum metric spaces and Lip-norms from compact-group
  actions;
- Latremoliere for the quantum propinquity and convergence of fuzzy tori.
- Latremoliere for the spectral propinquity, convergence and spectral
  stability of metric spectral triples, and the 2026 twisted construction
  approximating the standard flat triple by the natural discrete calculus on
  fuzzy tori;
- Barrett--Gaunt and Barrett--Druce--Glaser for explicit finite spectral
  triples, spectra, zeta functions and spectral estimators on fuzzy tori;
- Lawton for the matrix-bundle model of rational rotation algebras.
- Xiong--Xu--Yin for Fourier analysis and canonical derivations on quantum
  tori;
- Ha--Lee--Ponge for the smooth noncommutative torus, its Schwartz Fourier
  description, spectral invariance, and the analytic foundations for the
  later pseudodifferential calculus;
- Connes and Dubois--Violette for differential calculi, derivations,
  connections and curvature;
- Khalkhali for Hochschild and cyclic cohomology and the Chern--Connes
  pairings;
- Drucker--de Wolf for a concise published account of the classical Jackson
  kernel construction.
- Arveson and Davidson for completely positive extensions, Glimm
  approximation, and Voiculescu absorption;
- Gerhold--Pandey--Shalit--Solel for dilation distance and quantitative
  perturbations of noncommutative tori.
- Connes--Tretkoff and Fathizadeh--Khalkhali for conformal perturbations and
  Gauss--Bonnet on the noncommutative two-torus;
- Connes--Moscovici and Lesch for modular curvature and rearrangement
  operators based on divided differences.
- Aidan Sims for étale groupoid C*-algebras and groupoid equivalence;
- Rieffel's transformation-group equivalence theorem for the Kronecker
  foliation algebra and its complete-transversal model;
- Carolina Neira Jimenez for pseudodifferential operators and the canonical
  spectral triple on the noncommutative torus;
- Connes for the spectral distance formula and the metric interpretation of
  the Dirac commutator.
- Polishchuk--Schwarz for concrete right Heisenberg modules over the
  noncommutative two-torus;
- Jakobsen--Luef for time-frequency shifts, Gabor frames, sampling and
  periodization of Heisenberg-module generators;
- Latremoliere for metrized Heisenberg modules, the modular propinquity and
  continuity of these modules as the torus parameter varies.

When possible, use the exact local source and cite its theorem, section, or
page rather than citing a general book without a locator.

## Important history of editorial decisions

- Earlier audits repeatedly found transcription errors from Pedersen,
  Rordam--Larsen--Laustsen, Matthes--Szymanski, Blackadar, Davidson, and
  Rieffel. A new audit must distinguish an error in the source from an error
  introduced during transcription.
- The book contains a complete development of the Pimsner--Voiculescu
  sequence based on Blackadar rather than a schematic summary.
- The inductive-limit chapter was inserted because continuity of K-theory was
  being used later and needed a proved foundation.
- The noncommutative torus is introduced first by generators and relations;
  its crossed-product realization follows afterward.
- Part III was designed around the author's continued-fraction interests and
  the Smith--Christoffel--Sturmian bridge, not around physical Hamiltonians or
  temperature.
- The comments containing the multi-part roadmap have intentionally been
  preserved in the TeX source.

## Collaboration preferences

## Current Part VIII update

The current source includes Chapters 80--81, **Connection Coordinates and
Finite Modular Convergence** and **General Finite Approximation of Standard
Heisenberg Modules**. A
previous draft claimed qualitative modular convergence, but its heat and
finite-window arguments did not define the required operators and compared
the bare Grassmann finite differences with the wrong limiting connection.
That claim has been removed.

Chapter 80 now proves the Parseval-frame coordinate formula for the canonical
Heisenberg connection.  In projection coordinates the connection is
`p delta_j + omega_j`, not merely `p delta_j`.  It defines the corresponding
corrected twisted finite connection using explicit periodized corner
potentials. It proves common quasi-Leibniz constants, uniform Fourier
truncation of the complete corrected graph balls and fixed-window convergence
of all connection norms and inner products. The coefficient algebras are
compared directly by the fuzzy-torus bridge, so no unsupported central-fibre
reduction is used. The resulting single modular bridge proves qualitative
modular convergence. Part VIII is complete.

Chapter 81 removes the remaining restriction to the basic module
`E_theta^{0,1}`. It performs the sampling on the genuine Schwartz core of a
general standard module, checks the finite representation and frame-transfer
formulas, and extends the corrected modular convergence theorem to every
pair `(m,n)` with positive trace dimension.

This issue is independent of the unresolved quantitative `4/5` problem from
Part VII.

## Current Part IX update

The classical Yang--Mills block is complete through Chapter 88.  Chapters
83--86 construct the functional, field equation, topological minimum and
the explicit primitive-block moduli space.  Chapter 87 classifies all
critical connections and values by arithmetic partitions of the ordered
`K_0` class.  Chapter 88 proves differential Morita transport, including the
trace and energy formulas, and extends the symmetric-product description to
arbitrary projective modules and every critical stratum. Chapters 89--101
develop the finite/continuum block described below. Chapter 86 now also
computes the exact quotient metric, using primitive extraction on the Hom
module rather than the earlier CCR normal-form argument.

The certified interface and the repaired convention issues are recorded in
`MATHEMATICAL_CONVENTIONS.md` and `PROOF_OBLIGATIONS.md`. The continuation is
recorded in `OPEN_TASKS.md`; the author removed the former plan and
research-note files, which remain in Git history.

Riccardo expects exact mathematical criticism, not automatic agreement. State
clearly when a proof has a genuine gap and identify the precise hypothesis or
line that fails. Conversely, do not flag standard omissions when the text or
its source explicitly leaves a routine verification to the reader and the
user has asked to ignore such omissions.

Reports should give current line numbers, theorem/section identifiers, the
reason for the problem, and a proposed correction. When edits are requested,
perform them, compile, inspect the affected pages, and report only remaining
issues.


## Quantitative Part VIII: structure and local correction

The quantitative block is Chapter 82, **Quantitative Modular Approximation**,
with seven sections and automatic equation references. Part IX now starts
at Chapter 83; its written classical block ends at Chapter 88.
The centered-difference estimate uses the derivative bound for `S_R y`
and heat contraction, uniformly under `16R < min(K_j,L_j)`, without
assuming `R epsilon_j -> 0`. This local check is not a new certification
of every dependency of the global quantitative theorem.

## Part IX continuation: Chapters 89--101

The finite variational block is complete. Its chain is: oscillatory
first-order obstruction; finite links and polar chart; curvature consistency;
charge and exact minima; strong L2 liminf; H1 recovery and H2 gauge quotient;
fixed-multiplicity Weyl correction; distributed gauge and quasi-minimum
compactness. Chapters 97--101 extend this chain to all fixed energy
sublevels, the full curvature graph domain, and trajectories. The precise
statements and limitations are in the source and PROOF_OBLIGATIONS.md.

The uniform distance to exact finite minima is C E^(1/4) for every fixed
positive class and C sqrt(E) in primitive classes. Every sequence with
excess E_j -> 0 has a gauge-selected L2-convergent subsequence with a smooth
minimizing limit. Conversely every smooth continuous minimum has exact
finite minimum recovery. The proof does not assume a rate for E_j.

Chapter 97 proves critical-field recovery, sharpness of the stability
exponents, and a comparison estimate whose small-distance radius is
independent of the smooth reference. Chapter 98 constructs the local
critical-L2 parabolic representative, temporal continuation and curvature
graph density. Its linear curvature propagator is contractive in L1 and
L2, with a proof by divided differences and tracial integration by parts.
Chapter 99 proves the uniform matrix Nash estimate, spectral splitting,
Palais--Smale compactness and gauge-selected weak H1 compactness on every
fixed sublevel. Multiplicities are fixed, not required to be primitive.
Chapter 100 treats the complete orbit space, Gamma convergence on the full
L2 curvature domain, weak critical-point regularity, full-fiber compactness,
and Gromov--Hausdorff convergence of sublevels at regular thresholds.
Chapter 101 separately proves convergence of flows from arbitrary L2
initial orbits; it does not assume bounded initial energies.

The seven research notes were read and compared with these dependencies.
The rewrite makes two missing interfaces explicit: arbitrary reduced
rational parameters in the sampled frame construction, and small-step
operator control from strong coefficient convergence on anisotropic meshes.
It also expands the heat endpoint, second-difference commutators and the
backward-in-time compactness argument (which is not a backward heat flow).
The notes are working material, not proof certificates. No literature-wide
priority claim is made for the resulting theorems.

Chapter 82 has been incorporated into C_-algebras.tex: the remote deletion
of quantitative_part8_closure.tex no longer leaves an unresolved input.
All new Part IX chapters are also in the single main source.
The finite sources added to the bibliography are AMNS (2000),
Griguolo--Seminara (2004), and Glebsky (2010); the last two PDFs are in Biblio.
No assertion of worldwide novelty follows from the reference comparison.
