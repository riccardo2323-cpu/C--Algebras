# Part IX plan: Curvature, Yang--Mills Theory, and Finite Approximation

Status: Chapters 83--88 and the introduction to Part IX are written.  The
classical Block A is complete; Block B remains an architectural plan, not a
certification of the proposed new theorems.

The general geometric prerequisites have been separated into Appendix B,
**Differential-Geometric Background**.  That appendix is entirely classical
and contains the proofs of the bundle-theoretic identities used in Part IX.
Chapter 83 retains the Yang--Mills argument, the Serre--Swan bridge and the
normalization dictionary, so it can be read continuously without repeated
cross-references.

Last updated: 22 December 2026.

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

### Chapter 86 -- The Moduli Space of Minimizers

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

The completed theorem concerns
`(E_theta^{m_0,n_0})^{direct sum d}` for a primitive nonfree pair.  It proves
the smooth finite-multiplicity CCR normal form instead of citing the general
Stone--von Neumann integration step, computes the residual periods from the
endomorphism Fourier derivations, and constructs magnetic holonomies whose
joint spectrum proves the symmetric-product parametrization is a
homeomorphism.  The extension to arbitrary projective modules is deferred
until tensor-product connections and their gauge equivariance have been
proved in Chapter 88.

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
uses compact resolvent and an explicit ladder argument to obtain finite
curvature spectrum, and derives the complete arithmetic classification and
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

## 4. Block B: finite Yang--Mills theory and convergence

### Chapter 89 -- First-Order Convergence Does Not Control Curvature

Target theorem: construct smooth Hermitian connections whose zero-order
potentials tend to zero in the topology detected by the first-order modular
geometry while their derivatives, curvatures or Yang--Mills energies fail to
converge as expected.

The proof must specify:

- a fixed module and reference connection;
- explicit skew-adjoint perturbation potentials;
- the exact convergence of the associated graph norms or modular data;
- the exact curvature formula;
- the nonconvergence or energy defect;
- why gauge equivalence does not remove the example.

This obstruction motivates second-order control; it is not the final result
of the part.

### Chapter 90 -- Gauge Fields on Finite Noncommutative Tori

Planned content:

- covariant shift or link variables;
- finite gauge transformations;
- parallel transport along lattice paths;
- plaquette holonomy;
- a correctly normalized finite curvature;
- finite Yang--Mills action and its gauge invariance;
- canonical finite configurations associated with the corrected modules of
  Chapters 80--81.

An ordinary commutator of the finite twisted differences must not be called
curvature without proving module-linearity and covariance. The link-variable
and plaquette construction is the default until a better intrinsic formula
has been verified.

### Chapter 91 -- Consistency of Finite Curvature

First research gate. Prove, in increasing generality, the appropriate form of

```text
h_q^(-2) (P_q - 1) -> F_12.
```

Required stages:

1. canonical constant-curvature connections;
2. fixed Fourier windows;
3. smooth potentials with a uniform second-order bound.

The continuum and finite gauge actions must intertwine under the actual maps
of Chapters 80--81. Agreement of traces or K-theory classes is not enough.

### Chapter 92 -- Second-Order Modular Control

Candidate framework:

- a second-order D-norm or equivalent curvature-controlled structure;
- compactness of its unit ball;
- compatibility with module actions and inner products;
- stability under gauge transformations;
- tunnels or bridges that retain both first- and second-order information;
- comparison with the first-order convergence of Part VIII.

No new propinquity is to be advertised before its coincidence and quotient
properties have been proved or precisely sourced.

### Chapter 93 -- Lower Semicontinuity of Yang--Mills Energy

Target statement:

```text
YM(nabla) <= liminf_q YM_q(nabla_q)
```

under a completely stated second-order convergence and uniform energy bound.
The configuration spaces, gauge representatives and trace normalizations must
all be part of the theorem.

### Chapter 94 -- Recovery Sequences

Target statement: for every connection in the declared regularity class,
construct finite connections satisfying

```text
nabla_q -> nabla,
limsup_q YM_q(nabla_q) <= YM(nabla).
```

The construction must preserve Hermitian compatibility and the relevant
topological class.

### Chapter 95 -- Gamma Convergence and Convergence of Minimizers

This chapter is conditional on Chapters 91--94. If all gates close, combine
the liminf inequality and recovery sequences to prove Gamma convergence and
then prove convergence of minimum energies and compactness, modulo gauge, of
minimizers.

If any gate remains open, Chapter 95 is not written as a theorem chapter. The
part ends at the strongest proved result and states the remaining obstruction
explicitly.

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

Sources to inspect for Block B:

- J. Ambjorn, Y. M. Makeenko, J. Nishimura and R. J. Szabo, *Finite N Matrix
  Models of Noncommutative Gauge Theory*;
- G. Landi, F. Lizzi and R. J. Szabo, *From Large N Matrices to the
  Noncommutative Torus*;
- D. Bigatti, *Gauge Theory on the Fuzzy Torus*;
- rigorous lattice-gauge and variational sources to be identified before any
  Gamma-convergence theorem is stated.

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

## 7. Immediate source packet

Before drafting Chapter 83, verify that `Biblio/` contains readable copies of:

1. Atiyah--Bott on Yang--Mills over Riemann surfaces;
2. Connes--Rieffel on Yang--Mills for noncommutative two-tori;
3. Rieffel on critical points;
4. at least one authoritative mathematical introduction to classical gauge
   theory fixing the bundle notation;
5. the finite-matrix papers selected for Chapter 90.

Missing PDFs should be requested or downloaded into `Biblio/` before their
results are used.

## 8. Completion criterion

Block A is complete only when the classical theory through Morita covariance
is self-contained relative to the book's declared prerequisites.

Block B is complete at the strongest level actually proved. Gamma convergence
is the preferred destination, not a promised conclusion. The final
introduction and title of Part IX should be revised after the finite research
gates are resolved so that the part advertises exactly what it proves.
