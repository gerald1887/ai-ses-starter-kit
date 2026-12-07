# AI-Native Software Engineering System (AI-SES)

AI-SES is a reusable software engineering starter kit for building high-quality software with AI assistants through structured engineering workflows, disciplined execution and effective context management.

It is designed for independent engineers, solo founders, small engineering teams and early-stage startups.

## Core Principles

- Context-driven engineering.
- Hierarchical execution through phases, sub-phases and slices.
- Explicit engineering responsibilities and execution boundaries.
- Incremental implementation, validation and releases.
- Independent review and human oversight.
- Proportionate documentation and engineering discipline.
- Technology and AI provider independence.

## Repository Structure

```text
ai-ses-starter-kit/
├── README.md
├── AGENTS.md
├── CLAUDE.md
├── CHANGELOG.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── workflow.md
│   ├── project_initialization_prompt.md
│   └── prompt_template.md
└── artefacts/
    └── .gitkeep
```

## Core Documents

| Document | Purpose |
|---|---|
| `AGENTS.md` | Project context, engineering standards and execution discipline |
| `CLAUDE.md` | Claude Code entry point referencing `AGENTS.md` |
| `docs/workflow.md` | Engineering orchestration, context management and execution lifecycle |
| [Project initialization prompt](docs/project_initialization_prompt.md) | Reusable prompt for setting up a new AI-SES project |
| [Engineering execution prompt template](docs/prompt_template.md) | Standard template for assigning a scoped engineering activity to a coding tool |
| `artefacts/` | Engineering reports, execution evidence and decisions |

## Getting Started

1. Open the [project initialization prompt](docs/project_initialization_prompt.md) in the starter kit. Copy the full prompt into your primary AI assistant and replace the placeholder under **Project idea** with a short description of your project.
2. Provide any missing inputs and approve the proposed project name, repository slug and description. The assistant will produce project instructions and a separate initialization prompt for your coding tool.
3. Add the generated project instructions to your primary assistant and give the generated initialization prompt to your coding tool. After you authorize repository creation, the tool uses GitHub's Template Repository mechanism to create an independent repository with its own Git history. It clones the repository into a directory named for the approved project slug under the approved local parent directory and prepares the project-specific README, `AGENTS.md` and changelog for review.
4. Give your primary assistant access to the initialized project's `docs/workflow.md`, `docs/prompt_template.md` and populated `AGENTS.md` via attachments, a repository integration or another supported mechanism. Verify that it can open and read all three current documents. Keep its access current when relevant repository content changes.
5. Once document access is verified, begin with the Master Tracker and follow the [engineering workflow](docs/workflow.md) to establish requirements, architecture and the roadmap. Use the [engineering execution prompt template](docs/prompt_template.md) to authorize individual coding-tool activities. Include `AGENTS.md` in the execution context if your coding tool does not discover it automatically.

## Objective

Improve the reliability of AI-assisted software engineering by systematically constructing accurate, relevant, consistent and sufficiently complete engineering context, without introducing unnecessary process overhead.

## License

This starter kit is licensed under the [MIT License](LICENSE).

Projects created from this template preserve the complete upstream MIT license text and copyright notices for inherited AI-SES material. Licensing for original project work requires explicit approval from the project owner and remains unresolved until they make that decision.
