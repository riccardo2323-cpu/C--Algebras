# Mathematical conventions and interface ledger

This file is a mandatory source of truth for concrete realizations used in
the book.  It records operator formulas, not merely abstract isomorphism
classes.  Update it whenever a new realization or convention is introduced.

## Interval notation

Use round parentheses for open endpoints: `(a,b)`, `[a,b)`, `(a,b]`.
Closed intervals remain `[a,b]`; infinite endpoints are always open.
Do not use the alternative notation `]a,b[`, `[a,b[` or `]a,b]`.
This applies throughout the book and its appendices. Brackets used for
commutators, equivalence classes and continued fractions are unaffected.

## Unitization and basic terminology

The external unitization is ordered as `C direct-sum A`: write `(lambda,a)`,
with scalar coordinate first. The canonical maps are `a -> (0,a)` and
`lambda -> (lambda,0)`. Preserve this order in examples and identifications.
Use the upright subscript `\mathrm{sa}` for self-adjoint parts, and the
spellings `nonzero` and `non-degenerate` in the mathematical prose.

## Noncommutative torus

The abstract generators satisfy

```text
VU = exp(2 pi i theta) UV.
```

Translation and modulation on `L^2(R)` are

```text
(T_x f)(t) = f(t-x),
(M_w f)(t) = exp(2 pi i w t) f(t),
pi(x,w) = M_w T_x.
```

Coordinates in a time-frequency lattice are always ordered as
`(translation, modulation)`.

## Part VIII: two distinct real-line realizations

### Standard basic right module, Chapter 71

For `E_theta^{0,1}`:

```text
R_U = M_1,
R_V = T_theta.
```

The scalar Gabor orbit attached to a module frame is therefore

```text
{ M_k T_{l theta} g_i : k,l in Z },
```

with lattice `theta Z x Z`.

The canonical connection is

```text
nabla_1 = (1/(2 pi)) d/dx,
nabla_2 = (i/theta) x.
```

### Sampling realization, Chapters 76--80

The sampling chapters currently use

```text
U_s = T_1,
V_s = M_theta,
```

and the Gabor lattice `Z x theta Z`.  This is not the preceding orbit with
the same windows.

The unitary dilation

```text
(D_theta f)(x) = sqrt(theta) f(theta x)
```

satisfies

```text
D_theta T_{theta l} D_theta^{-1} = T_l,
D_theta M_k D_theta^{-1} = M_{theta k}.
```

Thus windows must be transported as `g_i -> D_theta g_i`.  The connection
is transported to

```text
D_theta nabla_1 D_theta^{-1} = (1/(2 pi theta)) d/dx,
D_theta nabla_2 D_theta^{-1} = i x.
```

The passage to the opposite coefficient algebra also swaps the roles of the
translation and modulation generators.  Its precise generator and derivation
map must be fixed before Chapters 76--80 can be certified.

## Prohibited shortcut

Equal covolume of `theta Z x Z` and `Z x theta Z` does not permit the same
windows to be used.  A compactly supported Parseval window for the first
lattice can fail even to be complete for the second.

## Part IX: Yang--Mills conventions

For smooth projective right modules, inner products remain linear in the
second variable.  The gauge group is the unitary group of the smooth
endomorphism algebra and acts by

```text
nabla^u_X = u^* nabla_X u,
F_{nabla^u}(X,Y) = u^* F_nabla(X,Y) u.
```

For an orthonormal Lie-algebra basis, the Yang--Mills functional is

```text
YM(nabla) = sum_{i<j} Tr_E(F_ij^* F_ij).
```

On the noncommutative two-torus,

```text
F_12 = [nabla_1,nabla_2],
YM(nabla) = -Tr_E(F_12^2).
```

Connes--Rieffel write the curvature as `Theta_nabla` and parametrize the same
gauge orbits by `u nabla u^*`; translation from the source therefore replaces
their gauge parameter by `u^*`, but does not change the curvature sign or the
normalization of the functional.

In the two-dimensional abelian calculus, use

```text
r_tau(E) = Tr_E(I_E),
c_tau(E) = -2 pi i Tr_E(F_12),
lambda_tau(E) = c_tau(E)/(2 pi r_tau(E)).
```

For `A_theta^infinity`, this charge is the first Chern number fixed in
Chapter 41.  A scalar constant-curvature connection therefore has
`F_12 = i lambda_tau(E) I_E`.  Do not conclude that a connection with a
positive defect above the universal lower bound is nonminimizing unless
attainment of that bound on the same module has been proved separately.

For Chapter 86, if `(m_0,n_0)` is primitive and nonfree and
`r_0=m_0+n_0 theta>0`, the diagonal constant-curvature parameters have the
residual gauge periods

```text
(s_1,s_2) ~ (s_1+a/r_0, s_2+b/r_0),  a,b in Z.
```

Thus the parameter torus is `(R/(r_0^{-1} Z))^2`, canonically homeomorphic
to `T^2`.  For a `d`-fold direct sum, simultaneous permutation of the `d`
parameter pairs gives `Sym^d(T^2)`.  Do not replace an arbitrary module with
this direct sum from K0 equality alone.

For Chapter 87, an arithmetic partition of `(m,n)` is recorded as distinct
primitive positive pairs `(m_k,n_k)` with multiplicities `d_k`; equal slopes
are combined.  Its critical value is

```text
(1/(4 pi^2)) sum_k d_k n_k^2/(m_k+n_k theta).
```

For Chapter 88, a differential imprimitivity bimodule `Omega` is oriented as
a `B`--`A` bimodule, and the transport of a right `B`-module is

```text
T_Omega(F) = F tensor_B Omega,
nabla^T = nabla^F tensor 1 + 1 tensor nabla^Omega.
```

Never reverse this orientation silently.  The Morita-corresponding traces
give equality of endomorphism traces; normalized canonical traces may differ
by one explicitly declared positive scalar.

## Part IX finite variational model

K_j=p_j q_j, L_j=q_j^2, h_1=2pi/K_j, h_2=2pi/L_j.
B_j has VU=exp(2pi i p_j/q_j)UV and periods K_j,L_j.
The frame projection is e_j, the continuous projection Pi, and
R_j=mq_j+nu p_j, r_j=R_j/q_j. The corner trace is
(1/(p_j q_j^2)) sum Tr_(R_j); tr_(R_j) means normalized matrix trace.
Coefficient convergence uses centered ordered Fourier arrays.

The admissible link u_i has u_i* u_i=alpha_i(e_j), u_i u_i*=e_j.
The physical plaquette is u_1 alpha_1(u_2) alpha_2(u_1*) u_2*.
The action is tau(|plaquette-e_j|^2)/(h_1 h_2)^2, with no subtraction
of the topological minimum in its definition. E_j denotes its excess.

The book gauge is u_i^v=v* u_i alpha_i(v). Explicit lattice calculations
use its inverse parametrization v u_i alpha_i(v*), stated in the text.
Polar-chart potentials are A_i=(g_i-e_j)/h_i for u_i=g_i w_i.
The chart preserves rescaled link L2 distances exactly.

For a smooth rectangular partial isometry V from P to Pi, connection
potentials transform to V a_i V*+V delta_i(V*) Pi, not just V a_i V*.
Finite transport is u_i -> v_j u_i alpha_i(v_j*), with both supports exact.
The frame construction uses only finite-subgroup equivariance of rho_j.

Chapter 94 first proves Gamma convergence for H1 potentials with relative
L2 topology and H2 corner-unitary gauges. Chapters 98 and 100 extend recovery
to all L2 potentials with distributional L2 curvature. The complete orbit
space X_t uses G_t^1: unitaries in the tracial von Neumann corner with first
derivatives in L2. Between H1 representatives the intertwining equation
bootstraps these gauges to H2; the two quotient distances agree.

Weak H1 compactness on a fixed energy sublevel must not be called strong H1
compactness. Strong convergence requires the additional energy/stationarity
hypotheses stated in the comparison and Palais--Smale results.

The arithmetic compactness theorem fixes an irrational theta in (0,1), a
positive integral class (m,nu), and periods pq,q^2. The comparison and flow
proofs have a separate rectangular extension K=qM,L=qN with periods tending
to infinity and max(M/N,N/M)/q bounded. Do not silently transfer the
holonomy compactness theorem to those more general meshes.

The rational parameters in Part IX need not be continued-fraction
convergents: lem:YMArbitraryRationals supplies the precise Part VIII
projection interface. Scalar phases, gauges and connection corrections
remain in the book's fixed ordered-generator convention.
