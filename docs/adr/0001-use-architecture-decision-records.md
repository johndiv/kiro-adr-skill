# ADR-0001: Use Architecture Decision Records

**Date**: 2026-04-29
**Status**: Accepted
**Deciders**: Engineering team

## Context

Architecture decisions are made throughout the lifecycle of any project. Without a
structured way to capture these decisions, teams lose context over time — new members
don't know why things were built a certain way, and revisiting decisions becomes
guesswork.

We need a lightweight, version-controlled format for recording significant architecture
decisions that is:
- Easy to write and read
- Lives alongside the code
- Provides historical context without becoming stale documentation

## Decision

We will use Architecture Decision Records (ADRs) as described by
[Michael Nygard](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
to capture significant architecture decisions.

Each ADR will:
- Be stored in `docs/adr/` as a numbered markdown file
- Follow the template at `docs/adr/template.md`
- Be immutable once accepted — changes create new superseding ADRs
- Be generated using the `architecture-decision-record` Kiro skill

## Alternatives Considered

### Option A: Wiki Pages

| Dimension | Assessment |
|-----------|------------|
| **Pros** | Rich formatting, easy linking, familiar to most teams |
| **Cons** | Disconnected from code, prone to staleness, no version history tied to releases |
| **Effort** | Low |
| **Reversibility** | Easy |

### Option B: Inline Code Comments

| Dimension | Assessment |
|-----------|------------|
| **Pros** | Lives with the code, always discoverable |
| **Cons** | Scattered across files, no chronological view, limited structure |
| **Effort** | Low |
| **Reversibility** | Easy |

### Option C: Architecture Decision Records (Chosen)

| Dimension | Assessment |
|-----------|------------|
| **Pros** | Version-controlled, structured, chronological, self-contained, widely adopted |
| **Cons** | Requires discipline to write, another file to maintain |
| **Effort** | Low |
| **Reversibility** | Easy |

## Consequences

### Positive
- Decisions are discoverable and searchable
- New team members can understand historical context
- Decision rationale survives team turnover
- ADRs can be generated and maintained with AI assistance via Kiro

### Negative
- Requires team commitment to writing ADRs for significant decisions
- Small overhead per decision (~15 minutes to write)

### Neutral
- ADRs are not a substitute for design documents — they capture the *decision*, not the full design

## References

- [Documenting Architecture Decisions — Michael Nygard](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
- [ADR GitHub Organization](https://adr.github.io/)
- [Lightweight Architecture Decision Records — ThoughtWorks Radar](https://www.thoughtworks.com/radar/techniques/lightweight-architecture-decision-records)
