## 2024-06-15 - Focus States for Keyboard Accessibility
**Learning:** Using `focus` variants applies styles indiscriminately on both mouse clicks and keyboard focus, which causes unsightly rings on click and often leads to them being removed altogether (harming a11y).
**Action:** Always prefer `focus-visible:outline-none focus-visible:ring-4 focus-visible:ring-moss/20` (or `/10`) for consistent, accessible focus states across interactive elements like buttons and links without degrading mouse user experience.
