## 2024-06-18 - Consistent Keyboard Focus Styling
**Learning:** The design system uses custom Tailwind colors (`moss`, `ink`, `paper`). Bare `focus` variants cause unsightly mouse-click rings.
**Action:** Always prefer `focus-visible:outline-none focus-visible:ring-4 focus-visible:ring-moss/20` (or `/10`) for consistent keyboard accessibility focus states across interactive elements like buttons and links.
