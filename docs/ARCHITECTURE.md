# MileTrack 2.0 — System Architecture

Version: 0.1.0 | Date: 2026-12-18 | Status: Proposed design for review

Companion documents: `../PROJECT.md`, `PRD.md`, `DATABASE.md`. PRD requirements take precedence over unapproved design assumptions. This is a design baseline, not an audit of the installed source or a deployment specification.

## 1. Architecture drivers and decisions

| ID | Decision | Rationale / trade-off | Status |
|---|---|---|---|
| ADR-01 | Modular monolith | One deployable application and relational transaction boundary; easier development and operations than microservices. Enforce module boundaries to avoid coupling. | Proposed |
| ADR-02 | Laravel Rust, React/TypeScript, Inertia and Vite | Reuse compiled starter. Verify actual framework APIs and installed manifests; do not assume PHP Laravel compatibility. | Starter observed; integration details pending |
| ADR-03 | Neon PostgreSQL | Existing configured cloud database; avoids installing a local database on disk C. Network dependency, connection limits and data residency require assessment. | Development baseline |
| ADR-04 | Workspace-scoped authorization | Every request checks active identity, membership, scope and permission. Project responsibility is independent of workspace role. | Required by PRD |
| ADR-05 | Integer minutes and explicit policy versions | Reproducible effort, capacity and approval reporting. Manday conversion and eligibility are pending business approval. | Proposed |
| ADR-06 | Transactional changes and durable events | Prevent partial changes, duplicate decisions and lost notifications. Introduce outbox only when asynchronous workflows need it. | Proposed |
| ADR-07 | Database-backed session/queue/cache where supported | Reuse verified starter facilities; no Redis deployment until justified. | Verify actual starter configuration |
| ADR-08 | Private version control, separate environments | Protect internal assets; branch and deploy gates, synthetic dev data. | Required; private visibility not independently verified |

## 2. System context and runtime

```mermaid
flowchart LR
  U[Internal users and managers] --> B[Browser: React / TypeScript]
  B <-->|HTTP / Inertia| A[Laravel Rust application]
  A --> P[(Neon PostgreSQL)]
  A --> Q[Queue worker]
  Q --> P
  Q -. approved provider later .-> E[Email / notifications]
  A -. later .-> S[Private attachment storage]
  V[Vite development server] -. development assets only .-> B
```

Local application URL: `http://localhost:8000`. Vite assets use a separate development port (5173 observed). In production, compile and serve versioned assets; no development server exposed. Actual deployment, TLS termination, DNS and storage providers are pending. Neon is remote; enforce TLS per verified connection configuration, use an appropriate direct connection for migrations, and assess pooled runtime connections against the installed database client. Do not log connection strings.

## 3. Logical module boundaries

| Module | Owns / responsibilities | Dependencies | PRD |
|---|---|---|---|
| Identity | User lifecycle, sessions, invite/recovery, identity integration | Starter auth primitives, mail adapter later | ID-01/02 |
| Workspace & Access | Workspaces, memberships, permission resolution, workspace context | Identity | WS-01/02 |
| Project | Projects, membership, project responsibility, lifecycle | Workspace & Access | PM-01 |
| Work | Work items, hierarchy, workflow, board, planning, comments | Project, Access | WM-01–07 |
| Time | Time entries, timers, timesheet submission, corrections | Work, Access | TM-01/02 |
| Resource | Allocation, work calendar, capacity, effort calculations | Project, Time | RM-01–03 |
| Approval | Rule definitions, immutable route snapshots, request stages, decisions | Access, Time (through explicit interface) | AP-01/02 |
| Notifications & Automation | Scoped notifications, event handling, retry/idempotency | Access, domain events | NT-01, AT-01 |
| Audit | Append-only records of selected actions; restricted queries | Identity, workspace context | AU-01 |
| Reporting | Read models and scoped aggregates/exports | Domain read interfaces | RP-01/02 |
| UI Shell | Navigation, current workspace, responsive layouts, feedback | Identity, Access | UI-01 |
| AI & Engagement | Separately approved features and policies | Approved read interfaces only initially | AI-01, EX-01 |

Each module owns its writes. Cross-module actions go through application services/explicit interfaces; no arbitrary table updates by UI or background worker. Shared kernel stays small (IDs, clock, errors, validated scope). Reporting may use read-only SQL across domains with the same visibility predicates.

## 4. Proposed code organization

Preserve actual starter paths and framework-specific route registration. Inspect `AGENTS.md`, `CLAUDE.md`, `README.md`, `Cargo.toml`, `package.json`, `src/`, `database/`, and existing tests before implementing. The following is a target logical structure, not a request to move existing files now.

```text
src/
  modules/                 # proposed, if consistent with starter
    identity/ workspace/ access/ project/ work/ time/
    resource/ approval/ notifications/ audit/ reporting/
  shared/                  # small reusable primitives
resources/                 # existing starter frontend tree; inspect before choosing paths
  ... app shell, module pages, reusable UI, typed contracts ...
database/                  # existing migration location; retain naming conventions
tests/                     # unit/integration/access and end-to-end coverage as supported
docs/                      # blueprint and decision records
```

Inside each module separate transport (handlers/request DTO), application use cases, domain rules and persistence adapters where useful. Do not introduce unnecessary abstraction for simple CRUD. Backend validates inputs and returns explicit success/error contracts. Frontend state is not the authorization source. Keep types synchronized through supported tooling or explicit reviewed contracts.

## 5. Request and authorization flow

1. Establish authenticated identity using verified starter mechanisms; reject disabled users and expired sessions.
2. Resolve requested workspace, confirm active membership; a cookie or path parameter alone never grants access.
3. Resolve project within workspace for project-scoped operations; check active responsibility/permission.
4. Validate request fields, object ownership, allowed status transition and optimistic version when relevant.
5. Execute mutation and required audit/domain event within transaction; return only allowed response fields.
6. Background jobs carry scope and correlation ID; revalidate relevant authorization and object state or apply explicitly documented system authority. Never expose raw payloads/secrets in logs.

```mermaid
sequenceDiagram
  participant UI as Browser
  participant H as Request handler
  participant Z as Access policy
  participant W as Work service
  participant DB as PostgreSQL
  UI->>H: Update task status + expected version
  H->>Z: Check actor, workspace, project, action
  Z-->>H: Allow or deny
  H->>W: Validated request (only if allowed)
  W->>DB: Transaction: validate transition, conditional update, audit
  DB-->>W: Commit or conflict
  W-->>UI: Updated item or safe error
```

Use deny-by-default. A UI hidden action is not a security boundary. Lists, searches, counts, direct IDs, exports, attachments and notifications must enforce equivalent scope. Database constraints strengthen integrity; PostgreSQL RLS is optional defense in depth pending role/pool design and verification, not a substitute for application policy.

## 6. Workflow and consistency

- Work item status: use configured project workflow, validate allowed transitions and expected version; board and list share canonical records. Sprint assignment does not alter parent hierarchy.
- Timesheet: draft entries editable only under approved ownership policy; submit freezes applicable records; approvals update request and timesheet atomically; corrections preserve history.
- Approval: version rules, snapshot routing at submission, lock/check current stage, persist decision once, then transition next stage or finalize. No automatic self-approval unless approved policy explicitly permits it.
- Jobs: commit business changes first; use transactional outbox when reliable event dispatch is required. Consumer deduplication key, bounded retry, failed-job handling and audit. External actions should not run inside a long database transaction.
- Time calculations: store integer minutes, use explicit period and timezone/calendar policy. Store policy versions with finalized aggregates as needed; no duplicated mutable consumed/remaining totals.

## 7. Security, privacy and reliability

| Control | Design / acceptance |
|---|---|
| Secrets | `.env` ignored/untracked; `.env.example` placeholder-only. Rotate exposed Neon password and APP_KEY; verify no secret in tracked content/history; never screenshot credentials. |
| Identity | Verify starter session, password hashing, CSRF and rate-limit support; decide invite/SSO/MFA before opening registration. |
| Database | Dedicated dev database/branch, least privilege where supported, TLS, connection limits; separate production credentials and migration privileges. |
| Data isolation | Cross-workspace/project negative tests including IDs, lists, exports, job payloads and attachment downloads. |
| Attachments | Later: private storage, authorized download, file size/type policy, malware handling and retention; do not rely on public URL obscurity. |
| Audit/logging | Correlation IDs, actor/scope/time/action/entity; redact credentials, tokens and sensitive employee payloads. Restricted audit access. |
| Recovery | Versioned migrations, tested restore from approved backups, explicit recovery for irreversible schema changes. RPO/RTO TBD. |
| Concurrency | Conditional updates/locking for board moves and approval decisions; unique constraints for retries. |
| Observability | Health and dependency readiness checks where supported, request latency/error rates, queue age/failures; alerting thresholds TBD. |

## 8. Environment and delivery

| Environment | Purpose | Restrictions |
|---|---|---|
| Local | Windows / VS Code, D:\Project\miletrack-v2, Neon dev | Synthetic data; APP_DEBUG only local; caches/builds on D where supported |
| Test / CI | Isolated disposable database and reproducible builds | No production secrets; no shared dev migration race |
| Staging | UAT and production-like validation | Separate credentials and approved test data |
| Production | Internal approved release | Host/SLA pending; debug off, HTTPS, backup/restore, monitoring, approval |

Lock Cargo and npm dependencies; use actual verified project scripts. CI plan: formatting/lint, locked build, unit/integration tests, tenant-isolation tests, frontend type/lint checks and E2E smoke; review migrations and secret scan before merge. No force push or deployment without approval. Prefer feature branches and reviewed PRs for material changes. Keep Git history and docs in sync. CI workflows from starter must be reviewed before relying on them.

## 9. Implementation sequence and validation gates

| Phase | Architecture output | Gate |
|---|---|---|
| 1 Blueprint | Architecture, conceptual schema, permissions, decisions | Approve scope and core model; review starter inventory |
| 2 Core | Identity, workspace, access, audit, app shell | Authentication and cross-workspace negative tests, synthetic read/write |
| 3 Work | Project, hierarchy, workflow, board/list | Invalid parent/transition and concurrent update tests |
| 4 Time/resource | Entries, allocations and capacity | Reconciliation against agreed effort policies |
| 5 Approval | Versioned routing and notifications | Stage ordering, retries, duplicate/stale decision tests |
| 6 Reporting | Authorized read models and exports | Aggregate reconciliation and access tests |
| 7 AI/experience | Separate approved adapters/features | Data policy and human review controls |
| 8 Production | Deployment/recovery plan | Security, load, UAT, restore and sign-off |

## 10. Open decisions and blockers

- Actual framework routes, auth APIs, starter tables and installed dependency versions require local inspection. No source or live DB access has been exercised for this design.
- Confirm corporate SSO/invite policy, workspace creation policy, role matrix, task hierarchy, approval policy, time conversion and notification channels with product owner.
- Confirm dedicated Neon dev database/branch and successful synthetic read/write; migration reported no pending migrations, not proof of all app behavior.
- Credential rotation and private repository visibility remain unverified. Complete before introducing real data.
- Storage provider, production deployment, residency, load targets, retention, RPO/RTO and final UI language remain open.
