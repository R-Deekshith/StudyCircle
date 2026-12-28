# Requirements

## Problem

**Intended user:** College students.

**Current workaround (hypothesis):** Students may use separate applications for academic discussions, notes, group chats, project coordination and study planning.

**Impact (not yet validated):** Information may be scattered, resources may be difficult to find again, and group work may be harder to coordinate.

**Desired change:** Provide one organised student platform for academic communities, discussions, resource sharing and collaboration.

**Evidence status:** No student interviews, survey results or observed usage data have been provided. The problem statement is a hypothesis to validate, not a research finding. Before treating it as validated, speak to intended students and record their current tools, frequency of the problem and practical impact.

## Actors

| Actor | Permissions and responsibility |
|---|---|
| Visitor | Can view community descriptions before joining. Must register and verify email before using student features. |
| Registered student | Can manage own profile, create public content, join communities, participate where authorised, create private groups and search permitted content. |
| Community administrator | Has community-specific moderation and membership permissions. The creator is the original administrator. |
| Private-group administrator | Manages members, administrator roles and settings for that private group. |
| Platform moderator/administrator | **Proposed role.** Needed if reports are to be reviewed centrally. Responsibilities and appointment process remain open. |

## Functional requirements

Status labels: **Confirmed** means explicitly agreed in the project discussion. **Proposed** means a reasonable starting design that still needs owner review.

### Accounts and profiles

- **F01 — Register (confirmed).** As a visitor, I want to register with my name, email and password so I can use StudyCircle.
  - Given valid unused details, when I submit registration, then an account is created and email verification is initiated.
  - Failure: invalid details show field-level errors; an existing email produces an account-exists error; no second account is created.
- **F02 — Verify email (confirmed).** As a registered student, I want to verify my email so the platform can confirm control of the address.
  - Given an unverified account, when the student completes the valid verification link, then the identity provider reports the email as verified and the API permits verified-student actions.
  - Failure: expired/invalid links do not verify the account; the interface offers a retry path subject to provider rate limits.
- **F03 — Sign in and sign out (necessary supporting behaviour).** A verified student can sign in and sign out.
  - Given valid credentials, sign-in creates an authenticated session; invalid credentials do not reveal whether a password is correct.
  - Failure: expired or invalid tokens are rejected by the API.
- **F04 — Maintain profile (confirmed).** A student can store name, college, department, academic year and profile photo.
  - Given valid profile values, when saved, then the updated profile is returned.
  - Failure: invalid fields or an invalid image are rejected without partially updating the profile.
- **F05 — Edit own profile (confirmed).** A student can edit their own profile.
  - Given the authenticated owner, when they submit valid changes, then only their profile changes.
  - Failure: attempting to edit another student's profile is denied.
- **F06 — View student profiles (confirmed).** A student can view another student's permitted profile fields.
  - Given an existing student, when another signed-in student opens the profile, then the public profile fields are shown.
  - Failure: private/internal fields such as authentication credentials are never returned.

### Communities

- **F07 — Create subject community (confirmed).** Any registered student can create a subject-based community with a name, subject/category and description, and becomes its original administrator.
  - Given valid community details, when creation succeeds, then the community exists with its subject/category and description, and its creator has the original-admin role.
  - Failure: invalid or duplicate community data is rejected without creating a partial community.
- **F08 — Preview community (confirmed).** A visitor/student can view a community description before joining.
  - Given a community, when its description page is opened, then its description and join/request information are visible without exposing member-only posts.
  - Failure: private member content is not returned to a non-member.
- **F09 — Request membership (confirmed).** A student can request to join a community.
  - Given a non-member, when a join request is submitted, then a pending request is recorded.
  - Failure: an existing member cannot create a duplicate request; a rejected/removed user's next action follows the configured membership rule.
- **F10 — Review membership requests (confirmed).** A community administrator can approve or reject a request.
  - Given a pending request, when an authorised administrator chooses approve or reject, then membership status changes accordingly.
  - Failure: a non-admin cannot review requests; an already processed request cannot be processed twice.
- **F11 — Invite students (confirmed).** A community administrator or authorised existing member can invite a student.
  - Given a valid invite, when it is created, then the intended student receives an invitation record/notification and can accept or decline.
  - Failure: unauthorised users cannot invite; duplicate active invitations are handled without duplicate membership.
- **F12 — Leave community (confirmed).** A member can leave a community.
  - Given an active membership, when the student leaves, then member-only access is removed.
  - Failure: a former member cannot continue accessing member-only content through an old URL.
- **F13 — Manage community (confirmed).** Administrators can remove members, pin important posts, remove inappropriate community posts and update community settings.
  - Given an authorised administrator, when an allowed management action is completed, then the change is persisted and reflected to members.
  - Failure: ordinary members cannot perform admin actions; an admin cannot remove/demote the original creator.
- **F14 — Manage administrators (confirmed).** Administrators can appoint additional administrators and remove another administrator's admin privileges, subject to creator protection.
  - Given an authorised admin action, when another member is promoted/demoted, then the role changes and is audited.
  - Failure: the original creator cannot be demoted or removed by another admin. If the creator leaves and no other admin remains, the succession rule is unresolved and must be decided before implementation.

### Discussions and questions

- **F15 — Create public discussion (confirmed).** Any registered student can create a public academic post.
  - Given valid post content, when submitted, then the post is visible to registered students.
  - Failure: empty or invalid content is rejected; an unauthenticated visitor cannot publish.
- **F16 — Create community discussion (confirmed).** An active community member can create a post in that community.
  - Given active membership, when a post is submitted, then it is visible to authorised community members.
  - Failure: a non-member cannot create or retrieve community-only content.
- **F17 — Ask and answer questions (confirmed).** Students can create academic questions and submit answers.
  - Given a valid question or answer, when submitted, then it is stored and displayed in its permitted scope.
  - Failure: invalid content is rejected; a user without scope access cannot read or answer a restricted question.
- **F18 — Interact with posts (confirmed).** Students can like, comment on and share posts.
  - Given an accessible post, when an interaction is submitted, then the interaction is stored once and the displayed count/list updates.
  - Failure: duplicate likes do not create duplicate records; comments on inaccessible posts are denied.
- **F19 — Edit/delete own content (confirmed).** Students can edit/delete their own posts and comments.
  - Given ownership, when the author edits or deletes, then the change is persisted.
  - Failure: another student cannot edit/delete the content; community-admin removal remains a separate moderation permission.
- **F20 — Report content (confirmed).** Students can report posts, comments and answers.
  - Given accessible content and a valid reason, when a report is submitted, then a report record is created.
  - Failure: duplicate/repeated submissions are rate-limited or safely handled; the reporter cannot alter another user's report.
  - Open decision: who reviews reports, what statuses exist and how outcomes are communicated.

### Private groups and messaging

- **F21 — Create private group (confirmed).** A student can create a private group for project/study collaboration.
  - Given valid group details, when created, then the group is private and the creator becomes its administrator.
  - Failure: invalid details do not create a group.
- **F22 — Control group membership (confirmed).** Only invited or approved members can enter a private group.
  - Given a non-member, when they attempt to open group content, then access is denied and private metadata/content is not disclosed.
  - Failure: changing an ID or URL does not bypass membership checks.
- **F23 — Administer private group (confirmed).** Group administrators can manage members, administrator roles and group settings using the agreed WhatsApp-style group-management behaviour.
  - Given an authorised group admin, when a membership/role/settings action is completed, then the new state is persisted.
  - Failure: ordinary members cannot administer the group; creator-protection and succession details must be applied consistently with the agreed group rules.
- **F24 — Send text messages (confirmed).** Current group members can exchange text messages.
  - Given a current member and valid message text, when sent, then the message is saved and delivered to authorised group members.
  - Failure: non-members cannot send or retrieve messages; a failed database write is not broadcast as a successful message.
- **F25 — Share group files (confirmed).** Current group members can share images, documents and other permitted files.
  - Given a current member and a valid file, when uploaded, then file metadata and a protected storage object are associated with the group.
  - Failure: disallowed or oversized files are rejected; non-members cannot download the object.
- **F26 — Edit/delete own messages (confirmed).** A student can edit/delete their own messages.
  - Given message ownership, when edited/deleted, then the persisted message reflects the change.
  - Failure: another member cannot edit/delete the message.
- **F27 — Excluded chat functions (confirmed).** Message replies, read receipts and voice/video calls are not required. Do not add them to V1 without a scope decision.

### Notes and resources

- **F28 — Upload resource (confirmed).** A student can upload academic notes/resources and choose public, community or private-group scope.
  - Given valid file metadata and access scope, when upload completes, then a resource record and storage object are created.
  - Failure: invalid scope, unsupported file or failed upload creates no visible resource record.
- **F29 — Enforce resource scope (confirmed).** Public resources are accessible to registered students; community resources to active members of that community; private-group resources to current group members.
  - Given an unauthorised student, when they request resource metadata or a download, then the API denies access.
  - Failure: guessing a storage path or reusing an expired/unauthorised URL does not expose a private file.
- **F30 — Download resource (confirmed).** Students can download any resource they are authorised to access.
  - Given valid access, when download is requested, then the system provides the file.
  - Failure: unauthorised requests are denied. Per-resource download-disable settings are not required.
- **F31 — Manage own resource (confirmed).** Students can edit/delete their own resource metadata and upload.
  - Given ownership, when edited/deleted, then the change is persisted and the storage object is handled consistently.
  - Failure: another student cannot modify or delete the resource.
- **F32 — Report resource (confirmed).** Students can report incorrect or inappropriate resources.
  - Given a valid report, when submitted, then a report record is created for review.
  - Failure: unauthorised or malformed reports are rejected.

### Group projects, tasks, scheduling, notifications and dashboard

The ten feature categories are part of the overall project plan. The following detailed behaviours are **proposed**, not yet confirmed by the project owner.

- **F33 — Project workspace (proposed).** A private group can organise a shared project with a title and description.
  - Given a current group member, when a project is created, then it is visible only to that group.
  - Failure: a non-member cannot view or change the project.
- **F34 — Tasks (proposed).** Group members can create tasks with a title, description, due date, priority and status.
  - Given valid task details, when saved, then the task appears in the group's task list.
  - Failure: invalid dates or missing required fields are rejected.
- **F35 — Task assignment (proposed).** A task can be assigned to one or more current group members.
  - Given an active group member, when assigned, then the assignee is recorded.
  - Failure: users outside the group cannot be assigned.
- **F36 — Study sessions (proposed).** A student can schedule a study session with a subject/title, start/end time and group or invited participants.
  - Given valid future times, when saved, then the session appears to authorised participants.
  - Failure: invalid time ranges are rejected; private sessions are not visible to outsiders.
- **F37 — In-app notifications (proposed).** The system can notify students about relevant membership requests/invitations, group messages, task changes and study-session updates.
  - Given a supported event, when it occurs, then an in-app notification is created for the intended recipient.
  - Failure: notification delivery failure must not undo the underlying action.
- **F38 — Academic dashboard (proposed).** A student dashboard can summarise memberships, recent activity, assigned tasks and upcoming study sessions.
  - Given a signed-in student, when the dashboard loads, then it displays only that student's permitted information.
  - Failure: one student's dashboard must never include another student's private data.

### Search

- **F39 — Search students (confirmed).** Students can search for other student profiles.
  - Given a query, when searched, then matching permitted profiles are returned.
  - Failure: private/internal profile fields are not included.
- **F40 — Search communities (confirmed).** Students can search communities and view their descriptions.
  - Given a query, when searched, then matching communities are returned.
  - Failure: private member content is not exposed in results.
- **F41 — Search discussions/questions (confirmed).** Students can search public and community discussions/questions they can access.
  - Given a query, when searched, then only public or authorised community content is returned.
  - Failure: non-member community content is excluded.
- **F42 — Search resources (confirmed).** Students can search resources they are authorised to access.
  - Given a query, when searched, then only accessible resource metadata is returned.
  - Failure: private resource titles, filenames and snippets are not leaked.
- **F43 — Search private groups (confirmed).** Students can find private groups they belong to.
  - Given a current group member, when searching, then their groups can be returned.
  - Failure: non-members cannot discover private group names, members or content.

## Quality and access

Targets below are proposed acceptance targets for a small academic pilot, not measured results or service guarantees. Review them after the first prototype and before claiming compliance.

- **N01 — API responsiveness:** For normal authenticated read requests, target p95 response time below 1.5 seconds under 25 concurrent simulated users and a documented test dataset. Exclude cold-start time and external email delivery; record both separately.
- **N02 — Cold-start behaviour:** On the proposed free Render API, measure at least 10 idle-to-first-request cycles. Target a successful response within 120 seconds after the service has slept. If this is not met, document the actual result; do not claim always-on availability.
- **N03 — Access control:** All automated tests for unauthorised access to private groups, community-only content and private resources must pass before a release. Test direct API requests, not only UI visibility.
- **N04 — File limits:** Proposed application upload cap: 20 MB per file, subject to the selected storage configuration. Supabase Free currently permits a global maximum of 50 MB per file; keep the application cap below the provider limit.
- **N05 — Browser support:** Test the current and previous major versions of Chrome, Edge, Firefox and Safari where available, plus responsive layouts at mobile and desktop widths.
- **N06 — Accessibility:** Target WCAG 2.2 AA for core journeys. Verify keyboard operation, visible focus, form labels, contrast and automated accessibility checks; do not claim full conformance without an audit.
- **N07 — Data integrity:** Operations that change related records (for example, membership approval and membership creation) must be transactional. Verify rollback on simulated failure.
- **N08 — Maintainability:** Keep frontend, API, identity verification, database access and file storage responsibilities separated. Add automated tests for each Must requirement before marking it complete.
- **N09 — Privacy:** Do not return private data in search, logs, public URLs or error responses. Verify with negative permission tests.
- **N10 — Cost:** The planned configuration must remain within provider free allowances. Review usage before each milestone. If a feature requires a paid tier, defer or redesign it rather than silently incur a charge.

## Access rules

| Data/action | Visitor | Registered student | Community member | Community admin | Private-group member/admin |
|---|---|---|---|---|---|
| Community description | View | View | View | View/manage | View |
| Public post/question | No publishing; public preview rules to be finalised | Read/create/interact | Read/create/interact | Read/create/interact | Read/create/interact |
| Community post/question | No | No unless member | Read/create/interact | Read/create/moderate | No unless member |
| Community membership requests | No | Request/invite where allowed | Leave/invite where allowed | Review/manage | No |
| Private-group messages/files | No | No unless member | No unless member | No unless member | Read/send; admins manage group |
| Public resource | No account access assumed | Read/download | Read/download | Read/download | Read/download |
| Community resource | No | No unless member | Read/download | Read/download/moderate | No unless member |
| Private-group resource | No | No unless member | No unless member | No unless member | Read/download |

All permission checks must be enforced by the API. A frontend-hidden button is not an access-control mechanism.

## Scope

### Required for the overall project

All ten feature categories listed in `README.md` are part of the overall project plan.

### Proposed first-release boundary (MoSCoW)

- **Must:** email/password registration and verification; profiles; community creation/join requests/admin; public and community discussions/questions/answers; likes/comments/shares; basic private groups with text/file messaging; public/community/private resource sharing with permission checks; search across the five confirmed categories with access filtering.
- **Should:** basic group project workspaces and task management; basic study-session scheduling; in-app notifications; a basic academic dashboard. These remain part of the overall plan but are deferred until the core Must journey is stable.
- **Could:** advanced search filters, notification preferences, activity history/analytics, recurring study sessions and richer project views.
- **Won't in the current scope:** voice/video calls, message replies, read receipts, accepted-answer marking and per-resource download-disable controls.

## Open decisions and assumptions

- Task assignment, attachments, task status/priority and deadlines are proposed until confirmed.
- Study-session invitations, RSVP, location/meeting links and reminders are proposed.
- Notification events and preferences are not finalised; in-app notifications are the proposed starting point.
- Dashboard widgets are proposed.
- Report review roles and workflow are not finalised.
- Blocking and account deletion/deactivation rules are not finalised. Before implementation, define how personal data, public content, messages and uploaded files are handled when an account is deleted.
- If the original community creator leaves and no administrator remains, the succession rule needs a decision.
- "WhatsApp-style" is a behavioural reference for group administration, not a claim that WhatsApp's full policies or product implementation are being copied.
