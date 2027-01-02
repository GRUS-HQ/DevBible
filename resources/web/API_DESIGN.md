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
- [13. Timeouts and retries](#13-timeouts-and-retries)
- [14. Async jobs](#14-async-jobs)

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
- Offset pagination (page numbers, `Skip`/`Take`) is simple and supports direct navigation, but deep pages make the database process every skipped row.
- Keyset pagination continues from the last record's sort value instead of skipping rows. It needs an indexed, stable sort and fits sequential navigation (feeds, infinite scroll) better than page numbers.
- Filter and sort with query params: `?status=active&sort=-createdAt`.

## 5. DTOs, not the database schema

- Validate every request body against a schema before it reaches business logic.
- Map what goes out. Internal IDs, audit columns, and password hashes stay inside.

## 6. Rate limiting

- One noisy client cannot take down the API for everyone else.
- A token bucket allows short bursts while blocking sustained floods.
- Return `429` with `Retry-After`. With more than one instance, store counters in Redis.

## 7. Idempotent writes

- `GET`, `PUT`, and `DELETE` are idempotent by definition. `POST` is not.
- Accept the `Idempotency-Key` header on `POST` and repeat the first response on retry.
- While the first request is still running, answer retries with `409` instead of starting duplicate work; replay the stored response when it finishes.
- If the same key arrives with a different body, reject with `422`.
- Idempotency at your server does not cover a crash after a payment provider accepted the charge. Use the provider's own idempotency mechanism for that case.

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

## 13. Timeouts and retries

- Every outbound call needs a timeout. Without one, a hung dependency hangs your request forever.
- Every retry needs exponential backoff and jitter. Without them, all clients retry at the same instant and keep a recovering server down.

## 14. Async jobs

- If work takes more than a few seconds, do not hold the request open. Return `202 Accepted` with a job ID and let the client poll for status or receive a webhook when the job finishes.

---

## See also

- [SYSTEM_DESIGN.md](../architecture/SYSTEM_DESIGN.md): rate limiting, idempotency, and API Gateways
- [SECURITY.md](../security/SECURITY.md): authentication, authorization, and input validation
- [PATTERNS.md](../distributed-systems/PATTERNS.md): API Gateway and integration patterns
