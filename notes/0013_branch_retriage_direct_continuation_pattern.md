# Branch Re-Triage and Direct-Continuation Initialization Pattern

Date: 2026-05-17
Status: method pattern note
Context: AI-assisted research paper development

## Summary

This note documents a workflow pattern that appeared after revisiting a future-bin paper branch.

A generalized overflow branch had been created during work on Paper 06. That branch preserved valuable ideas, but later review showed that it was not the desired direct continuation of Paper 06.

The solution was not to delete the branch. The solution was to re-triage it, move it into a companion branch area, and initialize a new direct-continuation project with a cleaner name and purpose.

## Pattern

The pattern is:

    create overflow branch during active paper
    finish or stabilize active paper
    return to overflow branch later
    realize overflow branch is valuable but not sequential
    move overflow branch into companion category
    initialize a new direct-continuation project
    import the prior paper's evidence snapshot
    create validation scripts
    create manuscript stubs only after artifacts pass

## Current example

During Paper 06, a generalized boundary-flux modal lens emerged.

It was captured as:

    07-boundary-flux-modal-lens

Later, this was reclassified as a generalized modal-theory branch rather than the direct continuation of Paper 06.

It was moved to:

    thalean-graph-theory/07-modal/07-boundary-flux-modal-lens

A new direct-continuation project was initialized as:

    thalean-graph-theory/07-sonoluminescence-regime-tests

## Resulting series map

The corrected stack became:

    06-sonoluminescence
        boundary-flux model and evidence ledger

    07-sonoluminescence-regime-tests
        regime tests and falsification matrix

    08 candidate
        mechanism audition against the Paper 07 regime matrix

    07-modal/07-boundary-flux-modal-lens
        generalized modal-theory overflow branch

## Why this matters

Paper numbering can become misleading when future-bin branches are created quickly.

A branch name may preserve the excitement of discovery, but not the actual sequence of the research program.

Re-triage prevents two failures:

    losing valuable generalized insight
    mistaking generalized insight for the next sequential paper

## Direct-continuation initialization

The new direct-continuation project was initialized with:

    README.md
    notes/0001_project_start.md
    artifacts/csv/regime_case_table.csv
    artifacts/csv/prediction_ledger.csv
    artifacts/csv/falsification_checklist.csv
    src/check_all.py

Then it imported a checked Paper 06 evidence snapshot:

    invariant_table.csv
    model_invariant_score_table.csv
    boundary_flux_regime_cases.csv
    boundary_flux_regime_case_results.csv
    emission_admissibility_by_regime_summary.csv
    validation_report.json

A manifest was created:

    artifacts/csv/paper06_import_manifest.csv

A checker was added:

    src/check_paper06_import.py

Then a derived Paper 07 test artifact was created:

    artifacts/csv/regime_test_matrix.csv

A checker was added:

    src/check_regime_test_matrix.py

Finally, the manuscript scaffold was initialized only after validation passed:

    paper/main.tex
    paper/sections/*.tex

## Method principle

A continuation paper should inherit evidence, not vibes.

The direct-continuation project should be able to say:

    This framework is derived from a checked snapshot of the prior paper's evidence ledger.

Only after that should manuscript prose begin.

## Failure modes

1. Treating the overflow branch as the next paper merely because it was named next.

2. Deleting or burying the overflow branch because it is not the next paper.

3. Starting the continuation paper from prose instead of imported evidence artifacts.

4. Failing to document the corrected series map.

5. Allowing the continuation paper to absorb the generalized theory branch and lose its specific test target.

## Working definition

Branch re-triage and direct-continuation initialization is a research workflow in which a previously captured overflow branch is reclassified according to its actual role, while a new continuation project is initialized from the prior paper's checked evidence artifacts. The method preserves insight, restores sequence, and grounds the next paper before drafting prose.

