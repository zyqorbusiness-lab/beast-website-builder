# Changelog

## 1.1.0 — 2026-12-04 (branch `upgrade/552-breakdowns`, PR #1)

Taste round + big upgrade. The owner rejected the award-library Top 30 and
gave @ayzz.thedesigner (product-hero websites) and @uidesignmahsa (app
redesigns) as taste references; this release rebuilds around that taste.

### Added
- `docs/taste-profile/` — Zyqor Taste Profile, ayzz pattern notes, mahsa app
  pattern summary, 114 taste-matched live references
  (`matched-references.csv`), 15 deep teardown cards, 18 app UI pattern
  cards, 9 similar designers.
- 3 skills (43 → 46): `app-redesign-system`, `product-hero-system`,
  `figma-to-code-workflow`.
- 8 components (15 → 23): `colourway-morph`, `travelling-product`,
  `giant-type-hero`, `orbit-fan`, `exploded-callouts`, `app-product-page`,
  `info-cards`, `bottom-nav`. Gallery `components/index.html` now shows all
  23 (previews are screenshots of each demo, credited).
- Blender: `product_podium.py` (product-in-a-world podium scene) and
  `colourway_variants.py` (4 colourway renders/GLBs); renders stay out of
  git, scripts + credits in repo.
- `docs/README.md` index linking references, taste profile, teardowns,
  legal templates and the pre-build map.

### Earlier on this branch (same PR)
- 552-site breakdown library + Top-30 deep teardowns
  (`docs/website-references-500/`), 30 WCAG-checked palettes, pre-build map,
  original legal templates, Blender font fix + `product_hero.py`,
  `search-expand` component (15th).

### Removed
- `assets/font/instrumentserif-italic.woff2` — exact duplicate (md5) of
  `instrumentserif-400-italic.woff2`, zero references. Its credit file is
  kept for the owner to decide (credits are never removed silently).
  Everything else audited stays: see the faltu audit summary in the PR
  discussion (duplicate pool and the 14.4 MB GLB double-storage are
  owner-decision items, not deletions).

### Not verified
Browser QA of new components (1440/390/360 + reduced motion), real devices,
Safari/WebKit, screen readers, EEVEE/GPU renders, GLBs in a browser
configurator. Instagram profiles not directly read (not connected).
