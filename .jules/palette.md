## 2024-06-04 - Keyboard Accessibility Focus States
**Learning:** Adding customized `focus-visible` states to interactive elements like buttons and links significantly improves keyboard accessibility and navigation without degrading the mouse-click experience. Relying only on `focus` may result in unsightly outlines upon clicks.
**Action:** Always prefer using `focus-visible` (e.g., `focus-visible:outline-none focus-visible:ring-4 focus-visible:ring-moss/20`) to ensure strict keyboard navigation styling while preventing unwanted artifacts during mouse clicks.
