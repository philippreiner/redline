# 2 Foundations

Every value on screen comes from the product's system, and fewer variants look calmer. Measure with `count.js`.

## Follow the system

- Match the existing look and feel: a new screen looks as if it was always part of the product. Study the library and three neighbor screens before styling.
- Find the token source first: the theme file, the CSS variables, the utility config. Take every color, size, space, radius, line, and shadow from it. A raw value in a component is a defect unless a comment says why it is needed; `count.js` `offTokenValues` lists them.
- A missing token: use the nearest one. Propose a new token only when two places need it.

## Few variants

Look for small differences between parts that do the same job. Reuse the same token when the difference carries no meaning. Preserve differences that improve legibility, interaction or hierarchy.

## Type

- A short type scale with a role per step: meta, body, section title, page title, key figure. Neighbor steps differ clearly, about 1.2 times or more; 13 beside 14 looks like a mistake.
- Hierarchy comes from size, weight, and ink order; a new grey or a third weight is a new variant.
- Body text runs at a line height of about 1.4 to 1.5, titles tighter; prose holds 60 to 75 characters a line.

## Color

- Color carries meaning: state, health, category, the one primary action. Everything else stays neutral, chrome included.
- Each color and each mark means one thing everywhere: a check means done in every list.
- One accent for actions; status colors from one ramp.
- Every color meaning also shows as a word, an icon, or a shape.
- Charts: the chart type follows the data (a trend is a line, a comparison bars, a share one stacked bar, a goal a progress bar); one accent on what matters and neutral steps for the rest; a value axis starts at zero or says where it starts.

## Lines, shapes, and icons

- Lines, icon strokes, and text stems look like one weight: a hairline border, icons whose stroke renders near the stem of the body text. A heavy icon beside light text, or a 2px border among 1px ones, looks like another product.
- Icon sizes follow text sizes: about 16 beside 13 to 14px text, 20 beside 16 to 18px. `count.js` `icons` lists each size with its rendered stroke.
- Radii nest: an inner radius is the outer radius minus the padding between them, border included, never below 4, or square. The gap around the corner then looks as wide as along the edges, neither pinched nor flared. An inner box as round as its outer one looks pinched at the corners. `count.js` `nestedRadius` lists the pairs that break it.
- One button shape: one radius and one padding rule; height by context.

## Contrast

- Text meets WCAG AA: 4.5:1, or 3:1 at 24px and above (18.66px bold). Icons and control edges meet 3:1.
- Muted text that carries information still meets 4.5:1.
- `count.js` `contrast` checks name each failing text color, every element that uses it, and a color that passes; fix every one that carries information.

## Dark mode

- Dark mirrors roles: each token has a dark twin, and every component takes its dark color from the twin.
- Depth in dark comes from lighter surfaces, not shadows.
- Check each changed screen once in dark: hairlines vanish, tinted fills turn muddy, logos on white glare.

## Consistency pass

Use `count.js` to look for repeated raw values and near-duplicate styles. Fix the shared token, component or layout that causes the drift. Check the affected screens in both themes and verify contrast again.
