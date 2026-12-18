# 1 Structure

The information architecture: which places exist, what each holds, how they nest, and how people move between them. Settle it first, before the frame: a clean screen in the wrong place still fails.

## Objects and places

- List the objects people work with (a project, a ticket, a meeting) and the places that hold them. Name both in the user's words.
- Give each object a linkable home. Let people act on the same record in context.
- Keep questions together when answering one depends on seeing the other.
- Nest the way people think about their work, not the way the data is stored: workspace, then the project, then its items. Three levels deep is plenty; the breadcrumb shows the path.

## Expose or nest

Consider frequency, urgency and the cost of missing a step. A rare recovery action can be the most important control on an error screen.

- An action people take on many items stays on the item; nesting it to tidy the screen costs a click every time.
- Show a summary where the user decides and the full content one level down; a summary never hides a problem the user must act on.

## Pick the container

The [pattern library](pattern-library.md) lists each pattern; choose by the job:

- Tabs: two to five parallel views of one thing, each with its own URL. Not for steps, and not for unrelated things.
- A list: many items of one kind, with sort, filter, and search where it can grow.
- Sections on one page: content read together, in one order.
- A sheet or side panel: work on one item while the list stays in view.
- A page: sustained work on one item, or a place worth linking to.
- A dialog: only to confirm or to block.

## Links and routing

- Every place, view, tab, filter, and open item has a URL; reload and Back return the user to where they were.
- A link goes to the object's home. Its label predicts what is behind it (information scent): the name of the place or the object, never "Click here" or "More".
- Cross-link where the next question goes: from a finding to its source, from an item to its parent and its related items.
- Navigation names places, not actions. The current place is always marked.

## Similar things, similar places

- Keep navigation, names and controls predictable across related views. Adapt the layout to what people compare or edit.
- Group what people compare; sort by the question the place answers (due first, newest first, worst first).
- A new place looks like its nearest sibling and differs only where its job differs.

## Check

- Walk a common task and a recovery path from their real entry points. Check that people can find the next step, inspect the source and return without repeating work.
