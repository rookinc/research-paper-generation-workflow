# Overflow Branch Re-Triage Pattern

Date: 2026-05-17
Status: method pattern note
Context: AI-assisted research paper development

## Summary

The overflow branch re-triage pattern describes what happens when a valuable generalized insight appears while developing a narrower paper.

The insight is too important to lose, but it does not belong in the active manuscript. Instead of forcing it into the paper, the operator creates a branch, stub, note, or project directory to preserve it.

This protects the active paper from scope creep while also preserving the future idea.

However, the overflow branch must later be re-triaged. A future-bin paper is not automatically the next paper.

## Pattern

The pattern is:

    active paper creates overflow insight
    overflow insight is captured in a stub
    active paper returns to cleaner scope
    overflow stub is later revisited
    stub is reclassified as direct continuation, companion branch, methods note, appendix seed, or icebox item

## Current example

While working on Paper 06, the project discovered a generalized version of the sonoluminescence boundary-flux action.

The generalized structure was:

    boundary -> deformation -> transition -> release -> signal -> validation

This structure was valuable, but it did not belong inside Paper 06.

Paper 06 needed to remain focused on sonoluminescence as boundary flux. Expanding it into Flettner rotors, black-hole ringdown, quantum gravity, and a generalized modal ladder would have weakened the manuscript.

So the generalized insight was captured in a future branch:

    07-boundary-flux-modal-lens

That branch preserved the insight and allowed Paper 06 to return to a clearer scope.

## Re-triage moment

Upon returning to the branch, the operator saw that the modal-lens project still had value but was not the desired direct continuation of Paper 06.

The branch was therefore reclassified.

Old ambiguous state:

    06-sonoluminescence
    07-boundary-flux-modal-lens

New clarified state:

    06-sonoluminescence
    07-modal/
        07-boundary-flux-modal-lens
    07-sono

Meaning:

    07-modal holds the generalized modal-theory overflow branch.

    07-sono is reserved for the direct sonoluminescence continuation.

This preserves both paths without confusing them.

## Method principle

Overflow capture protects the current paper from scope creep.

Re-triage protects the paper series from false sequence.

Both are necessary.

The capture step says:

    Do not lose the insight.

The re-triage step says:

    Do not mistake the captured insight for the next paper.

## Why this matters

AI-assisted work can generate useful generalizations quickly. These generalizations can be exciting and may feel like the next natural move.

But a generalized insight may belong to a companion theory branch rather than the immediate paper sequence.

If not separated, the project risks:

    scope creep
    premature generalization
    confused numbering
    unclear manuscript identity
    loss of the original continuation path

If separated too aggressively, the project risks:

    losing valuable insight
    burying a future paper
    failing to extract the broader structure discovered by the active paper

The overflow branch pattern balances these risks.

## Workflow rule

When an insight is valuable but out of scope, create an overflow branch.

When returning to an overflow branch, ask:

    Is this still the next paper?
    Is it a companion paper?
    Is it a methods note?
    Is it an appendix seed?
    Is it an icebox item?
    Does the numbered series need a different continuation?

Do not assume the original branch name still reflects its role.

## Directory-level expression

In the current project, the re-triage was expressed structurally:

    mv 07-boundary-flux-modal-lens/ 07-modal/07-boundary-flux-modal-lens

Then a new direct continuation directory was opened:

    07-sono

This made the distinction visible in the file tree.

## Relationship to three-forward/two-back

The overflow branch re-triage pattern is related to the three-forward/two-back pattern.

Three-forward/two-back governs short-cycle chat and artifact development:

    forecast
    execute one step
    re-ground

Overflow re-triage governs longer-cycle paper-series development:

    capture future insight
    return to active scope
    later reclassify the captured branch

Both patterns are ratchets. Both preserve forward motion while preventing drift.

## Working definition

The overflow branch re-triage pattern is a research-development workflow in which out-of-scope but valuable insights are captured in a future branch during active manuscript work, allowing the active paper to remain scoped. Later, the branch is revisited and reclassified according to its actual role in the project rather than its original excitement or provisional numbering.

