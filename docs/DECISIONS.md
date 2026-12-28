# Decision log

Keep previous entries when a decision changes. The status **proposed** means the option is recommended for review, not approved for implementation.

## D01 — Zero-cost operating constraint

- Date and owner: 2026-12-28; project owner
- Status: accepted constraint
- Context: The project must target ₹0 to launch and maintain.
- Alternatives: Use paid hosting/services; use free tiers with quotas; defer features that require payment.
- Choice and reason: Target free tiers and open-source tools only. Do not incur paid charges without explicit approval.
- Consequences: Quotas, cold starts, storage limits, pauses and lack of service-level guarantees affect the design. A dependable always-on production service may not be achievable within this constraint.
- Revisit when: The budget changes or a required feature cannot fit free allowances.

## D02 — React + Vite frontend

- Date and owner: 2026-12-28; project owner
- Status: proposed
- Context: The project needs a responsive web interface; the project owner knows basic React, HTML, CSS and JavaScript.
- Alternatives: React + Vite; Next.js.
- Choice and reason: Propose React + Vite because the first release can be a static client application and does not currently require server rendering.
- Consequences: Routing, data fetching and interface states must be implemented explicitly. Host static assets on Cloudflare Pages.
- Revisit when: Search-engine indexing, server rendering or a different frontend requirement is confirmed.

## D03 — Node.js + Express backend

- Date and owner: 2026-12-28; project owner
- Status: proposed
- Context: StudyCircle needs an API for validation, business rules, permission checks, database access and private-group messaging.
- Alternatives: Node.js + Express; Cloudflare Workers.
- Choice and reason: Propose Express because it matches the project owner's existing knowledge and supports the planned API and Socket.IO design.
- Consequences: Render Free can run a Node web service but sleeps after 15 minutes of inactivity and has limited resources. It is suitable only for a prototype/pilot if those limitations are accepted; it is not an always-on production guarantee.
- Revisit when: Cold-start tests fail the target or a more reliable free host is found and verified.

## D04 — Supabase PostgreSQL for application data

- Date and owner: 2026-12-28; project owner
- Status: proposed
- Context: The app needs relational data for users, communities, memberships, posts, groups, messages, tasks and resources.
- Alternatives: Supabase PostgreSQL; Neon PostgreSQL.
- Choice and reason: Propose Supabase PostgreSQL because the same provider also supplies private file storage. Neon offers a larger current free database allowance (1 GB vs Supabase's 500 MB) but would require a separate file-storage provider in this design.
- Consequences: Supabase Free currently has 500 MB database, 1 GB storage and can pause projects after seven days of low activity. Free-tier limits must be monitored. Prisma must be configured with the correct runtime and migration connections.
- Revisit when: Database/storage quotas are insufficient, inactivity pausing becomes unacceptable or account-specific terms change.

## D05 — Prisma ORM

- Date and owner: 2026-12-28; project owner
- Status: proposed
- Context: The backend needs typed relational access and controlled schema changes.
- Alternatives: Prisma; direct SQL with the PostgreSQL `pg` client.
- Choice and reason: Propose Prisma because the project owner already knows it and it supports PostgreSQL.
- Consequences: Learn and verify the selected Prisma version's connection-pooling and migration configuration for Supabase. Do not assume a transaction pooler supports every prepared-statement/session feature.
- Revisit when: Prisma introduces an incompatibility or direct SQL is materially simpler for a specific operation.

## D06 — Firebase Authentication for email/password identity

- Date and owner: 2026-12-28; project owner
- Status: proposed
- Context: Students need email/password registration and email verification. Supabase's built-in email sender is limited to team addresses and two emails per hour unless custom SMTP/email hooks are configured.
- Alternatives: Firebase Authentication Spark; Supabase Auth with custom SMTP.
- Choice and reason: Propose Firebase Authentication Spark because its documented no-cost plan supports email/password authentication and address verification emails, with current limits of 3,000 daily active users for most providers and 1,000 verification emails/day.
- Consequences: Firebase UID becomes the profile key in PostgreSQL. Express must verify ID tokens using Firebase Admin SDK. Identity and database lifecycle must be coordinated. Firebase limits can change.
- Revisit when: Authentication quotas, email delivery or account lifecycle requirements change.

## D07 — Supabase Storage for uploaded files

- Date and owner: 2026-12-28; project owner
- Status: proposed
- Context: Notes, documents, images and private-group attachments must persist outside the API server's ephemeral filesystem.
- Alternatives: Supabase Storage; files on the backend host.
- Choice and reason: Propose Supabase Storage with private buckets. Supabase supports access-controlled private buckets and time-limited signed URLs; Render Free local files are ephemeral.
- Consequences: Free storage is limited to 1 GB and the global file-size limit cannot exceed 50 MB. The Express API must check the Firebase user's permission before issuing a signed URL; keep the Storage secret key server-side.
- Revisit when: Storage usage exceeds the allowance, account integration proves too complex or a better free option is verified.

## D08 — Socket.IO for private-group messaging

- Date and owner: 2026-12-28; project owner
- Status: proposed
- Context: Private groups require text messaging, and access depends on PostgreSQL membership plus Firebase identity.
- Alternatives: Socket.IO on Express; Supabase Realtime.
- Choice and reason: Propose Socket.IO so the same Express service can verify identity and group membership before room access and persist messages before broadcast.
- Consequences: Render free WebSockets can be interrupted by idle sleep/restarts. Clients need reconnect and history reload. Supabase Realtime offers a documented free allowance (200 concurrent connections and 2 million messages/month), but private-channel authorisation would need a deliberate integration with Firebase identities.
- Revisit when: Socket reliability or free-host limitations make the design unsuitable.

## D09 — Static frontend hosting on Cloudflare Pages

- Date and owner: 2026-12-28; project owner
- Status: proposed
- Context: React + Vite can produce static frontend assets.
- Alternatives: Cloudflare Pages; Vercel Hobby.
- Choice and reason: Propose Cloudflare Pages for static hosting. Its documentation states static asset requests are free and unlimited; Functions consume Workers request quota and are not planned for the frontend.
- Consequences: API calls go to the separate Express backend. Configure production CORS and environment values carefully.
- Revisit when: Hosting limits or project requirements change.

## D10 — First-release scope

- Date and owner: 2026-12-28; project owner
- Status: proposed
- Context: The overall plan has ten feature categories, but the first release needs a manageable, testable boundary.
- Alternatives: Implement all advanced behaviour in V1; release the core community/resource/chat journey first and add planning features in later versions.
- Choice and reason: Propose a Must-first release covering identity, communities, discussions/Q&A, resources, private groups/basic messaging and permission-aware search. Defer advanced task management, scheduling, notifications and dashboard behaviour to later iterations while keeping them in the overall roadmap.
- Consequences: The first release does not deliver every planned feature category. Confirm this boundary with the project owner before implementation.
- Revisit when: The owner or instructor requires all ten categories in the first demonstrable release.

## Evidence links

- [Supabase pricing and limits](https://supabase.com/pricing)
- [Supabase free-project pausing](https://supabase.com/docs/guides/platform/free-project-pausing)
- [Firebase Spark plan](https://firebase.google.com/docs/projects/billing/firebase-pricing-plans)
- [Firebase Auth limits](https://firebase.google.com/docs/auth/limits)
- [Firebase ID-token verification](https://firebase.google.com/docs/auth/admin/verify-id-tokens)
- [Supabase Storage access model](https://supabase.com/docs/guides/storage/buckets/fundamentals)
- [Render Free limitations](https://render.com/docs/free)
- [Cloudflare Pages pricing](https://developers.cloudflare.com/pages/functions/pricing/)
- [Neon Free plan](https://neon.com/docs/introduction/plans)
