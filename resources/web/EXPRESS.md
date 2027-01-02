# API Node.js / Express

Express API structure, configuration, and hardening in production. Complements the [REST rules](./API_DESIGN.md), [SECURITY.md](../security/SECURITY.md), and [CODE_REVIEW.md](../practices/CODE_REVIEW.md).

## Index

- [Structure](#structure)
- [Configuration and Secrets](#configuration-and-secrets)
- [Essential Middleware](#essential-middleware)
- [Authentication and Authorization](#authentication-and-authorization)
- [Validation](#validation)
- [Errors](#errors)
- [Rate Limiting and Cache](#rate-limiting-and-cache)
- [Logging and Observability](#logging-and-observability)
- [Express vs NestJS](#express-vs-nestjs)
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

- `cors()` without options accepts any origin: use an *allowlist*.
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
- In multi-instance setups, use a shared store (Redis). Local memory does not sync.
- Cache with TTL and explicit invalidation; in-memory only works for one instance.
- Avoid Maps without cleanup (memory leak) for rate limit/cache.

## Logging and Observability

- Structured logger (`pino`/`winston`) with levels and `request-id`.
- *Redact* `authorization`, cookies, tokens, and PII.
- Do not use `console.log` with whole objects in production.
- Measure latency and errors per route; alert on 5xx and authentication failures.

## Express vs NestJS

Both handle the same HTTP request differently:

- **Express** passes the request through middleware to the route handler. You decide how to organize the rest of the application.
- **NestJS** has a defined request lifecycle: guards handle authorization, interceptors run before and after the handler, and pipes take care of validation and transformation. It provides a module-based structure with built-in dependency injection.

Note that NestJS uses Express by default, but it can also run on Fastify. Choosing NestJS is choosing structure and conventions, not a different HTTP layer.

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
