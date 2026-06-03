## 2026-06-03 - Focus Visible Classes
**Learning:** In the CatalogFlow AI design system, strict keyboard accessibility focus states are needed for interactive elements, but standard `focus` states create unsightly mouse-click rings.
**Action:** Always prefer `focus-visible:outline-none focus-visible:ring-4 focus-visible:ring-moss/20` (or `/10`) for buttons and links. This ensures screen reader/keyboard users can easily see their active element, while keeping the UI clean for mouse/touch users.
