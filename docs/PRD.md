# MileTrack 2.0 — Product Requirements Document

Version: 0.1.0 | Date: 2026-12-18 | Status: Draft for review

## 1. Purpose and outcomes
Provide an internal workspace for delivery teams and managers to track work, effort, capacity, approvals and delivery performance in one system. Reduce fragmented reporting and provide traceable operational data. Baseline measures (report preparation time, time-log completeness, delivery visibility and approval turnaround) are to be established before setting quantitative targets.

## 2. Users and access
| Persona | Intended use |
|---|---|
| Workspace Administrator | Configure workspace, members, access and governance |
| Project Manager | Manage authorized projects, assignments, planning and progress |
| Workspace Member / Project Member | Work on authorized assignments, log time and collaborate |
| Approver | Review assigned approval requests and record decisions |
| Management / Executive | View authorized aggregated reports |

Roles are proposed from historical requirements. Approver and management access may be permissions or separate roles; final role/permission matrix is pending. Default deny; project responsibility is distinct from workspace role. The final scope of administrative visibility is a design decision.

## 3. Priorities and delivery
P0 = required for the listed phase; P1 = enhancement after its core workflow; P2 = later/optional. Priorities are proposed and do not imply that all P0 items are required in the first release. Phase 2 core identity/workspace foundations precede Phase 3 work tracking; Phases 4–6 add operational capabilities. AI and engagement are not initial-release blockers.

## 4. Functional requirements and acceptance criteria
| ID | Phase / priority | Requirement | Acceptance criteria (summary) |
|---|---|---|---|
| ID-01 | 2 / P0 | Authentication and logout | Authorized test user can sign in and out; invalid credentials are rejected; protected pages require authentication. |
| ID-02 | 2 / P0 | Invitation, account recovery and membership lifecycle | Authorized administrator can invite/manage members; expiring one-use tokens and disabled accounts are enforced; cross-workspace access denied. Exact SSO/email policy pending. |
| WS-01 | 2 / P0 | Workspace management | Authorized user can create/manage a workspace under approved policy; workspace switch does not expose records from unauthorized workspaces. |
| WS-02 | 2 / P0 | Roles and permissions | Server enforces scoped permissions on reads, writes, lists and exports; changing permissions affects subsequent requests; unauthorized access is rejected. |
| AU-01 | 2 / P0 | Audit foundation | Selected sensitive actions capture actor, time, scope, action and affected entity; secrets excluded; logs visible only to authorized roles. |
| UI-01 | 2 / P0 | Application shell | Responsive navigation, workspace context, consistent form feedback and error/empty/loading states. |
| PM-01 | 3 / P0 | Project lifecycle and membership | Authorized manager creates/edits/archives a project and assigns members; records remain workspace-scoped. |
| WM-01 | 3 / P0 | Work hierarchy | Authorized users manage Feature, Story/Work Item and Task relationships; parent rules enforced and cross-project relationships rejected. Final hierarchy/subtask rules pending. |
| WM-02 | 3 / P0 | Work item fields and assignment | Maintain title, description, status, priority, assignee, dates and planned effort as applicable; validate inputs and record key changes. |
| WM-03 | 3 / P0 | List and Kanban | Both views reflect the same records; permitted drag/drop transitions persist and survive refresh; invalid transitions do not change data. |
| WM-04 | 3 / P0 | Configurable workflow | Authorized manager configures status/transition rules; referenced statuses cannot be removed without a safe mapping. |
| WM-05 | 3 / P1 | Sprint and backlog | Work can be planned without a sprint; sprint assignment can be changed with authorization without corrupting hierarchy. |
| WM-06 | 3 / P1 | Calendar and timeline | Authorized users can view scheduled work; unscheduled work is handled explicitly; dates remain consistent across views. |
| WM-07 | 3 / P1 | Collaboration | Comments and attachments are workspace-scoped; access and file constraints are enforced; unsupported uploads fail safely. |
| TM-01 | 4 / P0 | Time logging and timesheets | Users can record valid durations against eligible tasks; totals reconcile; submitted/approved entries follow defined edit rules. |
| TM-02 | 4 / P1 | Time tracker | Start/stop operations produce valid duration records, handle repeated requests and follow the approved concurrent-timer policy. |
| RM-01 | 4 / P0 | Resource allocation | Authorized manager allocates resources by period and project; overlapping allocations are flagged according to approved rules. |
| RM-02 | 4 / P0 | Mandays | Planned, consumed and remaining values reconcile to approved conversion, rounding and eligibility policies; negative remaining may represent overrun. |
| RM-03 | 4 / P1 | Capacity and utilization | Report availability and allocated/actual utilization using defined working calendar, leave and denominators; distinguish planned from actual. |
| AP-01 | 5 / P0 | Approval center | Submit eligible requests, assign approvers, record approve/reject decisions and show history; unauthorized/self-approval follows policy. |
| AP-02 | 5 / P0 | Sequential and conditional approvals | Evaluate versioned rules deterministically; enforce stage order; reject duplicate or stale decisions; preserve historical route. |
| NT-01 | 5 / P0 | Notifications | Eligible events generate scoped notifications; read/unread state persists; no cross-workspace leakage. |
| AT-01 | 5 / P1 | Workflow automation | Approved triggers/actions execute idempotently, capture failures and retry under policy; users cannot bypass permissions. |
| RP-01 | 6 / P0 | Role-scoped dashboards | Show agreed delivery, effort and capacity metrics only for authorized records; totals reconcile to source transactions. |
| RP-02 | 6 / P1 | Reports and export | Filters and export results follow the same access rules; prevent sensitive/unapproved data export. |
| AI-01 | 7 / P2 | AI assistance | Optional task decomposition, summary and risk suggestions require approved data handling and human review; no autonomous privileged writes. |
| EX-01 | 7 / P2 | Employee experience | Optional events, quiz, hackathon, points/rewards; separate policy and requirements approval before implementation. |

## 5. Key business rules
- Workspace is the security boundary; every project/work item/time entry must have a verifiable ownership chain.
- Project Manager responsibility is scoped to assigned projects unless explicitly authorized otherwise.
- Sprint is optional. Work item type hierarchy and allowed relationships must be settled before schema implementation.
- Planned mandays are entered manually. Proposed calculation: consumed mandays = eligible logged minutes / configured minutes per manday; remaining = planned - consumed. Example with a proposed 480-minute day: 3 planned, 600 eligible minutes = 1.25 consumed, 1.75 remaining. The 480-minute value and approval eligibility are not yet approved. Store duration in integer minutes and round for display according to final policy.
- Workflow and approval changes require versioned or historically traceable decisions. Approved records must not silently change after approval.
- Notifications are informational; authorization must be rechecked when a user follows a link.
- Prefer archive over destructive deletion of referenced operational records; retention and purge rules pending.

## 6. Non-functional requirements
| Area | Draft requirement / verification |
|---|---|
| Security | Server-side authentication/authorization, workspace isolation, secret exclusion, validated input, safe session and CSRF controls appropriate to the Rust starter. Test unauthorized cross-workspace requests. |
| Integrity | Transactions, foreign keys/constraints, safe migration procedure and idempotent approval/job processing. Test invalid relationships and concurrent changes. |
| Performance | Measure representative list/board, timesheet and dashboard workloads before setting latency and concurrency targets. Avoid unbounded queries; use pagination and indexes. |
| Reliability | Clear failure states, appropriate retries, operational logs and recovery procedures; test restart and failure scenarios. |
| Accessibility | Keyboard navigation, visible focus, labeled controls, sufficient contrast; accessible alternative to drag/drop. |
| UI/UX | Consistent responsive layout, actionable feedback and predictable navigation; dark mode/PWA proposed, not approved. |
| Privacy | Collect minimum necessary employee information, limit report access and define retention/export policy. Use synthetic data in development. |
| Operations | Private source control, pinned dependencies, separate environments, backup/restore testing and release gates. Production host and SLA pending. |

## 7. Release acceptance gates
- Core identity and scoped workspace/project operations pass positive and negative access tests.
- Work hierarchy and board/list changes persist correctly, including invalid and concurrent transitions.
- Where included, time and approval totals reconcile with source records and approved policies.
- Credential rotation and private repository checks complete; no secrets in Git or logs.
- Database read/write smoke test succeeds in the intended development database; migration and recovery approach documented.
- Automated tests and manual UAT are recorded; no unresolved critical security or integrity defects; authorized sign-off before production.

## 8. Open decisions (review before implementation)
| Decision | Proposed direction / question |
|---|---|
| First release scope | Core workspace and project/work tracking first; confirm whether timesheet/approval are required at launch. |
| Authentication | Invite-only vs self-registration, password vs corporate SSO, MFA and email delivery. |
| Workspace membership | Who can create workspace and whether a user can belong to multiple workspaces. |
| Role model | Admin/PM/member baseline; approve exact project roles, management visibility, and approver delegation. |
| Work hierarchy | Confirm Feature/Story/Task/subtask rules, optional levels and allowed parent types. |
| Time policy | Hours per manday, approved vs submitted consumption, overtime, working calendar, rounding and correction. |
| Approval policy | Request types, routing conditions, self-approval, rejection/resubmit and escalation. |
| Customization | Statuses per workspace or project, custom fields, sprint conventions and notification channels. |
| Language and UI | English UI proposed; confirm localization, brand, PWA and dark mode. |
| Infrastructure | Neon dev branch/database, production hosting, storage provider, expected volume, SLA and backup retention. |
| Data governance | Employee data retention, report visibility, AI policy and audit retention. |

## 9. Out of scope for the initial foundation
Production rollout, AI-driven autonomous actions, external customer billing, marketplace and commercial subscription management. No import of historical data or parity claim with MileTrack v1 unless explicitly scoped and validated.

This PRD is a draft based on discussion, not a validated inventory of old source code or signed-off requirements. Update after review and record approved decisions in the architecture and permission documents.
