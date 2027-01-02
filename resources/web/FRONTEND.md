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

## CSS-only carousel

A horizontal card row with scroll buttons can be built with Flexbox, scroll snap, and `::scroll-button()` without JavaScript. The browser generates focusable buttons, scrolls by about one page per click, and disables each button when there is nothing more to scroll in that direction.

```html
<ul class="carousel">
  <li>Design</li>
  <li>Development</li>
  <li>Photography</li>
</ul>
```

```css
.carousel {
  display: flex;
  gap: 1rem;
  padding: 0;
  overflow-x: auto;
  overscroll-behavior-x: contain;
  scroll-snap-type: x mandatory;
}

.carousel li {
  flex: 0 0 100%;
  list-style: none;
  scroll-snap-align: start;
}

.carousel::scroll-button(left) {
  content: "←" / "Previous";
}

.carousel::scroll-button(right) {
  content: "→" / "Next";
}

.carousel::scroll-button(*):disabled {
  visibility: hidden;
}
```

Without scroll snap the buttons still work, but items may stop between snap points. Keep the buttons visible with `:focus` styles for keyboard users.

**Support:** `::scroll-button()` is experimental and not Baseline. Check the browser support table before relying on it in production; the scrollable row itself remains usable as a plain horizontal scroll container as a fallback. See [MDN: `::scroll-button()`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/::scroll-button) and [Creating CSS carousels](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Overflow/Carousels).

## Text truncation in flex and grid layouts

`text-overflow: ellipsis` often fails in flex layouts: the text does not get cut and instead pushes sibling elements out of the container. The cause is usually one level up, on the flex item.

By default a flex item has `min-width: auto`, which means it refuses to shrink below its content size. With `white-space: nowrap`, the content is the full line of text, so the item stays as wide as the line and the ellipsis never appears.

```css
.row { display: flex; }

.text {
  flex: 1;
  min-width: 0; /* allow the item to shrink below its content */
}

.text p {
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}
```

`min-width: 0` removes the limit: the item can shrink, the paragraph shrinks with it, and the ellipsis shows up. CSS Grid has the same problem: a `1fr` column will not get smaller than its content either. Use `minmax(0, 1fr)` there.

When something overflows in a flex or grid layout, check `min-width`/`minmax` before anything else.

## Golden Rule

> Disorganized structure does not hurt on Day 1. It destroys productivity on Day 100.
