## 2024-03-21 - [Consistent Keyboard Focus States]
**Learning:** Adding consistent focus states using `focus-visible` (specifically `focus-visible:outline-none focus-visible:ring-4 focus-visible:ring-moss/20` or `ring-moss/10`) is crucial for keyboard accessibility while avoiding unsightly mouse-click rings.
**Action:** When adding or modifying interactive elements (buttons, links), always apply these `focus-visible` utility classes using the existing design system colors (like `moss`) instead of bare `focus` variants.
