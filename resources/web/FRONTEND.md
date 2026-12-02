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

See [Accessibility (A11Y)](./ACCESSIBILITY.md) for keyboard navigation, focus, ARIA, contrast, and forms. Accessibility is part of the definition of done for any component, not an extra.

## Golden Rule

> Disorganized structure does not hurt on Day 1. It destroys productivity on Day 100.
