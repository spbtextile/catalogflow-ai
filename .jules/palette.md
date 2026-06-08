## 2026-06-08 - Focus visibility styles for keyboard accessibility
**Learning:** Using `focus-visible:outline-none focus-visible:ring-4 focus-visible:ring-moss/20` on interactive elements like buttons and links improves keyboard accessibility by showing a clear focus indicator, without showing unsightly rings when a mouse user clicks on them.
**Action:** Always prefer `focus-visible` utility classes with a ring for focus states instead of bare `focus` variants for all interactive elements to ensure an accessible, seamless experience across both keyboard and mouse users.
