# Instructions for Codex and other agents

This repository contains Riccardo Moz's long-form mathematics book on
operator algebras, the noncommutative torus, continued fractions, symbolic
dynamics, and finite-dimensional approximation.

Before doing any work in this repository:

1. Read this file completely.
2. Read `BOOK_CONTEXT.md` completely.
3. Read `OPEN_TASKS.md` completely.
4. Read `MATHEMATICAL_CONVENTIONS.md` and `PROOF_OBLIGATIONS.md` completely.
5. Before working on Part IX, read its current scope in `OPEN_TASKS.md`
   and `PROOF_OBLIGATIONS.md`; the former research-plan files were removed
   by the author and remain available in Git history.
6. Inspect the current version of `C_-algebras.tex`; the source file is the
   authority whenever an older chat summary disagrees with it.

## Files and repository

- Main source: `C_-algebras.tex`.
- Current compiled book: `C_-algebras.pdf`.
- Local source library: `Biblio/`.
- GitHub repository: `https://github.com/riccardo2323-cpu/C--Algebras`.
- The repository is private.
- GitHub Actions compiles the book with `.github/workflows/build-latex.yml`.
- `.devcontainer/devcontainer.json` provides a browser-based LaTeX
  environment in GitHub Codespaces.

Only the main source, the current PDF, `Biblio/`, and project configuration
belong in Git. LaTeX auxiliary files, audit screenshots, intermediate PDFs,
and timestamped backups must remain untracked.

## Authority and scope

- A request to check, explain, review, or report does not authorize edits.
- A request to fix, add, or build does authorize the corresponding scoped
  edits and verification.
- Never silently rewrite unrelated sections.
- Preserve the user's changes and all commented roadmaps unless the user
  explicitly asks to remove them.
- Do not create timestamped source backups: Git is the version-history and
  recovery mechanism for the project.
- Use `apply_patch` for textual edits.

## Mathematical standard

- The book must never contain subsections or subsubsections. Use parts,
  chapters, sections and mathematical environments; do not introduce
  `\subsection` or `\subsubsection`, including starred variants.
- When following Putnam's notes, check substantive claims against an
  independent authoritative source as well. Retain Putnam's attribution
  and distinguish source errors from transcription errors.

- Treat the book as a serious mathematical monograph, not lecture-note
  shorthand.
- Check definitions, hypotheses, statements, proofs, notation, cross
  references, and dependence on earlier results.
- Give complete proofs when the user asks for a theorem to be included.
- Do not invent missing lemmas or attribute a result without checking it.
- If a source is ambiguous or appears wrong, verify it against the original
  source and, when appropriate, another authoritative source before changing
  the book.
- Prefer original papers and authoritative monographs. Local PDFs in
  `Biblio/` should be inspected before relying on recollection.
- Cite substantive borrowed results and constructions. Pure notation fixes,
  typographical corrections, and routine transcription repairs do not need a
  bibliography citation.
- If the text deliberately corrects a mathematical error in a source, say so
  precisely and cite the source. Do not accuse a source of error casually.
- Paraphrase sources except for short quotations; do not reproduce large
  copyrighted passages verbatim.

## Mandatory mathematical audit protocol

The book is written by Codex.  The user must never be treated as the final
mathematical checker.  Before inserting or certifying a theorem, Codex must
perform both a constructive proof pass and a separate hostile falsification
pass.

- Treat every proposed identification of representations, modules, lattices,
  coefficient algebras, connections, or finite models as false until an
  explicit intertwining map has been written down and checked on every
  generator.
- Matching parameters, dimensions, traces, covolumes, commutation phases, or
  K-theory classes are necessary invariants, never sufficient evidence of an
  identification.
- An identification involving metric or differential data must also verify
  the inner product and every connection or derivation:
  `J R_U J^{-1}`, `J R_V J^{-1}`, `J nabla_1 J^{-1}`, and
  `J nabla_2 J^{-1}` must all be computed explicitly.
- A passage to an opposite algebra must state the generator map and its effect
  on derivation indices.  Never suppress an opposite algebra before this is
  done.
- Words such as "the same", "identifies", "unchanged", "equivalently",
  "applies verbatim", and "up to convention" require the corresponding
  formulas in the proof.  If the formulas are absent, record a proof
  obligation instead of making the claim.
- For every frame or sampling assertion, verify the actual orbit of the
  windows, not only the lattice covolume.  Attempt a compact-support test and
  a low-dimensional or finite-group test whenever applicable.
- For every theorem, list its exact hypotheses and dependencies, check signs,
  primitivity, torsion, left/right conventions, and the variable in which the
  inner product is linear.
- Do not write a later chapter on top of an open interface lemma.  A dependency
  may be used only when it is marked `PROVED` or `SOURCE VERIFIED` in
  `PROOF_OBLIGATIONS.md`.
- After writing a proof, reread it from a falsification perspective: search
  for a counterexample, test boundary and nonprimitive cases, and recompute
  all generator formulas without relying on the prose of the first pass.
- Compilation verifies typography, not mathematics.  Never use successful
  compilation as evidence that a proof is correct.

## Writing style

- The book is written in English.
- Match the existing formal, compact mathematical prose.
- Lead from definitions to lemmas, propositions, and theorems in a coherent
  order; do not leave a collection of disconnected observations.
- Use the established theorem environments and numbering.
- Avoid unnecessary headings, parenthetical clutter, and excessive physical
  motivation. Riccardo prefers mathematics over physics.
- Preserve deliberate concise notation. In particular, expressions such as
  denominators `2\epsilon` do not need additional parentheses.

## Established notation

- Crossed products are always written with the algebra first and the group
  second: `A\rtimes_\alpha G`.
- The noncommutative torus is the universal algebra generated by unitaries
  `U,V` satisfying
  `VU=e^{2\pi i\theta}UV`.
- Its crossed-product realization is
  `A_\theta\cong C(S^1)\rtimes_{\alpha_\theta}\mathbb Z`.
- Use `\widetilde A` for unitization. Do not use `A^+` for unitization,
  because superscript `+` is used for positive cones.
- Use `CA` and `SA` for the cone and suspension; never `C_A` or `S_A`.
- The book deliberately uses `C_C` for compactly supported continuous
  functions. Do not change it to `C_c` without explicit permission.
- Use `M_n(\mathbb C)` when the scalar field should be visible; omit it only
  when the surrounding convention makes the meaning unambiguous.
- For continued fractions in Part III, normally
  `\theta=[0;a_1,a_2,\ldots]\in(0,1)\setminus\mathbb Q`, with convergents
  `p_n/q_n`.
- The positive approximation errors are
  `\delta_n=(-1)^n(q_n\theta-p_n)>0`.
- The Effros--Shen algebra is denoted `\mathcal E_\theta`, not `A_\theta`.

## Verification after edits

For every meaningful source change:

1. Compile `C_-algebras.tex` with `pdflatex` or `latexmk` for enough passes to
   stabilize references and the table of contents.
2. Search the final log for errors, undefined references or citations,
   `Overfull`, and new `Underfull` warnings.
3. Render and visually inspect every changed PDF page when layout can matter.
4. Report exact source lines after the final edit, not stale line numbers from
   an earlier version.
5. Do not claim success merely because LaTeX returned exit code zero.

The currently accepted compilation state has no errors, undefined references
or citations, `Overfull` boxes, or `Underfull` boxes.

## Git workflow

- Keep changes small and inspect `git diff` before committing.
- Never commit credentials, ChatGPT authentication data, GitHub tokens, or
  local machine configuration.
- Do not force-push or rewrite published history.
- When the user asks for changes to be available on other computers, commit
  and push only after compilation and verification succeed.

