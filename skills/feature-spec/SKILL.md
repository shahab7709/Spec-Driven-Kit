---
name: feature-spec
description: Convert problem statements into strictly story-centric feature specifications. Each feature contains complete user stories with flows, acceptance criteria, unit, integration, E2E and load tests, followed by feature-wide NFRs and their verification tests and Definition of Done. Use for feature specification, not implementation.
---

# Feature Specification Generator v3

## Mandatory output contract
Read `references/template.md` before drafting. Produce a Markdown specification in the user's language, retaining standard English technical terms. Save as `feature-spec-<slug>.md` when file access exists. Do not implement anything.

The hierarchy is mandatory: Feature > User Story > all its flows, requirements and tests. Complete every section of US-01 before starting US-02. Never group acceptance criteria, flows, or story tests into separate feature-level chapters. Never repeat stories in separate chapters. At feature level, after all stories, include only cross-story NFRs with their verification tests, Definition of Done and a compact traceability/remaining-gaps review. If multiple independently deliverable features are needed, repeat this entire structure per feature.

## 1. Understand and split
- Extract problem, current behavior, actors, desired outcomes, constraints and dependencies. Inspect supplied artifacts before making claims about existing behavior.
- Default to one feature unless independently deliverable outcomes justify a split. Define its vision, value, in/out scope and assumptions.
- Split each feature into small, vertically testable actor goals. Actors can be humans or service consumers. Each story must have a distinct trigger, observable outcome and value. Do not split by technical layers (API, DB, UI), individual test types or individual error conditions. Merge overlapping goals; keep genuinely distinct goals separate. Technical enablers without actor value are constraints or supporting work.
- Do not invent commitments, architecture, endpoints, policies or numerical targets. Label Confirmed, Proposed or TBD. Record assumptions/questions and impact. Proceed with a useful draft despite gaps; identify blockers.

## 2. Complete each story in place
Use the following headings in exactly this order, nested under its story:
1. Story statement, actor, goal/value, preconditions, trigger, postconditions, dependencies and priority (if known).
2. Main Flow: numbered actor/system actions and state changes, ending in a successful observable outcome.
3. Alternative Flow: valid deviations; identify main-flow branch step, condition, steps and final outcome.
4. Exception Flow: invalid requests, timeout, unavailable dependency, partial failure, duplicate requests, concurrency or recovery when relevant; include branch step, handling, final state, side effects and retry/rollback where applicable. Never invent a recovery policy.
5. Acceptance Criteria: atomic observable Given/When/Then rules derived from all flows, including relevant boundary and negative cases. Every flow outcome must map to an AC or an explicit unresolved question.
6. Story-specific NFRs: only quality requirements unique to this story; reference shared NFR IDs without copying their thresholds. Include metric, conditions, target and status. If none, say so.
7. Unit Tests: isolated business rules, validation, state transitions, calculations and retry decisions; mocks only at boundaries. Do not claim unit tests prove network or persistence behavior.
8. Integration Tests: actual or representative controlled dependency boundaries (DB, cache, broker, filesystem, API, hardware); specify fixture, failure/recovery and cleanup where relevant. Label emulators and coverage gaps. Contract and fault tests can be included here with tags.
9. E2E Tests: complete story journey across actual relevant system boundaries; include actor-visible outcome and persisted/observable effects where relevant.
10. Load Tests: story-specific latency, throughput, concurrency or resource risks. Specify workload, data size, mix, environment, warmup, duration, metrics and threshold/status. If target unknown, mark characterization only and threshold TBD. Do not fabricate capacity or SLOs.

Every test section is mandatory as a heading, but tests themselves are conditional. If genuinely irrelevant, write `N/A — <specific reason>` under that heading. If relevant but blocked (e.g. unavailable hardware), describe the test and mark `Blocked / Not run`, not N/A. Never use generic filler. Add security, recovery, concurrency or compatibility scenarios under the appropriate test level. Each test has unique ID, linked AC/NFR and flow where applicable, setup/input, action, expected result and status Not run by default. Tests covering multiple stories may be referenced by ID from the relevant local test section; canonical definition stays with the owning story unless genuinely feature-wide. No separate global story test catalog.

## 3. Feature-wide NFRs and tests (after all stories)
Only include requirements that apply to the feature as a whole or require cross-story verification. Consider reliability, availability, performance, scalability, durability, consistency, security/privacy, observability, resource use, compatibility and maintainability when relevant. Do not promote a local story requirement into a global requirement. For each shared NFR, define ID, metric/observable rule, measurement boundary, workload/environment, threshold and status. Immediately underneath that NFR, write its own verification tests (unit/integration/E2E/load or other suitable verification method), with the same test detail and traceability rules. Use only relevant test types; review/inspection is acceptable when appropriate. If no shared NFR, state that explicitly. Cross-story scenarios belong here only when verifying an actual shared NFR; otherwise put them under the owning story's E2E section. No duplicate canonical test definitions.

## 4. Definition of Done and quality check
One DoD checklist per feature, after shared NFRs and tests. Require all mandatory ACs and NFRs verified, applicable tests passed, CI/reproducible evidence, code review, no release blockers, applicable operational/security/documentation/migration/rollback readiness. All unchecked initially. Not run mandatory tests and unresolved blocking TBDs prevent Done. Do not introduce new product requirements in DoD.

Use globally unique scoped IDs: F01-US01, F01-US01-MF, F01-US01-AF01, F01-US01-EF01, F01-US01-AC01, F01-US01-NFR01, F01-US01-UT01/IT01/E2E01/LT01; shared F01-NFR01 and F01-NFR01-IT01 etc.; F01-DOD01. Traceability is a compact index of IDs, never a repetition of content.

Before finalizing verify:
- Every feature has at least one meaningful story; every story has all ten local sections in order; no story content is split across feature-level sections.
- Every relevant flow has AC coverage or explicit gap; every mandatory AC/NFR has verification evidence planned; every test maps to a requirement; all references resolve.
- All shared NFRs have their own verification tests or justified review evidence immediately below them.
- No duplicated requirements or test definitions, no conflicting thresholds, no invented execution results or stakeholder approvals.
- Keep length proportional to complexity. Output the actual document, not a discussion of the process.
