# ambertune-site

Public pages for the Ambertune Android app (GitHub Pages): landing, `privacy`, `terms`.

This folder is the source of the public repo `luanitvn/ambertune-site`. Copy its contents to the root of that repo and enable GitHub Pages (Settings › Pages › Deploy from a branch › `main`, `/ (root)`).

- Privacy: https://luanitvn.github.io/ambertune-site/privacy
- Terms: https://luanitvn.github.io/ambertune-site/terms

Source of the policy and terms: `docs/legal/` in the app repository. Edit there first, then rebuild with `python3 tools/design-gen/site.py <repo> "<effective date>"` and copy here.

Font: Manrope is self-hosted (`manrope.woff2`, SIL OFL 1.1, license in `OFL.txt`); the pages load nothing from third-party hosts.
