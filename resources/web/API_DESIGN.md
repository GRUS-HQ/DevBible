# API Design (REST & Node.js)

This guide covers everything from REST conventions to Express API hardening.

# Rules for Designing a REST API

12 rules that cost little on day 1 and avoid migrations when clients already depend on the API.

> Golden rule: the verbs are the HTTP methods, not the URL.

---

## Index

- [1. Consistent resource names](#1-consistent-resource-names)
- [2. Version from day 1](#2-version-from-day-1)
- [3. Real status codes](#3-real-status-codes)
- [4. Pagination on all lists](#4-pagination-on-all-lists)
- [5. DTOs, not the database schema](#5-dtos-not-the-database-schema)
- [6. Rate limiting](#6-rate-limiting)
- [7. Idempotent writes](#7-idempotent-writes)
- [8. A single error format](#8-a-single-error-format)
- [9. Authentication in the header](#9-authentication-in-the-header)
- [10. OpenAPI documentation](#10-openapi-documentation)
- [11. Health checks](#11-health-checks)
- [12. Observability from day 1](#12-observability-from-day-1)

---

## 1. Consistent resource names

- Plural nouns, kebab-case, no verbs. The HTTP methods are the verbs.
- `GET /api/order-items`, never `GET /api/getOrderItems`.

## 2. Version from day 1

- Put `/v1/` in the base path before the first client goes to production.
- When v1 is discontinued, announce the date in the `Sunset` header.

## 3. Real status codes

- `201` for creation, `204` for deletion, `409` for conflict, `422` for invalid input.
- A `200` with an error in the body breaks retries and alerts.

## 4. Pagination on all lists

- Use cursors on large tables. Deep offsets get slow and inserts change rows between pages.
- Filter and sort with query params: `?status=active&sort=-createdAt`.

## 5. DTOs, not the database schema

- Validate every request body against a schema before it reaches business logic.
- Map what goes out. Internal IDs, audit columns, and password hashes stay inside.

## 6. Rate limiting

- One noisy client cannot take down the API for everyone else.
- Return `429` with `Retry-After`. With more than one instance, store counters in Redis.

## 7. Idempotent writes

- `GET`, `PUT`, and `DELETE` are idempotent by definition. `POST` is not.
- Accept the `Idempotency-Key` header on `POST` and repeat the first response on retry.

## 8. A single error format

- All endpoints return errors in the same format, so clients interpret them in one way.
- RFC 9457 (Problem Details) is a ready-to-use format. A global error handler guarantees it.

## 9. Authentication in the header

- Send tokens in `Authorization: Bearer`, never in the query string. Query strings end up in access logs.
- Authentication and authorization are separate middlewares.

## 10. OpenAPI documentation

- Write the spec before the code and review it like code.
- A spec gives docs, request validation, generated clients, and contract tests.

## 11. Health checks

- `/health` tells the load balancer the process is alive.
- Keep the liveness probe cheap. If it queries the database, a database failure restarts all pods.

## 12. Observability from day 1

- Structured JSON logs with request ID, user ID, and duration on every request.
- Pass a correlation ID between services. Measure latency and error rate per endpoint.

---

## See also

- [SYSTEM_DESIGN.md](../architecture/SYSTEM_DESIGN.md) — rate limiting, idempotency, and API Gateways
- [SECURITY.md](../security/SECURITY.md) — authentication, authorization, and input validation
- [DISTRIBUTED_SYSTEMS.md](../architecture/DISTRIBUTED_SYSTEMS.md) — API Gateway and integration patterns


---

# API Node.js / Express

Express API structure, configuration, and hardening in production. Complements the REST rules above, [SECURITY.md](../security/SECURITY.md), and [CODE_REVIEW.md](../practices/CODE_REVIEW.md).

## Index

- [Structure](#structure)
- [Configuration and Secrets](#configuration-and-secrets)
- [Essential Middleware](#essential-middleware)
- [Authentication and Authorization](#authentication-and-authorization)
- [Validation](#validation)
- [Errors](#errors)
- [Rate Limiting and Cache](#rate-limiting-and-cache)
- [Logging and Observability](#logging-and-observability)
- [Checklist](#checklist)

## Structure

```
backend/
├── server.js          # bootstrap (app.listen)
├── app.js             # app creation and middleware
├── routes/
├── middleware/
├── services/
├── config/
├── utils/
└── .env.example
```

- Separate *bootstrap* from *app* to make testing easier (export the app without `listen`).
- Add `/health` and *graceful shutdown* (`SIGTERM`/`SIGINT`).

## Configuration and Secrets

- Validate required environment variables at startup and fail fast if they are missing.
- Never use defaults for secrets (a missing `API_PASSWORD` must not accept `Bearer undefined`).
- Version `.env.example` with all keys and placeholders; ignore `.env*`.
- Do not log secrets or full payloads.

## Essential Middleware

```js
import express from 'express';
import helmet from 'helmet';
import cors from 'cors';

const app = express();

app.disable('x-powered-by');
app.use(helmet());
app.use(cors({ origin: ['https://app.example.com'], credentials: true }));
app.use(express.json({ limit: '100kb' }));
```

- `cors()` without options accepts any origin — use an *allowlist*.
- Small body limit by default; increase it only on upload routes.
- Prefer `multipart/form-data` for files instead of base64 in JSON.
- Set `trust proxy` when behind a proxy/load balancer (needed for correct `req.ip`).

## Authentication and Authorization

- Validate the **ID token/JWT on the server** (signature, `exp`, issuer, and audience).
- Compare secrets with `crypto.timingSafeEqual`, not with `===`.
- Verify **ownership and roles** on every resource; do not trust IDs from body/query.
- Protect administrative endpoints and manual jobs (do not leave internal triggers public).
- Return 401 for unauthenticated and 403 for unauthorized.

## Validation

- Use `zod`, `joi`, or `express-validator` on body, query, and params.
- Whitelist fields; never forward the entire `req.body` to third-party APIs.
- Validate size, type, and format before calling external services.

## Errors

- One central *error handler* at the end of the chain.
- Log the full error on the server; return a generic message to the client.
- Do not expose `error.message`, stack traces, or upstream details.
- Use correct HTTP codes and a consistent error format.

```js
app.use((err, req, res, next) => {
  logger.error('Unhandled error', { requestId: req.id, err });
  res.status(500).json({ error: 'Internal server error' });
});
```

## Rate Limiting and Cache

- `express-rate-limit` per route; different limits for login and reads.
- In multi-instance setups, use a shared store (Redis) — local memory does not sync.
- Cache with TTL and explicit invalidation; in-memory only works for one instance.
- Avoid Maps without cleanup (memory leak) for rate limit/cache.

## Logging and Observability

- Structured logger (`pino`/`winston`) with levels and `request-id`.
- *Redact* `authorization`, cookies, tokens, and PII.
- Do not use `console.log` with whole objects in production.
- Measure latency and errors per route; alert on 5xx and authentication failures.

## Checklist

- [ ] Required env vars validated at startup
- [ ] Complete `.env.example` and `.env` ignored
- [ ] CORS with allowlist and limited body
- [ ] Tokens validated on the server with roles/ownership
- [ ] Internal endpoints authenticated
- [ ] Input validation with whitelist
- [ ] Central error handler without leaks
- [ ] Rate limit with shared store (if multi-instance)
- [ ] Structured logs without secrets
- [ ] `/health` and graceful shutdown

---

## Node.js Interview Questions

Questions to test your knowledge of the Node.js runtime. Try to answer without searching.

### Fundamentals
- [ ] 1. What is Node.js and how is it different from JavaScript?
- [ ] 2. What is the difference between CommonJS and ES Modules?
- [ ] 3. What is the Event Loop and why is it important?
- [ ] 4. What is the difference between synchronous and asynchronous code?
- [ ] 5. What is the difference between process.nextTick(), setImmediate(), and setTimeout()?

### Intermediate
- [ ] 6. Is Node.js really single-threaded?
- [ ] 7. What is the difference between Promise.all() and Promise.allSettled()?
- [ ] 8. What are Streams and when should you use them?
- [ ] 9. What is a Buffer in Node.js?
- [ ] 10. What is Middleware in Express?
- [ ] 11. How do you handle errors in asynchronous code in Node.js?
- [ ] 12. What is the difference between dependencies and devDependencies?

### Advanced
- [ ] 13. What happens when Node.js receives 1,000 concurrent HTTP requests?
- [ ] 14. What is the difference between worker_threads and child_process?
- [ ] 15. What is backpressure in Node.js Streams?
- [ ] 16. What can block the Event Loop?
- [ ] 17. How does Node.js handle CPU-intensive tasks?
- [ ] 18. What is the difference between authentication and authorization?
- [ ] 19. How would you implement rate limiting in a Node.js API?
- [ ] 20. How would you investigate a memory leak in a Node.js application?
