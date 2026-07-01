## 2024-07-01 - Consistent Keyboard Focus Styles
**Learning:** Relying on default browser focus outlines leads to inconsistent accessibility experiences across different browsers, and basic `focus:` classes cause unsightly rings when clicking with a mouse.
**Action:** Always prefer `focus-visible:outline-none focus-visible:ring-4 focus-visible:ring-moss/20` (or `/10`) for interactive elements like buttons and sidebar links to ensure clear keyboard navigability while preserving a clean mouse-click experience.
