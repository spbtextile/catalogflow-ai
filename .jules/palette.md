## 2024-07-02 - Accessible focus states for buttons
**Learning:** For consistent keyboard accessibility focus states across interactive elements like buttons, it's better to use `focus-visible:outline-none focus-visible:ring-4 focus-visible:ring-moss/20` over bare `focus` variants to prevent unsightly mouse-click rings while preserving strict keyboard navigation styling.
**Action:** Always prefer `focus-visible` utilities for focus styling on buttons and links across the app.
