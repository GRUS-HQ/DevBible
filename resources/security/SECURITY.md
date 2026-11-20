# Security Checklist for Developers

Practices for development, deployment, and code review. Complements [ARCHITECTURE.md](../architecture/ARCHITECTURE.md), [API_DESIGN.md](../web/API_DESIGN.md), [FRONTEND.md](../web/FRONTEND.md), and [ANDROID.md](../tools/ANDROID.md).

## Authentication & Authorization

| Practice | Description |
|----------|-------------|
| Password hashing | Use bcrypt, Argon2, or scrypt, never MD5/SHA1 |
| MFA | Require multi-factor authentication on sensitive accounts |
| JWT | Set short expiration, use refresh tokens, sign with a strong key |
| RBAC | Least privilege principle, deny by default |
| Sessions | Cookies with `HttpOnly`, `Secure`, `SameSite=Strict` |
| User enumeration | Generic login messages ("Invalid credentials"), without revealing whether the email exists |
| Ownership (IDOR) | Validate on the backend that the user only accesses their own resources; never trust IDs sent by the client |

## Session & Frontend

| Practice | Description |
|----------|-------------|
| Client expiration | Timestamp in `localStorage` is only UX; real authorization is validated by the backend via the JWT `exp` |
| Session cleanup | On expiry or failure, remove all sensitive data: token, IDs, profile data, and timestamp |
| Tokens in URLs | Never send tokens in query strings, redirects, or logs |
| `localStorage` | Store only non-sensitive preferences (theme, language), with validated values; never inject HTML from it |
| Production errors | Error boundaries without stack traces or internal messages; details only in the logger |
| 404 | Return a real HTTP 404 status, not 200 with error content, and apply `noindex` |
| Clock skew | Time comparisons tolerant to small timezone deviations |

## Mobile & Android

| Practice | Description |
|----------|-------------|
| Release | No `DEBUG`, with minify/shrink and release signing |
| Backup | `allowBackup=false` or rules that exclude sensitive data |
| Logs | Disable BODY/headers in release; never log tokens |
| Secrets in the APK | Treat client keys as public; do not authorize sensitive operations |
| Auth | Send the user token and validate it on the server; avoid static bearer |
| Network | Block cleartext and set production URLs |

See [ANDROID.md](../tools/ANDROID.md) for the complete guide.

## Firebase & Firestore

| Practice | Description |
|----------|-------------|
| ID tokens | Validate on the server with `verifyIdToken` |
| Rules | Deny by default, verify ownership/roles, and test in the emulator |
| Queries | Paginate and keep queries compatible with the rules |
| Admin SDK | Server only; service account outside Git |
| FCM | Validate the recipient and remove invalid tokens |

See [FIREBASE.md](../tools/FIREBASE.md) for the complete guide.

## Input & Validation

| Practice | Description |
|----------|-------------|
| SQL Injection | Use parameterized queries / ORMs, never concatenate input |
| XSS | Escape output, use CSP, sanitize HTML |
| CSRF | Anti-CSRF tokens in forms and state-changing mutations |
| File uploads | Validate MIME type, size, rename, outside the webroot |
| Rate Limiting | Limit requests per IP/session on sensitive endpoints |
| Brute force protection | Per-route limits (`/login` vs `/signup`), progressive lockout, CAPTCHA, and failed-attempt alerts |

## Data & Secrets

| Practice | Description |
|----------|-------------|
| Secrets | Never commit `.env` or keys; use vaults or env vars |
| Encryption | Sensitive data encrypted at rest (AES-256) and in transit (TLS 1.2+) |
| PII | Minimize stored personal data, anonymize logs |
| Backups | Regular, tested, encrypted backups with defined retention |
| Logs | Never log passwords, tokens, or banking data |
| Startup scripts | Do not expose sensitive env vars in logs or use `shell: true` with unsanitized input |

## Licensing & Content

| Practice | Description |
|----------|-------------|
| Third-party data | Confirm usage rights before versioning third-party data, images, or files |
| Fonts | Check redistribution license (e.g., SIL OFL) and include only the weights used |
| Weight | Use `font-display: swap` or `optional`; avoid hundreds of KB per family |
| Attribution | Preserve author and source of imported content |
| Critical data | Validate IDs and mappings (e.g., clubs, categories) before applying bulk replacements |

## Infrastructure & Network

| Practice | Description |
|----------|-------------|
| Public DB | Databases never exposed to the internet; use VPC/private network |
| Ports | Close unnecessary ports, use restrictive security groups |
| Dependencies | Update regularly, audit with `npm audit` / `pip-audit` |
| Containers | Minimal images, no root, with vulnerability scanning |
| WAF | Consider a Web Application Firewall for production |
| IoT/OT | Update firmware, remove default passwords, remote access only via VPN |
| Management interfaces | Never expose to the public internet; use VPN or protected network |

## Supply Chain & CI/CD

| Practice | Description |
|----------|-------------|
| Runtime | Use LTS versions and align the `engines` field; confirm support in the deploy environment |
| Dependencies | Run audit after updating (Vite, `source-map-js`, etc.) and check breaking changes |
| GitHub Actions | Pin stable major tags (`actions/checkout@v4`) or, ideally, a SHA; moving tags are a supply-chain vector |
| Workflow permissions | Least privilege: `contents: read` is enough for build and tests; do not grant `write` without need |
| `GITHUB_TOKEN` | Use only where needed and never log it in debug steps |
| Runners | Keep images updated and do not lose coverage of supported versions in the matrix |

## Build & Repository

| Practice | Description |
|----------|-------------|
| `.env.example` | Version it with placeholders and keep it updated |
| Lockfiles | One per project (npm or pnpm), never both |
| Artifacts | Do not version `.aux`, `.synctex.gz`, `.lck`, `dist/`, or `build/` |
| Service accounts | Ignore `admin-sdk.json` and `google-services.json` |
| Boilerplate | Fix `package.json` names and generator metadata |

## SEO, Metadata & PII

| Practice | Description |
|----------|-------------|
| Metadata | `canonical`, Open Graph, JSON-LD, and `sitemap.xml` without temporary URLs, previews (`deploy-preview-*`), or removed routes |
| Structured data | JSON-LD without email, phone, address, or unintentional personal data |
| `lang` | Sync `<html lang>` with the page's effective language |
| CSP and inline | Recalculate the hash of inline scripts (e.g., JSON-LD) when changing HTML; validate in staging |
| Public files | `TASKS.md`, `SITE-REVIEW.md`, and README without private notes, deadlines, contacts, or service IDs |
| Deploy docs | No build tokens, site IDs, or real environment variables; use placeholders |

## Observability & Response

| Practice | Description |
|----------|-------------|
| Structured logs | Logs with context (user_id, request_id) to trace incidents |
| Alerts | Monitor failed logins, traffic spikes, 5xx errors |
| Incident Response | Have a defined plan: detection → containment → eradication → recovery |
| Post-mortem | Document incidents and learn from them |

## Quick Pre-Deploy Checklist

- [ ] No secrets in code
- [ ] HTTPS everywhere
- [ ] Security headers (HSTS, X-Frame-Options, CSP)
- [ ] Rate limiting enabled
- [ ] DB not public
- [ ] Dependencies updated
- [ ] Logs without sensitive data
- [ ] Backup tested
- [ ] No stack traces exposed in production
- [ ] 404 returns real status and `noindex`
- [ ] `localStorage` without sensitive data
- [ ] Tokens never in URLs or logs
- [ ] CSP hashes updated after changing inline HTML
- [ ] CI actions pinned and with minimal permissions
- [ ] Metadata and sitemap without temporary URLs or PII
- [ ] Content and font licenses verified
- [ ] Mobile release without `DEBUG` and with backup disabled
- [ ] Firestore Rules tested and deny-by-default
- [ ] `.env.example` updated and `.env` ignored
- [ ] One lockfile per project

## Guidelines for Contributors

- Confirm that the guides do not include credentials, tokens, API keys, or internal URLs; always use generic placeholders in examples.
- Check that examples do not expose absolute paths from the local environment or references to private repositories.
- Temporary content should not be published; use the `toBeOrganized/` folder for drafts or add it to `.gitignore`.
- Do not include code changes in documentation contributions.
- Separate security or configuration changes from documentation changes in distinct commits, to allow isolated reversion.
- Versioned internal files (`TASKS.md`, `SITE-REVIEW.md`) must not expose priorities, personal deadlines, or private notes if the repository is public.
- Confirm usage rights for third-party data and images before versioning them.
- Code examples must not present anti-patterns as recommended (eval, innerHTML with unsanitized input, CORS * with credentials, permissive Firebase, secrets in NEXT_PUBLIC_*).

## See also

- [ARCHITECTURE.md](../architecture/ARCHITECTURE.md) — layers and separation of concerns
- [API_DESIGN.md](../web/API_DESIGN.md) — authentication and endpoint best practices
- [FRONTEND.md](../web/FRONTEND.md) — frontend project structure, Next.js, caching, and headers
- [ANDROID.md](../tools/ANDROID.md) — Android architecture and release
- [FIREBASE.md](../tools/FIREBASE.md) — Auth, Firestore Rules, and FCM
- [CODE_REVIEW.md](../CODE_REVIEW.md) — PR review checklist
