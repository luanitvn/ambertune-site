# ambertune-site

Public pages for the Ambertune Android app (GitHub Pages): landing, `privacy`, `terms`.

This folder is the source of the public repo `luanitvn/ambertune-site`. Copy its contents to the root of that repo and enable GitHub Pages (Settings › Pages › Deploy from a branch › `main`, `/ (root)`).

- Privacy: https://luanitvn.github.io/ambertune-site/privacy
- Terms: https://luanitvn.github.io/ambertune-site/terms

Source of the policy and terms: `docs/legal/` in the app repository. The landing copy, styles and script live in `tools/design-gen/site-src/` (`landing.html`, `site.css`, `site.js`); colours come from `design-system/tokens.json`. Edit there first, then rebuild with `python3 tools/design-gen/site.py <repo> "<effective date>"` and copy here. Do not edit the generated `*.html` or `assets/` by hand.

Pages are in English and Vietnamese (switch in the header; default follows the browser language, `#en` / `#vi` in the URL forces one). The legal text itself is English only, with a short Vietnamese note. Phone frames are drawn in HTML/CSS; animation stops under `prefers-reduced-motion`.

Font: Manrope is self-hosted (`manrope.woff2`, SIL OFL 1.1, license in `OFL.txt`); the pages load nothing from third-party hosts.
