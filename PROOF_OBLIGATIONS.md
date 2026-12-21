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
