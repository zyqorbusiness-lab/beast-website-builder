# Zyqor Taste Profile (2026-12-04)

Why this exists: the 552-site award library's Top 30 were rejected by the
owner ("mujhe website pasand nahi aya ak vi"). His taste references are two
Instagram designers, given 2026-12-04:

- [@ayzz.thedesigner](https://www.instagram.com/ayzz.thedesigner) — website
  design/redesign (ZZ Studio). Studied in
  [how-top-designers-build-unique-sites.md](../how-top-designers-build-unique-sites.md)
  §9 from his 499 public posts (Oct 27 2026).
- [@uidesignmahsa](https://www.instagram.com/uidesignmahsa) — app redesigns
  (Starbucks, Google Maps, Amazon, Spotify, Audible, Gmail, Monzo), from
  post summaries via social search 2026-12-04; profile not directly read
  (Instagram not connected to Muse).

Combined taste, one line: **clean, product-focused, animated hero/product,
clear hierarchy, minimal clutter — not heavy award WebGL worlds.**

## The profile

| Dimension | Rule | Source |
|---|---|---|
| Layout | One big rounded browser/app card or full-bleed product stage; one idea per screen; numbered dots/rail for chapters | §9 (ayzz signature) |
| Colour | One saturated colour per screen, set by the product/variant; background, headline and buttons flood with it on variant switch (colourway morph) | §9 pattern A |
| Type | Very heavy condensed headlines, viewport-wide word behind the product; word swaps per variant | §9 pattern B |
| Buttons | Pill buttons everywhere; one primary action per screen; visible press/focus states | §9; mahsa post summaries |
| Motion | Product travels across chapters while layout rearranges (smart-animate feel); 3D product rotation on scroll; physical reveals (tear/mask/wipes) | §9 patterns C, D, K |
| Product | Product is the hero and stays on screen; callouts/exploded views explain parts; product sits in a simple world (podium/island) | §9 patterns F, H |
| App UI | Hierarchy first: title → price/key fact → one CTA; card discipline (one idea per card); delivery/info as 3-card row; clean bottom nav | mahsa post summaries; [app-ui-patterns.md](app-ui-patterns.md) |
| Clean rule | "Clean website = good website": animated yet responsive and practical; nothing decorative without a job | ayzz reel themes, social search 2026-12-04 |

## What this taste is NOT

- Not heavy WebGL worlds or one-screen "app" demos that hide content
  (the rejected Top 30 style).
- Not cluttered dashboards, dense grids without hierarchy, or experimental
  art portfolios.
- Not AI-slop defaults: purple gradients, neon on black, pure-white canvas
  (see [colour-systems](../../skills/colour-systems/SKILL.md) R4–R8).

## Where each piece lives in Beast

| Taste element | Carrier |
|---|---|
| Colourway morph | [colourway-morph](../../components/colourway-morph/) component + [product-hero-system](../../skills/product-hero-system/SKILL.md) |
| Travelling product | [travelling-product](../../components/travelling-product/) component |
| Giant type behind product | [giant-type-hero](../../components/giant-type-hero/) component |
| Orbit/radial fan | [orbit-fan](../../components/orbit-fan/) component |
| Exploded callouts | [exploded-callouts](../../components/exploded-callouts/) component |
| Product in a world (3D) | [motion-graphics-blender](../../skills/motion-graphics-blender/scripts/product_podium.py) `product_podium.py` + `colourway_variants.py` |
| App product hierarchy | [app-product-page](../../components/app-product-page/) + [app-redesign-system](../../skills/app-redesign-system/SKILL.md) |
| Delivery/info cards | [info-cards](../../components/info-cards/) |
| Bottom navigation | [bottom-nav](../../components/bottom-nav/) |
| Figma → code → motion-fix loop | [figma-to-code-workflow](../../skills/figma-to-code-workflow/SKILL.md) |
| References | [MATCHED-REFERENCES.md](MATCHED-REFERENCES.md) + [matched-references.csv](matched-references.csv) (114 live sites) |
| Deep cards | [deep-cards/index.md](deep-cards/index.md) (15 sites) |
| Similar designers | [similar-designers.md](similar-designers.md) (9 verified) |

## Honesty labels

- ayzz patterns: repo §9 study (Oct 27 2026, 499 posts) + recent reel themes
  from social search 2026-12-04. Instagram profile not directly read in this
  round (not connected).
- mahsa patterns: post summaries via social search 2026-12-04 only.
- Matched references: every URL opened 2026-12-04 (text fetch); visual
  cleanliness/motion judged from structure, not measured fps. No awards
  claimed anywhere in this folder.
- Techniques and structures only: no designs, assets, copy or screenshots
  from ayzz, mahsa or any reference site are reproduced here.
