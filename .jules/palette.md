## 2026-06-29 - Consistent Keyboard Accessibility Focus States
**Learning:** Relying purely on default browser focus rings or simple hover states leaves keyboard users with inconsistent or missing visual feedback, especially when navigating through custom styled buttons and links.
**Action:** Always prefer `focus-visible:outline-none focus-visible:ring-4 focus-visible:ring-moss/20` over bare `focus` variants on interactive elements (like buttons and links) to prevent unsightly mouse-click rings while preserving strict, highly-visible keyboard navigation styling across the design system.
