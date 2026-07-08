## 2026-07-08 - Consistent Keyboard Focus Indicators
**Learning:** Many interactive elements like buttons lack explicit `focus-visible` styling, which degrades keyboard accessibility. Using standard mouse `focus` rings can look unsightly on click, whereas `focus-visible` ensures only keyboard users see the focus ring.
**Action:** Always prefer `focus-visible:outline-none focus-visible:ring-4 focus-visible:ring-moss/20` (or `/10`) over bare `focus` variants to preserve strict keyboard navigation styling without affecting mouse clicks.
