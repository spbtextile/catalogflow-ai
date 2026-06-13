## 2024-06-13 - [Consistent Focus States]
**Learning:** Found multiple UI components (inputs, textareas, selects, and buttons) using bare `focus` variants which can result in unsightly rings on mouse click, while many buttons lacked focus states altogether making keyboard navigation difficult.
**Action:** Consistently apply `focus-visible:outline-none focus-visible:ring-4 focus-visible:ring-moss/20` (or `moss/10` depending on context) across interactive elements to ensure clear keyboard accessibility without degrading mouse user experience.
