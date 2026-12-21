# DeckCover

The cover (layout "표지01") and section-divider (layouts "간지01·02") slides of the DOUZONE_2026 deck template: a full-bleed light glass background, the "Authentic innovation, AX and More" slogan at top left, a large title, and a white band at the bottom with the logo and the Confidential notice.

## Anatomy (1px = 1pt, 960×540)

- Background: `assets/Slides/cover-light.jpg` for the cover and `assets/Slides/divider-light.jpg` for section dividers. Dark alternatives (`cover-dark-layers`, `cover-dark-network`, `cover-dark-lens`) go with `slogan-ax-and-more-white.png` and white text.
- Slogan: `assets/Logos/slogan-ax-and-more-dark.png` at x=69, y≈44, 150px wide.
- Title in `deck-cover-title` and `navy-800`, then a 64×2 `blue-600` rule and one bold 17px lead line in `navy-900`.
- Document name and date in 10px `navy-800` below.
- Bottom band: `surface` white, 104px tall, with `assets/Logos/douzone-logo-deck.png` about 110px wide. Below it sits the Confidential badge (`confidential-badge.png` plus the word in `red-700`) and the notice in `deck-caption`.

## Section divider

Keep the same background, slogan and band, and add:

- `AGENDA 0n` in 12px bold `blue-600`.
- The section title in `deck-cover-title`.
- The one-line message in `deck-section-sub`, `blue-600`, over a 2px `blue-600` rule.
- Three headline figures in `deck-kpi-lg` on a translucent white panel, separated by 1px `rule` lines. Each figure has a bold 12.75px label and 12px `slate-700` bullets.

## Don't

- Don't put text on the glass highlight at the right of the background.
- Don't replace the slogan image with typed text: its gradient is part of the mark.
