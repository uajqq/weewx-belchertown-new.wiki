Use `custom.css` for CSS changes that will be retained across skin upgrades.

Create `custom.css` in the generated site directory for this report, usually the New Belchertown `HTML_ROOT`. After the next report run, New Belchertown will load that file after the built-in styles.

Keep custom CSS small and specific. If you are changing layout, test both light and dark mode and check the mobile view.

The 2.1 series uses Bootstrap 5.3.3 and native Bootstrap color modes. Review older custom CSS for Bootstrap 3 selectors, and do not depend on the removed `new-belchertown-dark.min.css`. Dark-specific skin rules can continue to target `.dark`, while Bootstrap components also respond to `html[data-bs-theme="dark"]`.
