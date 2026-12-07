---
title: "Kanban board"
description: "Build a kanban board in Vue 3 with drag and drop — columns and cards as sortable lists, one group moving cards across columns, WIP limits, a trash, and the full board as a live example."
canonical_url: "https://vue-dnd-kit.dev/docs/guides/kanban-board"
---

> Index of every page on this site: [llms.txt](https://vue-dnd-kit.dev/llms.txt)

The board below is one of the [examples](https://vue-dnd-kit.dev/docs/examples/board): columns you reorder, cards
that move between columns, WIP limits, a question before Done, multi-select, a trash with
Undo. All of it is sortable lists — this guide builds it up, from the smallest board to
the full one.

<example height="40rem" hint="Drag cards and columns; click a card to open it, Ctrl/Cmd-click to select" name="board" title="Project board">



</example>

## The smallest board

A board is two nested sortable lists: the columns are a horizontal list, and each column
holds a vertical list of cards. The cards of every column share one `group`, so they move
between columns.

**App.vue** — one provider above everything that drags:

```vue [App.vue]
<script setup lang="ts">
import { DnDProvider } from '@vue-dnd-kit/core';
import Board from './Board.vue';
import { board } from './board';
</script>

<template>
  <DnDProvider>
    <Board :board="board" />
  </DnDProvider>
</template>
```

**Board.vue** — the columns are a sortable list of their own:

```vue [Board.vue]
<script setup lang="ts">
import { useTemplateRef } from 'vue';
import { makeSortableList } from '@vue-dnd-kit/core';
import Column from './Column.vue';

defineProps<{ board: Board }>();

const lanes = useTemplateRef<HTMLElement>('lanes');
// A ref: the library writes the new order of the columns itself, on drop.
const { items } = makeSortableList(lanes, {
  items: board.columns,
  strategy: 'horizontal',
  axis: 'x',          // a column doesn't leave its row
});
</script>

<template>
  <div ref="lanes" class="lanes">
    <Column v-for="column in items" :key="column.id" :column="column" />
  </div>
</template>
```

**Column.vue** — a column is two things at once: an item of the board's list, dragged
by its header, and a list of cards in the `cards` group:

```vue [Column.vue]
<script setup lang="ts">
import { toRef, useTemplateRef } from 'vue';
import { makeSortableItem, makeSortableList } from '@vue-dnd-kit/core';
import Card from './Card.vue';

const props = defineProps<{ column: Column }>();

const el = useTemplateRef<HTMLElement>('el');
const header = useTemplateRef<HTMLElement>('header');
const list = useTemplateRef<HTMLElement>('list');

// The column itself: dragged by its header.
makeSortableItem(el, { item: () => props.column, handle: header, type: 'column' });

// Its cards, in one group with the other columns: same name, they exchange items.
const { items } = makeSortableList(list, {
  items: toRef(props.column, 'cards'),
  group: 'cards',
});
</script>

<template>
  <section ref="el" class="column">
    <header ref="header" class="head">
      <h3>{{ column.title }}</h3>
    </header>
    <ul ref="list" class="cards">
      <Card v-for="card in items" :key="card.id" :card="card" />
    </ul>
  </section>
</template>
```

**Card.vue** — a card is one sortable item:

```vue [Card.vue]
<script setup lang="ts">
import { useTemplateRef } from 'vue';
import { makeSortableItem } from '@vue-dnd-kit/core';

const props = defineProps<{ card: Card }>();
const el = useTemplateRef<HTMLElement>('el');
makeSortableItem(el, { item: () => props.card });
</script>

<template>
  <li ref="el" class="card">{{ card.title }}</li>
</template>
```

That is the whole thing. Cards reorder in their column, move between columns, columns
reorder by their headers — and every gesture already works from the keyboard: Tab to a
header or card, Space to pick it up, arrows to move it, Space to drop, Escape to cancel.
The rows slide out of the way while you drag and the overlay flies to its slot on drop,
no animation code anywhere.

Two details carry most of the weight:

- **handle: header** — the column drags by its header only, so the cards inside it stay
grabbable. Any selector or element ref works, and the handle gets the keyboard focus
and the screen reader label for free. See [sortable lists](https://vue-dnd-kit.dev/docs/guides/sortable-lists#handles).
- **group: 'cards'** — the lists of one group exchange items. It also takes the rules
shape, `{ name, pull, put }`, which the next section uses. See
[lists that share items](https://vue-dnd-kit.dev/docs/guides/shared-lists).

## WIP limits and the trash

Two `put` rules turn the toy into a board. A column takes cards only under its limit:

```ts [Column.vue]
makeSortableList(list, {
  items: toRef(props.column, 'cards'),
  group: {
    name: 'cards',
    // `keys` sees every card of a multi-drag at once: all fit under the limit, or none.
    put: ({ keys }) => props.column.cards.length + keys.length <= props.column.limit,
  },
});
```

And a trash is a droppable zone that takes cards — by `type`, so it never takes a column:

```vue [Trash.vue]
<script setup lang="ts">
import { useTemplateRef } from 'vue';
import { makeDroppable } from '@vue-dnd-kit/core';

const el = useTemplateRef<HTMLElement>('el');
makeDroppable(el, { id: 'trash', accept: 'card' });
</script>

<template>
  <div ref="el" class="trash">Drop here to delete</div>
</template>
```

The column gives its cards a `type` so only those go in:

```ts [Column.vue]
makeSortableItem(el, { item: () => props.card, type: 'card' });
```

`isAccepting` and `isOver` on the list light the column up while a drag hovers it, and the
trash's own `isOver` makes it red. Undo is the drop event: the list's `onDrop` hands you
`e.from` and `e.to` — enough to move a card back.

## The question before Done

Dropping into Done asks for a confirmation, and the drag waits for the answer:

```ts [Column.vue]
makeSortableList(list, {
  // ...
  onBeforeDrop: (event) =>
    props.column.confirm && !event.sameList ? board.ask(event.items) : 'accept',
});
```

Return `'accept'`, `'reject'`, or `'continue'` and the drag goes on. The full flow —
dialog, Undo bar, selection with Ctrl/Cmd-click — is in the example's
[`Column.vue`](https://github.com/ZiZIGY/vue-dnd-kit/blob/master/docs/examples/board/Column.vue)
and [`store.ts`](https://github.com/ZiZIGY/vue-dnd-kit/blob/master/docs/examples/board/store.ts).

## Where to go next

- [Lists that share items](https://vue-dnd-kit.dev/docs/guides/shared-lists) — `group` in depth: `pull`, `put`,
palettes that copy, controlled lists for a store with undo history.
- [Trees](https://vue-dnd-kit.dev/docs/guides/trees) — the same building blocks, nested.
- [Multi-drag](https://vue-dnd-kit.dev/docs/guides/multi-drag) — a selection that travels together.
- [Styling](https://vue-dnd-kit.dev/docs/guides/styling) — the placeholder, the overlay, `isOver` and friends.
- [The board example](https://vue-dnd-kit.dev/docs/examples/board) — the full source, runnable and editable.

## Sitemap

See the full [sitemap](https://vue-dnd-kit.dev/sitemap.md) for all pages.
