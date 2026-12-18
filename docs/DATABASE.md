# MileTrack 2.0 — Database Design & ERD

Version: 0.1.0 | Date: 2026-12-18 | Status: Proposed logical model; not executable SQL

Companions: `PRD.md`, `ARCHITECTURE.md`, `../PROJECT.md`. PostgreSQL on Neon for development. Existing Laravel Rust migrations and tables have not been inspected. Names and data types below are proposals; reconcile with actual starter schema before writing any migration. Do not recreate existing users, sessions, queue or cache tables.

## 1. Modeling conventions

- Business tables have a primary key (proposed UUID for new entities, subject to compatibility); existing user key type must be reused for user foreign keys. No assumptions about starter user columns or primary key.
- `workspace_id` is explicit on operational records where practical. For project-scoped records, store workspace/project and enforce composite foreign keys to reject mismatched scope. Use NOT NULL except documented optional fields.
- Timestamps use `timestamptz`; business dates use `date`. Store integer duration minutes, nonnegative planned effort, and exact `numeric` for fractional allocations/mandays. Avoid floating point for reconciliation.
- `created_at`, `updated_at`, actor IDs and archive fields are used as appropriate; append-only tables have event time rather than mutable history. Use version integer for concurrent updates.
- FK deletion defaults to RESTRICT/NO ACTION for referenced operational data; archive instead of deleting. Cascade only for disposable links under an approved policy. Decide retention and purge separately.
- Each tenant-scoped parent referenced by a composite FK needs a matching unique constraint, e.g. projects `(workspace_id,id)` and work_items `(workspace_id,project_id,id)`. Nullable composite references require all-or-none checks where appropriate. See section 5.

## 2. Core ERD (Phase 2–3)

```mermaid
erDiagram
  USERS ||--o{ WORKSPACE_MEMBERSHIPS : joins
  WORKSPACES ||--o{ WORKSPACE_MEMBERSHIPS : contains
  WORKSPACES ||--o{ ROLES : defines
  WORKSPACE_MEMBERSHIPS ||--o{ MEMBERSHIP_ROLES : receives
  ROLES ||--o{ MEMBERSHIP_ROLES : grants
  ROLES ||--o{ ROLE_PERMISSIONS : contains
  PERMISSIONS ||--o{ ROLE_PERMISSIONS : defines
  WORKSPACES ||--o{ PROJECTS : owns
  PROJECTS ||--o{ PROJECT_MEMBERS : assigns
  WORKSPACE_MEMBERSHIPS ||--o{ PROJECT_MEMBERS : participates
  PROJECTS ||--o{ WORKFLOWS : defines
  WORKFLOWS ||--o{ WORKFLOW_STATUSES : contains
  WORKFLOWS ||--o{ WORKFLOW_TRANSITIONS : allows
  PROJECTS ||--o{ WORK_ITEMS : contains
  WORK_ITEMS o|--o{ WORK_ITEMS : parents
  WORKFLOW_STATUSES ||--o{ WORK_ITEMS : current_status
  PROJECTS ||--o{ SPRINTS : plans
  SPRINTS o|--o{ WORK_ITEMS : groups
  WORK_ITEMS ||--o{ WORK_ITEM_COMMENTS : has
  WORK_ITEMS ||--o{ WORK_ITEM_ATTACHMENTS : has
  WORKSPACES ||--o{ AUDIT_EVENTS : records
```

`USERS` represents the starter identity table, not a migration to create it. ERD intentionally omits some actor and composite FKs for readability. Initial assumption: one role or multiple roles per workspace membership via join table, one project responsibility per membership/project, one assignee per work item initially; confirm in permission/hierarchy review.

## 3. Core table catalog

Types: `id` is proposed UUID unless inherited starter key; `text` means constrained text where policy defines values. All timestamps/scoped keys per conventions.

| Table | Principal fields | Constraints / behavior | Phase |
|---|---|---|---|
| users (existing) | existing identity fields | Inspect actual PK, auth lifecycle and disabled-state support; do not duplicate | 2 |
| workspaces | id, slug, name, status, timezone, archived_at | unique slug if globally routed; approved creation policy | 2 |
| workspace_memberships | id, workspace_id, user_id, status, joined_at | unique workspace+user; inactive member denied | 2 |
| roles | id, workspace_id, key, name, is_system | unique workspace+key; no silent system-role removal | 2 |
| permissions | id, key, description | unique stable permission key; system-controlled catalog | 2 |
| membership_roles | workspace_id, membership_id, role_id | unique membership+role; same workspace composite FKs | 2 |
| role_permissions | workspace_id, role_id, permission_id | unique role+permission; permission catalog shared | 2 |
| invitations | id, workspace_id, email_normalized, token_hash, expires_at, accepted_at, revoked_at, invited_by | hashed token unique; one-use atomic acceptance; normalized email policy | 2 |
| projects | id, workspace_id, key, name, description, status, start_date, end_date, archived_at, version | unique workspace+key; valid dates | 3 |
| project_members | id, workspace_id, project_id, membership_id, responsibility, status | unique project+membership; composite FKs | 3 |
| workflows | id, workspace_id, project_id, name, version, is_active | initial one active workflow per project proposed; old versions retained as needed | 3 |
| workflow_statuses | id, workspace_id, project_id, workflow_id, key, name, category, sort_order, is_archived | unique workflow+key; referenced status cannot simply be removed | 3 |
| workflow_transitions | id, workspace_id, project_id, workflow_id, from_status_id, to_status_id, required_permission_id (nullable) | both statuses in same workflow; unique from/to; role policy validated server-side | 3 |
| work_items | id, workspace_id, project_id, workflow_id, status_id, parent_id (nullable), sprint_id (nullable), number, type, title, description, priority, assignee_project_member_id (nullable), start_date, due_date, planned_minutes (nullable), board_rank, version, archived_at | unique project+number; same-scope FKs; no cycles; valid dates and effort; status belongs to workflow | 3 |
| sprints | id, workspace_id, project_id, name, start_date, end_date, state | end >= start; optional planning container | 3 |
| work_item_comments | id, workspace_id, project_id, work_item_id, author_user_id, body, edited_at | authorized read/write; audit sensitive edits per policy | 3 |
| work_item_attachments | id, workspace_id, project_id, work_item_id, uploaded_by, storage_key, original_name, media_type, byte_size, scan_state | unique storage key; private object store; enforce allowed size/type | 3 |
| audit_events | id, workspace_id, project_id (nullable), actor_user_id (nullable for system), action, entity_type, entity_id, occurred_at, correlation_id, safe_metadata jsonb | append-only for application role; no secrets; polymorphic entity reference for audit only | 2+ |

Identity recovery and session tables follow verified starter facilities rather than duplicating them. If existing starter does not implement an approved feature, document the gap before designing changes.

## 4. Time, resource and approval ERD (Phase 4–5)

```mermaid
erDiagram
  WORKSPACE_MEMBERSHIPS ||--o{ TIMESHEETS : owns
  TIMESHEETS o|--o{ TIME_ENTRIES : contains
  WORK_ITEMS ||--o{ TIME_ENTRIES : logged_against
  WORKSPACE_MEMBERSHIPS ||--o{ TIME_ENTRIES : logs
  PROJECTS ||--o{ RESOURCE_ALLOCATIONS : plans
  WORKSPACE_MEMBERSHIPS ||--o{ RESOURCE_ALLOCATIONS : allocated
  WORK_CALENDARS ||--o{ CALENDAR_DAYS : defines
  WORK_CALENDARS ||--o{ CALENDAR_ASSIGNMENTS : assigned
  WORKSPACE_MEMBERSHIPS ||--o{ CALENDAR_ASSIGNMENTS : follows
  APPROVAL_DEFINITIONS ||--o{ APPROVAL_VERSIONS : versions
  APPROVAL_VERSIONS ||--o{ APPROVAL_REQUESTS : governs
  TIMESHEETS ||--o{ APPROVAL_REQUESTS : submitted_for
  APPROVAL_REQUESTS ||--o{ APPROVAL_STAGES : snapshots
  APPROVAL_STAGES ||--o{ APPROVAL_ASSIGNMENTS : assigns
  APPROVAL_ASSIGNMENTS ||--o{ APPROVAL_DECISIONS : records
  WORKSPACE_MEMBERSHIPS ||--o{ NOTIFICATIONS : receives
```

| Table | Principal fields | Constraints / behavior | Phase |
|---|---|---|---|
| time_policies | id, workspace_id, version, effective_from, minutes_per_manday, eligibility_rule, rounding_rule | unique workspace+version; positive conversion; immutable published policy | 4 |
| timesheets | id, workspace_id, membership_id, period_start, period_end, state, submitted_at, approved_at, version, time_policy_id | unique workspace+membership+period_start+period_end; prevent overlapping active periods per policy; approved history immutable | 4 |
| time_entries | id, workspace_id, project_id, work_item_id, membership_id, timesheet_id (nullable), work_date, duration_minutes, note, source, state, supersedes_id (nullable) | duration >0; scope/member/date validation; no approved edit; correction linkage | 4 |
| time_timers | id, workspace_id, project_id, work_item_id, membership_id, started_at, stopped_at, state, time_entry_id (nullable) | stop >= start; one active timer per member if approved; idempotent stop | 4/P1 |
| resource_allocations | id, workspace_id, project_id, membership_id, period_start, period_end, planned_minutes, state | nonnegative effort; validate dates, overlap/capacity policy; membership belongs to workspace | 4 |
| work_calendars | id, workspace_id, name, timezone, version | published versions preserved; default policy pending | 4/P1 |
| calendar_days | id, workspace_id, calendar_id, work_date, available_minutes, reason | unique calendar+date; nonnegative capacity; working days/holidays defined | 4/P1 |
| calendar_assignments | id, workspace_id, membership_id, calendar_id, effective_from, effective_to | valid period; prevent conflicting active assignments per policy | 4/P1 |
| availability_exceptions | id, workspace_id, membership_id, work_date, unavailable_minutes, category | nonnegative; minimal employee data; avoid double counting | 4/P1 |
| approval_definitions | id, workspace_id, key, request_type, name | unique workspace+key; first target timesheet | 5 |
| approval_versions | id, workspace_id, definition_id, version, rules_json, published_at, state | unique definition+version; schema-validated rules, immutable published version | 5 |
| approval_requests | id, workspace_id, version_id, timesheet_id, requested_by, state, submitted_at, route_snapshot jsonb, version, idempotency_key | concrete timesheet FK initially; unique scoped key; one active request per timesheet; resubmissions create history | 5 |
| approval_stages | id, workspace_id, request_id, sequence, state, activated_at, resolved_at | unique request+sequence; immutable routing snapshot after submission | 5 |
| approval_assignments | id, workspace_id, stage_id, approver_membership_id, state | unique stage+approver; membership checked at decision; routing fallback policy pending | 5 |
| approval_decisions | id, workspace_id, assignment_id, decision, decided_by, decided_at, comment, idempotency_key | one terminal decision per assignment; unique scoped retry key; append-only | 5 |
| notifications | id, workspace_id, recipient_membership_id, event_key, kind, safe_payload jsonb, created_at, read_at | unique recipient+event_key; scope recheck on navigation | 5 |
| outbox_events | id, workspace_id, event_type, entity_id, correlation_id, safe_payload jsonb, state, attempts, next_attempt_at, created_at | atomic with domain mutation, retry and consumer deduplication; only if needed | 5 |

Approval target is a concrete timesheet FK initially to retain referential integrity. Additional request types need an explicit schema extension; avoid unconstrained polymorphic IDs for operational relations. Automation definitions/runs, dashboards, AI and engagement remain later detailed designs, not missing MVP migrations.

## 5. Integrity and isolation rules

| Rule | Database enforcement | Application / test |
|---|---|---|
| Tenant boundaries | Composite unique and foreign keys on scoped references | Reject cross-workspace list/read/write/export/notification requests |
| Project membership | FK to `(workspace_id,project_id,id)` on project_members for assignee | Check active membership and project responsibility |
| Parent hierarchy | Scoped self FK; check parent != self | Validate allowed type pairs, no ancestor cycles under concurrent edits; depth policy pending |
| Workflow | Composite FK includes workflow_id and scope for status and transition endpoints | Validate transition permission; safe remap when workflow changes |
| Sprint | Scoped FK if present | Sprint not a hierarchy parent; date/state policy |
| Time entry | Positive minutes, scoped work item/member/timesheet FKs; timesheet member match via composite key | Eligible item/period and approved edit policy; prevent double submission |
| Approval | Unique stage sequence, active request uniqueness, unique decision/idempotency keys, scope FK | Lock/check stage and actor; enforce rule snapshot; atomic target update |
| Audit | Restricted append access, event timestamps | Redact secrets, review retention, authorized queries |

Example of a proposed scoped constraint pattern (illustrative, not migration code): `projects UNIQUE(workspace_id,id)`; `work_items FOREIGN KEY(workspace_id,project_id) REFERENCES projects(workspace_id,id)`; `work_items UNIQUE(workspace_id,project_id,id)`; `work_items FOREIGN KEY(workspace_id,project_id,parent_id) REFERENCES work_items(workspace_id,project_id,id)`. Use the same principle for workflow, status, sprint and membership links. Default PostgreSQL MATCH SIMPLE permits NULL optional parent while required scope remains non-null. For tenant isolation in reads, use scoped query predicates; evaluate RLS only after verifying application role/connection pooling and migration patterns.

## 6. Proposed states and hierarchy (approval required)

- Workspace/member/project: active/inactive or archived as appropriate; membership states invited/active/suspended proposed. Project lifecycle proposed planned/active/on_hold/completed/archived.
- Work item types: feature > story > task; whether story/task may exist directly under project and whether task can contain subtask remains open. Sprint optional. Avoid enforcing a draft parent matrix in migrations until approved.
- Workflow statuses configurable; stable reporting categories proposed backlog/todo/in_progress/done/canceled. Exact categories pending.
- Timesheet draft/submitted/approved/rejected, with an explicit correction process. Final state mapping and resubmission rules pending.
- Approval request pending/approved/rejected/canceled; stages waiting/active/approved/rejected/skipped; decisions approve/reject initially. Quorum and delegation policy pending.

## 7. Mandays and reporting calculations

Store work item planned effort manually as integer minutes (or translate manually entered mandays using an approved conversion and preserve input/policy where needed). Proposed calculations at the applicable project/task scope:

- Planned mandays = planned effort minutes / policy minutes_per_manday.
- Consumed mandays = SUM(eligible time entry minutes) / applicable conversion. If policy varies across entries, aggregate converted values by policy, not a single arbitrary denominator.
- Remaining mandays = planned minus consumed; negative means overrun, not an automatic error.
- Do not sum parent and child estimates/logs twice; define roll-up semantics before reporting.
- Planned utilization = allocated minutes / available minutes; actual utilization = eligible actual minutes / available minutes. Zero capacity yields not applicable, not division by zero. Leave/holiday adjustments follow approved calendar policy.

Example only: 480 minutes/day, planned 1440 minutes (3 mandays), eligible 600 minutes = 1.25 consumed and 1.75 remaining. No 480-minute assumption or eligibility state is approved yet. Do not materialize redundant mutable totals in first implementation; use query/view or versioned snapshots when justified.

## 8. Index and performance plan

Initial candidates (verify against actual query plans): workspace_memberships `(user_id,status)`; projects `(workspace_id,status)`; project_members `(workspace_id,membership_id,status)`; work_items `(workspace_id,project_id,status_id,board_rank)` and `(workspace_id,project_id,parent_id)`, `(workspace_id,assignee_project_member_id,due_date)`; time_entries `(workspace_id,membership_id,work_date)` and `(workspace_id,project_id,work_date)`; timesheets `(workspace_id,state,period_start)`; approval_assignments `(workspace_id,approver_membership_id,state)`; notifications `(workspace_id,recipient_membership_id,created_at DESC)` with unread partial index if needed; audit_events `(workspace_id,occurred_at DESC)`. Index composite FK columns where needed. Measure before adding broad JSON indexes or materialized views; use bounded pagination.

## 9. Migration sequencing and verification

1. Inventory starter migration files, existing tables/columns/keys and config; confirm correct dev database identity without printing credentials. `laravel migrate` returned `No pending migrations found`; verify actual table inventory and synthetic read/write separately.
2. Core identity compatibility, workspaces, memberships and permissions; audit and invitations after approved policy.
3. Projects/membership, workflow definitions and statuses; work items and planning; then comments/attachments as scoped.
4. Time policies, timesheets, entries and resource allocations; calendar/capacity enhancements later.
5. Versioned approval routing, requests, stages, decisions, notifications/outbox; migrate integrations after tests.
6. Reporting indexes/read models based on measured usage; future modules separately.

Each migration must use verified Laravel Rust conventions and run against isolated development/test database first. Do not use destructive reset commands on shared/production DB. Prefer additive changes, backfill, validate constraints, then tighten schema; document rollback or restore steps and test recovery. Seed synthetic, deterministic users in two workspaces (only using approved starter auth APIs), projects, memberships and work items; test cross-tenant FK rejection and access denials, invalid states, duplicate decisions, concurrency and reconciliation. Clean synthetic data only in approved dev environment.

## 10. Decisions before implementation

Core gate: inspect actual `database/` migrations and auth user model, confirm user PK, workspace creation and membership policy, permissions, invitation/SSO approach. Work gate: parent matrix, task numbering, assignment cardinality, workflow scope and status remapping. Time gate: effort units, roll-up, manday conversion/rounding, entry eligibility, overlap and calendar policies. Approval gate: approver resolution, stages/quorum, self-approval, resubmission and delegation. Operational gate: private repo and credential rotation verified; dev/production separation, retention and backup strategy. No SQL has been executed and no live schema changed by this document.
