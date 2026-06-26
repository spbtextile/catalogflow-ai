## 2024-06-26 - Better Focus States
**Learning:** For consistent keyboard accessibility focus states across interactive elements like buttons, using bare `focus` variants creates unsightly mouse-click rings.
**Action:** Always prefer `focus-visible:outline-none focus-visible:ring-4 focus-visible:ring-moss/20` (or `/10`) over bare `focus` variants to preserve strict keyboard navigation styling while keeping mouse clicks clean.
