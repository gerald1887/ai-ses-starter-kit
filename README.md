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
| `docs/prompt_template.md` | Standard template for generating coding tool prompts |
| `artefacts/` | Engineering reports, execution evidence and decisions |

## Getting Started

1. Create a project repository using this starter kit.
2. Populate `AGENTS.md` with project-specific context and engineering constraints. Explicitly include `AGENTS.md` in the execution context if your coding tool does not discover it automatically.
3. Replace this README with a project-specific README.
4. Establish the project requirements, architecture and execution roadmap.
5. Execute the project using the defined engineering workflow.

## Objective

Improve the reliability of AI-assisted software engineering by systematically constructing accurate, relevant, consistent and sufficiently complete engineering context, without introducing unnecessary process overhead.

## License

This starter kit is licensed under the [MIT License](LICENSE).
