# AGENTS.md

This repository is developed spec-first. Specs say WHAT to build; ADRs say HOW and within which constraints. Do not write code from prompts alone.

## Where things live
- Feature specs: `docs/specs/feature-spec-<slug>.md`
- Architecture decisions: `docs/adr/NNNN-<slug>.md` (index: `docs/adr/README.md`)
- Skills: `feature-spec`, `adr`, `implement-from-spec`

## Reading order before any change
1. The spec for the feature you are touching.
2. ADRs with status Accepted that mention that feature or the affected area.
3. This file's rules below.

## Rules
- New feature or behavior change: write or update the spec first (`feature-spec` skill), then get user confirmation.
- Need a design decision not covered by an ADR: draft one as Proposed (`adr` skill) and ask; never decide silently.
- Implement with the `implement-from-spec` skill: tests first, one test per spec test ID, IDs in test names.
- Accepted ADRs are immutable; change a decision by superseding it.
- Never mark tests, ACs or Definition of Done items as passed without running or verifying them.
- Ambiguity: ask or record an open question; do not invent requirements, endpoints, thresholds or SLOs.
- Keep this file short. Put detail in specs and ADRs, not here.
