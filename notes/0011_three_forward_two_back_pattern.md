# Three Forward, Two Back Pattern

Date: 2026-05-17
Status: method pattern note
Context: AI-assisted research paper development

## Summary

The "three forward, two back" pattern describes a recurring workflow in AI-assisted research development.

The assistant is allowed to project several steps ahead, but the human operator usually executes only the first step. The operator then returns feedback from that step. The feedback may be generated data, a validation result, a file tree, a screenshot, a failed command, a commit hash, or a conceptual reaction.

At that point, the assistant should not blindly continue the old step two and step three. It should re-ground in the new artifact state and propose a revised short horizon.

The pattern is:

    forecast three steps
    execute one step
    return feedback
    re-ground
    forecast again

This produces forward motion without overcommitting to stale plans.

## Core principle

The assistant is allowed to see three steps ahead, but the operator only trusts one step at a time.

This is not hesitation. It is controlled ratcheting.

The forward projection gives momentum and context. The backward movement gives audit, correction, and method capture.

## Chat-level pattern

In chat, the operator may ask for a plan or command sequence. The assistant often gives a verbose response reaching two or three steps ahead.

The operator then acts only on the first practical step and returns the result.

Examples of returned feedback include:

    command output
    validation results
    a git status
    a directory tree
    a screenshot
    a conceptual objection
    a new phrase or interpretation
    a commit confirmation

The next assistant response should treat that feedback as new ground truth.

It should not simply continue the previous plan. It should re-evaluate the next three steps from the updated state.

## Project-level pattern

The same rhythm appears across a paper series.

A paper moves the program forward. The next paper may step back to formalize, audit, or generalize the structure that the previous paper used implicitly.

Example from the current series:

    Paper 06 moved forward by establishing a boundary-flux evidence ledger for sonoluminescence.

    Paper 07 stepped back by asking what modal grammar Paper 06 had implicitly used.

    Paper 07 then moved forward by making that grammar explicit as a boundary-flux modal lens.

In this sense, a later paper is not merely "the next chapter." It can be a re-grounding pass that extracts the method, constraint architecture, or validation grammar exposed by the prior paper.

## Why this matters

Without the two-back movement, AI-assisted work can drift. A model can continue a plan after the evidence has changed, overextend an analogy, or write prose before the scaffold is validated.

Without the three-forward movement, the work can stall in local command execution without a sense of trajectory.

The pattern balances both risks:

    direction without blind automation
    speed without overcommitment
    continuity without stale planning
    ambition without losing auditability

## Relation to artifact-first writing

This pattern works especially well with artifact-first paper development.

A typical cycle is:

    prompt
    forecast
    single-step execution
    feedback
    re-grounding
    revised forecast
    artifact
    validation
    commit
    method capture

The commit is important. It turns a step into a stable ratchet point.

The method note is also important. It turns a local success into reusable process knowledge.

## Method rule

Do not ask the assistant to merely continue the old plan after feedback.

Ask it to re-ground from the newest artifact state.

A good operating instruction is:

    Lead on, but re-evaluate from the current tree, current files, and current validation results.

## Failure modes

1. Executing all three forecasted steps without feedback

    This can produce drift, because later steps may depend on assumptions invalidated by the first step.

2. Treating feedback as a minor update

    Feedback may change the meaning of the next step. The workflow requires re-grounding, not just continuation.

3. Mistaking the backward step for regression

    The backward step is not loss of progress. It is audit, stabilization, and method extraction.

4. Skipping the method capture

    If the pattern works but is not documented, the project gains an artifact but loses a reusable process.

## Working definition

The three-forward/two-back pattern is an AI-assisted development rhythm in which the assistant projects a short sequence of future actions, while the human operator executes only the first actionable move before returning feedback. The next assistant response re-evaluates the project state from the new evidence and proposes a revised short horizon. The result is a ratcheting workflow: forward motion guided by repeated grounding.

