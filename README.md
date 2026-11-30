# skills

AI skill collections by [dskst](https://github.com/dskst) for Domain-Driven Design and for planning and estimation.

This repository ships two packages:

| Package | Contents |
|---------|----------|
| [`packages/ddd-skills`](packages/ddd-skills) | 12 DDD skills and 4 agents |
| [`packages/planning-skills`](packages/planning-skills) | 7 planning and estimation skills and 1 agent |

> **[日本語版 README はこちら](README.ja.md)**

## Packages

### ddd-skills

A Claude Code / APM package for Domain-Driven Design, from strategic design to tactical patterns.

**Skills**

| Skill | Description |
|-------|-------------|
| `ubiquitous-language` | Define, manage, and check consistency of Ubiquitous Language; generate glossary files |
| `bounded-context` | Analyze and extract Bounded Contexts; generate mermaid Context Maps |
| `domain-event` | Identify and design Domain Events; interactive Event Storming |
| `aggregate-design` | Design Aggregate Roots, boundaries, and invariants |
| `value-object` | Identify Value Object candidates and assist implementation |
| `entity-design` | Design Entities (identity, lifecycle, behavior, invariants); distinguish Entity vs Value Object |
| `domain-classifier` | Determine whether logic belongs to the Domain layer or Application layer |
| `domain-service` | Design Domain Services; decide where logic belongs within the Domain layer |
| `repository-design` | Design Repository interfaces |
| `exception-design` | Design, classify, and structure Domain Exceptions |
| `ddd-refactoring` | Incrementally refactor legacy code toward DDD (anemic model remediation, Strangler Fig) |
| `ddd-review` | Review diffs, PRs, or files from a DDD perspective with a 5-viewpoint checklist |

**Agents**

| Agent | Description |
|-------|-------------|
| `architecture-checker` | Check consistency of Layered, Onion, Hexagonal, and Clean Architecture |
| `ddd-reviewer` | Strict DDD compliance review (always at advanced-level standards) |
| `anti-pattern-detector` | Automatically detect 8 DDD anti-patterns |
| `evolvability-assessor` | Assess evolvability across 6 axes: changeability, testability, SOLID, and more |

### planning-skills

A package for task planning and estimation: requirement breakdown, Fibonacci / PERT points, risk identification, and registration to GitHub or Notion.

**Skills**

| Skill | Description |
|-------|-------------|
| `setup-baseline` | Register representative 2pt and 8pt stories as Fibonacci baselines |
| `decompose-stories` | Turn requirements into an Epic > Story > Task checklist structure |
| `estimate-points` | Estimate stories with PERT or simple Fibonacci points |
| `identify-risks` | Identify risks and fold them into the PERT pessimistic value |
| `breakdown-epic` | Split an existing Epic markdown file into individual Story files |
| `register-story` | Register stories under 13pt to a task tool, and recommend splitting larger ones |
| `convert-points-to-time` | Convert story points to time using a rate entered at run time |

**Agents**

| Agent | Description |
|-------|-------------|
| `estimate-validator` | Review estimates from backend, frontend, infrastructure, QA, and tech-lead viewpoints |

## Installation

### Agent Package Manager (APM)

Works with GitHub Copilot, Claude Code, Cursor, Codex, and other harnesses that APM supports.

In the consuming project:

```bash
apm init -y --target copilot,claude,cursor,codex
apm install dskst/skills
```

This installs both packages (19 skills). To install one package, or only some skills, declare them in `apm.yml`:

```yaml
dependencies:
  apm:
    - git: https://github.com/dskst/skills
      path: packages/ddd-skills
      # skills: [aggregate-design, value-object]  # omit this key to install every skill in the package
```

User-wide install:

```bash
apm install -g dskst/skills --target copilot,claude,cursor,codex
```

See the [APM documentation](https://microsoft.github.io/apm/).

### Claude Code

```
/plugin marketplace add dskst/skills
```

Then install either or both plugins:

```
/plugin install ddd-skills
/plugin install planning-skills
```

Slash commands keep the package prefix, for example `/ddd-skills:ubiquitous-language` and `/planning-skills:setup-baseline`.

## License

MIT License. Copyright (c) 2026 dskst.
