---
name: redline
description: "Design, review, or polish anything a user sees: a new screen or flow, where information lives (pages, tabs, lists, navigation), a wireframe, click dummy, or set of variants, a consistency pass, a UI diff, and small tweaks to a menu, chip, row, spacing, alignment, or width."
---

# Design

Start with the project’s design guidance and shared components. Use the references as diagnostics. Counts, grids and examples suggest where to look. A finding needs a consequence for someone using the product.

## Start

- Identify who is here, what they came to do, what they need to see together and where they go next. For a small change, focus on the affected step.
- Look at a similar flow and the shared components. Keep the user's settled decisions across variants. Match approved mockups and flag material deviations.
- Use real lengths and realistic data. Follow the project’s writing guidelines. Stay within the requested scope and preserve existing capabilities.

## Principles

- **Lead with the answer.** Make the next decision easy to find. Cut repetition. Keep context that saves a lookup, explains a consequence or prevents an error.
- **Group by task.** Align comparable facts and use space to show relationships. Adjust density to the work. Check what remains legible when the window narrows or text grows.
- **Make behavior predictable.** Use familiar names, controls and feedback. Keep one record reachable from the places people need it. Put frequent actions close to what they change.
- **Protect the journey.** Walk from the entry point through the result and back. Check what happens to focus, selection, unsaved work and the user's sense of where they are.

## The work

- **Tweak.** Inspect the affected region before and after. For spacing and alignment, use the [measurement tools](scripts/README.md) to compare edges and gaps. Confirm findings on the rendered screen.
- **Explore.** Compare genuinely different approaches when the direction is open. Vary structure, order, density, emphasis, type, words or interaction. Include the familiar pattern, explain the tradeoffs and recommend one. For prototypes see [click-dummy.md](references/click-dummy.md).
- **New feature or rework.** Settle navigation and layout before polishing parts. Reuse patterns that fit. If a pattern causes friction, fix it where it is shared and check the other places that use it.
- **Consistency pass.** Follow [foundations.md](references/foundations.md#consistency-pass) from tokens to parts to layouts.
- **Review.** Read removed lines and check consumers of shared parts. Flag lost capabilities, inaccessible controls, misleading states and risks of losing work. Separate these from preferences.

## Verify

Inspect changed UI in the running app. Exercise changed flows end to end. Cover the states and widths that could change the outcome, including long translations, empty or crowded lists, loading, errors and limited access. Check keyboard navigation, accessible names, focus and contrast in supported themes.

Show the outcome with screenshots for visual changes. Mention material tradeoffs, unresolved problems and skipped checks.

## Reference

Open a file when its topic is in play.

| Topic | File |
| --- | --- |
| Where things live: places, tabs, lists, sheets, links | [structure.md](references/structure.md) |
| Skeleton, frames, containers, white space, balance | [layout.md](references/layout.md) |
| Shared edges, columns, bands, indents, spacing rhythm | [alignment.md](references/alignment.md) |
| What leads, emphasis, text volume, groups | [hierarchy.md](references/hierarchy.md) |
| Reuse, one look per object, one shape language | [components.md](references/components.md) |
| Type, color, lines, contrast, dark, a consistency pass | [foundations.md](references/foundations.md) |
| Length, states, zero data, speed, motion, access | [detail.md](references/detail.md) |
| The tells of an undesigned screen | [slop.md](references/slop.md) |
| Patterns this product already has | [pattern-library.md](references/pattern-library.md) |
