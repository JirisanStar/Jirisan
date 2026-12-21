# DeckContentSlide

The standard content slide (layout "내지") of the DOUZONE_2026 deck template: a breadcrumb, a one-line message title, a subtitle, then stacked panels on a white 960×540pt slide.

## Anatomy (1px = 1pt)

- Breadcrumb at x=`slide-margin`, y=11, in `deck-breadcrumb` and `blue-600`: section number, section name, `/`, topic.
- DOUZONE logo (`assets/Logos/douzone-logo-deck.png`) top right, about 96px wide.
- Title at y=`slide-title-top` in `deck-title` and `navy-900`. Write it as the slide's conclusion, with the number in it ("반복 SW 2,403억 원, 기존 계약을 지키고 첫 청구를 늘립니다").
- Subtitle at y≈73 in `deck-subtitle` and `slate-600`: one sentence with the basis for the title.
- Content from `slide-content-top`. Use `deck-panel` rows separated by `panel-gap`, with an optional `deck-panel-label` column 97px wide on the left.
- Footer: a 1px `rule` line at `slide-footer-y`, the document name in `deck-caption` and the page number in 8px bold `blue-600` at the right.

## Patterns inside

- **KPI row**: up to four figures in `deck-kpi`, divided by 1px `rule` lines. The lead figure is `navy-800` and the rest `blue-600`, each with a bold 10.5px label and an 8px comparison line.
- **Composition bar**: a 32px stacked bar. The dark share is `indigo-800`, the main share `blue-600` and "other" `slate-500`, with white bold labels.
- **Cards**: white cards on a `deck-panel`, each with a 36×`accent-bar` `blue-600` bar on top, a number and title in `blue-600`, and body text in `slate-700`.
- **Section header bar**: a `header-bar` tall `navy-900` strip with white `deck-card-title` text, above a table or group.
- **Status colors**: `teal-700` for a third category or a completed state, `orange-700` for risk, churn or later phases. Pair each with its tint (`tint-teal`, `tint-orange`).

## Don't

- Don't round corners. Panels and cards are square; only a few small badges use a slight radius.
- Don't use shadows or gradients inside content slides. Gradients belong to the cover and divider backgrounds.
- Don't set body text below 7.5pt.
