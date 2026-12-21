Douzone has two faces that share one logo and one typeface, Pretendard. **Documents and decks** follow the DOUZONE_2026 template: deep navy type, one working blue (`blue-600`) for figures and markers, square pale-blue panels, and a glassy "Authentic innovation, AX and More" cover. **The website** (douzone.com) is white and square, with black type and a sky blue (`brand-sky`) that marks what's active. Use the deck rules for anything that reads like a report, proposal, plan or slide; use the web rules for web pages.

## Content fundamentals

- Write in Korean first, with product names in their own Latin spelling: Amaranth 10, OmniEsol, WEHAGO, ONE AI, iCUBE, Bizbox.
- Slide titles state the conclusion with its number: "반복 SW 2,403억 원, 기존 계약을 지키고 첫 청구를 늘립니다", "FY27 영업교육 계획과 본부별 실행 코칭". The subtitle gives the basis in one sentence.
- Write figures as Korean amounts with units (5,337억 원, 3,201개사, 93건) and changes as signed values with percentages (+821억 (+18.2%)). Write fiscal labels as FY26E, FY27B, '26.12 and 1Q.
- Use `·` to list short items and `→` for flows and before-and-after ("레거시 전환 → 가동 → 첫 반복 청구"). Don't use exclamation marks or emoji.
- On the web, put a short label (`eyebrow`) above a section title to name the area, such as SOLUTION or 지속가능경영.
- Body copy uses `word-break: keep-all` so Korean words never split across lines.

## Color: documents and decks (DOUZONE_2026)

- Set titles, card titles and header bars in `navy-900`, body text and labels in `navy-800`, secondary text in `slate-700`, and subtitles and footnotes in `slate-600`.
- `blue-600` is the working blue. Use it for KPI figures, breadcrumbs, page numbers, the 36×4 bar on top of a card and the 3×15 tick before a row title. It reads 5.7:1 on white.
- The DOUZONE_2026 theme accents are the chart series, in this order: `blue-500`, `indigo-500`, `indigo-800`, `violet-600`, `violet-400`, `purple-400`. Use `indigo-800` for the dark share of a stacked bar (반복 SW) and `slate-500` for "other".
- Use `teal-700` for a third category or a completed state, and `orange-700` for risk, churn, decreases or later phases. Put each on white or on its own tint (`tint-teal`, `tint-orange`), never on each other.
- Panels are `deck-panel`, with a `deck-panel-label` column at the left of a summary row. Highlighted cards and bands use `tint-blue`. Hairlines are `rule`, and table lines `rule-strong`.
- `red-700` appears only in the Confidential badge. `logo-sky` belongs to the logo's O's only.

## Color: website

- Use `surface` as the page ground and `surface-subtle` for alternate bands. Set text in `ink`. Body paragraphs can use `gray-650`, and captions `gray-450`.
- Use `brand-sky` for marks, not for reading text: the 2px underline under the active sub-tab, the ring dot before a `subtitle`, pagination dots, and the fill of a hovered outline-primary button (with `surface` text). On white it reads only 2.62:1, so never set text smaller than 24px in it. For small blue text, use `brand-gradient-end` (4.53:1).
- The brand gradient is `linear-gradient(115deg, brand-gradient-start, brand-gradient-end)`. Use it only for a selected tab, a hovered card or a hovered white-outline button, always with `surface` text.
- Dark areas are `navy-deep` (hero visuals) or `ink-strong` (dark buttons, footer text). Put `surface` text on them.
- Dividers are 1px (`hairline`) in `line-subtle`. Use `line` or `line-strong` only where a table needs more weight.
- `gray-400` is the site's disabled gray. White text on it is only 2.85:1, so pair it with a disabled label, never with information the user must read.

## Typography

- Set documents and decks in the `deck` family (Pretendard; files in `fonts/` at 400–700). The Deck styles are points on a 960×540 slide, so 1px = 1pt:
  - `deck-cover-title` (36, bold) for covers and dividers.
  - `deck-title` (23, bold, `navy-900`) for content-slide titles.
  - `deck-subtitle` (10.5) for subtitles and default body text.
  - `deck-kpi` (22) and `deck-kpi-lg` (27) for figures.
  - `deck-card-title` (12, bold) for card and row titles.
  - `deck-body` (9) for card copy.
  - `deck-breadcrumb` (9, bold, `blue-600`) for breadcrumbs.
  - `deck-caption` (7.5) for footnotes. Never go below 7.5.
- Set web pages in the `sans` family with letter-spacing -0.025em. Both `sans` and `deck` are Pretendard (version 1.309, all nine weights from Thin 100 to Black 900 in `fonts/`), including numbers in charts. Noto Sans KR stays in `fonts/` only as the fallback for characters Pretendard lacks. Both fonts are under the SIL Open Font License; the license texts sit beside the files.
- On the web, the section heading is `eyebrow` in brand blue, then `title` in `ink`, centered, with `space-64` below. Use `display` for sub-page banner titles, `heading` for menu and panel heads, and `subtitle` after a `brand-sky` ring dot. Use `body` for copy and buttons, `body-lg` for leads, `body-sm` for secondary links, and `caption` for fine print.

## Slide layout (DOUZONE_2026)

- The template has four layouts: cover (표지), table of contents (목차), section divider (간지) and content (내지). See the `DeckCover` and `DeckContentSlide` components.
- Content slides keep `slide-margin` (38) on both sides, the breadcrumb at y=11, the title at `slide-title-top`, content from `slide-content-top` and a `rule` footer line at `slide-footer-y` with the document name and page number.
- Build content from square panels and cards separated by `panel-gap`, with `panel-pad` inside. Use a `header-bar` in `navy-900` with white text over tables and groups. Use no shadows, no rounded corners and no gradients inside content slides.
- The table of contents lists the sections as rows: number in `deck-agenda-no` `blue-600`, title in bold `navy-800`, a one-line summary and the page range on the right, separated by `rule` lines.

## Spacing, shape and layout (web)

- Corners are square: `radius-none` for buttons, cards, tabs and images. Exceptions are `radius-pill` for small pill controls (language selector), `radius-md` for popups and `radius-round` for dots.
- Buttons are `control-md` tall (44px) with `space-20` side padding, or `control-lg` (64px, at least 240px wide) for primary calls to action. Separate buttons in a row by `space-9` on each side, with `space-80` above the row.
- The page has no shadows. Separate content with hairlines and alternate `surface-subtle` bands instead.
- Use generous vertical rhythm: `space-64` under section titles and `space-80` between major blocks.

## Buttons (from the site's CSS)

| Variant | Rest | Hover |
| --- | --- | --- |
| Outline primary | transparent, `brand-sky` border | `brand-sky` fill, `surface` text |
| Outline white (on imagery) | transparent, white border | brand gradient fill, no border |
| Dark | `ink-strong` fill, `surface` text | `gray-600` fill |
| Outline dark | `ink-strong` border and text | `surface-subtle` fill |
| Gray | `gray-400` fill and border, white text | — |

Focus: the site defines no focus ring of its own. Use a 2px solid `brand-gradient-end` outline offset by 2px (4.53:1 on `surface`).

## Logos and imagery

- In decks and documents, use `assets/Logos/douzone-logo-deck.png` (top right of content slides, bottom left of covers) and the slogan `slogan-ax-and-more-dark.png` (or `-white` on dark covers, `-dark-right` when right-aligned). Mark confidential material with `confidential-badge.png` and the notice line.
- Use the slide backgrounds in `assets/Slides/` only for covers and section dividers: `cover-light` and `divider-light` by default, and the dark `cover-dark-*` images for keynote-style covers.
- On the web, use `assets/Logos/douzone-logo-color.svg` on light grounds, `douzone-logo-white.svg` on dark or gradient grounds, and `douzone-logo-gray.svg` in the footer. Show it 150px wide and never redraw or recolor it.
- Use the site's photography from `assets/Photography/`. The photos are cool, blue-leaning business scenes with hands at work, never posed faces. `main_total01–06` are solution cards, `img_sub_kv01–06` are 1920×320 banner strips and `img_bg_main_saas_01–05` are tall panels. Keep them full-bleed and square, with white type only on the darker ones.
- Put `assets/Shapes/` (a pale ring and a pale disc) behind web content on light grounds as quiet decoration, partly off the edge.

## Iconography

Use the site's own icons from `assets/Icons/`. Actions are thin line glyphs and contact and transport icons are solid, each drawn in a single ink. Pick the `white` file on dark grounds. Use `ic-arr-right-20.svg` after "전체보기"-style links, `ic-home.svg` in breadcrumbs, `ic_external_*` for links that open a new window and `ic_download_*` for downloads. The decks use no icons, only numbers, arrows (→) and accent bars. Don't use emoji.
