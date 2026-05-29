# Research paper generation workflow

This project records the workflow used to generate, review, package, and refine research paper projects.

It is not the canonical source for any final manuscript unless explicitly stated in a project note. Live manuscript projects should usually be created outside this directory with `tools/spawn_paper_project.sh`.

## Purpose

This directory preserves reusable method patterns for:

- process notes
- manuscript-generation workflows
- journal-fit methodology
- review and triage logic
- hostile-referee hardening passes
- evidence-led synthesis workflows
- source-trail habits
- Overleaf packaging conventions
- reusable project scaffolding

## Layout

- `main.tex`: sample manuscript entry point
- `sections/`: sample manuscript sections
- `refs/`: sample bibliography
- `notes/`: process and method notes
- `scripts/`: local helper scripts
- `tools/`: reusable project tools
- `build/`: local build/staging output, ignored by git
- `dist/`: generated zip/output files, ignored by git

## Method notes

The `notes/` directory is the main record of reusable research-process lessons.

Current note themes include:

- spawned project setup
- iterative CoRI paper development
- journal-fit methodology
- hostile-referee scope compression
- external AI review triage
- boundary-flux transmission method bridge
- Paper 06 review pattern
- source-trail handling
- hostile-review hardening for Paper 06

These notes are intended to capture the method, not replace the live paper repositories.

## Boundary

This is a workflow record and template source.

It may contain sample manuscript files, example sections, and generated bundles, but live manuscripts should be treated as authoritative only in their own project directories.

For example, the Paper 06 sonoluminescence manuscript lives in:

    thalean-graph-theory/06-sonoluminescence

The methods note here records how the review-hardening workflow was performed. It does not replace the Paper 06 manuscript source.

## Recommended workflow

1. Create or update a live manuscript in its own project directory.
2. Keep source papers, evidence tables, scripts, and manuscript sections with that live project.
3. When a reusable method emerges, write a note here.
4. If the method becomes repeatable, promote it into a script, template, or checklist.
5. Keep generated outputs in `dist/` and local staging files in `build/`.
6. Do not treat this directory as the source of record for external submissions unless a project note explicitly says so.

## Recent checkpoint

Paper 06 produced a useful hostile-review hardening pattern:

1. Let the manuscript become coherent before attacking it.
2. Ask what a skeptical expert would reject.
3. Convert objections into visible audit structure.
4. Patch only the points that reduce reviewer ambiguity.
5. Recompile and inspect layout, not just text.
6. Commit only after the PDF reflects the intended structure.
7. Stop once the manuscript reaches a stable review-hardened checkpoint.

Short form:

    cooling phase now
    forge later
