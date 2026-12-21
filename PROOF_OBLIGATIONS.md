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
