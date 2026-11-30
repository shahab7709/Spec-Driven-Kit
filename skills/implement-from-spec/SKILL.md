---
name: implement-from-spec
description: Implement a feature from an existing feature specification (feature-spec output) and Accepted ADRs, test-first, with full traceability from acceptance criteria to tests to code. Use whenever the user asks to implement, build, code or develop a feature, story or ticket that has a spec file such as feature-spec-<slug>.md, or says "implement F01", "start coding US-02", "follow the spec", even if they do not name this skill.
---

# Implement From Spec v1

## Inputs (read before writing any code)
1. The feature spec `feature-spec-<slug>.md` (or the path the user gives).
2. All ADRs in `docs/adr/` with status Accepted that list this feature, or whose scope covers the code you will touch. Ignore Superseded and Deprecated ADRs.
3. `AGENTS.md` for repository conventions.

If there is no spec, stop and offer to run the `feature-spec` skill. If an Accepted ADR conflicts with the spec, stop and report the conflict.

## Rules
- Work one User Story at a time, in spec order. Finish a story's tests and code before the next.
- Do not change requirements. If the spec is ambiguous, wrong or incomplete, list the question and its impact; continue only with the parts that are unaffected. Never edit the spec silently.
- Do not violate an Accepted ADR. If a needed decision is not covered by any ADR, draft one with the `adr` skill as Proposed and ask the user; do not decide alone.
- Do not claim a test passed unless you ran it. Never mark spec statuses or DoD items as done on assumption.
- Keep changes minimal and scoped to the story.

## Workflow per story
1. List the story's ACs and their IDs. Map each AC to its planned tests (IDs from the spec).
2. Write tests first, one per spec test ID. Put the spec ID in the test name or a comment (for example `F01-US01-AC02`, `F01-US01-UT01`). Run them and confirm they fail for the right reason.
3. Implement the smallest code that satisfies the Main, Alternative and Exception Flows.
4. Run unit, then integration, then E2E tests. Load tests only when the spec defines a workload and environment; otherwise report them as characterization only.
5. Update only the `Status` field of tests in the spec that you actually ran (Passed / Failed / Blocked). Leave everything else unchanged.
6. Report: ACs covered, tests run with results, gaps, open questions, and any ADR proposals.

## After all stories
- Verify shared NFR tests and walk the Definition of Done. Leave items unchecked unless evidence exists (CI run, test output, review). Mandatory tests that were not run keep the feature from being Done.
- Produce a compact traceability list: AC ID -> test IDs -> files changed. IDs only, no repeated content.
