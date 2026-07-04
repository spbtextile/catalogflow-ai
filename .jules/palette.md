## 2024-07-04 - Keyboard Accessibility Focus States
**Learning:** Using `focus` variants on interactive elements (like buttons and links) creates unsightly rings when users click them with a mouse, leading developers to remove them and accidentally break keyboard accessibility.
**Action:** Always prefer `focus-visible:outline-none focus-visible:ring-4 focus-visible:ring-moss/20` (or similar opacity) for interactive elements to ensure strict keyboard navigation styling is preserved without affecting mouse clicks.
