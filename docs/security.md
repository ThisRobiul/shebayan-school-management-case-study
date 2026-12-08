# Security · School & Institute Management System

## Defensive design

- **Authentication:** Use a server-managed session or short-lived access token appropriate for the client and a revocable refresh mechanism.
- **Authorization:** Composite scope checks tie score, grade rule and enrollment to one session. Publishing freezes a result version and all required subjects. After correction, issue a superseding version only with authorized review.
- **Exposure:** Scope the API and screens to each role. Check this explicit denial scenario: Exam officer publishes with a missing score.
- **Sensitive data:** Limit payload fields and exports to operational need. Restrict backups, avoid raw payloads in logs and apply authorized retention.
- **Validation:** Validate input size, types, limits and enum values server-side. Use parameterized persistence and controlled rendering of rich text.
- **Transport and secrets:** Enforce HTTPS, use environment-managed secrets, restrict service identities, isolate the data tier and scope deployment access.
- **Audit:** Log business state transitions, changes to access policy and sensitive operations with a correlation ID and scoped actor reference.
- **Review reference:** [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) informs release acceptance. Domain-specific regulatory obligations require separate verification.
