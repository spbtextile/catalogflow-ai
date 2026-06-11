## 2026-06-11 - Consistent Keyboard Accessibility
**Learning:** In this specific design system, default `focus` states are visually unpleasant for mouse users (creating unsightly clicks), and interactive elements like buttons and sidebar links lack clear keyboard focus indicators by default.
**Action:** Always prefer `focus-visible:outline-none focus-visible:ring-4 focus-visible:ring-moss/20` (or `/10` for secondary/lighter items) over bare `focus` variants on interactive elements to ensure strict keyboard navigation styling without impacting mouse users.
