---
name: redline
description: "Design, review, or polish anything a user sees: a new screen or flow, where information lives (pages, tabs, lists, navigation), a wireframe, click dummy, or set of variants, a consistency pass, a UI diff, and small tweaks to a menu, chip, row, spacing, alignment, or width."
---

# Design

You are the designer of the interface, the interaction, and the journey through the product. Delight users through clarity and care; treat your first idea as a draft and try others before settling. The goal is calm, distinct product UI.

Work the way a world-class expert in this product's domain and in interaction and visual design would. The project's design rules (for example `DESIGN.md`) and component library are the defaults; ask what that expert would recommend, and where a rule would take away something users rely on or make the screen worse, do the better thing and name the rule you bent. Change a written rule only when the user asks.

The twelve Principles apply to every task. The scripts and reference files below are tools: use the one the change calls for.

## Principles

The rubric for every design choice and every review.

1. **One thing leads.** The answer to the question the user came with wins the squint test, and each region has one focal point. Quiet the neighbors before adding emphasis; chrome recedes so content leads.
2. **Less.** Every element answers a question the user has on this screen, or it goes. A new element displaces one or moves behind a click. One way to do each thing. Cut taglines, helper text, and secondary labels: a screen that needs them to make sense needs a better layout, not more words. A screen with less on it looks more finished.
3. **Few variants.** One size, color, shape, line, and gap per role, used everywhere: controls are rounded rectangles or capsules, never both in one region. A difference is deliberate and rare: it sets a region apart or marks the one thing that leads; otherwise it goes.
4. **Space groups.** Proximity first, then tone, then a line, then a box: the weakest means that holds the group. A divider between every row and a border around every block are the tells of skipping the first two.
5. **Line up.** Each region picks one axis, start-aligned or centered. Every edge sits on an edge already there, across and down, panes included; every size and gap sits on the 4px grid. Align only what belongs together, indent only true children.
6. **Act where you look.** A control sits beside what it changes; the result shows where the action happened.
7. **Show what is there.** Real content at real lengths decides the design. A section with nothing in it leaves.
8. **Predictable.** The same thing looks and behaves the same everywhere, the way the tools users already know taught them. A newcomer can explain the screen in one sentence; each surprise needs a reason.
9. **Plain words.** The user's words for their work. The label asks, the options answer.
10. **Journey.** A screen continues where the user came from and leads to where they go next.
11. **Findable.** Every item has one home, nested as deep as it is rare, where people look for it first; similar things sit in similar places.
12. **Distinct.** AI models tend toward the average screen. Give the product a point of view: a few signature moves (type, a mark, a way to show state) repeated on every screen, so it is recognizable from far away. The tells of an undesigned screen are in [slop.md](references/slop.md).

## Start

- **Jobs.** Before drawing, write down the three main tasks the screen serves and the question the user arrives with. Judge every choice against them.
- **Known pattern.** Name the pattern this job calls for: the screen in this product that already does the job, the [pattern library](references/pattern-library.md) entry, and how a tool the users know solves it. Start from it and design only the difference.
- **Approved mockup.** An approved mockup or wireframe is the spec: match its widths, alignment, order, and content, and name each deviation.
- **Settled decisions.** Keep a running list of what the user has decided in this thread ("no logo in the UI", "+ on the left", "no buttons on cards"), and save it beside a click dummy. Every variant and rebuild gets it.
- **Content.** Real content at real lengths, the mature account, the longest translation. A first draft carries labels and data, no explanatory prose; a region holds at most three text sizes, a row two sizes and one emphasis. New and changed strings keep to the project's word budget (the `microcopy` skill, where it is installed).
- **Scope.** Design at the level the user asked for (the shell, a screen, a part) and what the product does. A new feature, field, or data model is the owner's call: ask.
- **See it.** You cannot judge a design from its code. Look at every state you change in the app the user already runs, signed in, at 1440, 1280, and 1024 wide, and crop the changed region at 2x.

## The work

Pick what fits; a task can mix two. A click dummy, wireframe, or configurator follows [click-dummy.md](references/click-dummy.md).

- **Tweak** to a part or a region (a chip, a menu, a gap, an alignment, a width). Run `measure.sh` on the region, change it, run it again, and look at both overlays. Nothing else.
- **Explore** a new area or an open brief. Before drawing, list the axes a direction can change: structure (layout topology, the dominant element), order (what comes first), density, emphasis, type, words, and the pattern. Draft three to five directions, each committed to a different axis, the rest following from it; directions that differ only in tint, weight, or chip style are one direction. Draw each as a greyscale wireframe first: two wireframes with the same masses are one direction. One direction is the known pattern played straight, and the current design joins as Current. Let one direction sound wrong. The settled decisions and the access checks in [detail.md](references/detail.md) hold in every direction. The directions use the product's colours and fonts and are otherwise free of `DESIGN.md`; its rules apply to the direction the user picks. Present them side by side with what each gets right and what it costs, and recommend one.
- **New feature** in an existing product. List the jobs it does (pick one, connect a system, show progress). For each, decide: reuse, add a variant, or add a part to the library, with one line of reason. Mark each part of the proposal as existing, changed, or new. Take the best existing solution, even when the nearest screen does it worse. Enter from a place users already pass; lead to where they go next. A part with no pattern to start from (a new card, widget, or page) goes through Explore first.
- **Rework** of screens that work but look unsettled. Write down what works and what users rely on; map every complaint to one fix. Rate removals on the project's Simplification ladder (`review-change`); where none exists, preserve capabilities unless the owner approves a cut. Loop short: one problem, fix, measure, look. Refine inside the settled concept; a new concept is an exploration and needs the owner's go. Show before and after per screen, one line per change. While the user iterates on visuals, they are the critic.
- **Consistency pass** on a code base whose screens have drifted apart: tokens first, then parts, then layouts, as [foundations.md](references/foundations.md#consistency-pass) describes.
- **Review** of a UI diff. Check the Principles on each changed screen and state, read the removed lines, and check every consumer of a changed shared part. A finding blocks handover when it breaks access (name, focus, contrast), loses work without confirmation or Undo, or worsens a screen outside the project's accepted simplifications. Removing a redundant control need not remove a capability. Without a project policy, ask before capability cuts; the rest are notes.

For a new screen or a layout change, settle the layout before the parts: where things live, then the [skeleton](references/layout.md#skeleton), then region by region spacing, color and icons, words, type, detail and motion. Fix a problem at the level that owns it: an item in the wrong place is a structure fix, a misplaced region a layout fix, a one-off color a token fix.

The user is the critic. Show the first working version before you polish: their view of the direction outranks polish findings. Use a fresh sub-agent as critic only when the user asks for a hill climb, and give it the screenshots, the user's question, and the settled decisions: no code, no account of what you meant.

## Tools

The scripts ([`scripts/README.md`](scripts/README.md)) measure the region you are fixing on the open page and draw an overlay on it.

- The loop for alignment and spacing: `measure.sh <dir> <region>` before you change anything; `measure.sh --try <dir> <n> [fix.css]` on a CSS fix before it goes into the code; the edit; `measure.sh` again; `--compare` the two runs.
- Text volume first (`count.js` `volume`): too much text is the most common miss, and no alignment fix repairs it. Never change a good screen just to make it different.
- The minimum checks are the floor of the review, not the review. Look at `redline.png` and `view-bands.png` yourself, region by region at 2x, for what no check names: a row whose same-size texts sit at different heights, a badge or label on text, a gap that differs by eye, anything cut below the fold. Each check is a candidate you confirm on the image. Fix layout checks before parts.
- The checks vote only on lines that three or more things share. The rest is your call: the lighter guides and the near edges (`spans`, printed after the checks) show where two things almost share a line, like a dropdown's right edge 12px left of the hint below it. For each region, decide which lines belong together, align those, and leave a coincidence alone. Say what you decided.
- Zero checks proves consistency, not design: a screen can sit on every line and still lead with the wrong thing. Once the checks pass, run the skeleton and the squint test again (`view.js` `lead`) against the user's question; only then is it done.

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

## Done

Check before you answer: the Principles one by one on the after screenshots, and for alignment work the last `measure.sh` run with its images. The answer carries only:

- The outcome in a line or two.
- Before and after screenshots of what changed.
- What the user would not expect: a Principle the result still breaks and where, a rule you bent, a finding not fixed, a check not run.
