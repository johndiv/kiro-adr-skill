# kiro-adr-skill

A [Kiro](https://kiro.dev) skill for generating structured **Architecture Decision Records (ADRs)** using spec-driven development.

## What It Does

Given an architecture question or decision point, this skill:

1. **Captures context** — Parses your decision into structured fields
2. **Researches alternatives** — Uses available tools to explore options
3. **Analyzes trade-offs** — Evaluates each option across multiple dimensions
4. **Generates a formatted ADR** — Produces a markdown file following the [Michael Nygard format](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
5. **Files and indexes** — Auto-numbers and saves to `docs/adr/`

## Quick Start

1. Copy `.kiro/skills/adr/` into your project's `.kiro/skills/` directory
2. Copy `docs/adr/template.md` into your project
3. Ask Kiro: *"Create an ADR for choosing between X and Y"*

## Skill Location

```
.kiro/skills/adr/SKILL.md
```

## ADR Template

```
docs/adr/template.md
```

## Examples

- [ADR-0001: Use Architecture Decision Records](docs/adr/0001-use-architecture-decision-records.md) — The meta-ADR
- [ADR-0002: Transit Gateway vs VPC Peering](examples/0002-vpc-connectivity-strategy.md) — Multi-account networking decision
- [ADR-0003: ECS Fargate vs EKS](examples/0003-container-orchestration-platform.md) — Container orchestration platform selection

## ADR Format

Each ADR includes:

| Section | Purpose |
|---------|---------|
| **Title** | `ADR-{N}: {Descriptive Name}` |
| **Date** | When the decision was made |
| **Status** | Proposed / Accepted / Deprecated / Superseded |
| **Context** | Forces driving the decision |
| **Decision** | What was chosen and why |
| **Alternatives** | Options evaluated with pros/cons |
| **Consequences** | Positive, negative, and neutral impacts |
| **References** | Related docs, prior ADRs, external resources |

## Contributing

Contributions welcome! See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Apache-2.0 — see [LICENSE](LICENSE).
