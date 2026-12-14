# Plan (approved by Stephen 2026-12-14)
- Scenes: Hero (crown + wordmark), GTA VI (pinned, 3 beats), Warzone, SHORTS LIVE, links footer.
- Look: ink #0B0B0D, bone #F7F8F1, crown red #D91E18 / hot #FF003A, Vice City dusk for GTA, crimson/bone/slate for Warzone. Display font Bebas Neue stack (Impact fallback). Chamfered boxes, no pills. Kept apart from Night Roast / Crema Clip.
- Engine: no-GSAP, one rAF loop sets --t/--o/--g; motion only under prefers-reduced-motion: no-preference + html.motion; transform/opacity only; CSS sticky pin at >=900x640.
- Host: GitHub Pages from main root, CNAME kingsandcoffee.com (root domain moves from Streamlabs to GitHub Pages; decided 2026-12-14, replaces the play. subdomain plan). No build step. Streamlabs restyle lives in streamlabs/custom.css.
- Open: swap placeholder crown (assets/crown.svg) for the real Flat Red 3-Point Crown vector; add Streamlabs link URL; no schedule shown until Stephen confirms one.
