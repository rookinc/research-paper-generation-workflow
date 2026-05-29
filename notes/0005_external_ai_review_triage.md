# 0005 - External AI review triage

Date: 2026-05-15

Purpose:

This note documents the procedural use of external AI systems, specifically DeepSeek and Claude, during CoRI paper development.

This is not a note about the relativity paper itself. It is a process note for generalized CoRI paper development using AI-assisted review, critique, and revision triage. It may later become part of a standard operating procedure.

Context:

During development of the clock-pair/ruler-pair paper, the main drafting process happened through iterative CoRI paper development. After the draft stabilized, external AI systems were used as secondary reviewers.

The role of these systems was not to author the paper and not to determine truth. Their role was to generate pressure from another angle.

Systems used:

- DeepSeek
- Claude

Observed roles:

DeepSeek was useful as a technical sanity-check reviewer.

It tended to:
- review derivations section by section
- identify small mathematical or notation risks
- distinguish fatal issues from minor issues
- suggest precise local clarifications
- confirm when the core physics appeared stable

Examples of useful DeepSeek output:
- check that the Lorentz transformations were used correctly
- check the clock-pair and ruler-pair derivations
- check the phase-invariance derivation
- flag the need to clarify the directional Doppler convention
- flag that diagram lines were representative examples
- distinguish PDF text-extraction artifacts from real source problems

Claude was useful as a journal-fit and rhetorical-risk reviewer.

It tended to:
- evaluate whether the paper fit AJP's readership
- identify likely reviewer concerns
- notice repetition and pacing
- assess whether the paper was framed as pedagogy rather than new physics
- anticipate a possible reviewer request for classroom-use evidence

Examples of useful Claude output:
- confirm that double-blind AJP framing was appropriate
- note that AJP reviewers may ask for classroom-use or student-confusion evidence
- recommend clarifying that the paper is a notational proposal, not an education study
- flag repeated restatement of the central claim

Process distinction:

The two tools served different review functions.

DeepSeek:
  technical reviewer

Claude:
  journal-fit reviewer

ChatGPT/CoRI working thread:
  drafting, synthesis, command generation, revision planning, and process integration

Human role:
  judgment, authorship, scope control, ethical responsibility, and final acceptance or rejection of suggestions

Important rule:

External AI feedback is not accepted automatically.

Each suggestion is triaged into one of four categories:

1. Apply now

   The suggestion is correct, low-risk, and improves clarity without changing the thesis.

2. Save for later

   The suggestion may be useful, but belongs to a later revision stage.

3. Reject

   The suggestion adds risk, expands scope, weakens the thesis, or misunderstands the paper.

4. Verify first

   The suggestion may be based on a PDF rendering artifact, OCR artifact, source mismatch, or convention issue.

Example:

DeepSeek flagged an apparent HTML prime artifact in Table 1. Source inspection showed no such artifact in the LaTeX. This was treated as a text-extraction/rendering artifact rather than a source defect.

This illustrates why AI review must be checked against source files and compiled PDFs before action.

Observed pattern:

External AI review became most useful after the draft had a stable claim.

Before claim stability:
  AI review can amplify scope drift.

After claim stability:
  AI review can identify weak boundaries, unclear conventions, and journal-fit risks.

Process insight:

Use external AI systems as independent lenses after the paper has a center.

Do not let them choose the center.

Suggested SOP:

1. Draft internally until the paper has:
   - a title
   - an abstract
   - a central claim
   - a section structure
   - a clear scope boundary

2. Run a hostile internal review.

3. Apply scope compression.

4. Generate a clean PDF.

5. Send the PDF or text to one external AI system for technical review.

6. Send the same draft to a different external AI system for journal-fit review.

7. Triage suggestions:
   - apply now
   - save for later
   - reject
   - verify first

8. Apply only changes that preserve the paper's central claim.

9. Regenerate the PDF.

10. Re-run final review only after the document compiles cleanly.

Reusable CoRI principle:

External AI review is most valuable when treated as adversarial instrumentation, not authority.

The author remains responsible for:
- deciding what the paper claims
- deciding what it does not claim
- checking all mathematical changes
- checking source/PDF consistency
- preserving ethical authorship and attribution

Current procedural lesson:

DeepSeek and Claude were useful because they were assigned different jobs.

DeepSeek helped answer:
  Is the technical content coherent?

Claude helped answer:
  Will the intended journal understand why this paper belongs there?

Neither replaced human judgment.
