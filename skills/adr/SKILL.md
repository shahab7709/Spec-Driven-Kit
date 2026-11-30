---
name: adr
description: Write, update and supersede Architecture Decision Records (ADRs) as small, single-decision Markdown files that an AI coding agent reads before implementing. Use whenever the user mentions architecture decisions, ADR, "why did we choose X", technology or pattern choices, trade-offs, or asks to document or record a design decision, even if they do not say "ADR". Also use when an implementation would need a decision that no existing ADR covers.
---

# ADR Writer v1

## Output contract
Read `references/template.md` before drafting. Write in the user's language, keeping standard English technical terms. Save as `docs/adr/NNNN-<slug>.md` when file access exists (NNNN = next unused 4-digit number). Record decisions; do not implement anything.

## Rules
- One decision per file. If a draft holds two decisions, split it.
- Keep each ADR short: a reader should finish it in about one minute.
- Never invent decisions, alternatives, metrics or stakeholder approvals. Label each decision Confirmed, Proposed or TBD. A decision the user has not confirmed is Proposed.
- Status is one of: Proposed, Accepted, Deprecated, Superseded by ADR-NNNN. Only the user accepts an ADR.
- Never rewrite the body of an Accepted ADR. To change a decision, write a new ADR that supersedes it, and update only the old ADR's Status line and `Superseded by` link.
- Link each ADR to the feature specs it constrains by ID (for example `F01`, `F01-US02`) and to related ADRs. Use IDs only; never copy spec content.
- Consequences must include at least one real cost or risk, not only benefits.
- List at least two considered options, including "do nothing" when it is realistic. If the user gave only one option, ask once for alternatives or record `Alternatives: TBD`.

## Workflow
1. Inspect existing `docs/adr/` first. Detect conflicts or duplicates and report them instead of silently overlapping.
2. Extract from the conversation: the problem/forces, the decision, options, consequences, affected specs.
3. Draft the ADR from the template and list unresolved questions at the end.
4. Update `docs/adr/README.md` index (one line per ADR: number, title, status) if it exists.

## Quality check before finishing
- Exactly one decision, stated in one sentence starting with "We will".
- Context explains why a decision is needed now, without prescribing the answer.
- Every consequence is observable or verifiable; no filler.
- Status, date and links are filled; nothing is marked Accepted without user confirmation.
