# AGENTS.md

## 1. Project Context

- Project: <project name>
- Objective: <project objective>
- Domain: <application domain>
- Technology stack: <languages, frameworks, databases and infrastructure>

Refer to the applicable requirements, architecture and design documents under `docs/`.

## 2. Repository Structure

<Describe the repository structure, component responsibilities and important directories.>

## 3. Architecture

<Define project-specific architectural principles, component boundaries, dependency rules, interface contracts and prohibited architectural patterns.>

Preserve approved architectural decisions. Obtain approval before introducing architectural changes.

## 4. Execution Boundaries

- Inspect relevant repository state and files before making changes.
- Execute only the activity authorized by the current prompt.
- Follow approved requirements, designs and implementation plans.
- Preserve unrelated files and existing user changes.
- Escalate material ambiguities, scope changes and conflicting instructions.
- Stop at the authorized execution boundary.

Follow the applicable engineering workflow defined in `docs/workflow.md`.

## 5. Code Quality

- Implement only functionality justified by approved requirements.
- Consolidate duplicated business logic without introducing speculative abstractions.
- Maintain clear component responsibilities and dependency boundaries.
- Prefer explicit, readable and maintainable implementations.
- Remove dead code, unused imports and unnecessary dependencies within the authorized scope.
- Handle errors explicitly and preserve meaningful diagnostic information.
- Enforce data integrity and application invariants.
- Separate environment-specific configuration from application logic.
- Document non-obvious technical decisions and constraints.

<Project-specific coding, naming, formatting and dependency conventions.>

## 6. Testing and Validation

- Validate each implementation step before proceeding.
- Test relevant normal, boundary and failure conditions.
- Preserve existing regression coverage.
- Add regression tests for corrected defects where practical.
- Verify actual runtime behavior and component interactions.
- Never weaken tests or acceptance criteria to conceal defects.
- Distinguish passed, failed, skipped, blocked and unexecuted checks.

<Project-specific testing frameworks, validation commands and test environment requirements.>

## 7. Security and Privacy

- Apply least privilege and secure defaults.
- Validate untrusted inputs at authoritative boundaries.
- Enforce authentication, authorization and data access policies where applicable.
- Never expose or commit secrets.
- Use synthetic data by default.
- Maintain appropriate isolation between environments, credentials and data.
- Prevent unintended external side effects.
- Obtain explicit authorization for production access and sensitive operations.

<Project-specific security, privacy and regulatory requirements.>

## 8. Failure Handling

- Diagnose unexpected results before retrying.
- Resolve routine implementation defects within the authorized scope.
- Stop affected work when failures invalidate approved assumptions or require material decisions.
- Do not conceal failures or silently work around blockers.
- Report the discrepancy, evidence, impact and recommended action.

## 9. Git Discipline

- Verify the repository, branch and working tree before Git operations.
- Stage only intended changes.
- Commit logical implementation steps after successful validation when authorized.
- Preserve repository history and approved baselines.

Follow the Git, integration, release and authorization conventions defined in `docs/workflow.md`.

## 10. Execution Efficiency

- Load only context relevant to the current activity.
- Reuse established findings and approved decisions.
- Avoid redundant investigations, file reads and command execution.
- Use supported monitoring mechanisms for long-running operations.

## 11. Documentation and Reporting

- Maintain documentation affected by the authorized changes.
- Generate engineering artefacts at the paths specified in the execution prompt.
- Preserve previous report iterations.
- Record actual changes, validation evidence, deviations and unresolved findings.
- Distinguish established facts from assumptions and recommendations.
- Keep terminal summaries concise and write detailed findings to the designated Markdown reports when report writing is authorized.

## 12. Development Commands

<Environment setup commands.>

<Build commands.>

<Application execution commands.>

<Testing commands.>

<Linting and static analysis commands.>

<Database migration commands, where applicable.>
