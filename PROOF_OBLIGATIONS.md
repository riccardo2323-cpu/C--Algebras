# Proof obligations

Statuses are `PROVED`, `SOURCE VERIFIED`, `NEEDS EXPANSION`, `OPEN`, and
`FALSE / COUNTEREXAMPLE`.  No later result may use an item marked `OPEN`,
`NEEDS EXPANSION`, or `FALSE / COUNTEREXAMPLE` as though it were proved.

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

Status: `PROVED IN THE EXPLICIT PRIMITIVE-BLOCK SCOPE`.

Chapter 86 fixes a primitive nonfree pair `(m_0,n_0)` and proves

```text
M_min((E_theta^{m_0,n_0})^{direct sum d}) ~= Sym^d(T^2).
```

The proof is internal.  A bounded-smooth finite-multiplicity CCR lemma uses
the annihilation operator, compact graph embedding, Fredholm index and the
ladder decomposition to obtain the required smooth normal form.  Fourier
eigenvalues in the endomorphism torus give the exact residual lattice
`(1/r_0) Z^2`, and Hall's matching argument produces the permutation.  The
topology is proved by explicit magnetic holonomies; their order-`|n_0|`
central powers give a continuous commuting unitary pair whose unordered
joint spectrum is the inverse parametrization.

This item does not claim that `E_theta^{d m_0,d n_0}` is the displayed direct
sum merely because the K0 classes agree, and it does not yet include free or
arbitrary projective modules.  Those extensions remain dependent on the
tensor-product connection and Morita-equivariance proof planned for Chapter
88.

### P9-04: critical-point decomposition and critical values

Status: `PROVED`.

Chapter 87 proves cancellation for smooth projective modules over the
irrational rotation algebra from its circle-algebra inductive-limit model.
For a critical connection it sets `H=-iF` and uses the compact-resolvent
operator `N=K^*K`, together with the exact ladder commutators, to prove that
`H` has finite spectrum.  Its smooth invariant spectral projections give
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
Recovery for every L2 potential with L2 distributional curvature is not claimed.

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

### Remaining stronger questions (not dependencies)
Status: `OPEN`.
Equicoercivity of all bounded-energy families, optimality of the E^(1/4)
modulus, H1 convergence of arbitrary quasi-minimizers, uniformity for
growing multiplicities, and recovery on the whole distributional L2 domain.
None is used in the final variational corollary.
