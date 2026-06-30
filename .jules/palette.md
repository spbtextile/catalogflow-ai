## 2026-06-30 - Keyboard Accessibility Focus Rings
**Learning:** The design system uses custom Tailwind colors (moss, ink, paper). To ensure consistent keyboard accessibility focus states across interactive elements like buttons, it is crucial to use focus-visible instead of plain focus to prevent unsightly mouse-click rings while preserving strict keyboard navigation styling.
**Action:** Use focus-visible:outline-none focus-visible:ring-4 focus-visible:ring-moss/20 (or /10) on all button and interactive element classes.
