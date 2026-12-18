# MileTrack 2.0 — Project Context

Version: 0.1.0 (draft baseline)  
Date: 2026-12-18  
Status: Phase 1 — Project Blueprint

## 1. Product vision
MileTrack is an internal Work Operating System for project delivery, work tracking, resource allocation, time management, approvals, governance, and management reporting. Employee experience and AI capabilities are later phases. The rebuild is greenfield; historical business requirements are a reference, not evidence of implemented functionality.

## 2. Technical baseline
| Area | Baseline |
|---|---|
| Local project | `D:\Project\miletrack-v2` |
| Backend | Laravel Rust v0.4.0 starter (observed welcome page) |
| Toolchain | Rust/Cargo 1.100.1, Laravel CLI 0.5.5, MSVC/Windows SDK |
| Frontend | React, TypeScript, Inertia, Tailwind, Vite (starter; inspect actual manifests before changes) |
| Database | Neon PostgreSQL, dedicated development environment intended |
| Architecture | Modular monolith, proposed |
| Local URL | http://localhost:8000 |
| Version control | Git, main, origin/main; initial push reported successful |
| Storage | Project and intended Cargo/npm caches on D:; CLI/toolchain may remain on C: |

Keep existing `AGENTS.md`, `CLAUDE.md`, framework rules, and dependency lockfiles. Verify actual framework APIs against the installed source and starter documentation; do not assume PHP Laravel commands, ORM, middleware, or package compatibility.

## 3. Scope and principles
- Workspace is the access boundary; projects belong to a workspace.
- Proposed hierarchy: Workspace > Project > Feature > Story / Work Item > Task. Sprint is an optional planning container, not a required parent. Exact parent rules and subtask depth are to be approved.
- Workspace roles and project responsibilities are independent; a workspace role does not automatically grant every project permission.
- Work tracking: list and board views over the same records, configurable workflow, task ownership, activity history.
- Time/resource management: planned effort, actual time logs, capacity and utilization. Planned mandays are manually entered; consumed mandays derive from eligible time logs; remaining = planned minus consumed. Eligibility, working hours and rounding require approval.
- Approval: conditional and sequential multi-level routing, decisions, history, notifications, and protection against duplicate processing.
- Governance: server-side authorization, workspace isolation, audit history, safe data handling and explicit retention rules.
- Later: analytics, AI assistant and employee experience; no external data sharing or AI actions without governance approval.

## 4. Development phases
0. Environment and infrastructure — baseline verified except open security/data checks.
1. Project Blueprint — PRD, architecture, database model, permissions, design system, roadmap.
2. Core Foundation — identity, workspace, membership, authorization, app shell and audit foundations.
3. Project & Work Management — projects, work hierarchy, list/board, workflow and collaboration.
4. Time & Resource Management — time logs, timesheets, allocations and capacity.
5. Approval & Automation — approvals, notifications, automation and audit.
6. Dashboard & Analytics — role-scoped reports and exports.
7. AI & Employee Experience — optional, separately approved scope.
8. Production Readiness — security, performance, UAT, CI/CD, recovery and deployment.

## 5. Engineering rules
- Read project and framework instructions first. Make small, testable changes; document assumptions and acceptance criteria.
- Keep business logic separate from transport/UI. Use server-side validation, transactions for multi-record changes, and database constraints where appropriate.
- Authorize every protected operation, including reads, lists, exports and background jobs; never trust a client-provided workspace or role alone.
- Use versioned migrations; avoid destructive changes and run only against the intended development database. Do not edit already applied migrations without an agreed recovery plan.
- Never log, commit, paste or screenshot credentials. Keep `.env` untracked and `.env.example` placeholder-only. Rotate previously exposed Neon credentials and APP_KEY before entering real data; key rotation can invalidate encrypted data/sessions. Use development-only test data.
- Preserve Cargo.lock and package-lock.json. Confirm existing scripts and CLI help before running framework-specific commands.
- Responsive, accessible UI: keyboard support, clear errors, loading/empty states and consistent components. Light/dark mode and PWA are proposed; validate scope.
- Test backend, authorization, database integrity, and UI journeys before declaring a feature complete. Commit and push reviewed milestones; do not force push or deploy production without explicit approval.
- Keep source and compilation artifacts on D: where supported. Reapply session-only Cargo/npm environment variables in new terminals as needed; don't silently change global configuration.

## 6. Verified progress and open gates
- [x] Rust/Cargo and MSVC compile/run smoke test (`Hello, world!`).
- [x] Laravel Rust starter downloaded, npm dependencies installed and application compiled.
- [x] Localhost welcome page rendered, HTTP 200 observed; Vite and queue worker startup observed.
- [x] Git initialized, `.env` ignored/untracked, initial commit and push to origin/main observed.
- [x] `laravel migrate` returned `No pending migrations found`.
- [x] `docs/` directory created (local screenshot).
- [ ] Confirm Neon development database identity, table inventory and read/write smoke test using synthetic data.
- [ ] Rotate exposed database password and application key, confirm private repository and secret exclusion; never include replacement values in screenshots.
- [ ] Review/approve PRD and design decisions; write architecture, schema, permission matrix and test strategy before core implementation.

Migration output is not a complete application/database integrity test. This document does not assert source code inspection or live repository access.

## 7. Documentation map
- `PROJECT.md` — master context (this file).
- `docs/PRD.md` — draft product requirements.
- Planned: `docs/ARCHITECTURE.md`, `docs/DATABASE.md`, `docs/PERMISSIONS.md`, `docs/DESIGN_SYSTEM.md`, `docs/ROADMAP.md`, `docs/PROGRESS.md`, `CHANGELOG.md`.
- Preserve existing `AGENTS.md` and `CLAUDE.md`; extend after reviewing their content, not by overwriting blindly.
