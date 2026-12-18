# MileTrack-specific AI Coding Agent Instructions

Version: 0.1.0 | Date: 2026-12-18 | Status: Supplemental draft

This file supplements, never replaces, the starter's root `AGENTS.md`, `CLAUDE.md`, and applicable nested framework rules. Read those files first. If instructions conflict or a framework feature is uncertain, stop that change, record the conflict, inspect actual implementation/docs, and ask for a decision. Do not copy PHP Laravel APIs into Laravel Rust by analogy.

## Required context at session start

1. Read `../PROJECT.md`, `PRD.md`, `ARCHITECTURE.md`, `DATABASE.md`, `PERMISSIONS.md`, `DESIGN_SYSTEM.md`, `ROADMAP.md`, `PROGRESS.md`, and `../CHANGELOG.md` as relevant to the ticket.
2. Inspect `git status -sb`, current branch and recent log; respect unrelated work. Verify actual file layout, Cargo.toml/Cargo.lock, package.json/package-lock.json, routes, model and migration conventions before editing. Never dump `.env` or real credentials to chat or logs.
3. Identify the active milestone, requirement IDs, approved policies and open blockers. Propose a small implementation slice and concrete verification steps. Do not treat draft design or examples as approved business rules.

## Engineering guardrails

- Preserve Laravel Rust starter conventions and dependencies. Use verified framework APIs and scripts; check help/manifests rather than inventing commands or packages. Pin versions via existing lockfiles; do not update dependencies broadly without a scoped reason.
- Modular monolith: keep transport, business logic, authorization, persistence and frontend concerns appropriately separated. Prefer small reusable components; avoid unnecessary microservices and abstraction.
- Server-side default deny: authenticate, resolve active workspace membership, check workspace role and relevant project responsibility/ownership/assignment/state. Scope every query and mutation; verify relationships in the same tenant. Never trust UI hiding or caller-supplied role/tenant alone.
- Use transactions, constraints, appropriate concurrency handling and append-only audit evidence for sensitive actions. Do not log tokens, passwords, connection strings, application keys or personal data unnecessarily.
- Migrations: inspect starter schema and identity PK first; use additive, versioned migrations against the intended isolated dev/test DB. Never reset, drop, truncate, alter production, or rewrite applied migrations without explicit authorized recovery plan. Never run tests against production. Use deterministic synthetic fixtures in at least two workspaces.
- Keep `.env` and other secrets untracked, `.env.example` placeholders only. Check staged content and ignored artifacts. Do not expose Neon URL or APP_KEY even in screenshots. Rotate previously exposed credentials and confirm repository privacy before real data.
- UI: follow approved semantic tokens and accessible interaction patterns; implement loading/empty/error/forbidden states, validation and keyboard support. No fabricated operational numbers; no buttons without intended behavior. Dark mode/PWA and UI language remain proposed unless approved.
- Local project `D:\Project\miletrack-v2`; keep new dependencies/build output on D: where supported. Session-only Cargo/npm settings may need reapplying; do not silently change machine-wide paths or delete existing tools.

## Verification and completion

- Test positive, negative and edge cases for the change; for scoped operations include unauthorized cross-workspace, cross-project and inactive membership cases, and check that denied writes did not mutate data.
- Run verified repository commands for relevant Rust tests, formatting/lint, frontend type checks/build and UI tests as applicable. Use actual package scripts; if absent, document the gap. Do not claim a test passed unless observed. Do not change unrelated files just to satisfy a broad formatter.
- Inspect diffs and staged filenames/content safely. No secrets, generated build artifacts, dependency directories, or unrelated local edits. Do not override failing checks or force push. Commit/push after review and permission; never deploy production automatically.
- Update `PROGRESS.md` with exact files changed, migration impact, test commands/results, remaining risks, current milestone, next action and commit reference if available. Update `CHANGELOG.md` for meaningful changes; update requirements/architecture if an approved decision changes them.

## Handoff format

Report: milestone + PRD IDs; implemented scope; decisions/assumptions; files changed; migrations (none/applied/pending and target environment without credentials); tests (passed/failed/not run and why); security/authorization checks; commit/push status; blockers and one next action. Do not say a module is complete just because it compiles.

## Current starting point

Phase 1 drafts exist; six documents were reported pushed on 2026-12-18. Remaining blueprint artifacts are prepared but their repository integration is not verified at the time of writing. Phase 2 starts with CORE-00 and CORE-01 in ROADMAP.md: read-only starter inventory, credential/DB verification, then core policy review. Do not implement authentication, workspace migrations or role seeds from draft designs until their gates are met.
