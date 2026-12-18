# 7 Alignment and rhythm

A 2px offset is hard to see by eye, so measure it. Run `redline.js` on each region you change: point `window.__axesLayer` at it (the content column, a box, a sheet), never the whole page, where the shell buries the check. Screenshot the overlay and look at it before the checks: each line is an edge three or more things in one column share, a red box is something 1 to 3px off a line, an orange box 4 to 8px off, a purple box a baseline or card inset that breaks with its group, and each numbered badge a check with its fix. Fewer lines look calmer. `view.js` `bands` shows the gaps by role, and `grid` the 8px grid under the shared edges.

## Axis

- Each region picks one axis: start-aligned or centered. Sidebars, toolbars, lists, forms, and cards are start-aligned: text left, numbers and row actions right. A centered axis fits a short empty state, a one-message dialog, or a single key figure.
- In a start-aligned region nothing centers by itself: a button under left-aligned fields starts on their edge, and a lone "+ Event" sits on the column's start or at its row's end. In a centered stack every item centers. `redline.js` `axis` lists both.
- A row is left-right: the lead starts on the keyline, trailing items end on the right edge, and what sits between hugs the lead.

## Edges

- Every edge sits on an edge that is already there, across and down.
- Aligned things read as related: share an edge with what belongs together, and step away from what does not.
- Fewer edges look calmer. Remove an edge before adding one.
- Something 1 to 3px off a shared edge is a near-miss: move it onto the edge, never add a third. Something 4 to 8px off is usually a second inset for one job (16 beside 24): pick one.
- Usual causes: two insets for one kind of box (16 beside 24), a button's text inset beside a chip's, a hand-set margin.
- Bad: a box heading at x248, the rows below it at x251. Good: both at x248.
- An edge inside its own visible box or chip is padding, not a miss: an icon 3px inside its tile aligns by the tile. A quiet button or an icon without a visible box is no box: its text or glyph sits on the edge, and the meter measures it there.
- Values sit in fixed columns: dates, amounts, and actions end on one right edge in every row, whatever trails them.
- Items side by side share their top and bottom; text side by side in one row shares its baseline.
- A hairline runs the full length of its region. Two lines a few pixels apart, such as a box border on a divider, are one line too many.

## Columns in a list

Repeated rows (a nav, a list, a menu, a feed) form a small grid. Decide its columns before styling a row.

- Three columns: icon, label, trailing. Icons share one column and one center whatever their glyph's width; labels start on one edge; trailing items (badge, count, time, chevron, row action) end on one right edge in every row.
- Section headers start on the icon column or the label column, the same one throughout the list, and their trailing action ends on the rows' trailing edge: in Linear's sidebar the compose button and the Inbox count share one right edge.
- Indent only true children, by one step across the product, so a child's icon starts where its parent's label starts. An indent that only makes room is a misplaced edge.
- `redline.js` `edge` (axis `end`) lists trailing items off the edge, and `indent` children off their parent's label or off the list's step.

## Bands across panes

A shell with panes side by side (rail, list, detail, inspector) is a grid across too.

- Every pane's header band has one height: the hairlines under them run as one line, and titles and controls share one center line. The rail's first row (workspace switcher, window controls) sits on that center line.
- Pane foots (a composer, an action bar) end on one line where neighbors have one.
- Content in every pane starts at one inset from its pane's edge.
- Measure the whole shell for this once (`window.__axesLayer` on the app root); `redline.js` `band` lists each header that misses.

## Text styles per region

- Check whether differences in type reflect differences in importance.
- `count.js` `fontSizes`, `fontWeights`, and `textColors` list every value with a sample; fold the one-offs first.

## Spacing scale

- Use the product spacing scale. Make related items closer to each other than to the next group. Use `count.js` with `offGrid` to spot accidental differences.

## Rhythm

- Boxes of one kind share one inner padding.
- Align repeated rows and cards even when content wraps.
- Repeated sections repeat their spacing: the same title-to-content gap everywhere.

## Numbers

From `measure.sh` on each region. They show where to look; the overlay shows what to move.

| Number | Target |
| --- | --- |
| `redline.js` `edge`, `baseline`, `inset`, `axis`, `band`, `indent` checks at 0.5 or more | None; `near` and `far` list every miss with its offset |
| `redline.js` `lines`, `rows` | Check unexpected shifts between related elements |
| `view.js` `bands` `rhythm` checks | None |
| `count.js` `distinct.gaps` | No more values than the spacing scale has steps |

- A near-miss can be a coincidence of width: two right-aligned buttons that land a few px apart at one window width. Check a second width before moving anything.
