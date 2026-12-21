# Mathematical conventions and interface ledger

This file is a mandatory source of truth for concrete realizations used in
the book.  It records operator formulas, not merely abstract isomorphism
classes.  Update it whenever a new realization or convention is introduced.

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
