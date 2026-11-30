# Spec-Driven Kit

Three skills that give an AI coding harness a repeatable, human-readable workflow:

| Skill | Answers | Output |
| --- | --- | --- |
| `feature-spec` | What do we build? | Feature > User Story > flows, ACs, unit/integration/E2E/load tests, shared NFRs, DoD |
| `adr` | How, and under which constraints? | One small ADR per architecture decision |
| `implement-from-spec` | Build it, provably | Tests first, code, traceability AC -> test -> code |

`AGENTS.md` is the thin context file that tells the agent where specs and ADRs live and in what order to read them.

## Flow
Problem statement -> `feature-spec` -> user confirms spec -> `adr` for any missing decision -> `implement-from-spec` -> evidence against the Definition of Done.

## Install
1. Copy each folder under `skills/` (and your existing `feature-spec/`) into your harness's skills directory.
2. Copy `AGENTS.md` to the repository root (or merge it into your existing `CLAUDE.md`/`AGENTS.md`).
3. Create `docs/specs/` and `docs/adr/`.

## Example
Input: "Users should be able to sign up with email."
Output: `docs/specs/feature-spec-email-signup.md` containing, per story, Main/Alternative/Exception flows, Given/When/Then ACs, and tests that each point at an AC.

## Notes
- A spec is per feature, small, and iterated feature by feature. This is not Waterfall.
- For small features, sections without relevance are written `N/A — <reason>`.
- The agent never marks a test passed unless it ran it.
