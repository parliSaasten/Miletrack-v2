# MileTrack 2.0 — UI/UX Design System

Version: 0.1.0 | Date: 2026-12-18 | Status: Proposed design baseline, not implemented

Companions: `../PROJECT.md`, `PRD.md` (UI-01, WS-01/02, WM-03/06, TM-01, RP-01/02), `ARCHITECTURE.md`, `DATABASE.md`, `PERMISSIONS.md`. Use the actual React/TypeScript/Inertia/Tailwind starter conventions after inspecting `resources/`, package manifests and framework instructions. No new packages or theme changes are authorized by this document alone.

## 1. Product experience

MileTrack is an internal work operating system. Design for daily repeated use: calm, professional, dense enough for operations, approachable for nontechnical staff. Prefer predictable interactions, clear current workspace/project scope, readable data and minimal visual decoration. Inspiration: streamlined issue navigation, flexible work views and clear resource dashboards; do not copy any proprietary interface or assets. Proposed language: English UI; localization-ready labels, Indonesia timezone defaults subject to policy. Brand, logo, dark mode and PWA scope require approval. Mobile-responsive layout is a baseline requirement; PWA installation/offline capabilities are separate and not assumed.

## 2. Visual tokens (proposed)

Use semantic CSS variables mapped to existing Tailwind conventions; inspect installed version before writing config. Avoid hardcoded per-component colors. Initial neutral/slate palette with restrained blue accent; not a final corporate brand approval.

| Semantic token | Light | Dark (proposed later) | Use |
|---|---|---|---|
| canvas | #F8FAFC | #0F172A | Main background |
| surface | #FFFFFF | #1E293B | Cards, panels, menus |
| surface-subtle | #F1F5F9 | #273449 | Hover, selected groups |
| text-primary | #0F172A | #F8FAFC | Primary content |
| text-secondary | #475569 | #CBD5E1 | Metadata, labels |
| border | #CBD5E1 | #64748B | Dividers, boundaries |
| control-border | #64748B | #94A3B8 | Input and interactive boundaries |
| accent | #1D4ED8 | #93C5FD | Primary action / active navigation |
| on-accent | #FFFFFF | #0F172A | Primary button text |
| accent-subtle | #DBEAFE | #1E3A8A | Selected background |
| accent-subtle-text | #1E40AF | #BFDBFE | Selected text |
| focus | #2563EB | #93C5FD | Focus ring |
| success-bg / text | #DCFCE7 / #166534 | #14532D / #BBF7D0 | Successful / done |
| warning-bg / text | #FEF3C7 / #92400E | #78350F / #FDE68A | At risk / attention |
| danger-bg / text | #FEE2E2 / #991B1B | #7F1D1D / #FECACA | Error / critical |
| info-bg / text | #DBEAFE / #1E40AF | #1E3A8A / #BFDBFE | Informational |

Use status color together with text or icon, never color alone. Verify contrast for real combinations including disabled/hover/focus states before acceptance; aim for at least 4.5:1 for normal text, 3:1 for large text and meaningful control boundaries/focus indicators where applicable. Tokens are candidate values, not evidence of accessibility certification. Light mode first; implement dark mode after confirming starter capabilities and scope, without storing sensitive information in theme preferences.

### Type, spacing and shape

- Font: system sans-serif (`system-ui`, Segoe UI, sans-serif); consider a bundled or locally approved brand font later. No external font requests by default. Use tabular numerals for dates, durations and metrics.
- Type scale: 12px/16px metadata, 14px/20px body and table cells, 16px/24px comfortable body, 18px/26px section headings, 24px/32px page titles, 32px/40px key KPI. Use 400/500/600 weights. Avoid tiny essential text.
- Spacing base 4px: 4, 8, 12, 16, 20, 24, 32, 40, 48px. Typical input/button height 36–40px desktop; 44px touch targets on mobile. Row heights 44px standard, 36px optional compact desktop mode.
- Radius 6px controls, 8px cards, 12px dialogs; minimal shadows (floating menus/dialogs); borders for most cards. Motion 120–200ms where helpful, respect reduced-motion preference.
- Icon system: one consistent outline icon library if already supported; 16/20/24px, accessible names for icon-only buttons. Do not add package before confirming existing dependency.

## 3. Application shell and navigation

Desktop target: collapsible sidebar (240–256px expanded; 64px collapsed), top bar (~56px), fluid main content; optional work-item detail panel (400–480px) or full-page view. Tablet: collapsed or overlay sidebar; mobile: drawer and full-screen details. Breakpoints proposed 640/768/1024/1280px, aligned with existing CSS utilities. No page-level horizontal scroll except bounded data surfaces such as board/table, with visible alternatives. Navigation is keyboard accessible; mobile drawer traps focus and returns it when closed.

```text
+----------------------+----------------------------------------------------+
| MileTrack / Workspace| Breadcrumbs       Search*   Notifications*  User |
+----------------------+----------------------------------------------------+
| My Work              | Page title                 [Primary action]      |
| Projects             | Context / subtitle / status                        |
| Time*                | Tabs or view switch     Filters     Sort          |
| Resources*           +----------------------------------------------------+
| Approvals*           |                                                    |
| Reports*             | Main content: list / board / form / dashboard     |
|                      |                                                    |
| Administration       |                                                    |
| Settings             |                                                    |
+----------------------+----------------------------------------------------+
* Show only when feature is implemented and user is authorized.
```

Phase 2 shell: Workspace switcher, Home/My Work placeholder only if useful, workspace administration (members, roles and settings), user profile/logout. Phase 3 adds Projects and project views; Phase 4 adds Time/Resources; Phase 5 adds Approvals/Notifications; Phase 6 adds Reports. Later modules should remain hidden or explicitly unavailable; avoid dead-end menu items. Global search and keyboard shortcuts are later improvements. Do not display cross-workspace counts or data in switcher. Preserve navigation state only when scope is still authorized. Use stable route links for shareable work views; no secrets in URLs.

## 4. Page templates

| Template | Structure | Key behavior |
|---|---|---|
| Auth | Compact branded card, email/password or approved SSO, error and recovery links | Only show supported auth flows; generic invalid-credential errors; no public self-registration if invite-only |
| Workspace settings | Breadcrumb, workspace title, tabs, forms | Role-gated; audit-sensitive confirmations; no silent saves of permissions |
| Members & roles | Search/filter, table, Invite action, status, role chips, detail dialog | Confirm privilege changes; show effective scope; prevent last-admin removal |
| Project directory | Title, filter bar, list/cards, create project | Show authorized projects only, archive instead of hard delete |
| Project detail | Project header, metadata, Overview/List/Board tabs; later Backlog/Calendar/Timeline | Shared data source for views, preserve URL-safe filters |
| Work item | ID/title, status, priority, assignee, dates, parent, effort; activity/comments panel | Field-level capabilities, save feedback, version conflict recovery |
| Timesheet | Period selector, status, daily entries, totals, submit | Clearly distinguish draft/submitted/approved; prevent editing locked entries |
| Resources | Period selector, availability vs allocated/actual effort, data table | Show units and capacity denominator; identify over-allocation with labels |
| Approvals | Assigned queue, request detail, route history, approve/reject | Decision confirmation, reason per policy, duplicate-submit prevention |
| Dashboard | KPI cards, trends, grouped tables, period/filter | Denominators, freshness, scoped metrics; distinguish zero from unavailable |

## 5. Components and interaction contracts

| Component | Variants / rules |
|---|---|
| Button | Primary (one dominant action per section), secondary, ghost, destructive; clear verbs; disabled while submitting; accessible loading state |
| Input / select / date picker | Visible label, hint, required marker, inline error, keyboard support; preserve entered values on validation failure |
| Modal / drawer | Focus management, Escape unless blocking safe completion, explicit cancel, confirmation for destructive changes; full screen on narrow device |
| Table | Accessible header/sort state, pagination, loading skeleton, filters, empty/error state; bounded columns and overflow; no unbounded query |
| Status chip | Text + semantic color; stable reporting category separate from configurable workflow name; do not use for headings |
| Avatar | Initials fallback, approved image if available; accessible name; no public employee image links |
| Toast | Brief success or retryable error, no secrets; inline form errors remain visible; announce to assistive technology |
| Empty state | Explain no records vs filtered no results vs lack of access; authorized next action only |
| Loading | Skeleton for initial layout, local spinner for action, avoid whole-page blocking on small updates; prevent duplicate writes |
| Error state | Explain recoverable next action; retry without duplicate submission; safe correlation ID if supplied |
| Confirmation | Name target, consequence and cancel/confirm; archive language distinct from delete; never rely on button color alone |

Use frontend capability flags for affordance; backend always reauthorizes. Disabled action may include a useful reason only when revealing that reason does not expose forbidden records. Hide unavailable privileged navigation. Preserve input and allow refresh/retry for conflict, avoid silent overwrite. No optimistic success for approvals or privilege changes. Never display raw server errors, connection strings or tokens.

## 6. Work management patterns (Phase 3)

Proposed initial default status names: Backlog, To Do, In Progress, Done, Canceled; reporting categories follow DATABASE.md. Workspace/project customization and valid transitions are server-controlled. A board column is a workflow status, not a separate task database. Example priority labels: Low, Medium, High, Urgent (pending approval); use label and icon. Cards show work ID, title, type, priority, assignee and due date if set, with optional effort. Avoid displaying unrelated employee details.

Board: horizontally scrollable bounded columns, clear counts and empty columns, drag-and-drop only where authorized, keyboard/menu alternative to move status. On invalid move, restore previous state and show explanation. On version conflict, reload authoritative record and allow retry. Filters (assignee, type, status, priority, search) must be server-scoped. Never hide moved tasks without explaining active filter. List view supports same records, status and filters; refresh should preserve committed changes. Hierarchy display uses indentation and expandable rows with breadcrumbs; parent choices restricted by approved parent matrix. Sprint optional, not mandatory navigation hierarchy. No drag-and-drop library selection until existing package inventory and compatibility checked.

## 7. Reporting and time semantics

Use display labels `Planned Mandays`, `Consumed Mandays`, `Remaining Mandays`, with clear eligibility/rounding policy. Render duration as `h m` or `HH:mm`, numeric mandays with consistent display precision (proposed 2 decimals), preserve exact source minutes. Negative remaining shows overrun, not zero; missing values show em dash with explanation. Use timezone-aware formatting for timestamps and business-date semantics for due dates; default `Asia/Jakarta` proposed for workspace, configurable pending policy. Use explicit period ranges and units on charts. Provide table/text alternatives to charts. Executive aggregate views must not reveal unauthorized detail via tooltips, drilldowns or export.

## 8. Accessibility and responsive acceptance

| Test ID | Verification |
|---|---|
| UX-01 | 360px, 768px, 1024px and 1440px widths: shell usable, no clipped primary actions or unintended page scroll |
| UX-02 | Navigate auth, menus, workspace switcher, table, dialog and task status change with keyboard only; visible focus and sensible order |
| UX-03 | Inputs have programmatic labels, validation announced, icon-only actions named; dialog returns focus |
| UX-04 | Verify actual text/control contrast in supported themes; status/priority/error not conveyed by color alone |
| UX-05 | Loading, empty, filtered-empty, forbidden and server failure render appropriate safe states |
| UX-06 | Form validation preserves input; duplicate submit blocked; conflict does not silently overwrite |
| UX-07 | Member/admin/executive menus and action affordances reflect scope; server still rejects forged calls |
| UX-08 | Board and list reconcile after refresh; denied transition restores state; accessible non-drag alternative |
| UX-09 | Browser zoom to 200% and reduced-motion setting remain usable; touch actions have comfortable targets |
| UX-10 | Time/report units, negative overrun, unknown metrics and timezone formatting match approved policy |

Use manual keyboard/screen-reader checks and automated accessibility/E2E tooling where supported. Test with synthetic data including long titles, no assignee, empty workspace, many records and slow/failing requests. These are planned acceptance tests, not passed tests.

## 9. Implementation sequence

1. Inspect starter manifests, actual `resources/` tree, auth/routes and AGENTS.md/CLAUDE.md. Identify existing tokens, component library and scripts; do not replace starter blindly.
2. Define semantic variables and reusable primitives; build app shell with synthetic or empty data, preserving welcome/auth behavior until verified. Light mode and responsive navigation first.
3. Implement identity/workspace pages with real authorized backend flows and tests. Avoid fake buttons and hardcoded demo data in operational views.
4. Add project list/detail and work views only after schema, role and hierarchy gates. Then time, approval and dashboards in roadmap order.
5. Add dark mode, PWA installability, personalization and global search only after scope/compatibility review. Offline mutation is out of baseline; never cache private authenticated pages/data by default in a service worker.

Proposed decisions requiring review: visual identity/logo and accent palette, English vs localized UI, compact density, initial navigation labels, default workflow/priority labels, project member creation policy, dark mode and PWA scope. Confirm with product owner before broad component rollout. No code, dependency, migration or live application has been changed by this document.
