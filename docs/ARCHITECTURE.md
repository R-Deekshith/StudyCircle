# Architecture and data

## Status

This is a proposed design for the planning stage. No application components, APIs, database tables or deployment services have been created or tested.

## User journey

**Core success journey:** A student registers with email/password, verifies the email, completes a profile, finds a subject community, requests membership, receives approval, creates a community question, and shares a resource with that community. Another member can find the question/resource and access it. The API checks the student's identity and current community membership at each protected step.

## Conceptual architecture

```mermaid
flowchart TD
    U[Student browser] --> CF[Cloudflare Pages: React frontend]
    U --> FA[Firebase Authentication]
    U -->|HTTPS API + Firebase ID token| API[Render: Node.js / Express API]
    API -->|verify ID token| FA
    API --> PR[Prisma ORM]
    PR --> DB[(Supabase PostgreSQL)]
    API -->|authorise then create signed URL| ST[Supabase Storage: private bucket]
    U <-->|authenticated Socket.IO connection| API
    API -->|persist before broadcast| DB
```

The diagram shows proposed providers, not a deployment. The final hosting decision depends on free-tier signup and quota checks at deployment time.

## Request path

1. **Client:** React screens collect input and show loading, empty, success and error states. The browser signs in through Firebase Authentication and obtains an ID token.
2. **API identity:** The browser sends the ID token in the HTTPS Authorization header. Express verifies the token with the Firebase Admin SDK and derives the authenticated Firebase UID. The API must not trust a user ID or role supplied in the request body.
3. **Business rules:** Express validates the request, loads the relevant profile/membership/ownership data and checks permissions before accessing protected records.
4. **Storage:** Prisma reads/writes Supabase PostgreSQL. For files, the API checks access and ownership before creating a short-lived signed URL for a private Storage object. The Supabase secret/service key stays on the server.
5. **Response:** The API returns only fields the caller is allowed to see. Failed writes return an error; the UI must not display a false success state.
6. **Messaging:** Socket.IO connections authenticate using a Firebase ID token. The server verifies identity and group membership before joining a group room. A message is saved in PostgreSQL before it is broadcast. Clients reconnect and reload persisted history after a dropped connection.

## Data model

The Firebase UID is the proposed stable identifier for the student profile. PostgreSQL stores application profile and collaboration data; it does not store passwords.

| Entity | Primary key | Foreign keys | Important constraints |
|---|---|---|---|
| users | firebase_uid (text) | — | email unique; email_verified; profile fields; timestamps |
| communities | id (UUID) | creator_uid → users | name, subject/category and description; creator is original admin |
| community_memberships | id (UUID) | community_id, user_uid | unique community/user pair; role and membership status constrained |
| community_invites | id (UUID) | community_id, invited_user_uid, invited_by_uid | invite status and expiry |
| posts | id (UUID) | author_uid; optional community_id | scope is public or community; community_id required for community scope |
| comments | id (UUID) | post_id, author_uid | post must be accessible to commenter |
| answers | id (UUID) | question_post_id, author_uid | question reference and scope must be valid |
| post_likes | id (UUID) | post_id, user_uid | unique post/user pair |
| reports | id (UUID) | reporter_uid; target reference | target type, reason, status and review metadata |
| private_groups | id (UUID) | creator_uid → users | private by default |
| private_group_memberships | id (UUID) | group_id, user_uid | unique group/user pair; role/status constrained |
| private_group_invites | id (UUID) | group_id, invited_user_uid, invited_by_uid | invite status and expiry |
| messages | id (UUID) | group_id, sender_uid | message text/file metadata; no reply-to or read-receipt fields required |
| resources | id (UUID) | owner_uid; optional community_id/group_id | exactly one valid visibility scope; storage path unique |
| projects | id (UUID) | group_id, creator_uid | proposed; visible only to group members |
| tasks | id (UUID) | project_id, creator_uid | proposed; status, priority and due date |
| task_assignees | id (UUID) | task_id, user_uid | proposed; unique task/user pair; assignee must be group member |
| study_sessions | id (UUID) | creator_uid; optional group_id | proposed; start time before end time |
| study_session_participants | id (UUID) | session_id, user_uid | proposed; unique session/user pair |
| notifications | id (UUID) | recipient_uid; optional actor_uid | proposed; type, read state and creation time |

## Relationships and consistency

- One user can create many communities, posts, private groups, resources, tasks and study sessions.
- A community has many memberships, posts, invitations and resources.
- A private group has many memberships, messages, invitations, resources and (proposed) project workspaces.
- A post has many comments, answers where it is a question, likes and reports.
- A project has many tasks; a task can have multiple assignees.
- A study session can have multiple participants.
- A user has many notifications.
- Enforce unique constraints for membership pairs, invitations where applicable, likes, task assignments and session participants.
- Use database transactions for multi-row operations such as approving a membership request and creating membership, removing a member and invalidating their access, or saving a message and its related file metadata.
- Use indexes on foreign keys and common search fields. Add full-text search only after measuring the initial search approach.

## Access and privacy rules

- **Public:** visible to registered students. Do not assume anonymous visitors can read all public posts unless that is explicitly approved.
- **Community:** only active members of the matching community can read or create member content. Administrators can perform the agreed moderation actions.
- **Private group:** only current group members can read group metadata, messages, files and group resources. Administrators can manage membership and settings.
- **Ownership:** a student can edit/delete their own profile, posts, comments, messages and resources, subject to moderation rules.
- **Creator protection:** another administrator cannot remove or demote the original creator. If the creator leaves, remaining admins continue. The no-admin succession case remains open.
- **Search:** apply the same permission checks before returning a result, title, filename, snippet or count. Do not fetch private rows and rely on the UI to hide them.
- **Files:** use private buckets. Supabase private-bucket downloads require authorised access or a time-limited signed URL. The Express API must check the application's Firebase identity and PostgreSQL membership before creating the URL. Never put the Supabase service key in the browser.
- **Account deletion:** final cascade/anonymisation policy is open. Before implementation, decide how authored public posts, private messages, reports, resources and audit history are handled. Do not run destructive deletion until this policy is approved.

## Data lifecycle

- Store only profile data needed for the agreed profile: name, email, college, department, year and profile photo reference.
- Do not duplicate passwords in PostgreSQL.
- When a user leaves a community/group, revoke access immediately; retain historical content only according to the eventual deletion/moderation policy.
- When a resource is deleted, remove its database record and storage object. Handle partial failure so the UI does not report complete deletion if the file remains.
- Keep uploaded files in private storage. A signed URL grants temporary access and must be issued only after a fresh permission check.
- Free-tier database backups and recovery are limited. Maintain documented manual exports before important milestones; verify restore procedures before relying on them.

## User journey: successful path

1. Visitor opens StudyCircle and views a community description.
2. Visitor registers with name, email and password.
3. Firebase sends a verification email; the student completes verification.
4. Student completes the profile.
5. Student searches for a subject community and submits a join request.
6. Community administrator approves the request.
7. Student opens the community and creates a question.
8. Another member answers and the student uploads a resource with community-only visibility.
9. Another member searches for the resource, opens it and downloads it.
10. The API confirms membership before returning community content or a signed file URL.

## Failure and recovery journeys

### Failure 1 — Registration or verification fails

- **Condition:** Email is already registered, form data is invalid, the verification link is expired, or the provider rate limit is reached.
- **Expected behaviour:** Show a clear error; do not create duplicate accounts or mark an email verified without provider confirmation.
- **Recovery:** Correct invalid fields, sign in to an existing account, or request another verification email when the provider allows it.
- **Acceptance check:** An expired link does not grant verified access; duplicate registration does not create a second user.

### Failure 2 — Community join request is denied or access is revoked

- **Condition:** An administrator rejects a request or removes a member.
- **Expected behaviour:** Update membership status; block subsequent member-only API requests and search results.
- **Recovery:** Show the membership state and allow the student to follow the configured re-request rule.
- **Acceptance check:** A former/non-member cannot read community posts or download community resources by using a previously copied URL.

### Failure 3 — Resource upload fails

- **Condition:** File type/size is rejected, network upload fails, or Storage is unavailable.
- **Expected behaviour:** Show the reason where known; do not publish a resource record pointing to a missing file.
- **Recovery:** Retry with a valid file or retry after the provider recovers.
- **Acceptance check:** No incomplete resource appears in search after a failed upload.

### Failure 4 — Private resource access is attempted by a non-member

- **Condition:** A user guesses a resource ID or copies a private URL.
- **Expected behaviour:** API denies access and does not return private metadata or create a signed URL.
- **Recovery:** The user requests membership through the normal group/community flow.
- **Acceptance check:** Direct API and URL tests fail for non-members and pass for authorised members.

### Failure 5 — Database or API is temporarily unavailable

- **Condition:** The backend sleeps, restarts, or cannot reach PostgreSQL.
- **Expected behaviour:** UI shows a retryable error; no fake success is displayed; no unpersisted message is broadcast.
- **Recovery:** Reconnect, retry idempotently where safe, and reload persisted data after service recovery.
- **Acceptance check:** Simulated database failure returns an error and leaves no partial operation.

## Architecture verification still required

- Confirm that Firebase token verification works from the deployed Express service.
- Confirm Prisma can connect to the selected Supabase Postgres pooler and run migrations using the appropriate direct connection.
- Verify private Storage signed URLs and access checks with Firebase-authenticated users.
- Test Socket.IO authentication, membership enforcement, reconnect behaviour and Render idle sleep.
- Verify provider quotas and file-size limits on the actual free accounts before deployment.
