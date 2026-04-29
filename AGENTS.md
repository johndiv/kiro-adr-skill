# Agents

This file provides guidance for AI agents working in this repository.

## Project Overview

This is a Kiro skill for generating Architecture Decision Records (ADRs).
The skill definition lives at `.kiro/skills/adr/SKILL.md`.

## Key Conventions

- ADRs use the template at `docs/adr/template.md`
- ADR filenames follow the pattern `{NNNN}-{kebab-case-slug}.md`
- ADR numbers are zero-padded to 4 digits and auto-incremented
- ADRs are immutable once accepted — changes create new superseding ADRs
- Example ADRs in `examples/` are sanitized real-world decisions

## File Structure

- `.kiro/skills/adr/SKILL.md` — The skill definition (workflow, instructions)
- `docs/adr/template.md` — ADR template
- `docs/adr/0001-*.md` — The meta-ADR
- `examples/` — Example ADRs demonstrating the format
