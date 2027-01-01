# Code Review

Checklist for pull request reviews. Complements [SECURITY.md](../security/SECURITY.md), [API_DESIGN.md](../web/API_DESIGN.md), [FRONTEND.md](../web/FRONTEND.md), [ANDROID.md](../platforms/android/ANDROID.md), and [PROJECT_DOCUMENTATION.md](./PROJECT_DOCUMENTATION.md).

## Index

- [Secrets and Configuration](#secrets-and-configuration)
- [Authentication and Authorization](#authentication-and-authorization)
- [Data and Privacy](#data-and-privacy)
- [Frontend](#frontend)
- [Mobile](#mobile)
- [Dependencies and CI](#dependencies-and-ci)
- [Tests](#tests)
- [Documentation and Commits](#documentation-and-commits)

## Secrets and Configuration

- [ ] No tokens, keys, passwords, or internal URLs in code/docs
- [ ] `.env` ignored and `.env.example` updated with placeholders
- [ ] No service accounts, `google-services.json`, or keystores versioned
- [ ] Per-environment configuration (dev/staging/prod), no production defaults

## Authentication and Authorization

- [ ] Tokens validated on the server (signature, `exp`, issuer)
- [ ] Ownership and roles verified per resource
- [ ] No shared static bearer on the client
- [ ] Internal endpoints and manual jobs authenticated
- [ ] Correct 401 vs 403; messages without user enumeration

## Data and Privacy

- [ ] Logs without tokens, passwords, or PII
- [ ] Input validated and fields whitelisted
- [ ] Errors do not expose stack traces or upstream details
- [ ] Paginated queries and proper indexes
- [ ] Sensitive data encrypted/limited to what is needed

## Frontend

- [ ] No `ignoreBuildErrors`/`ignoreDuringBuilds`
- [ ] No `console.log` of sensitive data
- [ ] Correct security headers and CSP
- [ ] `localStorage` only with non-sensitive preferences
- [ ] Accessibility (focus, labels, contrast, keyboard)

## Mobile

- [ ] Release without `DEBUG=true` and with minify/shrink
- [ ] Network logging disabled in release
- [ ] `allowBackup` disabled or with exclusions
- [ ] No secrets in the APK; `networkSecurityConfig` applied
- [ ] Centralized versions and no duplicate dependencies

## Dependencies and CI

- [ ] Dependencies updated and audited (`npm audit`/`pip-audit`)
- [ ] Actions pinned to major tag or SHA
- [ ] Workflow `permissions` with least privilege
- [ ] One lockfile per project
- [ ] CI runs lint, typecheck, tests, and build

## Tests

- [ ] Change accompanied by tests (unit/integration)
- [ ] Critical flows covered (auth, payments, permissions)
- [ ] No commented or skipped tests without justification

## Documentation and Commits

- [ ] README/install updated with the new behavior
- [ ] No build artifacts (`.aux`, `.synctex.gz`, `.lck`, `dist/`)
- [ ] Atomic commits with prefix (`feat:`, `fix:`, `docs:`, `security:`)
- [ ] Security/config changes separated from documentation
- [ ] Internal files (`TASKS.md`, notes) without private information
