# Technology choices

## Decision status

The table below contains **proposed selections**, not owner-approved or deployed technology. The project owner should review the trade-offs before implementation. All service limits were checked against official documentation on 28 December 2026; recheck them before creating production resources.

| Layer | Requirement | Options | Proposed choice | Trade-off |
|---|---|---|---|---|
| Frontend | Student-facing responsive web UI | React + Vite; Next.js | React + Vite | Matches existing basic React/JavaScript knowledge and can be served as static assets. Does not provide server rendering by itself. |
| Backend | API, validation, business rules and permission checks | Node.js + Express; Cloudflare Workers | Node.js + Express | Familiar runtime and conventional server API. Free Render hosting sleeps when idle and is not a production availability guarantee. |
| Database | Relational data, membership and permission relationships | Supabase PostgreSQL; Neon PostgreSQL | Supabase PostgreSQL | Integrated with Supabase Storage and Realtime; 500 MB free database and inactivity pause. Neon offers 1 GB but would require a separate file-storage provider. |
| ORM | Relational queries and schema migrations | Prisma; direct SQL with `pg` | Prisma | Matches existing knowledge and supports PostgreSQL. Connection strings/pooling and migrations need correct configuration. |
| Authentication | Email/password registration and email verification | Firebase Authentication; Supabase Auth | Firebase Authentication | Spark plan supports email/password and email verification; avoids Supabase's built-in SMTP restriction. It is a separate identity provider from the database. |
| File storage | Public/community/private resources and group attachments | Supabase Storage; local backend filesystem | Supabase Storage | Private buckets and signed URLs; free storage is limited to 1 GB and Free max file size to 50 MB. Local Render filesystem is ephemeral and unsuitable for durable uploads. |
| Real-time messaging | Authenticated private-group chat | Socket.IO on Express; Supabase Realtime | Socket.IO on Express (proposed) | Lets the API verify Firebase identity and PostgreSQL group membership before room access. Render idle sleep and reconnect behaviour must be tested. |
| Frontend hosting | Static React application | Cloudflare Pages; Vercel Hobby | Cloudflare Pages | Static asset requests are free/unlimited under Pages; Functions use Workers quotas. Use static hosting only for the frontend. |
| API hosting | Node.js Express service | Render Free; Cloudflare Workers | Render Free for prototype/pilot only | Runs a conventional Express server and supports WebSockets, but sleeps after 15 minutes without inbound traffic, may take about a minute to wake, has 512 MB RAM and 750 free instance hours per workspace/month. Render says free instances are not for production applications. |
| Testing | Unit, API and browser-flow tests | Vitest; Node test runner; Supertest; Playwright | Evaluate Vitest, Supertest and Playwright | Open-source tools; exact selection and commands should be recorded after the scaffold exists. |
| Monitoring | Detect failures without paid tools | Host logs and health endpoint; external monitoring service | Host logs and a basic API health endpoint initially | No paid monitoring service is included. Free host logs/retention are limited. |

## Technology comparisons

### Frontend: React + Vite vs Next.js

- **React + Vite:** A client-rendered React app can be built to static files and hosted on Cloudflare Pages. It fits the project's JavaScript and basic React starting point. Routing, data fetching and screen states must be added explicitly.
- **Next.js:** Adds integrated routing and server-rendering options, but those are not essential to the initial authenticated collaboration app and add framework concepts.
- **Proposed choice:** React + Vite. Reconsider if search-engine indexing or server rendering becomes a confirmed requirement.

### Backend: Express vs Cloudflare Workers

- **Express:** Conventional Node.js server, familiar to the project owner, supports REST endpoints and Socket.IO. The free Render deployment has cold starts and no persistent local disk.
- **Cloudflare Workers:** Offers a free allowance of 100,000 requests/day and a 10 ms CPU limit per request on the Workers Free plan. It is not a drop-in conventional Express server and would require adapting the runtime and real-time design.
- **Proposed choice:** Express on Render for the prototype/pilot because it matches the intended Node.js backend and chat design. This is not a claim of always-on production hosting. If cold starts or uptime are unacceptable, the ₹0 constraint and backend hosting choice must be revisited.

### Database: Supabase PostgreSQL vs Neon PostgreSQL

- **Supabase Free:** 500 MB database, 1 GB file storage, 5 GB egress and up to two active free projects. A free project may pause after a week of low activity. This is convenient because the project also needs object storage.
- **Neon Free:** 1 GB PostgreSQL storage per project, 100 compute-unit hours per project/month and 5 GB public network transfer per project/month. Compute scales to zero after five minutes of inactivity. It does not provide the same integrated Supabase Storage bucket in the selected architecture.
- **Proposed choice:** Supabase PostgreSQL because a single provider can supply the relational database and private file storage. The lower 500 MB database allowance and inactivity pause are accepted limitations for a small academic pilot. Neon remains a valid alternative if database capacity becomes more important than integrated storage.

### Authentication: Firebase Authentication vs Supabase Auth

- **Firebase Authentication Spark:** Firebase documents email/password authentication, email verification and a no-cost Spark plan. Current documented Spark limits include 3,000 daily active users for most providers and up to 1,000 address-verification emails/day. The Spark plan does not require payment information for most Firebase no-cost products.
- **Supabase Auth built-in email provider:** The built-in SMTP service sends only to pre-authorised team addresses and is limited to two emails/hour. Sending to general student addresses requires custom SMTP or an email hook.
- **Proposed choice:** Firebase Authentication. The Express API will verify Firebase ID tokens using the Firebase Admin SDK. PostgreSQL will store the application profile keyed by Firebase UID; it will not store passwords.
- **Trade-off:** Identity and database are separate providers, so the backend must map Firebase UID to the profile row and handle account lifecycle consistently.

### File storage: Supabase Storage vs backend filesystem

- **Supabase Storage:** Free plan currently includes 1 GB file storage; Free projects cannot set the global file-size limit above 50 MB. Private buckets enforce access controls and can issue time-limited signed URLs.
- **Render local filesystem:** Free web-service files are ephemeral and can be lost on restart, redeploy or spin-down.
- **Proposed choice:** Supabase Storage with private buckets for student uploads. The API checks membership/ownership before creating a signed URL. Proposed application upload cap is 20 MB per file, below the provider's current 50 MB maximum; larger uploads require resumable upload handling.
- **Trade-off:** The 1 GB total storage and 5 GB egress allowances are small. Users must be told that this is a limited pilot service.

### Real-time messaging: Socket.IO vs Supabase Realtime

- **Socket.IO on Express:** The same API can verify Firebase tokens and check group membership in PostgreSQL before allowing a connection to a private group room. Messages can be persisted through Prisma before broadcasting.
- **Supabase Realtime:** Free plan currently documents 200 concurrent connections and 2 million messages/month. It supports Broadcast, Presence and Postgres Changes. However, this project uses Firebase identities rather than Supabase Auth, so private channel authorisation needs a deliberate trusted-token integration rather than assuming Firebase tokens work as Supabase Auth tokens.
- **Proposed choice:** Socket.IO on the Express API for one consistent identity and permission path. Render WebSockets can be interrupted when the free instance sleeps/restarts; reconnect and history reload are mandatory. This choice must be validated in a working prototype.

## Proposed deployment shape

- **Frontend:** Cloudflare Pages static site.
- **API:** Render Free Node.js web service, only for a prototype/pilot while its cold-start and availability limitations are acceptable.
- **Database:** Supabase Free PostgreSQL.
- **Identity:** Firebase Authentication Spark.
- **Files:** Supabase Storage private bucket.
- **Realtime:** Socket.IO hosted with the Express API.
- **No paid services:** Do not activate paid plans, paid add-ons, custom domains or billable products. If a provider requires a payment method or paid upgrade for a required capability, stop and record the blocker rather than proceeding.

## Free-tier facts and limitations checked 28 December 2026

| Provider | Current documented free allowance/limitation relevant to this proposal |
|---|---|
| Supabase | Free: 500 MB database, 1 GB file storage, 5 GB egress, 50,000 monthly active users listed on pricing, two active free projects. Projects with low activity over a 7-day period can be paused. |
| Supabase Storage | Free global file-size limit cannot exceed 50 MB. Private buckets require access control; signed URLs are time-limited. |
| Firebase Authentication | Spark: 3,000 daily active users for most sign-in providers; address verification emails up to 1,000/day. Firebase documents that most Spark no-cost products do not require payment information. |
| Render | Free web service: 512 MB RAM, 750 free instance hours per workspace/month; spins down after 15 minutes without inbound HTTP/WebSocket messages; wake-up can take about one minute; filesystem is ephemeral. Render states free instances are not for production applications. |
| Cloudflare Pages | Static asset requests are free and unlimited. Pages Functions consume Workers request quota; Workers Free currently includes 100,000 requests/day and 10 ms CPU per request. |
| Neon alternative | Free: 1 GB PostgreSQL storage/project, 100 compute-unit hours/project/month and 5 GB public network transfer/project/month; compute scales to zero after five minutes idle. |

These are provider-published limits, not a promise that an account will be approved or that a service will meet StudyCircle's workload. Recheck before signup/deployment. No account-specific signup, payment-method or deployment test has been performed.

## Evidence

- [Supabase pricing](https://supabase.com/pricing)
- [Supabase free-project pausing](https://supabase.com/docs/guides/platform/free-project-pausing)
- [Supabase Storage file-size limits](https://supabase.com/docs/guides/storage/uploads/file-limits)
- [Supabase private and public buckets](https://supabase.com/docs/guides/storage/buckets/fundamentals)
- [Supabase Realtime limits](https://supabase.com/docs/guides/realtime/limits)
- [Firebase Spark pricing plans](https://firebase.google.com/docs/projects/billing/firebase-pricing-plans)
- [Firebase Authentication limits](https://firebase.google.com/docs/auth/limits)
- [Firebase server-side ID-token verification](https://firebase.google.com/docs/auth/admin/verify-id-tokens)
- [Render free services and limitations](https://render.com/docs/free)
- [Render WebSockets](https://render.com/docs/websocket)
- [Cloudflare Pages Functions pricing](https://developers.cloudflare.com/pages/functions/pricing/)
- [Neon free plan limits](https://neon.com/docs/introduction/plans)
- [Prisma PostgreSQL support](https://www.prisma.io/docs/orm/v7/core-concepts/supported-databases/postgresql)

## What would cause reconsideration?

Reconsider the choices if free-tier quotas are insufficient, student data needs stronger availability/backup guarantees, file usage exceeds the allowance, Render cold starts disrupt chat, provider signup requires an unacceptable billing commitment, or the owner prefers fewer providers over the integrated storage benefit. Record any replacement in [DECISIONS.md](DECISIONS.md).
