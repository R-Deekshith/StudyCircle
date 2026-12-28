# Project context

## Project identity

- Name: StudyCircle
- Tagline: Learn together. Grow together.
- Repository: https://github.com/R-Deekshith/StudyCircle
- Project type: Individual academic project
- Current stage: Foundation documentation; no application code has been implemented.

## Users and problem

StudyCircle is intended for college students who need a shared place to discover academic communities, discuss subjects, share learning resources and coordinate study work. The current problem statement is a hypothesis: students may be spreading these activities across separate apps, which can make information and collaboration harder to organise. No student interviews or survey results have been supplied, so do not present this problem as validated research.

## First release

The proposed first release focuses on the core collaboration journey:

1. A student registers with an email address and password and verifies the email address.
2. The student completes a profile.
3. The student discovers or creates a subject community.
4. The student requests to join a community; an administrator approves or rejects the request.
5. Members create public or community discussions and questions, answer questions, and share resources.
6. Students create private groups for project or study collaboration and exchange text messages and files.
7. Search returns only content the signed-in student is authorised to discover.

The first-release boundary is proposed in `docs/REQUIREMENTS.md` and `docs/ROADMAP.md`. Task management, study scheduling, notifications and the dashboard remain part of the overall project plan, but their detailed behaviour is not yet confirmed.

## Confirmed product decisions

- Intended users: college students. A college email address is not required; ordinary email verification is required.
- Students can register with name, email and password, maintain college, department, year and profile photo, edit their own profiles and view other profiles.
- Any registered student can create a community. Its creator becomes the original administrator.
- Students can view a community description before joining, request to join, and leave a community. Members/admins can invite students.
- Community administrators can approve/reject requests, invite or remove members, pin posts, remove inappropriate community posts, manage settings and appoint additional administrators.
- Administrators can remove another administrator's admin privileges. The original creator cannot be removed or demoted by another administrator. If the creator leaves, remaining administrators continue managing the community.
- Discussions and questions can be public or community-scoped. Registered students can create public posts, ask questions and answer. Students can like, comment on and share posts, edit/delete their own posts and comments, and report posts, comments and answers.
- An accepted-answer/correct-answer feature is not required.
- Private groups are private and used for project/study collaboration. They support text messages and file sharing. Members can edit/delete their own messages.
- Message replies, read receipts, voice calls and video calls are not required.
- Notes/resources can be public, community-only or private-group-only. Owners can edit/delete their own uploads. Authorised users can download. Per-resource download restrictions are not required.
- Students can report incorrect or inappropriate resources.
- Search covers students, communities, public/community discussions and questions, authorised resources, and private groups the student belongs to. Search must not reveal private content to unauthorised users.

## Proposed technologies — not yet owner-approved

See `docs/TECH_STACK.md` and `docs/DECISIONS.md`. The researched proposal is React with Vite, Node.js with Express, PostgreSQL on Supabase, Prisma, Firebase Authentication, Supabase Storage, Socket.IO, Cloudflare Pages for the static frontend and Render for the API. These are recommendations, not deployed or tested components. The free-tier limitations are material: Render services sleep when idle, Supabase free projects can pause after low activity, and quotas can change.

## Constraints

- Target cost: ₹0 per month.
- Prefer HTML, CSS, JavaScript, React, Node.js, Express.js, PostgreSQL and Prisma, which the project owner already knows.
- No paid service, add-on, custom domain or paid API may be assumed.
- Keep private data protected by server-side authorisation.
- Do not add unnecessary frameworks or services.
- Do not claim research, implementation, tests, deployment or production verification without evidence.

## Current task

Review and maintain the project foundation documents. Do not implement application features as part of the documentation submission.

## Out of scope

- Voice/video calling.
- Message replies and read receipts.
- Accepted-answer marking.
- Per-resource download-disable controls.
- College-email-only registration.
- Any paid service or paid tier under the ₹0 constraint.

## Open questions

- Confirm detailed task fields, task assignment rules and task attachments.
- Confirm study-session fields, invitations, RSVP and reminders.
- Confirm which events create in-app notifications and whether email notifications are needed.
- Confirm dashboard contents.
- Define platform-level report review responsibilities.
- Define blocking behaviour and account deactivation/deletion.
- Decide what happens if a community creator leaves and no other administrator remains.
- Validate the problem hypothesis with intended students.
- Review and approve the proposed technology stack and V1 boundary.

Read [requirements](docs/REQUIREMENTS.md), [architecture](docs/ARCHITECTURE.md), [technology choices](docs/TECH_STACK.md), [decisions](docs/DECISIONS.md) and [progress](docs/PROGRESS.md). Before changing the project, restate the requested task and identify missing information.
