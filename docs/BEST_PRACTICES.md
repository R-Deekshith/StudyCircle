# Engineering practices

These practices apply when application development begins. They are project-specific standards, not evidence that code or tests already exist.

- **Naming and modules:** Use clear JavaScript names such as `communityMembershipService.js`, `resourceAccessService.js` and `verifyFirebaseToken.js`. Keep routes/controllers, business services, database access and validation separate.
- **Input validation:** Validate request bodies, query parameters, identifiers, dates, file metadata and allowed enum values on the server. Reject invalid input before writing to the database.
- **Authentication:** Verify Firebase ID tokens with the Firebase Admin SDK on the API. Never decode a JWT and trust its payload without signature/issuer/audience/expiry verification.
- **Authorisation:** Check resource ownership, active community membership and current private-group membership for every protected API request and socket event. Do not rely on hidden buttons or frontend route guards.
- **Privacy:** Public content is for registered students. Community content is for active members. Private-group content is for current group members. Search results, counts, filenames, snippets and error messages must follow the same access rules.
- **Passwords and credentials:** Let Firebase Authentication manage passwords. Keep Firebase Admin credentials, database URLs and Supabase secret/service keys in server-side environment variables. Never commit `.env` or expose server secrets in Vite-prefixed variables.
- **Database:** Use primary/foreign keys, unique constraints, indexes and transactions. Use Prisma migrations for schema changes. Keep runtime and migration database connection configuration separate where the provider requires it.
- **File uploads:** Use a private Storage bucket for notes, documents and private-group attachments. Validate file size, extension and actual content type; generate non-guessable object paths; record owner and sharing scope; check access before signing a download URL. Never trust a client-provided storage path.
- **Messaging:** Authenticate socket connections. Check membership before room join and before every send. Persist a message before broadcasting. Handle reconnects by fetching saved history. Do not add read receipts or message replies to the current scope.
- **API responses:** Use consistent JSON response shapes and suitable HTTP status codes. Never return stack traces, secrets, tokens or private database details to the browser.
- **Error handling:** Show actionable user-facing errors for invalid input, denied access, unavailable services and failed uploads. Do not report success when the database write or file operation failed.
- **Abuse prevention:** Rate-limit registration-related API calls where appropriate, posting, reporting, invitations and file uploads. Add safe pagination and maximum query lengths to search endpoints.
- **Interface states:** Every data-driven screen should define loading, empty, success and error states. Forms should show field-level validation and prevent duplicate submissions.
- **Accessibility:** Use semantic HTML, labels, keyboard-operable controls, visible focus and sufficient contrast. Test core flows with keyboard navigation and automated accessibility checks.
- **Testing:** For each requirement, test the successful path, invalid input and denied access where relevant. Include direct API tests for private resources and membership rules. Test transactions, provider failures, file-upload failure and socket reconnect.
- **Dependencies:** Prefer existing and necessary packages. Review maintenance, licence and security advisories before adding dependencies. Do not add paid SDKs or external services without approval.
- **Git:** Use small, descriptive commits. Review `git diff` and `git status` before committing. Do not commit secrets, generated build output or unrelated files.
- **AI-assisted work:** Read the relevant documentation, inspect existing code, plan substantial changes, explain trade-offs and report exactly what changed and what was tested.

## Verification

No application scaffold, package scripts or test suite exists at this planning stage. Therefore, no lint, test or build commands are recorded as passing.

When the application is created, record the actual verified commands here. The intended checks to configure and run are:

1. JavaScript linting and formatting.
2. Frontend component and interaction tests.
3. Express API tests, including invalid input and permission-denied cases.
4. PostgreSQL/Prisma integration tests using a disposable test database.
5. Browser tests for registration, email verification, community membership, resource sharing and private-group access.
6. Socket authentication, membership and reconnect tests.
7. Production-build check.
8. Manual verification of provider quotas, private file access and deployment cold starts.

Until commands are configured and run, these are planned checks only.
