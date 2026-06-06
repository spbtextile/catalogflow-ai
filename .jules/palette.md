## 2024-05-15 - Focus Visible over Focus
**Learning:** In this design system, using plain `focus:ring` classes causes unsightly visual rings when users simply click on buttons or inputs with their mouse, which degrades the visual polish of the app.
**Action:** Always prefer `focus-visible:outline-none focus-visible:ring-4 focus-visible:ring-moss/20` (or `/10`) over bare `focus` variants across all interactive elements (buttons, inputs, links) to preserve strict keyboard navigation styling without compromising mouse click UX.
