# Instructions for coding assistants

Read `README.md`, `AI_CONTEXT.md`, `docs/PROGRESS.md` and the relevant design documents before making changes. Inspect the existing repository and code before editing. If instructions conflict, explain the conflict and ask for clarification.

## Project scope

- Work only on StudyCircle and only within the requested scope.
- Do not implement features during the documentation-submission stage.
- Preserve all confirmed requirements in `docs/REQUIREMENTS.md`.
- Treat requirements marked **proposed** or **open** as unapproved. Do not silently turn them into confirmed behaviour.
- Do not invent user research, usage figures, test results, credentials, deployment status or production readiness.
- Ask before adding a feature that is not documented or changing an accepted decision.

## Technology and dependencies

- Follow the stack only after the project owner approves the proposed choices in `docs/TECH_STACK.md`.
- Prefer HTML, CSS, JavaScript, React, Node.js, Express.js, PostgreSQL and Prisma where they meet the requirement.
- Do not add a new language, framework, database or external service without explaining why it is needed and getting approval.
- Do not add paid APIs, paid hosting, paid domains, paid add-ons or services that can incur charges under the ₹0 constraint.
- Recheck free-tier limits before configuring external services. A free tier is not an unlimited or availability guarantee.

## Security and privacy

- Verify Firebase ID tokens on the server with the official Admin SDK. Never trust a user ID, role or email-verification flag supplied only by the browser.
- Enforce authorisation in the Express API for every protected operation.
- Public content means visible to registered students; community content is restricted to active members; private-group content is restricted to current group members.
- Check membership and ownership before returning private resource metadata or creating a signed download URL.
- Keep private files in private storage buckets. Never expose service-role or admin credentials in browser code.
- Validate file size, file type and ownership on the server.
- Protect passwords through the identity provider; do not store plaintext passwords in PostgreSQL.
- Use HTTPS in deployed environments, restrict CORS to the deployed frontend, validate inputs and rate-limit sensitive endpoints.
- Do not log passwords, tokens, signed URLs, private messages or uploaded file contents.

## Database and API

- Use the approved relational schema and preserve primary-key, foreign-key, uniqueness and check constraints.
- Use transactions for multi-record operations that must succeed or fail together.
- Use migrations for schema changes. Never reset, drop or rewrite a database without explicit approval.
- Return consistent HTTP status codes and error responses. Never report success when persistence failed.
- Keep private data out of search results and error messages.

## Messaging

- Authenticate socket connections with a verified identity token.
- Check current private-group membership before joining a room or sending/receiving group messages.
- Persist a message before broadcasting it.
- Re-fetch message history after reconnecting; do not treat an in-memory socket event as durable storage.

## Engineering quality

- Use readable modules and consistent naming.
- Define loading, empty, success and error states for user-facing screens.
- Test success, invalid input, missing permission, ownership violations and provider failures.
- Run only commands that exist in the repository. Do not invent lint, test or build commands.
- Explain any AI-generated code and report exactly which files changed and which checks were actually run.

## Git and documentation

- Do not force-push, rewrite history, delete files or change branches without explicit approval.
- Do not commit secrets or personal data.
- Review the staged file list before committing.
- Update `docs/DECISIONS.md` when an important design choice changes.
- Update `docs/PROGRESS.md` with evidence. Keep planned, implemented, tested and production-verified work separate.

## Project-specific checks

No application scripts or test commands have been configured yet. Add verified commands here after the application scaffold exists and the commands have actually been run.
