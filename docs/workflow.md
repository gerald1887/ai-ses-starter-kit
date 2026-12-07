# AI-SES Engineering Workflow

## 1. Purpose and Authority

This document governs how the main GenAI tool coordinates software engineering activities, manages context, generates execution prompts, evaluates evidence and obtains human approval.

Coding tools execute authorized activities in accordance with `AGENTS.md`, this workflow and the current execution prompt.

The human project owner retains authority over project scope, material engineering decisions, implementation plans, integration and releases.

## 2. Execution Hierarchy

| Module | Equivalent role | Responsibility |
|---|---|---|
| Master Tracker | Architect | Project direction, architecture and roadmap |
| Phase Tracker | Technical Lead | Capability decomposition and architectural oversight |
| Sub-phase Tracker | Senior Engineer | Component design, engineering execution and incremental releases |
| Slice Tracker | Implementation Engineer | Investigation, planning, implementation, review and integration |
| Implementation Step | Developer | Independently testable logical change |

The hierarchy establishes responsibility and context boundaries, not different levels of model intelligence.

Each tracker manages its immediate children. Coding tools perform repository operations; trackers coordinate execution and evaluate outcomes.

Use separate conversations for trackers when independent context management is beneficial.

For smaller projects, combine tracker responsibilities within a single conversation while preserving the logical execution hierarchy, artefact conventions and approval boundaries. Keep separate activity reports and scale engineering activities and report depth to project complexity and risk.

### 2.1 Common Tracker Responsibilities

Every tracker must:

- Establish objectives, scope, requirements, constraints, dependencies, baseline and completion criteria.
- Maintain a progress checklist of immediate children or activities.
- Generate initialization prompts for child trackers and execution prompts for coding tools.
- Evaluate engineering findings, recommendations and execution evidence.
- Obtain applicable human approvals before advancing.
- Escalate decisions outside its authority to the parent tracker.
- Consolidate outcomes and communicate completion to the parent tracker.

Use the following progress statuses:

- Pending
- In Progress
- In Review
- Awaiting Approval
- Blocked
- Complete

### 2.2 Master Tracker

The Master Tracker owns project-wide requirements, architecture, engineering constraints and the execution roadmap.

Activities:

- Establish project objectives, functional and non-functional requirements, architecture and technology stack.
- Maintain authoritative project documentation and project-specific instructions in `AGENTS.md`.
- Decompose the project into phases with defined objectives, scope, dependencies and completion criteria.
- Identify architectural release milestones.
- Obtain approval for the roadmap and material revisions.
- Initialize and coordinate Phase Trackers.
- Resolve cross-phase dependencies and project-level decisions.
- Evaluate phase outcomes and update the project baseline and roadmap.
- Coordinate repository initialization.

Maintain a single living roadmap at `artefacts/roadmap.md`. Do not create separate roadmaps at lower levels.

### 2.3 Phase Tracker

The Phase Tracker owns a major capability or architectural objective.

Activities:

- Establish phase scope and applicable architectural constraints.
- Commission phase-level investigation when necessary.
- Establish and obtain approval for sub-phase decomposition, dependencies and sequencing.
- Initialize and coordinate Sub-phase Trackers.
- Resolve cross-sub-phase dependencies and architectural concerns.
- Maintain the phase-level deferred items index when applicable.
- Evaluate phase completion and communicate outcomes to the Master Tracker.

A phase may serve as either a coordination boundary or an architectural release boundary.

**Coordination-only phase:**

- Sub-phases deliver incremental feature and patch releases where applicable.
- Phase-level investigation, review, remediation and summary are performed only when necessary.
- No additional phase release is required.

**Architectural release phase:**

1. Investigation.
2. Sub-phase decomposition and approval.
3. Incremental sub-phase execution and applicable releases under Section 8.2.
4. Integrated phase review.
5. Remediation and re-review, where required.
6. Architectural release preparation.
7. Architectural release.
8. Summary and handoff.

### 2.4 Sub-phase Tracker

The Sub-phase Tracker owns a cohesive functional capability or patch and is the primary engineering execution and incremental release boundary.

Activities:

1. Establish sub-phase scope, technical requirements and component boundaries.
2. Commission investigation, including proposed slice decomposition.
3. Evaluate component design, slice cohesion, dependencies and technical risks.
4. Obtain approval for design decisions and slice decomposition.
5. Initialize and coordinate Slice Trackers.
6. Coordinate slice integration and resolve cross-slice dependencies.
7. Maintain deferred-item records and the phase-level index.
8. Commission integrated sub-phase review.
9. Coordinate remediation and re-review, where required.
10. Prepare and execute the feature or patch release, where applicable.
11. Generate the sub-phase summary and communicate completion.

Escalate changes affecting phase-level architecture or scope.

**Slice decomposition:**

Group sequentially dependent work when it can be reliably investigated, planned, implemented and validated within a single slice.

Create separate slices when work:

- Is independently implementable and testable.
- Requires substantially different engineering context.
- Introduces materially different risks.
- Requires a distinct approval or validation boundary.
- Cannot be reliably executed within the existing slice.

Use implementation steps or work packages for smaller dependent changes.

The coding tool proposes slice decomposition during investigation. The Sub-phase Tracker evaluates it and obtains approval.

### 2.5 Slice Tracker

The Slice Tracker owns a bounded implementation outcome.

It coordinates the following lifecycle:

Investigation → Planning → Implementation → Independent Review → Integration → Completion

Review findings determine whether investigation, planning or implementation must be repeated.

Slices do not independently increment product versions or create release tags.

## 3. Context Management and Prompt Generation

### 3.1 Context Specialization

| Tracker | Primary context |
|---|---|
| Master | Product objectives, requirements, system architecture and roadmap |
| Phase | Applicable architecture, capability objectives and sub-phase dependencies |
| Sub-phase | Component design, interfaces, technical requirements and slice dependencies |
| Slice | Bounded requirements, relevant implementation, approved design and acceptance criteria |

### 3.2 Top-Down Context Propagation

Parent trackers provide child trackers with:

- Objective, scope and exclusions.
- Applicable requirements and approved decisions.
- Architectural and technical constraints.
- Dependencies and interfaces.
- Repository baseline.
- Completion criteria.
- References to authoritative documents and relevant reports.

Do not propagate unrelated engineering history or entire parent conversations.

### 3.3 Bottom-Up Context Consolidation

Child trackers communicate:

- Delivered capabilities and material decisions.
- Validation and review outcomes.
- Integration or release baseline.
- Deviations, risks and deferred-item references.
- Completion status.

Parent trackers consolidate relevant outcomes and update authoritative documentation where necessary.

### 3.4 Session Continuity

Use repository documentation, approved decisions, engineering artefacts and Git baselines to reconstruct context in new sessions.

Reference exact report paths and iterations. Do not depend exclusively on conversation history or repeat completed investigations without justification.

### 3.5 Execution Prompts

Generate coding tool prompts using `docs/prompt_template.md`.

Provide task-specific context, exact input references, authorized scope, repository baseline, acceptance criteria, authorized Git operations and expected output paths.

Reference existing instructions rather than reproducing them.

## 4. Slice Execution Lifecycle

### 4.1 Investigation

Investigate without modifying application code, configuration, tests or existing engineering artefacts. Establish:

- Existing implementation and repository baseline.
- Applicable requirements and design constraints.
- Affected components, interfaces and dependencies.
- Technical risks, assumptions and uncertainties.
- Candidate deferred findings.
- Recommendations for implementation planning.

Output: `investigation_v<N>.md` when the prompt authorizes writing that report. Commit it only when authorized. For strictly read-only activities, return findings through the terminal without writing files.

Evaluate the findings before authorizing planning.

### 4.2 Planning

Establish:

- Implementation approach and ordered steps.
- Affected components and files.
- Dependencies and constraints.
- Acceptance criteria and validation strategy.
- Risks and applicable recovery considerations.
- Authorized Git operations.

Output: `planning_v<N>.md`

Obtain human approval before implementation.

### 4.3 Implementation

Execute the approved plan in independently testable logical steps.

Validate each completed step and commit it when authorized. Resolve routine defects within scope and escalate findings that invalidate the approved plan.

Record changes, affected files, commits, validation results, deviations and unresolved findings.

Output: `implementation_v<N>.md`

Record implementation-step evidence within the implementation report rather than separate reports.

### 4.4 Independent Review

Commission an independent review using a separate coding tool session.

Provide the applicable requirements, approved investigation and planning reports, implementation evidence and exact repository baseline.

The reviewer evaluates the actual implementation against the approved scope and acceptance criteria.

Output: `review_v<N>.md`

Use the review and remediation rules in Section 5 to determine the next activity.

### 4.5 Integration

After the receiving parent tracker commissions integration under Section 8.3:

- Verify the approved implementation baseline.
- Finalize approved deferred items.
- Merge into the designated receiving branch.
- Perform applicable post-integration validation.
- Record the integrated baseline and outcome.

Output: `integration.md`

### 4.6 Completion

Consolidate delivered functionality, technical decisions, validation and review outcomes, integration baseline and deferred-item references.

Output: `summary.md`

Communicate the outcome to the Sub-phase Tracker.

## 5. Review, Remediation and Validation

### 5.1 Review Scope

| Level | Review responsibility |
|---|---|
| Slice | Implementation correctness and acceptance criteria |
| Sub-phase | Integrated functionality, component design and cross-slice interactions |
| Phase | Architectural consistency and cross-sub-phase interactions |

Phase-level review is mandatory for architectural releases and conditional otherwise.

Evaluate correctness, design consistency, maintainability, security, data integrity, runtime behavior, regression evidence and scope compliance as applicable.

Scale review and validation depth according to complexity and risk.

Review reports must identify findings, severity, evidence, verdict and recommended next activity.

### 5.2 Review Verdicts

| Verdict | Meaning |
|---|---|
| PASS | Applicable acceptance criteria are satisfied |
| CONDITIONAL PASS | Acceptance depends on identified conditions or approved dispositions |
| FAIL | Material findings prevent acceptance |

A technical verdict does not constitute authorization to proceed.

### 5.3 Review Feedback Loop

| Finding | Next activity |
|---|---|
| Insufficient investigation or invalid assumptions | Investigation |
| Inadequate design or plan | Planning |
| Implementation defect within approved scope | Implementation or remediation |
| Decision outside tracker authority | Escalation |
| Acceptance criteria satisfied | Integration or release preparation, upon approval |

Repeat only the activities necessary to resolve the findings.

Subsequent implementation or remediation must undergo independent review.

### 5.4 Phase and Sub-phase Remediation

Use `remediation_v<N>.md` for bounded corrective work arising from integrated reviews.

Record the originating findings, authorized scope, changes, validation evidence, resulting baseline and remaining findings.

Substantial changes requiring independent investigation and planning must follow the slice lifecycle.

### 5.5 Review Termination

- Resolve defects.
- Resolve material gaps or obtain explicit acceptance where safe.
- Clarify consequential ambiguities.
- Consolidate redundancy where beneficial.
- Treat optional improvements and stylistic preferences as non-blocking.

Terminate review when applicable acceptance criteria are satisfied and material findings are appropriately dispositioned, not when AI-generated suggestions cease.

### 5.6 Validation Boundaries

Perform targeted validation during implementation and broader regression validation at applicable integration and release boundaries.

Verify actual runtime behavior and component interactions where applicable.

Follow the testing, validation and evidence integrity requirements in `AGENTS.md`.

## 6. Engineering Artefacts

### 6.1 Directory Naming

| Level | Convention | Example |
|---|---|---|
| Phase | `phase_<number>` | `phase_1` |
| Sub-phase | `<phase><letter>` | `1a` |
| Slice | `<sub-phase>_<number>` | `1a_1` |

Use lowercase letters and non-zero-padded numbers.

### 6.2 Directory Structure

```text
artefacts/
├── roadmap.md
├── phase_1/
│   ├── deferred_items_index.md
│   ├── 1a/
│   │   ├── investigation.md
│   │   ├── review_v1.md
│   │   ├── remediation_v1.md
│   │   ├── review_v2.md
│   │   ├── release_preparation.md
│   │   ├── release.md
│   │   ├── summary.md
│   │   ├── deferred_items/
│   │   │   └── session_cleanup.md
│   │   ├── 1a_1/
│   │   │   ├── investigation_v1.md
│   │   │   ├── planning_v1.md
│   │   │   ├── implementation_v1.md
│   │   │   ├── review_v1.md
│   │   │   ├── implementation_v2.md
│   │   │   ├── review_v2.md
│   │   │   ├── integration.md
│   │   │   └── summary.md
│   │   └── 1a_2/
│   └── 1b/
└── phase_2/
    ├── investigation.md
    ├── review_v1.md
    ├── remediation_v1.md
    ├── review_v2.md
    ├── release_preparation.md
    ├── release.md
    ├── deferred_items_index.md
    ├── summary.md
    ├── 2a/
    └── 2b/
```

Phase 1 illustrates a coordination-only phase. Phase 2 illustrates an architectural release phase.

Create directories and reports only when applicable.

### 6.3 Artefact Matrix

| Artefact | Master | Phase | Sub-phase | Slice |
|---|---|---|---|---|
| `roadmap.md` | Required | — | — | — |
| `investigation.md` | — | Conditional | Required | — |
| `investigation_v<N>.md` | — | — | — | Required when report writing is authorized under Section 4.1 |
| `planning_v<N>.md` | — | — | — | Required |
| `implementation_v<N>.md` | — | — | — | Required |
| `review_v<N>.md` | — | Conditional | Required | Required |
| `remediation_v<N>.md` | — | Conditional | Conditional | — |
| `integration.md` | — | — | — | Required |
| `release_preparation.md` | — | X release | Y/Z release | — |
| `release.md` | — | X release | Y/Z release | — |
| `deferred_items_index.md` | — | Conditional | — | — |
| `deferred_items/` | — | — | Conditional | — |
| `summary.md` | — | Conditional | Required | Required |

For architectural release phases, investigation, review, release preparation, release and summary reports are mandatory.

### 6.4 Naming and Preservation

- Use Markdown and lowercase snake_case filenames.
- Start iterative report numbering at `v1`.
- Maintain independent iteration counters for each report type.
- Never overwrite previous report iterations.
- Maintain single-instance reports without iteration suffixes.
- Obtain approval before materially revising approved reports.
- Preserve report history through Git.
- Freeze completed execution evidence.
- Maintain the roadmap and deferred items indexes as living documents.

### 6.5 Report Traceability

Each report must identify, as applicable:

- Hierarchy identifier and activity.
- Objective and scope.
- Relevant input documents and report iterations.
- Repository branch and commit baseline.
- Findings, decisions or execution results.
- Supporting evidence and validation.
- Deviations, limitations and unresolved findings.
- Recommended next activity or required approval.

## 7. Deferred Items

### 7.1 Ownership and Storage

Store individual deferred-item records at the sub-phase level:

`artefacts/phase_<number>/<sub-phase>/deferred_items/`

Use descriptive filenames and unique identifiers within the originating sub-phase.

Example:

- File: `session_cleanup.md`
- Identifier: `1A-D1`

Maintain one file per coherent deferred topic.

Assign phase-originated findings to an appropriate existing or future sub-phase.

### 7.2 Individual Record

Each deferred-item record must contain:

- Identifier and title.
- Originating hierarchy, activity, report and finding.
- Date, repository baseline and applicable product version.
- Description, evidence and impact.
- Status at recording.
- Deferral rationale.
- Future resolution requirements or trigger.
- Approved disposition.

### 7.3 Recording and Preservation

Identify candidate deferred items throughout execution.

Finalize slice-level deferred items during integration and higher-level items before module completion.

Obtain approval for deferral. Do not defer findings that prevent safe acceptance or release.

Freeze individual records after the originating sub-phase completes.

### 7.4 Phase-Level Index

Maintain `artefacts/phase_<number>/deferred_items_index.md` when deferred items exist.

Record:

- Identifier.
- Concise description.
- Reference to the individual record.
- Current status.
- Resolution evidence or resolving work reference.

Record subsequent status changes in the index without modifying frozen records.

The Master Tracker coordinates cross-phase follow-up through the roadmap and relevant index references.

## 8. Git Operations and Release Management

The branching, integration, versioning and release conventions below are defaults. Projects may override these conventions in `AGENTS.md` with human approval, including whether work can complete without a release. Preserve applicable validation and authorization boundaries.

### 8.1 Git Responsibilities

| Operation | Master | Phase | Sub-phase | Slice |
|---|---|---|---|---|
| Repository initialization | Yes | — | — | — |
| Branch creation | Yes | Yes | Yes | Yes |
| Add and commit | Yes | Yes | Yes | Yes |
| Push | Yes | Yes | Yes | Yes |
| Child integration and branch deletion | Yes | Yes | Yes | — |
| Version increment | — | X | Y/Z | — |
| Release preparation, tagging and publication | — | Yes | Yes | — |

Coding tools execute Git operations under tracker coordination and applicable human authorization.

Follow the Git discipline defined in `AGENTS.md`.

### 8.2 Branching Strategy

| Branch | Purpose |
|---|---|
| `main` | Stable integration and release baseline |
| `phase/1` | Isolated architectural integration, when required |
| `subphase/1a` | Sub-phase implementation and integration |
| `slice/1a_1` | Bounded slice implementation |

Default hierarchy:

```text
main
└── subphase/1a
    ├── slice/1a_1
    └── slice/1a_2
```

Integrate reviewed slices into their sub-phase branch. In the default topology, integrate completed and validated sub-phases into `main` for incremental releases where applicable.

Create a dedicated phase branch only when architectural changes cannot safely be introduced incrementally:

```text
main
└── phase/2
    └── subphase/2a
        └── slice/2a_1
```

Obtain approval for isolated integration and deferred release boundaries. In the isolated topology, integrate completed and validated sub-phases into the phase branch without publishing stable sub-phase releases. After successful integrated phase review and validation, obtain human authorization to integrate the reviewed phase commit into `main` for the architectural release. Use the validated integration baseline on `main` for that release. Independently releasable capabilities may follow the default topology with human approval.

### 8.3 Commit and Integration Boundaries

- Commit each successfully validated logical implementation step when authorized.
- Commit documentation and reports at appropriate activity boundaries when authorized.
- Create branches from the approved receiving baseline.
- The receiving parent tracker evaluates integration readiness and obtains human authorization before commissioning integration. The authorization must identify the reviewed commit and receiving branch.
- Verify integration before deleting completed branches.

### 8.4 Versioning

AI-SES uses the following X.Y.Z convention:

| Component | Release type | Release boundary |
|---|---|---|
| X | Architectural release | Phase |
| Y | Feature release | Sub-phase |
| Z | Patch release | Sub-phase |

Reset lower version components when incrementing a higher component.

This convention is based on AI-SES release boundaries and does not necessarily correspond to strict Semantic Versioning.

Example for incremental releases using the default topology:

| Milestone | Version |
|---|---|
| Existing baseline | v1.0.0 |
| Sub-phase 2A | v1.1.0 |
| Sub-phase 2B | v1.2.0 |
| Sub-phase 2C | v1.3.0 |
| Sub-phase 2D — Patch | v1.3.1 |
| Phase 2 — Architecture | v2.0.0 |

Do not increment versions at slice or implementation-step level.

### 8.5 Patch Development

Use the standard sub-phase and slice lifecycle.

Create the patch branch from the applicable released baseline. Use a maintenance branch when unreleased changes must be excluded.

Propagate corrections to affected active development baselines through authorized integration.

### 8.6 Release Preparation

- Verify the release scope, branch, version and baseline.
- Confirm applicable integration, review and finding dispositions.
- Exclude unfinished or unauthorized work.
- Update product version declarations and `CHANGELOG.md`.
- Check affected version references.
- Execute applicable regression, build and release validation.
- Record results and limitations.
- Commit release preparation changes when authorized.
- Obtain authorization for the release version and baseline.

Output: `release_preparation.md`

### 8.7 Release Execution

- Verify the authorized version and commit.
- Create annotated Git tag `vX.Y.Z`.
- Push the designated branch and tag.
- Publish release metadata or packages where applicable.
- Verify the actual release outcome.

Output: `release.md`

Record the version, tag, commit, validation references, publication outcome and limitations.

Generate one release preparation report and one release report per releasing phase or sub-phase.

### 8.8 Authorization

The activity execution prompt may authorize branch creation, staging and local commits.

Obtain explicit authorization for pushes, merges, tags, release publication, branch deletion and destructive or history-rewriting operations.

Related operations may be authorized together when their scope, targets and outcomes are explicit.

Deployment requires separate authorization.

## 9. Completion

| Level | Completion criteria |
|---|---|
| Slice | Acceptance criteria satisfied, review accepted, integration validated, deferred items recorded and summary communicated |
| Sub-phase | Required slices integrated, integrated review accepted, applicable release completed, deferred records current and summary communicated |
| Phase | Required sub-phases completed, phase objectives satisfied, applicable architectural review and release completed, deferred index current and outcomes communicated |
| Master | Approved project objectives satisfied and authoritative documentation, roadmap and outstanding work updated |

Resolve or explicitly disposition material findings before completion.

A coordination-only phase may complete without phase-level reports when sub-phase evidence and the roadmap sufficiently establish completion.

An architectural release phase requires a phase summary.

Scale engineering activities and documentation according to actual complexity and risk without bypassing applicable engineering, security, quality or authorization boundaries.

The workflow exists to construct accurate, relevant, consistent and sufficiently complete engineering context for reliable AI-assisted software engineering.
