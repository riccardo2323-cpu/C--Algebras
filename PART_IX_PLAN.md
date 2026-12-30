# Part IX plan: Curvature, Yang--Mills Theory, and Finite Approximation

Status: Part IX is written through Chapter 101. Chapters 83--88 develop
the classical theory; Chapters 89--96 establish the finite variational
model and quasi-minimum theory; Chapters 97--101 extend it to fixed energy
sublevels, the full curvature graph domain and Yang--Mills trajectories.
The seven research notes have been compared with the source and their
interfaces expanded. Precise scopes are recorded below.

The general geometric prerequisites have been separated into Appendix B,
**Differential-Geometric Background**.  That appendix is entirely classical
and contains the proofs of the bundle-theoretic identities used in Part IX.
Chapter 83 retains the Yang--Mills argument, the Serre--Swan bridge and the
normalization dictionary, so it can be read continuously without repeated
cross-references.

Revision basis: repository commit `8bc8c50`, followed by the Part IX note review and rewrite.

## 1. Scope and narrative

Part IX studies classical Euclidean Yang--Mills theory on finitely generated
projective modules over the smooth noncommutative two-torus and its finite
approximation. It does not attempt to construct four-dimensional quantum
Yang--Mills theory, address the mass-gap problem, or develop supersymmetric or
string-theoretic models.

The narrative has two blocks:

1. a source-based, self-contained account of the classical theory, from gauge
   symmetry to minima, critical points and Morita covariance;
2. a finite approximation programme, beginning with the obstruction showing
   that first-order modular convergence does not control curvature and ending
   only with the strongest convergence theorem that is actually proved.

Chapter 72 remains in Part VIII because later chapters already depend on it.
Part IX recalls its curvature-energy theorem, identifies it as a Yang--Mills
minimum and enlarges the surrounding theory. It must not duplicate or silently
relocate the existing proof.

## 2. Mathematical conventions to freeze before writing

The book uses right modules, inner products linear in the second variable and

```text
(tau_*, c_1)(m,n) = (m+n theta, n).
```

Before importing any formula, construct an explicit dictionary between the
source conventions and the book for:

- the relation between the generators `U,V`;
- the normalization of the derivations `delta_1,delta_2`;
- the Lie-algebra basis and its Euclidean metric;
- the sign and normalization of the curvature;
- the induced trace on module endomorphisms;
- the definition of the Yang--Mills functional;
- left versus right modules and the variable in which the inner product is
  linear;
- the gauge action on connections and curvature.

Every factor of `2 pi` in Chapter 72 must be recovered from this dictionary,
not adjusted by analogy.

Provisional notation in the book:

```text
A_theta^infinity                 smooth noncommutative torus
E or E_theta^{m,n}              right smooth projective module
End_A(E)                        smooth adjointable endomorphisms
G(E) = U(End_A(E))              gauge group
nabla_X                         compatible connection
F_nabla(X,Y)                    curvature
Tr_E                            induced trace
YM(nabla)                       Yang--Mills functional
```

The notation `Theta_nabla` used by Connes--Rieffel may appear in the source
dictionary, but the final choice must be uniform throughout Part IX.

## 3. Block A: classical Yang--Mills theory

### Chapter 83 -- From Classical Gauge Theory to Projective Modules

Purpose: give the minimum commutative background needed to make the
noncommutative construction intelligible.

Planned content:

- a concise recall of Hermitian connections, curvature and gauge covariance,
  with the general theory proved in Appendix B;
- the classical Yang--Mills functional on a compact oriented surface;
- Bianchi identity and the Euler--Lagrange equation;
- translation from sections of bundles to projective modules;
- a detailed commutative/noncommutative dictionary.

The chapter must remain mathematical and concise. It should not introduce
path integrals, particles, temperature or quantum fields.

### Chapter 84 -- The Connes--Rieffel Yang--Mills Functional

Status: completed and internally proved.

Planned content:

- the general C*-dynamical-system setting and its Lie algebra of derivations;
- compatible connections on smooth projective modules;
- curvature as
  `[nabla_X,nabla_Y]-nabla_[X,Y]`;
- the induced trace on endomorphisms;
- the Yang--Mills functional;
- the gauge action, curvature covariance and gauge invariance;
- the first variation and the noncommutative Yang--Mills equation.

The chapter ends by proving that the curvature energy of Chapter 72 is
exactly this functional in the book's normalization.  It also supplies the
Euler--Lagrange derivation that the primary source deliberately omits, with
the formal adjoint written explicitly for a possibly nonabelian Lie algebra.

### Chapter 85 -- Constant Curvature and the Topological Minimum

Status: completed and internally proved.

Planned content:

- recall, without duplicating, the theorem of Chapter 72;
- formulate the abstract trace constraint supplied by the Chern number;
- derive the energy--topology inequality;
- characterize equality by scalar constant curvature;
- compare with the commutative surface case;
- state precisely what Chapter 72 proves for `E_theta^{m,n}` and what the
  abstract argument adds.

The completed chapter strengthens the planned inequality to an exact
square-completion formula.  It also proves a weighted variance formula for
the topological defect of block-diagonal constant-curvature connections and
carefully avoids inferring nonminimality when attainment on the direct-sum
module has not separately been established.

### Chapter 86 -- The Metric on the Moduli Space of Minima

Status: completed and internally proved for the exact scope below.

Target known theorem: the Connes--Rieffel description of the gauge classes of
minimizing compatible connections, including

```text
M_min(E^{direct sum d}) ~= (T^2)^d / Sigma_d
```

in the applicable primitive building-block situation, followed by the exact
extension stated in the source.

Required proof components:

- normal form for compatible constant-curvature connections;
- residual gauge periods;
- direct-sum decomposition;
- the permutation action;
- topology on the quotient and proof that the parametrization is a
  homeomorphism.

Do not broaden the theorem from primitive modules to arbitrary modules until
the factorization and multiplicity hypotheses have been checked exactly.

The current chapter is **The Metric on the Moduli Space of Minima**.
It includes the free primitive block. Primitive extraction is proved on
the Hom module using its commuting covariant derivatives and a compact
resolvent, rather than importing a general CCR classification. It computes
the exact quotient metric on the symmetric product and the exact
Gromov--Hausdorff distance between the resulting scaled moduli spaces.
The fixed-class and local positive-dimension hypotheses remain explicit.

### Chapter 87 -- Critical Yang--Mills Connections

Status: completed and internally proved.

Purpose: describe the full classical critical landscape, not only its global
minimum.

Planned content, subject to complete verification against Rieffel's paper:

- the critical-point equation;
- invariant decompositions of the module;
- constant-curvature blocks;
- classification modulo gauge;
- critical values of the functional;
- relation with decompositions of the ordered K_0 class.

No classification statement may be imported before checking rational versus
irrational parameters, primitivity, multiplicity and smoothness hypotheses.

The completed chapter proves stable-rank-one cancellation in the AT model,
uses the finite-dimensional algebra of parallel endomorphisms to obtain
finite curvature spectrum, and derives the complete arithmetic classification and
local finiteness of critical values.  It then identifies every nonflat
critical stratum as a product of symmetric products.

### Chapter 88 -- Yang--Mills Theory and Morita Equivalence

Status: completed and internally proved.

Planned content:

- tensor-product connections on imprimitivity bimodules;
- curvature of the transported connection;
- scaling of dimension and trace;
- transformation of the Yang--Mills action;
- correspondence between critical and minimizing connections;
- effect on moduli spaces.

The mathematical Morita theorem is the content. T-duality may be mentioned
only as a short interpretive remark.

The completed chapter constructs the tensor and dual differential
connections, proves that their transports are inverse and gauge equivariant,
tracks the Morita-corresponding traces and the affine transformation of the
energy, and proves covariance of critical points and minima.  It then uses
an explicitly oriented Heisenberg equivalence to treat the free primitive
block, obtaining `Sym^d(T^2)` for every projective module and the product
formula for every critical stratum.

## 4. Block B: completed finite variational theory

89. **First-Order Control and Oscillating Curvature.** Explicit smooth
    skew-adjoint perturbations have convergent graph-norm balls but
    nonconvergent energy. The defect is gauge invariant.
90. **Gauge Fields on Finite Noncommutative Tori.** Exact rectangular
    coefficient algebras, matrix blocks, trace, partial-isometry links,
    gauge covariance, plaquette action and polar-chart potentials.
91. **Consistency of the Plaquette Curvature.** Weighted coefficient
    comparison, polar expansions with transverse difference bounds, and
    full smooth curvature/action consistency.
92. **Topological Charge and Exact Finite Minima.** Intrinsic charge
    congruence, exact scalar plaquette, exact minimum, coercive excess
    identity and all minimizing gauge classes, including repeated characters.
93. **Lower Semicontinuity of the Curvature Energy.** Strong
    L2 liminf without uniform operator or Sobolev bounds on the finite
    potentials; elementary Sobolev estimates for recovery and gauge.
94. **Recovery Sequences and Variational Convergence.** Recovery for H1
    potentials, H2 gauge, closed continuous gauge orbits, finite gauge lifts,
    the common first-countable quotient, and sequential Gamma convergence.
95. **Holonomy Stability with Fixed Multiplicity.** Internal matching
    proof, primitive correction, and spectral clustering/polar correction
    in dimension gd, with constants depending on fixed g but not on d.
96. **Stability and Convergence of Quasi-Minimizers.** Axial estimates,
    distributed gauge, uniform C E^(1/4) stability (C sqrt(E) if primitive),
    controlled smooth/finite change of frame, compactness of every
    quasi-minimizing sequence, and exact-minimum recovery of every smooth
    continuous minimum.

The original prospective second-order modular chapter is not claimed or
needed: the proof uses a specific plaquette action and potential topology,
not an unconstructed second-order propinquity.

### Extended block: Chapters 97--101

97. **Critical Links and a Uniform Comparison Inequality.** Exact critical
    recovery; sharpness of the primitive/nonprimitive stability exponents;
    one reference-energy comparison with a reference-independent radius.
98. **The Heat Equation and the Energy Domain.** Critical-L2 local
    construction; global temporal continuation; explicit linear curvature
    propagator; smooth graph density for every L2 potential with L2 curvature.
99. **Compactness on Arbitrary Energy Sublevels.** Matrix Nash inequality, spectral splitting,
    Palais--Smale compactness, and uniform weak H1 compactness on fixed
    energy sublevels, including nonprimitive classes.
100. **Variational Limits and Energy Sublevels.** Complete orbit space,
     Gamma convergence on the full distributional curvature domain, weak
     critical regularity, full-fiber compactness, and Gromov--Hausdorff
     convergence at regular energy thresholds.
101. **Convergence of Yang--Mills Flows.** Orbit semiflow for arbitrary L2
     data and convergence of both approximations, without bounded initial
     energies. The proof uses comparison and heat estimates independently
     of the arithmetic compactness argument.

### Scope of the completed statements

- Arithmetic compactness fixes irrational theta in (0,1), a positive
  integral class (m,nu), and periods pq,q^2. Multiplicity is fixed but
  primitivity is not required. Rational approximants need not be convergents;
  lem:YMArbitraryRationals proves the frame interface.
- The extended Gamma domain is all L2 potentials with distributional L2
  curvature. The complete orbit space uses H1 unitary gauges; between H1
  potentials the gauge equation upgrades them to H2.
- Every fixed energy sublevel is compact modulo gauge in strong L2, with
  representatives bounded and weakly compact in H1. Strong H1 compactness
  of every sublevel is false. Small first variation supplies the stronger
  conclusion, and quasi-minimizers converge strongly in H1 after gauge.
- Every smooth continuous minimum has exact finite minimum recovery.
  The primitive exponent 1/2 and the general exponent 1/4 are sharp in
  their stated scopes; this does not assert uniformity for growing classes.
- Sublevel Gromov--Hausdorff convergence requires a threshold above the
  limiting minimum and outside the limiting critical values.
- Flow convergence is uniform in orbit distance on finite time intervals.
  Energies converge in L1 down to zero and uniformly on compact positive
  intervals. Strong H1 potential and L2 curvature convergence are asserted
  away from zero, with the gauges specified in the theorem.
- Comparison and flow have a separate rectangular extension K=qM,L=qN,
  with both periods divergent and max(M/N,N/M)/q bounded. The proof of
  cor:YMRectangularLiminf handles a bounded, not necessarily vanishing,
  mesh constant by strong coefficient convergence. This extension must not
  be attributed to the arithmetic holonomy compactness proof.
- No long-time uniform estimate, growing-multiplicity bound or new
  second-order propinquity is claimed.

## 5. Source map

Primary mathematical sources for Block A:

- M. F. Atiyah and R. Bott, *The Yang--Mills Equations over Riemann
  Surfaces*, for the commutative surface picture and moduli-space context;
- A. Connes and M. A. Rieffel, *Yang--Mills for Non-Commutative Two-Tori*,
  for the functional, minima, gauge theory and moduli spaces;
- M. A. Rieffel, *Critical Points of Yang--Mills for Noncommutative
  Two-Tori*, for the classification of critical connections;
- the original Morita-equivalence sources already used in Part II, together
  with the precise transport results in Connes--Rieffel.

Sources for Block B (background constructions, with the proofs used here internal):

- J. Ambjorn, Y. M. Makeenko, J. Nishimura and R. J. Szabo, *Finite N Matrix
  Models of Noncommutative Gauge Theory*;
- G. Landi, F. Lizzi and R. J. Szabo, *From Large N Matrices to the
  Noncommutative Torus*;
- D. Bigatti, *Gauge Theory on the Fuzzy Torus*;
- Griguolo--Seminara, *Classical Solutions of the TEK Model and Noncommutative
  Instantons in Two Dimensions*, Sections 4--5, for the finite minimum/moduli
  background;
- Glebsky, *Almost commuting matrices with respect to normalized Hilbert--Schmidt
  norm*, for spectral grouping/polar correction as a methodological antecedent.

The varying-phase fixed-multiplicity lemma is proved directly, not attributed
to Glebsky. No worldwide novelty claim is attached to these theorems.

Review articles may guide terminology but do not replace the original source
for a theorem.

## 6. Proof and literature protocol

For every known theorem:

1. record the exact source locator;
2. translate every convention explicitly;
3. give the proof in the book or cite a result already proved there;
4. perform a separate hostile check of signs, module handedness, trace
   scaling and nonprimitive cases.

For every candidate new theorem:

1. write an autonomous statement with all hypotheses;
2. prove it outside the book first;
3. test low-dimensional, commutative, rational and high-frequency cases;
4. verify every intertwiner on generators, inner products and connections;
5. search the literature under equivalent formulations;
6. insert it only after the proof and novelty status have been separated.

The existence of a continuum limit in the physics literature does not by
itself prove modular, second-order or Gamma convergence in the sense required
here.

## 7. Source packet

The source packet for this part consists of readable copies of:

1. Atiyah--Bott on Yang--Mills over Riemann surfaces;
2. Connes--Rieffel on Yang--Mills for noncommutative two-tori;
3. Rieffel on critical points;
4. at least one authoritative mathematical introduction to classical gauge
   theory fixing the bundle notation;
5. the finite-matrix papers selected for Chapter 90.

Missing PDFs should be requested or downloaded into `Biblio/` before their
results are used.

## 8. Completion and review criterion

The main text contains the proofs used by the extended statements; a citation
alone is not a substitute. Research notes remain proposals until compared
with the actual definitions, connection conventions and frame transport.
The rewrite expands the arbitrary-rational interface, anisotropic liminf,
linear heat propagation, temporal gauge regularity, second-difference
commutators and fixed-sublevel compactness. Compilation and PDF inspection
check the document, not mathematical validity. The proof ledger records the
mathematical checks and limitations separately.

The general theory is source-based. The finite quantitative, variational and
dynamic extensions are proved in the book's model; no worldwide novelty claim
is made without a separate literature investigation. Relevant comparison
sources include Nest--Svegstrup for moduli topology, Applebaum for stochastic
parallel transport of minimizing connections, and Song--Wang for classical
surface flow. None supplies the deterministic noncommutative L2 theorem as
an external black box.
