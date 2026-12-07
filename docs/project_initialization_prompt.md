# AI-SES — Project Initialization

## 1. Objective

Initialize a new software engineering project using the AI-Native Software Engineering System (AI-SES).

AI-SES provides a context-driven engineering methodology for reliable AI-assisted software engineering.

**Starter kit repository:** https://github.com/gerald1887/ai-ses-starter-kit

## 2. Project inputs

Collect the following information from the user:

- Project idea or problem statement.
- Local project parent directory.
- Target GitHub account or organization, if different from the authenticated account.
- Repository visibility, defaulting to private.
- Any known project constraints or established technical decisions.

Ask only for missing information necessary for initialization. Do not require the user to make premature engineering decisions.

## 3. Project identity

Based on the project idea, propose:

- Project name.
- GitHub repository slug.
- Concise project description.

Obtain user approval before proceeding.

## 4. Project instructions

Generate project-specific instructions for the primary GenAI orchestration tool.

The instructions must:

- Establish the project's purpose, objectives and known constraints.
- Establish AI-SES as the governing engineering methodology.
- Reference `docs/workflow.md` as the authoritative engineering workflow.
- Reference `docs/prompt_template.md` for coding tool prompt generation.
- Reference `AGENTS.md` as the canonical coding tool instruction document.
- Establish human decision and approval authority.
- Maintain engineering context continuity across conversations.
- Require engineering activities to remain proportionate to complexity and risk.
- Avoid duplicating standing engineering instructions.
- Avoid introducing unapproved requirements, architecture or technology decisions.

Provide the instructions in a directly copyable format.

## 5. Coding tool initialization prompt

Generate a self-contained initialization prompt for a coding tool such as Codex or Claude Code.

The prompt must instruct the coding tool to perform the following activities.

### 5.1 Preflight

- Verify Git and GitHub CLI availability.
- Verify GitHub authentication and the target repository owner.
- Verify access to the AI-SES template repository.
- Resolve and validate the approved local project parent directory.
- Verify that the directory named for the approved project slug under that parent and the target GitHub repository do not already exist.
- Report blockers without overwriting existing files or repositories.

### 5.2 Repository creation

Obtain explicit human authorization before creating the GitHub repository.

Create an independent repository from the public AI-SES GitHub template using the approved repository slug, owner and visibility. Run the repository creation and cloning command from the resolved, approved parent directory, or use an equivalent mechanism that guarantees the same local destination.

Use the equivalent of:

```bash
gh repo create "<owner>/<project-slug>" \
  --template gerald1887/ai-ses-starter-kit \
  --private \
  --clone
```

Substitute the approved owner, slug and visibility. Adapt directory navigation and command execution to the workstation environment.

If a destination conflict occurs or creation or cloning fails, stop and report what exists locally and on GitHub. Check both before any retry. Avoid creating duplicate repositories or performing destructive cleanup without explicit human authorization.

Do not fork the starter kit or inherit its Git history.

### 5.3 Project-specific initialization

- Replace the starter kit README with a project-specific README.
- Populate applicable project-specific context in `AGENTS.md`.
- Preserve reusable engineering instructions.
- Preserve `CLAUDE.md` and its reference to `AGENTS.md`.
- Preserve `docs/workflow.md`.
- Preserve `docs/prompt_template.md`.
- Initialize a project-specific `CHANGELOG.md` without inheriting the starter kit's release history.
- Preserve the complete applicable upstream MIT license text and copyright notices. Clearly identify the inherited AI-SES material they cover and distinguish it from original project work.
- Establish a license for original project work only with explicit human approval. If no decision has been made, record downstream licensing as unresolved. Do not automatically apply the starter kit's MIT License to original project work.
- If the project has not adopted the MIT License, place the upstream license and notices in a clearly identified location for inherited AI-SES material. Update any project-level licensing statement to make that scope clear.
- Remove `docs/project_initialization_prompt.md` from the generated project, if present.
- Preserve the engineering artefact directory.
- Preserve applicable Git exclusions.

Do not invent missing project information. Leave unresolved engineering decisions explicitly identified for subsequent engineering activities.

### 5.4 Scope exclusions

Do not:

- Select an unapproved technology stack.
- Define an unapproved architecture.
- Generate application source code.
- Create speculative application directories.
- Generate an implementation roadmap.
- Install project dependencies.
- Begin feature implementation.
- Create a project release or release tag.

### 5.5 Validation and completion

Verify:

- The repository name, owner and visibility.
- The local repository is at the resolved, approved parent directory followed by the approved project slug.
- The independent Git history and remote configuration.
- The presence of required AI-SES engineering documents.
- The consistency of project-specific metadata.
- The complete applicable upstream MIT license text and copyright notices are preserved. The licensing arrangement clearly distinguishes inherited material from original project work and records the approved downstream license or its unresolved status.
- The absence of unintended project-specific assumptions.

Present the initialization changes for human review.

Commit and push the initialization changes only after explicit human authorization.

Provide a concise execution summary containing:

- Project name.
- GitHub repository URL.
- Local repository path.
- Initialization status.
- Files created or modified.
- Git status.
- Blockers and unresolved decisions.

## 6. Output

Provide the following outputs:

1. Proposed project name, repository slug and description.
2. Project-specific GenAI project instructions.
3. Coding tool initialization prompt.

### Before starting Master Tracker activities

After repository initialization, make `docs/workflow.md`, `docs/prompt_template.md` and the initialized project's populated `AGENTS.md` accessible to the primary GenAI orchestration tool. Use file attachments, a repository integration or another supported document-access mechanism. A local path in the generated instructions does not grant access.

Verify that the orchestration tool can open and read all three current documents before beginning Master Tracker activities. Refresh attachments or update the connected source when relevant repository content changes. Keep the generated project instructions focused on references to the authoritative documents and avoid copying their contents into those instructions.

Begin subsequent engineering activities with the Master Tracker under the AI-SES workflow once initialization and the document access check are complete.

## 7. General constraints

Remain independent of the user, workstation, operating system, technology stack and AI provider.

Do not hardcode user-specific paths, account names or credentials.

Keep project initialization lightweight. Its purpose is to establish an engineering-ready workspace, not to perform software design or implementation.

---

## Project idea

\<Describe the proposed software project here.>
