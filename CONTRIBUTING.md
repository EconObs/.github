# Contributing to EconObs

Thank you for your interest in contributing to EconObs.

EconObs is an independent research initiative focused on the engineering of automated observation systems for economic and financial data. Our work combines software engineering, data collection, financial intelligence (FININT), cross-source correlation, and reproducible research.

We welcome contributions from software engineers, financial analysts, economists, data scientists, researchers, and open-data advocates.

This document establishes the general principles and contribution guidelines shared across the EconObs organization.

**Important:** This is an organization-wide guideline. Individual repositories may provide additional instructions, workflows, technical requirements, and contribution procedures. Repository-specific documentation takes precedence whenever more detailed instructions are necessary.

---

## 1. Core Principles

Our projects share a common set of principles, regardless of their size, technology stack, or development stage.

### 1.1 Free and Open Source Software (FOSS)

EconObs supports the principles of Free and Open Source Software.

We aim to develop and maintain software that encourages:

- Transparency and inspectability.
- Freedom to use, study, modify, and redistribute software under its license.
- Reproducible development and research.
- Community collaboration and knowledge sharing.
- Long-term maintainability and accessibility.

Every repository should clearly identify its applicable software and documentation licenses.

Contributions must respect the licensing terms of the project and the original authorship and licensing of third-party materials.

### 1.2 Conventional Commits

We encourage the use of [Conventional Commits](https://www.conventionalcommits.org/) as the preferred commit message convention across our repositories.

The convention provides a consistent way to communicate the intent and scope of changes.

Common types include:

| Type | Purpose |
|---|---|
| `feat` | Introduces a new feature |
| `fix` | Corrects a bug |
| `docs` | Documentation changes |
| `refactor` | Code restructuring without functional changes |
| `test` | Adds or modifies tests |
| `build` | Build system or dependency changes |
| `ci` | Continuous integration and automation changes |
| `chore` | Maintenance and miscellaneous tasks |

Examples:

```text
feat(collector): add historical exchange rate retrieval
fix(api): handle unavailable data sources
docs: document collection methodology
test(parser): cover invalid response formats
chore: update development dependencies
```

The level of detail and granularity may vary according to the project's complexity.

Small projects may use a simpler commit structure, while larger projects may benefit from scoped commits, detailed descriptions, and explicit breaking-change annotations.

The objective is meaningful, traceable history rather than rigid enforcement.

### 1.3 Semantic Versioning (SemVer)

When a project publishes versioned releases, we encourage [Semantic Versioning](https://semver.org/).

The standard version format is:

`MAJOR.MINOR.PATCH`

- **MAJOR:** Incompatible changes to the public interface or behavior.
- **MINOR:** New functionality introduced in a backward-compatible manner.
- **PATCH:** Backward-compatible bug fixes.

Projects at an early experimental stage may not require formal versioning.

Versioning practices should reflect the maturity, distribution model, and compatibility requirements of each project.

When applicable, releases should communicate relevant changes and migration requirements.

---

## 2. Contribution Guidelines

### 2.1 Before Contributing

Before starting work:

1. Read the repository's `README.md`.
2. Review its `CONTRIBUTING.md`, if available.
3. Check existing issues and discussions.
4. Review the project's research objectives and technical documentation.
5. Identify whether the proposed contribution aligns with the project's scope.

For research-oriented projects, consult `RESEARCH.md` when available.

The repository is the single source of truth for its respective tool, including its technical documentation, research protocols, issues, and development history.

### 2.2 Issues and Research Discussions

Issues and discussions are encouraged for:

- Bug reports and unexpected behavior.
- Feature proposals and technical improvements.
- Research questions and methodological discussions.
- Data source availability and reliability.
- Documentation improvements.
- Automation opportunities and operational concerns.

When reporting a problem, provide enough information to make it reproducible whenever possible.

Include relevant logs, error messages, environment details, and reproduction steps.

For research-related discussions, distinguish observed facts, assumptions, hypotheses, and interpretations.

### 2.3 Code Contributions

Contributions should prioritize:

- Readability and maintainability.
- Clear separation of responsibilities.
- Appropriate abstraction without unnecessary complexity.
- Reproducible behavior.
- Explicit error handling.
- Minimal and justified dependencies.
- Compatibility with the project's existing architecture.

Prefer solutions that address the actual problem without introducing unnecessary complexity.

Existing project conventions should be respected unless there is a clear technical reason to change them.

### 2.4 Testing and Validation

Contributors should validate their changes before submitting them.

Depending on the project, validation may include:

- Unit and integration tests.
- Static analysis and linting.
- Build verification.
- API response validation.
- Data consistency checks.
- Manual reproduction of relevant scenarios.

Not every repository requires the same testing infrastructure.

The expected level of validation should be proportional to the project's complexity, maturity, and potential impact.

Changes involving data collection should preserve the ability to inspect and verify the collected information.

### 2.5 Documentation

Documentation is an essential part of our research and engineering practices.

Contributions should update relevant documentation whenever behavior, interfaces, configuration, or operational procedures change.

Where applicable, maintain:

- `README.md` — Project overview, purpose, and usage.
- `RESEARCH.md` — Research questions, methodology, and investigation history.
- `CONTRIBUTING.md` — Repository-specific contribution procedures.
- `CHANGELOG.md` — Relevant changes between releases.
- Configuration and operational documentation.

Technical instructions should favor explicit, reproducible procedures over undocumented assumptions.

Examples, commands, and configuration references should be checked for accuracy.

### 2.6 Pull Requests

Pull requests should be focused and sufficiently documented.

A good pull request should:

- Explain what changed.
- Explain why the change is necessary.
- Reference related issues or research discussions, when applicable.
- Identify relevant testing and validation performed.
- Highlight breaking changes or migration requirements.

Keep changes reasonably scoped to facilitate review.

Contributors should be prepared to discuss implementation decisions and make adjustments based on constructive feedback.

The specific branching strategy, review requirements, and merge policies are defined by each repository.

---

## 3. Research Integrity and Data Sources

EconObs develops systems for collecting, correlating, and analyzing economic and financial information.

Contributions to these systems should prioritize transparency and reproducibility.

We encourage contributors to:

- Identify the original source of collected information.
- Document source endpoints, retrieval methods, and relevant limitations.
- Preserve original responses when required by the project's observation methodology.
- Distinguish raw data from transformed or derived datasets.
- Document assumptions, transformations, and calculation methods.
- Avoid presenting estimates or interpretations as verified facts.
- Respect source terms of use, licensing, access restrictions, and applicable laws.

Public availability does not automatically mean unrestricted redistribution.

When working with proprietary or restricted sources, ensure that the proposed implementation respects the applicable access and usage conditions.

Research integrity is more important than producing results that merely appear complete.

---

## 4. Security and Responsible Development

Contributors must follow responsible development practices.

In particular:

- Never commit passwords, access tokens, API keys, or private credentials.
- Use environment variables or appropriate secret-management mechanisms.
- Avoid collecting or exposing unnecessary personal information.
- Respect API usage policies, rate limits, and access restrictions.
- Report security vulnerabilities responsibly rather than publishing exploitable details in public issues.
- Avoid introducing dependencies with unclear licensing or security implications.

Security-related concerns should be communicated to the project maintainers through an appropriate private channel whenever public disclosure could create risk.

---

## 5. Documentation Languages

EconObs encourages multilingual documentation to improve accessibility and knowledge sharing.

English is the primary reference language for organization-wide documentation.

Portuguese and Spanish translations are welcome.

Where applicable, use the established filename conventions:

- `README.md`
- `README.pt.md`
- `README.es.md`

Translations should preserve the technical meaning of the original documentation.

When a document changes, corresponding translations should be reviewed and updated when practical.

Perfect synchronization is not a prerequisite for every contribution.

---

## 6. Contribution Scope and Project Autonomy

EconObs projects differ in scope, maturity, architecture, and maintenance requirements.

Organization-wide guidelines establish common principles, not a mandatory implementation template.

Individual repositories may define their own:

- Programming languages and technology stacks.
- Branching and release strategies.
- Testing and quality requirements.
- Commit granularity and conventions.
- Code review procedures.
- Dependency management policies.
- Development environments and automation workflows.

These differences are intentional.

A small experimental collector and a mature data-processing pipeline do not necessarily require the same engineering processes.

The goal is consistency in principles while preserving technical autonomy at the repository level.

---

## 7. Community and Code of Conduct

All contributors are expected to follow the organization's [Code of Conduct](CODE_OF_CONDUCT.md).

We are committed to maintaining a welcoming, inclusive, respectful, and scientifically driven environment.

Technical disagreements are welcome when conducted constructively.

Contributions should be evaluated based on their technical merits, research relevance, and alignment with project objectives.

Personal attacks, harassment, discriminatory behavior, and deliberate misinformation have no place in our community.

---

## 8. Licenses and Intellectual Property

Contributors must ensure that submitted code, documentation, and other materials can legally be incorporated into the target repository.

Before submitting third-party material:

- Verify its license.
- Preserve required copyright and attribution notices.
- Confirm compatibility with the repository's license.
- Identify external assets and dependencies when necessary.

Each repository defines its own applicable licenses.

For example, EconObs currently identifies:

- **Software:** Apache License 2.0.
- **Documentation:** Creative Commons Attribution 4.0 International (CC BY 4.0).

Do not assume that every repository in the organization uses identical licensing terms. Always consult the relevant repository's license files.

---

## 9. Getting Started

If you are unsure where to begin:

1. Explore the organization's repositories.
2. Read the project documentation.
3. Look for issues labeled `good first issue`.
4. Explore issues labeled `research` for research-oriented discussions.
5. Open an issue or discussion if you have an idea that requires clarification.

Project status and roadmaps are available through [EconObs GitHub Projects](https://github.com/orgs/EconObs/projects).

Contributions of different sizes are welcome, including documentation corrections, reproducibility improvements, bug fixes, research discussions, and new functionality.

---

## 10. Final Remarks

EconObs is an independent research initiative conducted alongside professional activities.

Our development pace is pragmatic, and our priorities are guided by research relevance, technical feasibility, and long-term value.

We value meaningful contributions over contribution volume, reproducible results over unsupported claims, and maintainable solutions over unnecessary complexity.

**Intelligence begins with systematic observation.**

Thank you for contributing to EconObs.
