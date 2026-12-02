# Next.js

Structure, caching, configuration, and security in Next.js (App Router). Complements the [frontend architecture](./FRONTEND.md), [SECURITY.md](../security/SECURITY.md), and [API_DESIGN.md](./API_DESIGN.md).

## Index

- [App Router Structure](#app-router-structure)
- [Server vs Client Components](#server-vs-client-components)
- [Route Handlers and Caching](#route-handlers-and-caching)
- [Configuration](#configuration)
- [Security and Headers](#security-and-headers)
- [Images and Performance](#images-and-performance)
- [Quality](#quality)
- [Checklist](#checklist)

## App Router Structure

```
app/
├── layout.tsx        # root layout (html/body)
├── page.tsx          # home page
├── globals.css
└── api/
    └── resource/
        └── route.ts  # route handler
components/
├── ui/               # primitives (shadcn/Radix)
└── feature/          # domain components
lib/                  # utils and clients
```

- `layout.tsx` defines `<html lang>`, metadata, and providers.
- Domain components separated from UI primitives.

## Server vs Client Components

- Server Components by default; `"use client"` only when there is state, effects, or browser APIs.
- Do not pass secrets or Admin clients to client components.
- Calls to internal APIs in Server Components avoid round-trips in the browser.
- Avoid `useEffect` for data that can be fetched on the server.

## Route Handlers and Caching

- Define runtime when needed (`export const runtime = 'nodejs'` for Node SDKs).
- Explicit cache: `export const revalidate = 60` or `fetch(url, { next: { revalidate: 60 } })`.
- For data that changes little (statistics, catalog), cache instead of querying the database on every request.
- Validate input and limit the response; do not return everything without pagination.
- Do not return `200` with `{ error }` in the body — use the correct HTTP status.
- Protect routes that expose sensitive data and apply rate limiting when applicable.

## Configuration

```js
// next.config.mjs
const nextConfig = {
  // do not use ignoreBuildErrors
  images: {
    remotePatterns: [{ protocol: 'https', hostname: 'example.com' }],
  },
}
export default nextConfig
```

- **Do not** enable `typescript.ignoreBuildErrors` or `eslint.ignoreDuringBuilds`.
- **Do not** disable `images.unoptimized` without a reason (e.g., static export).
- One lockfile (`package-lock.json` **or** `pnpm-lock.yaml`), never both.
- Fix the `name` in `package.json` and remove generator metadata (`generator: "v0.app"`).

## Security and Headers

```js
const securityHeaders = [
  { key: 'X-Frame-Options', value: 'DENY' },
  { key: 'X-Content-Type-Options', value: 'nosniff' },
  { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
  { key: 'Permissions-Policy', value: 'camera=(), microphone=(), geolocation=()' },
  { key: 'Content-Security-Policy', value: "default-src 'self'; img-src 'self' data: https:;" },
]
```

- Apply headers via `next.config` or middleware.
- CSP with inline scripts requires `nonce`/hash; recalculate after changing inline HTML.
- Do not expose `NEXT_PUBLIC_*` with secrets; those variables go to the browser.
- Use `server-only` for modules that must never reach the client.

## Images and Performance

- Use `next/image` with `width`/`height` or `fill` + `sizes`.
- Configure `remotePatterns` instead of disabling optimization.
- Avoid large libraries without *code splitting*; import icons individually.
- Measure Core Web Vitals and avoid blocking data in the `layout`.

## Quality

- ESLint installed **and** configured (the `lint` script must work).
- `tsc --noEmit` in CI, with no ignored errors in the build.
- Component and route handler tests.
- CI: `lint` → `typecheck` → `test` → `build`.

## Checklist

- [ ] No `ignoreBuildErrors`/`ignoreDuringBuilds`
- [ ] One lockfile and clean `package.json`
- [ ] ESLint configured and running
- [ ] Security headers set
- [ ] Route handlers with correct cache/validation/status
- [ ] Secrets server-only
- [ ] Optimized images
- [ ] Metadata, `lang`, and accessibility reviewed
