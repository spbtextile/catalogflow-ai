## 2024-06-09 - Consistent Keyboard Focus Visibility
**Learning:** Using generic `focus:` styling often results in unsightly rings during regular mouse clicks, leading developers to either remove them entirely or keep poor ones.
**Action:** Use `focus-visible:outline-none focus-visible:ring-4 focus-visible:ring-moss/20` (or `ring-moss/10` for darker elements) on interactive elements like `button`, `input`, and `Link` to ensure keyboard navigation remains highly visible without degrading the mouse/touch experience.
