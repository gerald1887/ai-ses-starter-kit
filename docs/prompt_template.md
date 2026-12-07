# Coding Tool Prompt Template

## Execution Context

- Phase: <phase identifier and title, where applicable>
- Sub-phase: <sub-phase identifier and title, where applicable>
- Slice: <slice identifier and title, where applicable>
- Activity: <workflow activity>
- Iteration: <iteration number, where applicable>
- Branch: <target Git branch>

## Objective

<What this activity must achieve.>

## Context and References

<Relevant background, approved decisions and references to authoritative documents, previous reports and exact repository baselines.>

## Scope

<Work authorized for this activity.>

Authorized Git operations: <List the operations and their targets, or state “None.”>

## Out of Scope

<Explicit exclusions, where applicable.>

## Instructions

<Activity-specific instructions, constraints and engineering decisions not already established in the referenced documents.>

## Acceptance Criteria

<Conditions that must be satisfied to consider this activity complete.>

## Deliverables

<Expected outputs, including exact artefact paths and filenames.>

## Response

Provide a concise execution summary containing:

- Outcome.
- Generated or modified artefacts.
- Validation results, where applicable.
- Blockers, deviations and unresolved findings.
- Decisions requiring human approval.

Stop at the authorized execution boundary.
