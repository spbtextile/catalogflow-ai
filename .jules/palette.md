## 2024-05-24 - Focus-visible for interactive elements
**Learning:** For consistent keyboard accessibility focus states across interactive elements like buttons and navigation links, using `focus-visible` instead of bare `focus` variants prevents unsightly mouse-click rings while preserving strict keyboard navigation styling.
**Action:** Always prefer `focus-visible:outline-none focus-visible:ring-4 focus-visible:ring-moss/20` (or `/10`) over bare `focus` variants on interactive elements to ensure both a pleasant mouse experience and excellent keyboard accessibility.
