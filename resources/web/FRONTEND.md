# Frontend Architecture

## Folder Structure (React)

```
src/
├── api/            # API calls and configuration
├── assets/         # Images, fonts, static media
├── components/     # Reusable UI components
│   ├── layout/
│   └── ui/
├── context/        # Global state (React Context API)
├── data/           # Static or mock data
├── hooks/          # Custom hooks (reusable logic)
├── pages/          # Pages and route components
├── redux/          # Advanced global state (Redux Toolkit)
├── services/       # Business logic and related functions
└── utils/          # Utility and helper functions
```

## Learning Plan

| Phase | Topics |
|-------|--------|
| 1. Fundamentals | HTML, CSS, JavaScript, DOM, ES6+ |
| 2. React | Components, Props, State, useEffect, Forms, Routing |
| 3. Architecture | Folder structure, separation of concerns |
| 4. Professional Level | Custom Hooks, Context API, Redux Toolkit, Auth, Protected Routes, API Layer, Error Handling |
| 5. Advanced | TypeScript, React Query, Next.js, Testing, Performance, CI/CD |

## Accessibility

See [Accessibility (A11Y)](#accessibility-a11y) for keyboard navigation, focus, ARIA, contrast, and forms. Accessibility is part of the definition of done for any component, not an extra.

## Golden Rule

> Disorganized structure does not hurt on Day 1. It destroys productivity on Day 100.


---

# Next.js

Structure, caching, configuration, and security in Next.js (App Router). Complements the frontend architecture above, [SECURITY.md](../security/SECURITY.md), and [API_DESIGN.md](./API_DESIGN.md).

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


---

# Accessibility (A11Y)

Practices to make interfaces usable by keyboard, screen readers, and people with low vision. Complements the frontend architecture and Next.js guides in this file, plus [SECURITY.md](../security/SECURITY.md).

## Index

- [Keyboard Navigation](#keyboard-navigation)
- [Focus](#focus)
- [ARIA](#aria)
- [Contrast & Motion](#contrast--motion)
- [Forms](#forms)
- [Quick Checklist](#quick-checklist)

## Keyboard Navigation

| Practice | Description |
|----------|-------------|
| Skip link | Target (`#main` or equivalent) exists on all pages and becomes visible on focus |
| Focus order | Follows the page's visual and logical order |
| Focus trap | Modals and menus trap focus while open |
| Focus restore | Return focus to the button that opened the menu/modal on close |
| Shortcuts | Do not intercept keys without an alternative or a way to disable them |

## Focus

| Practice | Description |
|----------|-------------|
| `:focus-visible` | Never remove on buttons, links, and inputs |
| Contrast | Visible focus indicator in both themes (light/dark) |
| Consistency | Same focus style on all interactive elements |

## ARIA

| Practice | Description |
|----------|-------------|
| `aria-current="page"` | Apply to the active navigation link |
| `aria-expanded` / `aria-controls` | Correct on menu and accordion toggles |
| Landmarks | Use `header`, `nav`, `main`, and `footer` with accessible labels |
| Dynamic content | `aria-live` for status messages and errors |
| Sparing use | Prefer semantic HTML; ARIA only when necessary |

## Contrast & Motion

| Practice | Description |
|----------|-------------|
| Contrast | WCAG AA: 4.5:1 for normal text, 3:1 for large text |
| `prefers-reduced-motion` | Respect the preference and remove animations without hiding content |
| Intermediate states | Avoid elements stuck at `opacity: 0` after removing animations |
| Blur and overlays | Ensure overlaid text remains legible in both themes |
| Resizing | Text usable up to 200% without content loss |

## Forms

| Practice | Description |
|----------|-------------|
| Labels | Every input has an associated `<label>` or `aria-label` |
| Errors | Identify the field and describe the error; do not rely on color alone |
| Autocomplete | Correct attributes (`email`, `current-password`, etc.) |
| Language | `<html lang>` synced with the page's effective language |

## Quick Checklist

- [ ] Functional skip link visible on focus
- [ ] Complete keyboard navigation
- [ ] Visible focus restored when closing overlays
- [ ] Correct ARIA without excess
- [ ] WCAG AA contrast
- [ ] `prefers-reduced-motion` respected
- [ ] Accessible labels, errors, and language
