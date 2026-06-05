## 2024-05-24 - Custom Tailwind Color Focus Indicators
**Learning:** The design system uses custom Tailwind colors (like `moss` and `ink`). Bare `focus` classes trigger unsightly rings on mouse click, while relying on default browser focus states creates an inconsistent look with custom colors.
**Action:** For consistent, accessible keyboard navigation focus states across interactive elements (like buttons), always use `focus-visible:outline-none focus-visible:ring-4 focus-visible:ring-moss/20` (or `/10`) rather than standard `focus` variants to ensure only keyboard users see the ring.
