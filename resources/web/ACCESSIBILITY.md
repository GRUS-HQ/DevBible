# Accessibility (A11Y)

Practices to make interfaces usable by keyboard, screen readers, and people with low vision. Complements the [frontend architecture](./FRONTEND.md) and [Next.js](./NEXTJS.md) guides, plus [SECURITY.md](../security/SECURITY.md).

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
