# Proof obligations

Statuses are `PROVED`, `SOURCE VERIFIED`, `NEEDS EXPANSION`, `OPEN`, and
`FALSE / COUNTEREXAMPLE`.  No later result may use an item marked `OPEN`,
`NEEDS EXPANSION`, or `FALSE / COUNTEREXAMPLE` as though it were proved.

Editorial record: the Part IX audit follow-up to source `480ed48` expands
the proofs without changing theorem hypotheses. In particular cancellation
now uses explicit complex detours around the finitely many determinant
zeros; the nonprimitive polar correction includes zero singular values;
and the uniform comparison, Nash and spectral-splitting arguments spell out
their absorptions, normalizations and order of limits. These are local
proof revisions, not a claim of formal verification of the whole book.

## Chapter 1 foundations

Status: `PROVED / SOURCE VERIFIED`, source `e0e0e60`.
The unitization construction no longer uses approximate units; uniqueness
follows separately from contractivity. The spectral, functional-calculus,
finite-dimensional and quotient arguments identified in C1-01--C1-07 are
expanded and rechecked. General prerequisites are supplied in Appendix A.8.
The former Chapter 1 report is preserved in Git history at `eaeebef`
(the final inventory contained 87 units); it was removed at the author's request.
This scoped review does not certify the later chapters afresh.
Follow-up `6712d42` removes a duplicated positivity argument and repairs
the general projection-independence proof without invoking scalar corners.
The stronger cross-corner hypothesis remains explicit in the subsequent
classification. The shift example and nonunital real-spectrum corollary
are proved internally; the audit records the corrected trace commentary.

## Chapter 2 foundations

Status: `PROVED / SOURCE VERIFIED`, source `6186af8`, for the Chapter 2
scope documented in the former AUDIT_CAPITOLO_2.md (history at `49124dd`).
C2-01--C2-13 have been corrected. The editorial follow-up `f466eed` preserves
the proofs and adds two direct examples: 48 units and 23 proof environments;
all seven exercises were checked.
The proof architecture follows Pedersen, Putnam and Murphy, with general
locally convex prerequisites in Appendix A (Conway). No previous label was
removed. This is a scoped mathematical review, not formal certification.

Follow-up `6ac81d6`: Corollary 2.4.4 proves non-unital C*-GNS by the positive
extension to the unitization and the estimate
||xi - pi(u_lambda)xi||^2 <= 1 - phi(u_lambda) -> 0.
The closure of pi(A)xi therefore contains xi and hence the full cyclic
orbit for the unitization. This uses only proved Chapter 2 results and
positive contractive approximate units from Chapter 1. Chapter 2 now has
49 numbered units and 24 proof environments. It does not settle the
separate Banach *-algebra obligation below.

## Chapter 3 corrective review

Status: `PROVED / SOURCE VERIFIED` for the corrected Chapter 3.
The chapter now supplies the group-specific L1(G) GNS construction
(Folland, A Course in Abstract Harmonic Analysis, first edition, 3.17--3.20),
including boundedness, translations and the cyclic vector. Integrated and
universal representations, Haar measure, amenability and Powers averaging
have complete proofs in the chapter. General measure, spectral-measure and
von Neumann prerequisites are stated with sources in Appendix A, as permitted
for appendices. The two valid L1/L2 estimates replace the false combined
inequality. Positive measures, convolution domains and normalization of
positive approximants are explicit. The corrected chapter has 76 numbered
units and 48 proof environments, on PDF pages 71--105; the full build has
885 pages and no warnings. This is a scoped review, not formal certification.

The following Chapter 3 findings describe the superseded source, not the
corrected text. A new audit report was waived by the author.

## Chapter 4 corrective review

Source `50dac9c`, TeX blob `22fe1f5f9d1643682c63a1fd579f115344b91851`.
Status: `PROVED / SOURCE VERIFIED` for the corrected Chapter 4 scope.
`AUDIT_CAPITOLO_4.md` records all C4-01--C4-18 resolutions and the current
42-unit inventory, pp. 107--134. The initial findings are historical at
`ce84c47`; they do not describe the corrected source.

- Proposition 4.4.4 states and proves the nondegenerate correspondence.
- Theorem 4.4.6 uses canonical multipliers and the closed span of integrated
  generators. Remark 4.4.7 explains the false point-unitary inclusion.
- Lemma 4.4.9 proves canonical functional extension; Proposition 4.4.10
  proves the coefficient-algebra Banach *-GNS construction internally.
- Theorem 4.5.5 uses convexification and amplification, including both
  kernel inclusions, instead of the false vector-state density assertion.
- State topology, compact coefficient fields, normal positivity, compact
  tensors and the stabilizing intertwiner have their required details.
- Theorem 4.7.2 separates the general Takai formula from its separable
  stable-isomorphism consequence and explains finite/infinite groups.
- Appendix A.10 states the general analytic prerequisites with Williams
  and Folland references, as permitted for appendices. Chapter-specific
  arguments are proved in the main text.


Follow-up in source `50dac9c`: compact-uniform convolution continuity,
dense-field nondegeneracy (no dominated convergence for nets), explicit
compactly supported normalized amenability coefficients, and a countable
L2-dense family of finite tensor sums. Two exercises were added. Local
page-break controls in Chapters 1--4 were visually checked; Chapter 4 now
ends on p. 134 and Chapter 5 still starts on p. 135.

The chapter's downstream uses in rotation, exactness and Thom/Pimsner--
Voiculescu were checked for these interfaces; this is not a new complete
audit of later chapters or formal certification. The full 891-page build
has no LaTeX warnings or box diagnostics.

## Historical Chapter 3 interface: GNS on L1(G)

Status: `OPEN`.
The Chapter 3 invocation of the C*-algebra GNS construction for L1(G)
requires a separate Banach *-algebra argument, including boundedness and
the cyclic vector. Completing the unital theorem in Chapter 2 does not
prove this interface. The full audit of source `f466eed` confirms the gap
(AUDIT_CAPITOLO_3.md, C3-08). The Chapter 4 appeal to the same construction
inherits this open dependency.

## Historical Chapter 3 additional obligations

Status: `OPEN / NEEDS EXPANSION`; local `FALSE / COUNTEREXAMPLE` findings
are explicitly distinguished in AUDIT_CAPITOLO_3.md.
The complete 65-unit audit of `f466eed` identifies missing integrated and
universal representation details, Haar/L1 prerequisites, spectral inputs to
Stone, multiplier-functional extensions, normal/predual theory and positive
density in the amenability criterion. Powers' averaging estimate is cited
but not proved; Davidson VII.7.2--3 supplies a full proof to import.
The final combined inequality of Proposition 3.8.5 is false for arbitrary
complex f (C3-14), although its two directions separately prove the theorem.
The right-convolution positivity assertion needs its bounded-operator domain
retained (C3-11). Positive-definite Fourier transforms require positive
measures, not arbitrary bounded measures (C3-07). No Chapter 3 correction
is claimed by this audit or by the clean LaTeX build.

## Chapter 5 corrective review

Status: `PROVED / SOURCE VERIFIED`, source `3affec0` for this chapter.
`AUDIT_CAPITOLO_5.md` records all C5-01--C5-05 resolutions and the current
18-unit inventory (including two exercises), pp. 135--142, with 13 proofs.

- Proposition 5.1.3 supplies universal existence and nonzero consistency,
  following Davidson pp. 166--167. The family of separable representations
  is a set; the norm-attaining lemma is applied to a*a.
- Lemma 5.3.3 proves both inner averages, norm convergence and ideal
  preservation (Davidson VI.1.1). The faithful trace now precedes it.
- Theorem 5.4.4 proves irrational simplicity using those averages and
  faithfulness (Davidson VI.1.4); uniqueness follows VI.1.3.
- Proposition 5.4.1 proves the universal property of C(T²) from internal
  Gelfand theory. Lemma 5.4.2 proves the scalar-centre consequence of
  simplicity using internal irreducible-representation results.
- The universal, gauge and faithful-trace constructions hold for all real
  theta; the inner-average formulas and uniqueness retain irrationality.
- Later references preserve their labels and generator conventions.
  The former missing simplicity dependency in Chapters 70--71 is now
  supplied; this does not certify those chapters in their entirety.

Full build: 893 pages, no LaTeX warnings or box diagnostics; chapter pages
visually checked. The earlier open statuses remain in Git history at
`5608e9c`, not as obligations of the corrected source.

Follow-up `3affec0`: generator spectra are proved from gauge invariance;
two checked exercises cover parameter symmetries and finite-dimensional
representations. Both rational-centre references are explicit. Section
openings were adjusted and the updated 893-page build is clean.

## Chapter 6 audit obligations

Status: `PROVED / SOURCE-VERIFIED WITH EXPLICIT SCOPE`, source `96c5279`.
The complete corrected inventory and checks are in `AUDIT_CAPITOLO_6.md`.

- C6-01: restored the source's unital C*-hypothesis and proved the norm
  estimate, reusing the earlier Neumann-series lemma.
- C6-02--C6-03: Lemma 6.2.2 and Propositions 6.4.1--6.4.2 now prove the
  partial-isometry, orthogonality and rank facts before their necessary uses.
- C6-04: closed by restricting Example 6.2.10 to the proved counterexample.
  Unitary equivalence without homotopy is not asserted or imported here.
- C6-05--C6-07: explicit unitization, quotient functional calculus,
  deformation-retract definition, path formulas and rectangular/block proofs.
- C6-08--C6-09: source attribution and editorial/layout corrections checked.
- C6-10: Proposition 7.1.8 now explicitly uses the two stabilization steps
  and homotopy subscript; subsequent rank/orthogonality references updated.

No obligation from this chapter audit remains open. This does not constitute
a new full audit of the later chapters that use its results.

Follow-up: the exact identity ||z-1||=||p-q|| was checked directly in the
external unitization; the existing polar proof now uses the local threshold 1.
Example 6.3.5 proves failure of cancellation from the unilateral shift and
the orthogonal-sum formula, including nonvanishing after stabilization.
The monoid identity and the uniform continuity estimate for the exponential
path are explicit. These additions require no unproved external theorem.

## Part VIII

### P8-01: smooth Parseval frame for nonprimitive standard modules

Status: `PROVED`.

Chapter 71 now constructs a finite smooth Parseval frame directly for every
pair `(m,n)` with `m+n theta>0`.  The construction uses compactly supported
partitions of unity and Fourier Parseval on intervals of length one; it does
not identify the adjoint-lattice algebra with a two-generator torus and does
not assume `(m,n)` primitive.  The completion, projectivity and compactness
arguments now use this exact frame.

### P8-02: identification of the Chapter 71 and Chapter 76 Gabor systems

Status: `FALSE AS ORIGINALLY STATED / REPAIRED BY FOURIER TRANSPORT`.

Chapter 71 uses the orbit `M_k T_{l theta} g`; Chapters 76--77 use
`M_{theta l} T_k g`.  The same windows cannot be retained.  A smooth compactly
supported window of support length strictly between `theta` and `1` can be a
Parseval frame for the first system while the second system is incomplete.

The counterexample is now Proposition
`prop:BasicHeisenbergLatticeMismatchCounterexample`.  Chapters 77--80 repair
the problem by transporting the module, windows, inner product and canonical
connection with the unitary Fourier transform.  The opposite-algebra map is
the transpose followed by entrywise passage to the opposite algebra, and the
finite difference directions are compared with the transported derivations.
No later theorem identifies the two raw window systems.

### P8-03: final Part VIII certification

Status: `PROVED AFTER DEPENDENCY AUDIT`.

The theorem-by-theorem audit from Chapters 70 through 81 has been completed.
In particular it checked the right/left and opposite-algebra conventions,
the two Gabor lattices, Haar and covolume normalizations, the exact deck
seminorm in the modular bridge, the uniform graph-ball truncations, the
single direct base bridge, and the general `(m,n)` sampling group.  The two
places formerly summarized by an appeal to an unchanged proof--rational
parameter existence and continuous graph-ball truncation--are now expanded.
The complete book compiles through all cross-reference passes with no LaTeX
warnings, undefined references, overfull boxes or underfull boxes.

### P8-04: second convention and bridge audit

Status: `PROVED AFTER CORRECTION`.

A second independent audit found and repaired four local convention errors:
the false order inequality in the right-module estimate, the polarity of the
mixed Janssen coefficient under the first-variable-linear Hilbert-space
convention, the Weyl reordering phase after Fourier transport, and the
Fourier normalization of the Hermite--Laguerre basis.  The matrix map
`M_r(A) -> M_r(A^op)` is now correctly described as a star anti-isomorphism;
its preservation of projections, rather than a false multiplicativity
claim, is what is used for right Gram matrices.

The same audit expanded the common-representation bridge with pivot `1`,
the extension of the continuous graph-ball estimate from smooth vectors,
the norm and constants in the rectangular state comparison, the centered
coefficient lower bound, the diagonal sequence of pivots, and the free-module
finite gauge D-norm.  None of these corrections changes the statement of the
general finite modular convergence theorem.

### P8-05: state-height, free-module and finite-section audit

Status: `PROVED AFTER CORRECTION`.

A third audit corrected the scale used in the finite-dimensional state
network: the Hausdorff error, the network radius and the same-state
restriction error are now all measured in the declared dual coefficient norm
and multiplied by the same evaluation constant.  The diagonal sequence of
bridges records these constants explicitly.

The free-module case now uses the full finite gauge-action `D`-norm.  The
text no longer identifies it with Euclidean combinations of the two
elementary coordinate differences, which need not agree at finite level.
Uniform fixed-window convergence of the full action seminorm is proved
directly from compact coefficient families and density of the rectangular
grids.

The same audit fixed the radial variable in the Hermite--Laguerre argument,
proved polynomial control of all required Schwartz seminorms, preserved
self-adjointness in the common-representation bridge by taking the real
part after changing the twisting parameter, and restored the scalar before
measuring the rescaling error.  The final generator-to-module-norm passage
is now proved directly by the book's Schwartz coefficient estimates rather
than by an unproved general assertion about the Feichtinger algebra.

### P8-06: quantitative modular upper bound

Status: `PROVED`.

For every fixed pair `(m,nu)` with `m+nu theta>0`, Chapter 82,
**Quantitative Modular Approximation**, constructs a two-bridge modular
trek and states the following bound for all sufficiently large
convergents `p_j/q_j`,

```text
Lambda_mod <= C ( |theta-p_j/q_j|^(1/2) + epsilon_j^(7/11) ),
epsilon_j = max{2 pi/(p_j q_j), 2 pi/q_j^2}.
```

The proof includes the discrete-Gaussian Kantorovich estimate, both directed
graph-ball lifts, both orders of the column-pivot estimates, the inner-product
control, and an explicit UCP state-height construction.  Consequently

```text
Lambda_mod <= C ((q_j q_{j+1})^(-1/2) + q_j^(-14/11)).
```

Along any subsequence satisfying `q_{j+1} >= c_0 q_j^(3/2)`, this gives the
conditional rate `O(q_j^(-5/4))`.  No existence claim for such a subsequence,
no matching lower bound and no optimality claim are made. The final section
also contains the separate intrinsic lower bound of order `q_j^(-2)`.

Local review of the former equation (5.16), now labelled
`eq:QuantitativeP8-5-16`: the proof now uses the previously established
derivative bound for `S_R y`, heat contraction and finite equivariance.
Its constant is uniform under `16R < min(K_j,L_j)`; no limit
`R epsilon_j -> 0` is invoked. The chapter's 109 manually tagged equations
have been converted to automatic labels without changing their formulas.
This local correction does not independently re-certify all dependencies
of the global upper or lower bound.

## Part IX classical theory (Chapters 83--88)

### P9-01: Connes--Rieffel functional and field equation

Status: `PROVED`.

Chapter 84 constructs compatible connections and the endomorphism trace on a
smooth projective right module, proves curvature covariance and gauge
invariance, and derives the first-variation formula and the equation
`d_nabla^* F_nabla = 0`.  The proof includes the nonabelian bracket term in
the explicit formula for the covariant adjoint and does not appeal to the
Euler--Lagrange calculation omitted by the primary source.

The convention audit verifies that the book's gauge action
`nabla^u = u^* nabla u` is the inverse parametrization of the source action
and leaves both curvature covariance and the functional unchanged.  On the
two-torus the functional is exactly the curvature energy of Chapter 72, with
value `n^2/(4 pi^2 (m+n theta))` on the canonical constant-curvature
connection.

### P9-02: topological minimum and slope defect

Status: `PROVED`.

Chapter 85 proves directly that the trace-curvature charge is independent of
the compatible connection in the two-dimensional abelian calculus.  It then
establishes the exact identity

```text
YM(nabla) = c_tau(E)^2/(4 pi^2 r_tau(E))
            + Tr_E((F_12-i lambda_tau(E)I)^*
                   (F_12-i lambda_tau(E)I)).
```

Faithfulness of the endomorphism trace gives the equality case.  Existence of
a scalar constant-curvature connection is retained as a genuine hypothesis
when concluding that the lower bound is attained.  For direct sums, the
block energy defect is proved to be the weighted variance of the component
slopes; the text does not infer nonminimality from a positive defect unless
attainment on the whole module is separately known.

### P9-03: moduli space of minimizing connections

Status: `PROVED`.

Chapter 86 uses the finite-dimensional algebra of parallel endomorphisms
and the compact-resolvent form on Hom(E_0,E) to extract primitive summands.
The form operator is constructed by Riesz representation; elliptic
bootstrapping makes its joint eigenvectors smooth. No general CCR
classification is imported. The primitive block includes the free case.
The proof of thm:YMConnesRieffelModuliSpace computes the exact orbit metric
on Sym^g(T^2), with squared scale 1/r_0 and matching over permutations.
cor:IXGH gives the exact Gromov--Hausdorff distance between these scaled
minimum moduli spaces. Fixed positive class and the stated parameter
neighborhood are retained; no priority claim follows from this status.

### P9-04: critical-point decomposition and critical values

Status: `PROVED`.

Chapter 87 proves cancellation for smooth projective modules over the
irrational rotation algebra from its circle-algebra inductive-limit model.
For a critical connection it uses the finite-dimensional algebra of
parallel endomorphisms: its tracial unit ball is bounded in H1 and hence
compact in L2. The parallel curvature therefore has finite spectrum.
Its smooth invariant spectral projections give
the constant-curvature block decomposition.  The chapter then proves the
arithmetic formula for every critical value, its sharp minimum inequality,
local finiteness, and the nonflat critical-stratum moduli formula.

### P9-05: differential Morita covariance and arbitrary modules

Status: `PROVED`.

Chapter 88 proves the balanced tensor-product connection, its curvature
formula, the dual connection and the inverse transport.  It checks gauge
equivariance and traces the Morita-corresponding coefficient traces before
deriving the energy transformation, so critical points and minimizers are
preserved.  The left/right orientation is fixed explicitly in the free
primitive case: an `A_theta`--`A_phi` Heisenberg bimodule sends
`(A_theta)^d` to `X^d`.  Consequently every projective module of class
`(m,n)` has minimizing moduli `Sym^gcd(|m|,|n|)(T^2)`, with the usual
interpretation when `n=0`, and every critical stratum has the corresponding
product form.

## Part IX finite continuation (Chapters 89--96)

### P9-06: finite interfaces and smooth consistency
Status: `PROVED`.
The finite blocks and trace are computed on the ordered generators.
Polar transports have exact supports; their transverse remainders are
bounded before division by h_1 h_2. Smooth curvature and action consistency
are proved in prop:YMSmoothConsistency from weighted frame convergence.

### P9-07: charge, minimum, and all minimizing classes
Status: `PROVED`.
The determinant of semilinear transport proves integer charge; a separate
reduced determinant proves kappa=nu mod q. Scalar plaquettes attain the
Jensen bound. The exact minimum and energy-excess coercivity are internal.
The classification decomposes X^d,Y^d jointly before constructing cyclic
irreducible blocks, including coincident characters and nonprimitive classes.

### P9-08: strong L2 liminf and H1 Gamma recovery
Status: `PROVED IN THE STATED DOMAIN`.
thm:YML2Liminf needs no uniform operator or Sobolev bound on finite
potentials. Its plaquette remainder is controlled against tests in L1,
not incorrectly in L2. H1 recovery uses smoothing and H1 -> L4, proved
internally. H2 gauge orbits are closed by an H1 compactness/H2 bootstrap;
gauge lifts justify the first-countable varying-fiber quotient.
This is the original Chapter 94 scope. The later graph-density theorem
extends recovery to every L2 potential with L2 distributional curvature;
see P9-12 and P9-14 below. The anisotropic liminf interface is now explicit
in lem:YMStrongArraySmallSteps and cor:YMRectangularLiminf.

### P9-09: uniform Weyl correction and distributed gauge
Status: `PROVED`.
thm:YMMultiplicityCorrection has fixed g, N=gd and delta<=c_g/d^2.
Cycle divisibility, clustering in central characters, original-eigenvalue
gaps and square-block polar completion are explicit. The gauge square
retains corner error delta, giving q t+q^(3/2)delta after mesh division.
This proves C E^(1/4) stability, and C sqrt(E) for primitive classes.

### P9-10: every quasi-minimizer and exact-minimum recovery
Status: `PROVED`.
thm:YMAllClassQuasiMinCompactness treats all fixed positive (m,nu).
Smooth cancellation is an existing proved dependency. The rectangular
partial isometry is transported to rational parameters by a controlled
polar series, then to the finite quotient. Both supports, trace, L2
isometry and the derivative term V delta(V*) Pi are checked.
Compact central-character parameters and primitive smooth recovery then
give L2 compactness modulo gauge for every E_j -> 0 and exact finite
minimum recovery for every smooth continuous minimum.

## Part IX extensions (Chapters 97--101)

These statuses describe proofs in the text and the checks performed on
them; they are not an independent external referee certificate.

### P9-11: uniform comparison and critical fields
Status: `PROVED`.
thm:IXblocks gives exact critical recovery and compactness of bounded-energy
critical fields in each fixed class. The stability exponents are sharp
in the stated primitive/nonprimitive scopes. lem:IXcomparison has a radius
independent of the reference; its size enters through A=1+B^2+R. The proof
keeps the plaquette transport until after multiplication by the reverse
path and absorbs only terms controlled by the bounded mesh constant and
the small orbit distance. This is used in static and dynamic arguments.

### P9-12: heat construction and the full curvature graph domain
Status: `PROVED`.
prop:IXmild constructs the critical-L2 mild solution, smoothing and uniformly
vanishing endpoint energy integrals. thm:IXglobal proves temporal continuation,
including the cancellation Z=Delta_0 v-vd needed for H2 gauge regularity.
lem:IXcurvaturepropagator proves L1 and L2 contractions independently of the
size of the smooth coefficients. thm:IXgraph applies these to the curvature
remainder of smoothed L2 potentials; no unproved endpoint H1 regularity is
assumed in the graph-density proof.

### P9-13: fixed-sublevel gauge compactness
Status: `PROVED`.
lem:IXnash proves the uniform matrix Nash inequality. lem:IXsplit controls
second differences by normalized L2 commutator defects and derives spectral
splitting, including the L4 derivatives of its projections. thm:IXps uses
this splitting, block charges and fixed-multiplicity Weyl correction.
thm:IXcompact then propagates compactness backwards through finitely many
short finite trajectories. It does not solve a backward heat equation.
The result is weak H1/strong H^sigma, sigma<1, compactness modulo gauge
on each fixed sublevel. Strong H1 for every such sequence is false.

### P9-14: full orbit space and both variational limits
Status: `PROVED`.
lem:IXdensity and lem:IXorbit prove smooth gauge density, orbit separation,
completeness and varying-fiber compatibility. thm:IXGamma uses P9-12 for
recovery on the maximal distributional L2 curvature domain. prop:IXweak
proves weak critical regularity independently of the finite Palais--Smale
argument. prop:IXdual and thm:IXfullcompact give strong convergence under
the stated small-first-variation hypothesis. Full-fiber compactness uses
an inner rational diagonal, justified by lem:YMArbitraryRationals rather
than an implicit restriction to convergents. cor:IXSublevelGH requires a
regular threshold strictly above the limiting minimum.

### P9-15: convergence of Yang--Mills flows
Status: `PROVED`.
thm:IXflow uses the comparison, heat and orbit lemmas, independently of
the matrix compactness theorem. Initial coefficient-L2 orbit convergence
gives uniform orbit convergence on finite time intervals, L1 convergence
of energies down to zero and uniform energy convergence away from zero.
No uniform initial-energy bound is assumed. The full-fiber diagonal uses
orbit lower semicontinuity, not a triangle inequality between unidentified
fibers. The rectangular extension is conditional on the explicit bounded
mesh aspect ratio; it does not extend the arithmetic holonomy theorem.

### Remaining stronger questions (not dependencies)
Status: `OPEN`.
Uniformity for growing multiplicities; long-time uniform convergence or
rates; global holonomy compactness on every anisotropic mesh allowed by
the comparison estimate; literature-wide priority of the extensions.
Strong H1 compactness on arbitrary energy sublevels is excluded by the
oscillating example in Chapter 101, not left as a conjecture.
