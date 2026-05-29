# 0009 - Paper 06 hostile-review hardening checkpoint

Date: 2026-05-16
Project source: thalean-graph-theory/06-sonoluminescence
Related methods project: 01-research-paper-generation-workflow
Status: checkpoint note

## Session summary

Paper 06, "Single-Bubble Sonoluminescence as Boundary-Flux Closure: An Invariant-Led Literature Synthesis," was taken through a hostile-referee hardening pass.

The starting manuscript was already coherent as a preprint. The hostile pass identified the main vulnerability as not overclaiming the physics, but under-demonstrating novelty and audit visibility. The repair pass therefore focused on making the contribution harder to dismiss as merely renaming known SBSL constraints.

## Main hostile-review risks addressed

1. Boundary-flux closure could be interpreted as a new name for known constraints.
2. The evidence ledger was described but not sufficiently visible in the manuscript body.
3. The emission-admissibility score could look arbitrary or overclaimed.
4. The word "flux" could be read as implying an undeclared conserved scalar.
5. The source ledger could be mistaken for an exhaustive review.
6. The prediction section needed clearer operational connection to future classifiers.

## Manuscript repairs applied

The introduction now explicitly states the novelty boundary:

The paper is not claiming to discover that SBSL depends on stability windows, gas composition, shape stability, thermodynamic closure, or timing. The contribution is the construction of an explicit invariant-led evidence ledger and its use in comparing boundary-gated closure against scalar-collapse null models.

Section 4 now includes a visible audit table for the seven constraint families:

- recurrence and timing
- admissibility windows
- boundary survival and shape stability
- material readiness
- spectrum and mechanism boundary
- thermodynamic and model-closure cautions
- observation boundary

Section 5 now defines "flux" in the broad transport sense: energy, momentum, heat, and mass transfer across or through the moving gas-liquid interface. It does not introduce a single conserved scalar flux unless a specific model later defines one.

Section 5 also now includes a null-model table showing what scalar or single-family models capture and what they fail to close.

Section 7 now hardens the emission-admissibility score. The product form A_emit = C G is presented as a transparent audit metric, not a microscopic emission law, not a fitted law, and not a unique mathematical form.

Section 7 also adds a future quantitative implementation: compare classifiers trained on scalar collapse proxies alone against classifiers trained on collapse proxies plus gate-integrity variables.

Section 8 now explicitly states that the evidence ledger is a curated source spine, not an exhaustive review of the full SBSL literature.

## Validation and compile status

The evidence ledger validation passed:

- 8 registered sources
- 44 extracted claims
- 20 extracted measurements
- 7 timing claims
- 18 extracted equations
- 27 invariants
- 93 model-invariant score rows
- no errors
- no warnings

The Overleaf zip was rebuilt successfully.

The manuscript was recompiled on Overleaf.

A table-float issue was found: the null-model table initially floated into Section 6. This was fixed by adding the placeins package and a FloatBarrier before Section 5.6 Scope.

The final reviewed compile had the null-model table inside Section 5, before Scope. Layout was accepted as clean enough for the checkpoint.

## Git state

Final commit:

    5c3e09b Harden boundary-flux manuscript for hostile review

Final repository state:

    working tree clean
    branch up to date with origin/main

The GitHub remote was updated successfully after fetching and pulling/rebasing remote changes.

## Methodological lesson

The useful hostile-review sequence was:

1. Let the manuscript become coherent before attacking it.
2. Ask what a skeptical expert would reject.
3. Convert objections into visible audit structure.
4. Patch only the points that reduce reviewer ambiguity.
5. Recompile and inspect layout, not just text.
6. Commit only after the PDF reflects the intended structure.
7. Stop once the manuscript reaches a stable review-hardened checkpoint.

## Current status

Paper 06 is now in a review-hardened preprint state.

Recommended next move is not immediate editing. Let the manuscript cool. The next pass should be a separate hostile-referee read, focused on objections rather than line edits.

Short form:

    cooling phase now
    forge later
