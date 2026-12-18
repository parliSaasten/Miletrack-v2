# MileTrack 2.0 — Roles & Permission Matrix

Version: 0.1.0 | Date: 2026-12-18 | Status: Proposed baseline, pending product-owner approval

Companions: `../PROJECT.md`, `PRD.md` (ID-01/02, WS-01/02, AU-01, PM-01, WM-01–07, TM-01/02, RM-01–03, AP-01/02, NT-01, AT-01, RP-01/02), `ARCHITECTURE.md`, `DATABASE.md`. This is a policy design, not implemented access control. Preserve actual Laravel Rust conventions after inspecting starter code.

## 1. Identity and scope

- A user is a global identity. An active `workspace_memberships` record links the user to a workspace. Workspace is the primary tenant boundary; one user may belong to multiple workspaces (proposed).
- Workspace roles are assigned through `membership_roles` and resolve to a system-controlled catalog in `permissions` via `role_permissions`. A workspace role does not implicitly confer project membership.
- Project responsibilities are stored on `project_members.responsibility`, with active membership in the same workspace. Proposed values: `project_manager` and `project_member`.
- Approver is a runtime assignment to an active `approval_assignments` record, not an unrestricted global administrator role. Executive access is a scoped read-only permission bundle; it does not grant individual time logs or access to every project.
- No global support/admin bypass in the first release. Workspace creation proposed to be provisioned by an authorized operator via a reviewed bootstrap path; no public self-service creation until approved. Do not implement a hard-coded email or universal superuser.

## 2. Proposed built-in workspace roles

| Key | Display name | Responsibilities | Explicit boundaries |
|---|---|---|---|
| administrator | Administrator | Workspace settings, membership, invitations, role assignments, project provisioning, governance | No implicit read/write of private project content or approval decisions; no cross-workspace access |
| project_manager | Project Manager | Eligible for project provisioning and managing projects where assigned manager responsibility | Cannot manage workspace roles or other managers' projects by default |
| member | Member | Participate in assigned projects, collaborate, log own time | No workspace administration, arbitrary assignment, or approval rights |
| executive_viewer | Executive Viewer (proposed optional bundle) | Authorized aggregated workspace reports | Read-only; no raw employee records, unrestricted exports or project details without separate membership |

All active memberships receive basic self-service (own profile, own notifications, workspace context). Administrator/PM may also receive project responsibility as needed. Multiple roles per membership combine allowed permissions, but hard scope/ownership/state rules always apply. No explicit deny grants in v1; default deny for ungranted actions. Role grants and membership changes must take effect on subsequent protected requests; avoid long-lived stale claims.

## 3. Matrix legend and interpretation

`W` = current workspace only; `P` = current project only with active project membership; `O` = own records only, with all applicable project/workspace checks; `M` = assigned project manager responsibility required; `A` = active assigned approver at current stage, safe request-specific view only; `G` = approved workspace aggregate only; `—` = denied by default. `P/M` means project membership plus manager responsibility, not an either/or rule. Project columns also require an active workspace membership. Administrator actions are explicit grants, not a bypass. Effective permission = workspace-role grant (or approved base membership grant), relevant scope, responsibility/ownership/assignment and record-state conditions. For the matrix below, project-manager responsibility is eligible for scoped management only when the workspace role permits it (administrator or project_manager); ordinary members need an explicit authorized role change before receiving manager access. Project members can receive ordinary collaboration access regardless of admin/PM/member workspace role, if assigned and otherwise eligible. Executive-only members need an additional collaborating role for project access. Approver assignment requires an eligible active collaborating membership; no self-approval by default.

## 4. Workspace permissions (Phase 2)

| Stable permission key | Admin | PM | Member | Executive | Conditions |
|---|---|---|---|---|---|
| workspace.view | W | W | W | W | Active membership; safe metadata only |
| workspace.update | W | — | — | — | Audit changes; immutable identifiers as appropriate |
| workspace.archive | W | — | — | — | Explicit confirmation, no orphaned active records; restoration policy pending |
| member.directory.read | W | W | W | — | Basic directory fields only; no secrets/private HR fields |
| member.invite | W | — | — | — | One-use expiring hashed token, normalized email |
| member.manage | W | — | — | — | Activate/deactivate; no deletion of historical records |
| role.read | W | — | — | — | Own effective permissions may be shown separately |
| role.assign | W | — | — | — | Scope and privilege ceiling; protect last administrator |
| role.manage | W | — | — | — | P1 custom roles; system permission catalog immutable by UI |
| audit.workspace.read | W | — | — | — | Workspace governance events only; project-sensitive payload separately scoped |
| profile.self.update | O | O | O | O | Identity changes follow verified auth policy |
| notification.self.read | O | O | O | O | Recipient scope; recheck deep-link access |
| notification.self.update | O | O | O | O | Read/unread only |

Invitation acceptance must not grant permissions from client-supplied role IDs. Existing identity may be linked only after verified identity matching. Deactivation must revoke applicable workspace/project access and outstanding privileged actions; preserve authorship and audit. Role assignment cannot target another workspace, escalate beyond the actor's delegable grants, or remove the last active administrator. Prevent last-admin race using transaction and appropriate locking. Bootstrap first admin via explicitly approved controlled process. Custom role editing deferred until base role tests pass.

## 5. Project and work permissions (Phase 3)

| Permission key | Admin | PM | Member | Executive | Conditions |
|---|---|---|---|---|---|
| project.create | W | W | — | — | Provisioning policy pending; atomically assign an eligible initial manager |
| project.view | P | P | P | — | No workspace-wide project content visibility by default |
| project.update | P/M | P/M | — | — | Project manager responsibility |
| project.archive | P/M | P/M | — | — | Confirm, protect active approvals/time records |
| project.members.manage | P/M | P/M | — | — | Same-workspace active memberships; eligible role for manager; protect last manager |
| work_item.view | P | P | P | — | Active project membership |
| work_item.create | P/M | P/M | — | — | Proposed conservative create policy; member task creation pending approval |
| work_item.update | P/M | P/M | O | — | O = assigned items; members may edit approved fields only (initially status via transition and description, subject to review) |
| work_item.assign | P/M | P/M | — | — | Assignee must be active project member |
| work_item.transition | P | P | O | — | Manager may transition any project item; non-manager only assigned items; evaluate workflow transition permission |
| work_item.reorder | P/M | P/M | — | — | Within allowed status/project; member drag allowed only for own permitted transition, with server-generated rank |
| work_item.archive | P/M | P/M | — | — | No destructive delete of referenced records |
| workflow.manage | P/M | P/M | — | — | Versioning, transition validation, safe status remap |
| sprint.manage | P/M | P/M | — | — | P1; same-project assignment and dates |
| comment.create | P | P | P | — | Authorized item view; active project |
| comment.update | O | O | O | — | Own comment, policy-defined edit window if adopted |
| attachment.upload | P | P | P | — | P1; file validation, size limits, scanning policy |
| attachment.download | P | P | P | — | Reauthorize each download; no public object keys |
| audit.project.read | P/M | P/M | — | — | Safe project events only |

In `work_item.update`, admin/PM without manager responsibility receive the same assigned-item field restrictions as Member if participating. In transitions, status category or UI drag/drop never replaces server enforcement. Manager edits use explicit field allowlists and expected version; members cannot change parent, assignee, planned effort, priority or dates by tampering with request bodies. No access to unassigned project items via direct ID if not a project member. Archive policy and manager reassignment workflow remain to be approved; no administrative rescue bypass until designed.

## 6. Time, resource, approval and reporting (Phases 4–6)

| Permission key | Admin | PM | Member | Executive | Conditions |
|---|---|---|---|---|---|
| time_entry.create | O | O | O | — | Eligible project/work item, date and duration validation |
| time_entry.update | O | O | O | — | Draft/returned entries only; approved records use correction workflow |
| time_entry.read_own | O | O | O | — | Own records only; historical visibility after removal needs review |
| time_entry.read_project | P/M | P/M | — | — | Project-scoped entries, minimum necessary detail |
| timesheet.submit | O | O | O | — | Own eligible timesheet, state/version checks |
| timesheet.read_own | O | O | O | — | No unrestricted full employee timesheet for managers |
| allocation.manage | P/M | P/M | — | — | Eligible project members, capacity policy and dates |
| allocation.read_own | O | O | O | — | Own allocations |
| allocation.read_project | P/M | P/M | — | — | Current project |
| approval.definition.manage | W | — | — | — | Version/publish audited; cannot alter submitted route |
| approval.request.read_own | O | O | O | — | Own requests and safe history |
| approval.assignment.read | A | A | A | — | Active assignment, only minimum needed request data |
| approval.assignment.decide | A | A | A | — | Active stage, assigned actor, no self-approval, valid state/version |
| automation.manage | W | — | — | — | P1; allowlisted actions and explicit service permissions |
| report.project.read | P/M | P/M | — | — | Reconcile only authorized project data |
| report.workspace.aggregate | G | — | — | G | Approved metrics, no unauthorized drill-down; suppress small groups if required |
| report.export | P/M | P/M | — | — | P1 explicit project export grant; aggregate exports need separate approval |

Own time-entry editing is not permission to edit another user's hours. Timesheet spanning several projects is not automatically visible to any one PM. Assigned approver access is purpose-limited, not blanket access to all referenced project content; resolve routing and authorized minimum fields before Phase 5. Approval assignment does not grant edit access to source records. Reject stale, repeated or out-of-order decisions and record audit history. Background jobs revalidate approved scope and use limited service permissions; do not run as arbitrary administrators.

## 7. Enforcement design

1. Authenticate with verified starter APIs; reject disabled identity.
2. Resolve workspace from route or trusted session and verify active membership. Treat client IDs as untrusted. Do not trust an arbitrary workspace header alone.
3. Resolve grant from stable key and role membership. Resolve project and active project responsibility for project operations; fetch objects using scoped query predicates.
4. Apply ownership, assignment, field-level, lifecycle, workflow and version constraints. Any failure denies the action. Use a consistent 404 for inaccessible scoped records where revealing existence is inappropriate, 403 for known scope but forbidden operation, and appropriate validation/conflict responses.
5. Validate input and enforce scoped FKs/transactions. Log safe audit event for sensitive changes. Return only authorized fields. Lists/counts/search/exports must use same filters; no client-only filtering.
6. Frontend receives minimal capability flags from backend for navigation/buttons; recheck at API/handler on every action. Notifications and signed attachment links require authorization and expiration as appropriate.

Database mapping: `workspace_memberships`, `roles`, `permissions`, `membership_roles`, `role_permissions`, `project_members`, `approval_assignments`, `audit_events` as in DATABASE.md. Grant keys here are proposed seed catalog, not executable SQL. Core implementation should first support fixed roles and tests; introduce editable custom roles only after privilege-boundary review. If PostgreSQL RLS is considered, test actual application role and pooled connection behavior first.

## 8. Authorization acceptance tests

| Test | Expected |
|---|---|
| AUTHZ-01 Anonymous protected route | Rejected or redirected to login; no business data |
| AUTHZ-02 Inactive member uses prior session | Workspace data inaccessible on subsequent request |
| AUTHZ-03 User in two workspaces switches context | Only authorized scoped records; role in A does not leak to B |
| AUTHZ-04 Forged cross-workspace project or parent ID | No read, mutation or existence leak; database scoped constraint rejects mismatched relation |
| AUTHZ-05 Admin not in project | Governance access only, no private project content |
| AUTHZ-06 PM attempts another project's settings | Denied even in same workspace |
| AUTHZ-07 Member modifies own permitted task fields | Allowed; invalid workflow or stale version rejected |
| AUTHZ-08 Member sends forbidden assignee/effort field | Rejected, no partial write |
| AUTHZ-09 Manager adds a member from another workspace | Rejected; no membership inserted |
| AUTHZ-10 Remove last admin/manager concurrently | Invariant preserved; no orphaned active workspace/project |
| AUTHZ-11 Role changed during session | New request uses updated permissions |
| AUTHZ-12 User attempts another member's time edit | Denied, no state change |
| AUTHZ-13 Assigned approver decides once | Valid decision applied once; duplicate, self or inactive stage denied |
| AUTHZ-14 Executive drills into individual records | Denied unless separately authorized; aggregate counts scoped |
| AUTHZ-15 Direct export/download/notification link | Same scope checks as normal UI; revoked membership denied |
| AUTHZ-16 Audit logs | Sensitive actions logged; no secrets, no unauthorized log access |
| AUTHZ-17 Hidden UI button manually invoked | Server denies forbidden operation |

Use synthetic fixtures in two workspaces, at least two projects in one workspace, assigned/unassigned members and an inactive member. Test both positive and negative results; verify no unauthorized DB mutation and no cross-tenant data in payloads, counts or exports. No real employee data during development.

## 9. Decisions to approve before coding

- Workspace bootstrap, creation, archival and member lifecycle; corporate SSO vs invite-only credentials.
- Role bundles, multi-role policy, eligible project managers, admin project visibility and manager recovery path.
- Whether project members may create work items, which own fields they may edit, and workflow transition/reorder policy.
- Executive aggregate visibility, employee privacy and export limits.
- Time eligibility, approver assignment, self-approval/delegation, escalation, quorum and resubmission.
- Audit retention and support/admin emergency procedure. Verify private repository, credential rotation and test database before real data.

Review and approve Phase 2 policy before core coding; Phase 3–6 permissions remain design proposals until their respective gates. Update PRD/DATABASE/ARCHITECTURE where decisions change. No role seed, API or database migration has been executed by this document.
