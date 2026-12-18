# MileTrack 2.0 — Development Roadmap

Version: 0.1.0 | Date: 2026-12-18 | Status: Proposed delivery baseline

Read `../PROJECT.md`, `PRD.md`, `ARCHITECTURE.md`, `DATABASE.md`, `PERMISSIONS.md`, `DESIGN_SYSTEM.md` and `PROGRESS.md` together. Phase numbers follow PROJECT.md. This is a dependency-driven plan, not a calendar commitment or approved release scope. Requirement priorities follow the PRD; P1 enhancements need not block the P0 milestone.

## Delivery sequence

| Phase | Work package | PRD references | Exit gate |
|---|---|---|---|
| 0 | Environment & infrastructure | NFR operations/security | Starter compiles, renders, Git remote push, migration command succeeds; outstanding security/data checks tracked separately |
| 1 | Blueprint | All | Draft documents complete, core decisions reviewed, roadmap and progress versioned |
| 2 | Core foundation | ID-01/02, WS-01/02, AU-01, UI-01 | Tested identity, membership, access isolation, audit and app shell |
| 3 | Project & work | PM-01, WM-01–07 | Scoped CRUD; hierarchy and board/list reconcile, invalid transitions denied |
| 4 | Time & resource | TM-01/02, RM-01–03 | Logged minutes, allocation and manday reconciliation under approved policies |
| 5 | Approval & automation | AP-01/02, NT-01, AT-01 | Versioned routes, stage order, authorized decisions, idempotency and notification isolation |
| 6 | Dashboard & analytics | RP-01/02 | Scoped and reconciled metrics, safe export |
| 7 | AI & employee experience | AI-01, EX-01 | Separately approved scope, privacy and human review; optional |
| 8 | Production readiness | NFRs, release gates | Security, performance, UAT, restore rehearsal and authorized go-live |

## Phase 2 — implementation backlog (next)

| ID | Deliverable | Depends on | Acceptance evidence |
|---|---|---|---|
| CORE-00 | Starter inventory, baseline and secret hygiene | Phase 0 | Actual manifests/routes/auth/migrations reviewed; version and test commands recorded; dev DB and repo visibility checked; exposed credentials rotated; synthetic DB read/write verified |
| CORE-01 | Core policy decision record | CORE-00 inventory, owner review | Auth/invitation/SSO policy, workspace provisioning, membership states, role rules and admin visibility recorded and reflected in existing docs |
| CORE-02 | Design tokens and responsive app shell | CORE-00, UI decisions | Existing welcome/auth behavior preserved; accessible layout, navigation, loading/empty/error states; no fake operational metrics or inert controls |
| CORE-03 | Authentication and account lifecycle | CORE-00/01 | Positive/negative login, logout, protected routes, disabled account and approved invitation/recovery flow; secure sessions |
| CORE-04 | Workspace & membership foundation | CORE-01/03 | Additive migrations using actual starter PK types, controlled first workspace/admin provisioning, membership switching; cross-workspace access rejected |
| CORE-05 | Roles & permissions | CORE-04 | Scoped grants enforced on reads/writes; last-admin and privilege escalation protection; inactive membership denied; relevant AUTHZ tests pass |
| CORE-06 | Workspace/user administration and audit | CORE-04/05 | Authorized admin operations, safe directory fields and recorded governance actions; no secret logging |
| CORE-07 | Phase integration and demo | CORE-02–06 | Synthetic two-workspace fixtures, integration/E2E evidence, UI/access tests, no unresolved critical defects, reviewed commit and push |

CORE-02 can begin with isolated presentation work after UI decisions; do not wire protected business operations until server authorization exists. Audit instrumentation for sensitive mutations belongs in the same implementation as those mutations, not retrofitted only in CORE-06. CORE-00 and CORE-01 are the immediate next tasks; neither authorizes use of production data.

## Subsequent phase breakdown

- Phase 3: project lifecycle and membership; approved hierarchy and workflow model; task fields/assignment; list and Kanban with durable rank/status changes and conflict handling; optional sprint, calendar/timeline and collaboration after core gate.
- Phase 4: approved time policy and time-entry schema; timesheet lifecycle; allocations and mandays; optional timer and capacity/utilization. If approval engine is not yet available, do not misrepresent a submitted time entry as approved; decide interim approval/release sequencing before coding.
- Phase 5: versioned approval definitions; requests/stages/assigned approvers; submit/decide/resubmit policy; notifications and transactional outbox where appropriate; optional automation and bounded retries. No hidden bypass of permission checks.
- Phase 6: agreed KPI definitions and scoped queries; executive/project/resource views; filtered exports; reconciliation tests and privacy review.
- Phase 7: separate requirement discovery, AI data-governance review, human review and employee engagement policy; no automatic rollout.
- Phase 8: deployment target, environment separation, operational runbook, recovery, monitoring, security/load tests and UAT. Define RPO/RTO/SLA before go-live; production deploy requires explicit approval.

## Working agreement and release control

Each ticket contains scope, PRD IDs, dependencies, decisions, acceptance tests, migration impact, security impact, and evidence. Use status Proposed / Ready / In progress / Blocked / Verified / Released. A push is not evidence of feature acceptance. Record actual tests and unrun tests in PROGRESS.md; update CHANGELOG.md for meaningful changes. Prefer small commits, no force push, no destructive database resets, and no production deployment without explicit approval. Keep existing framework guides and lockfiles. Use D: for project and supported build/cache locations.

No time estimates or dates for future releases are approved. Confirm the MVP boundary (especially time/approvals), resource availability and milestone scope before scheduling. Phase 1 documentation completion is distinct from approval of its business policies.
