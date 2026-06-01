## 2024-06-01 - Focus Visible for Accessibility
**Learning:** For custom design systems like CatalogFlow AI which uses specific Tailwind colors like `moss`, applying `focus` variants blindly creates unsightly focus rings on mouse-click that users may complain about. However, accessibility is crucial.
**Action:** Always prefer `focus-visible:outline-none focus-visible:ring-4 focus-visible:ring-moss/20` (or `/10`) over bare `focus` variants to preserve strict keyboard navigation styling without negatively impacting the mouse user experience.
