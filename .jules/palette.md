## 2024-05-14 - Keyboard focus states for interactive elements
**Learning:** For consistent keyboard accessibility focus states across interactive elements like buttons, using bare `focus` utility variants can lead to unsightly rings when a user clicks with a mouse.
**Action:** Always prefer `focus-visible:outline-none focus-visible:ring-4 focus-visible:ring-moss/20` (or `/10`) over bare `focus` variants to preserve strict keyboard navigation styling without compromising mouse-click aesthetics.
