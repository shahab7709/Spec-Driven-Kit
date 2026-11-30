# Feature Specification — [Title]

## F01 — [Feature title]
**Status:** Draft | **Version:** 1.0

### Feature Overview / Vision
- Problem/current state:
- Desired outcome and business value:
- Actors:
- In scope / out of scope:
- Dependencies and constraints:
- Assumptions and open questions (ID, status, impact):

### F01-US01 — [Distinct actor goal]

#### Story
As a [actor], I want [capability], so that [value].
- Preconditions:
- Trigger:
- Postconditions:
- Dependencies / priority:

#### Main Flow
**F01-US01-MF**
1. [Actor action]
2. [System response]
3. [Observable outcome and final state]

#### Alternative Flow
| ID | Branch step / condition | Steps | Outcome / final state |
|---|---|---|---|
| F01-US01-AF01 | ... | ... | ... |

#### Exception Flow
| ID | Branch step / failure | Handling | Final state / recovery |
|---|---|---|---|
| F01-US01-EF01 | ... | ... | ... |

#### Acceptance Criteria
| ID | Flow ID | Given | When | Then | Status |
|---|---|---|---|---|---|
| F01-US01-AC01 | ... | ... | ... | ... | Confirmed/Proposed/TBD |

#### Story-specific NFRs
| ID | Requirement / metric | Conditions / environment | Target | Status |
|---|---|---|---|---|
| F01-US01-NFR01 | ... | ... | ... | ... |
Shared NFR references: [IDs or none].

#### Unit Tests
| ID | AC/NFR/Flow IDs | Scenario | Setup / input | Action | Expected result | Status |
|---|---|---|---|---|---|---|
| F01-US01-UT01 | ... | ... | ... | ... | ... | Not run |

#### Integration Tests
| ID | AC/NFR/Flow IDs | Scenario | Dependency / fixture / input | Action | Expected result | Status |
|---|---|---|---|---|---|---|
| F01-US01-IT01 | ... | ... | ... | ... | ... | Not run |

#### E2E Tests
| ID | AC/NFR/Flow IDs | Scenario | Setup / input | Journey / action | Expected result | Status |
|---|---|---|---|---|---|---|
| F01-US01-E2E01 | ... | ... | ... | ... | ... | Not run |

#### Load Tests
| ID | AC/NFR IDs | Workload / data / mix | Environment / warmup / duration | Metrics | Pass/fail threshold | Status |
|---|---|---|---|---|---|---|
| F01-US01-LT01 | ... | ... | ... | ... | ... | Not run |

<!-- Repeat the COMPLETE story block for US02, US03, etc. before proceeding. Replace irrelevant sections with N/A and reason, never delete headings. -->

### Feature-wide Non-Functional Requirements and Tests

#### F01-NFR01 — [Shared quality requirement]
- Requirement and measurement boundary:
- Environment / workload:
- Target and status:
- Applies to: [story IDs / whole feature]

##### Verification Tests for F01-NFR01
| ID | Type | Scenario | Setup / workload / environment | Action | Expected result / threshold | Status |
|---|---|---|---|---|---|---|
| F01-NFR01-IT01 | Integration | ... | ... | ... | ... | Not run |

<!-- Repeat NFR + its own verification block for each shared NFR. If none, state none. -->

### Feature Definition of Done
- [ ] F01-DOD01 — All mandatory story ACs verified with evidence.
- [ ] F01-DOD02 — All applicable mandatory NFRs verified against agreed targets.
- [ ] F01-DOD03 — Required tests pass, CI and reproducible evidence recorded.
- [ ] F01-DOD04 — Code reviewed; no release-blocking defects.
- [ ] F01-DOD05 — Applicable operational/security/documentation and release gates satisfied.
<!-- Tailor gates and add requirement IDs/evidence. -->

### Traceability and Remaining Gaps
| Requirement ID | Flow IDs | Test IDs / review evidence | DoD IDs | Coverage status |
|---|---|---|---|---|
| ... | ... | ... | ... | Planned / blocked |

Open decisions, blockers and readiness: ...

<!-- For multiple features repeat the entire F01 block using F02, etc. -->
