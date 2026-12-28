# Roadmap

This roadmap separates the full project vision from the proposed first-release boundary. Dates and delivery estimates are intentionally not invented.

## Foundation

- [x] Establish the project name and initial concept.
- [x] Identify the ten overall feature categories.
- [x] Record confirmed account, community, discussion, private-group, resource and search behaviour.
- [x] Inspect the college-provided ten Markdown templates.
- [ ] Validate the problem hypothesis with intended students and record evidence.
- [ ] Review and approve the proposed functional requirements and NFR targets.
- [ ] Confirm the first-release MoSCoW boundary.
- [ ] Approve or revise the technology comparisons and proposed stack.
- [ ] Review the architecture, data model, access rules and deletion policy.
- [ ] Create the required local Git commit after reviewing the staged list.

## First release

**Smallest complete journey:** A student registers and verifies an email address, completes a profile, discovers/creates a community, requests membership, receives approval, creates a discussion or question, shares a resource with the correct visibility, and another authorised student finds and accesses it.

Proposed Must scope and proof:

- **Identity and profile:** Registration, email verification, sign-in/out and profile management. Demonstrate a valid registration, an invalid/duplicate registration and an unverified account being denied protected actions.
- **Communities:** Create, preview, request to join, approve/reject, invite, leave and administer. Demonstrate that a non-member cannot read member-only content.
- **Discussions and Q&A:** Public/community posts, questions, answers, likes, comments, sharing, owner edits/deletes and reports. Demonstrate scope restrictions and ownership checks.
- **Private groups:** Private creation, membership administration, text messaging and file sharing. Demonstrate that a non-member cannot access a group by changing a URL or identifier.
- **Resources:** Public/community/private-group upload, authorised download, owner edit/delete and reporting. Demonstrate denied access to a private resource.
- **Search:** Search students, communities, public/community discussions, authorised resources and groups the student belongs to. Demonstrate that private names, titles and snippets are not leaked.

## Later versions

These feature categories remain part of the overall StudyCircle plan. Their detailed behaviour is proposed and must be confirmed before implementation.

- **Group project collaboration:** Private-group project workspace, shared project information and member collaboration.
- **Task and assignment management:** Create tasks, assign them to group members, set due dates/priority/status and track completion. Confirm whether attachments and comments are required.
- **Study group scheduling:** Create sessions, invite participants, record RSVP and show upcoming sessions. Confirm location/meeting-link and reminder requirements.
- **Notifications:** Start with in-app notifications for relevant invitations, membership changes, messages, tasks and sessions. Confirm preferences and whether email notifications are required.
- **Personal academic dashboard:** Summarise communities, recent activity, tasks and upcoming sessions. Confirm exact widgets.
- **Could-have improvements:** Search filters, activity history, recurring sessions, notification preferences and richer dashboard analytics.

## Explicitly excluded from current scope

- Voice and video calls.
- Replies to individual chat messages.
- Message read receipts.
- Accepted-answer/correct-answer marking.
- Per-resource download-disable controls.
- College-email-only verification.

## Completion criteria

A feature is complete only when:
- Its requirement ID is implemented.
- Its successful acceptance test passes.
- Relevant invalid-input and permission-denied tests pass.
- Data persists correctly after reload/restart where applicable.
- The feature is demonstrated in the intended environment.
- Known limitations are documented.
- Progress is updated with actual evidence.

A document, mock-up or planned design alone does not count as a working feature.
