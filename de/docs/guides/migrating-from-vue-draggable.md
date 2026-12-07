---
title: "Migrating from vue-draggable · Vue DnD Kit"
description: "From the SortableJS wrapper to Vue DnD Kit — v-model lists, groups, handles, clone and events, mapped one to one, and what works differently on purpose."
canonical_url: "https://vue-dnd-kit.dev/de/docs/guides/migrating-from-vue-draggable"
meta:
  "og:description": "From the SortableJS wrapper to Vue DnD Kit — v-model lists, groups, handles, clone and events, mapped one to one, and what works differently on purpose."
  "og:image": "https://vue-dnd-kit.dev/_og/s/o_d61471737e083189.png"
  "og:image:height": "600"
  "og:image:type": image/png
  "og:image:width": "1200"
  "og:title": "Migrating from vue-draggable · Vue DnD Kit"
  "twitter:image": "https://vue-dnd-kit.dev/_og/s/o_d61471737e083189.png"
---

> Index of every page on this site: [llms.txt](https://vue-dnd-kit.dev/llms.txt)

Dokumentation/Leitfäden

# Migrating from vue-draggable

From the SortableJS wrapper to Vue DnD Kit — v-model lists, groups, handles, clone and events, mapped one to one, and what works differently on purpose.

[Diese Seite bearbeiten](https://github.com/ZiZIGY/vue-dnd-kit/edit/master/docs/content/en/2.guides/17.migrating-from-vue-draggable.md)

Diese Seite ist noch nicht übersetzt. Du liest das englische Original.

[**vue-draggable**](https://github.com/SortableJS/vue.draggable.next) wraps [**SortableJS**](https://sortablejs.github.io/Sortable/) as a component: you pass it an array with `**v-model**`, it mutates the DOM and emits the change. Vue DnD Kit is a set of composables: you keep your markup, hand element refs to the library, and it reorders a draft of your array while the real one updates on drop.

This page maps the two onto each other.

## The same list, both ways

A `**v-model**` list becomes two composables: one for the list, one per row. The provider must wrap the app (or the part of it that drags).

Tasks.vue — before

```
<script setup lang="ts">
import draggable from 'vuedraggable';

const tasks = ref([
  { id: 1, title: 'Write the invite' },
  { id: 2, title: 'Send the invite' },
]);
</script>

<template>
  <draggable v-model="tasks" item-key="id">
    <template #item="{ element }">
      <li>{{ element.title }}</li>
    </template>
  </draggable>
</template>
```

Tasks.vue — after

```
<script setup lang="ts">
import { useTemplateRef } from 'vue';
import { makeSortableList, makeSortableItem } from '@vue-dnd-kit/core';

const tasks = ref([
  { id: 1, title: 'Write the invite' },
  { id: 2, title: 'Send the invite' },
]);

const list = useTemplateRef<HTMLElement>('list');
// `items` is the draft: it reorders while you drag, `tasks` updates on drop.
const { items } = makeSortableList(list, { items: tasks });
</script>

<template>
  <ul ref="list">
    <TaskRow v-for="task in items" :key="task.id" :task="task" />
  </ul>
</template>
```

TaskRow.vue

```
<script setup lang="ts">
import { useTemplateRef } from 'vue';
import { makeSortableItem } from '@vue-dnd-kit/core';

const props = defineProps<{ task: Task }>();
const el = useTemplateRef<HTMLElement>('el');
makeSortableItem(el, { item: () => props.task });
</script>

<template>
  <li ref="el">{{ task.title }}</li>
</template>
```

## Options, one to one

| **vue-draggable** | **Vue DnD Kit** |
| --- | --- |
| `**v-model**` / `**:list**` | The `**items**` ref passed to `**makeSortableList**`. The library writes the new order into it on drop. Read-only source? Pass a getter and apply `**e.result**` in `**onDrop**`, see [**controlled lists**](https://vue-dnd-kit.dev/de/docs/guides/shared-lists#controlled-lists). |
| `**item-key="id"**` | Nothing to declare: the key is `**item.id**` by default. Other keys: `**getKey**` on the list, `**:key**` on the row. |
| `**group="name"**` | `**group: 'name'**` on the list. Same name, items move between the lists. |
| `**:group="{ name, pull, put }"**` | `**group: { name, pull, put }**` — same shape, plus `**pull: 'clone'**` for palettes. |
| `**handle=".grip"**` | `**handle: '.grip'**` on the item. Same selector, and the handle gets keyboard focus and drag attributes for free. |
| `**ghost-class**` | The dragged row stays in the list as its landing slot, marked with `**data-dnd-placeholder**`. Style that attribute, see [**styling**](https://vue-dnd-kit.dev/de/docs/guides/styling). |
| `**drag-class**` | The floating preview is the overlay: `**[data-dnd-overlay]**` in CSS, or the [`**DragPreview**`](https://vue-dnd-kit.dev/de/docs/api/drag-preview) component for a custom one. |
| `**animation: 200**` | Nothing. Rows slide while you drag and land on drop — animated by default, no option. |
| `**:sort="false"**` | `**sort: false**` on the list. Same meaning: items leave but don't reorder inside. |
| `**:disabled**` | `**disabled**` on the list or the item, as a getter or ref. |
| `**:move="fn"**` / `**onMove**` | `**group.put**` — a function `**(context) => boolean**` deciding what a list takes, plus `**onDrop**` with `**e.from**`/`**e.to**` for the rest. |
| `**@start**`, `**@end**` | Provider events `**onDragStart**` / `**onDragEnd**`, and the list's `**onDrop**`. In `**onDrop**`, `**e.result**` holds the whole new array, `**e.from**` and `**e.to**` the indices and lists. See [**events**](https://vue-dnd-kit.dev/de/docs/api/events). |
| `**:clone**` with `**group.pull: 'clone'**` | `**group: { name, pull: 'clone', put: false }**` on the source list — the palette pattern, see [**lists that share items**](https://vue-dnd-kit.dev/de/docs/guides/shared-lists). |
| `**fallback**` options, a11y hacks | Nothing. Pointer, touch and full keyboard operation with screen reader announcements are built in, see [**accessibility**](https://vue-dnd-kit.dev/de/docs/guides/accessibility). |

## Clone and shared groups

Groups keep their shape. A kanban that pulls copies from a palette keeps the same rules:

Palette.vue

```
makeSortableList(palette, {
  items: blocks,
  group: { name: 'canvas', pull: 'clone', put: false },
  sort: false,             // the palette itself never reorders
});
```

Canvas.vue

```
makeSortableList(canvas, { items: shapes, group: 'canvas' });
```

## What differs on purpose

- **`**filter**`** means something else.**** In SortableJS, `**filter**` excludes elements from dragging. In Vue DnD Kit, `**filter**` on a list shows a subset of the items and sorts among those (a search box over a list). To keep an element from dragging, make it a [**handle**](https://vue-dnd-kit.dev/de/docs/guides/sortable-lists#handles) or set `**disabled**` on the item.
- ****No DOM mutation.**** vue-draggable moves nodes and relies on Vue patching around it. Vue DnD Kit never touches your DOM: the draft drives `**v-for**`, the drop writes your ref — one-way, like everything else in Vue.
- ****State is data, not classes.**** `**ghost-class**`, `**chosen-class**`, `**drag-class**` become refs ( `**isPlaceholder**`, `**isDragging**`, `**indicator**`) and `**data-***` attributes, so styling and logic read the same source.
- ****The array updates on drop, not during the drag.**** The preview shows the new order live through the draft; `**tasks**` itself changes once, when the drop lands. Undo histories, watchers and computed columns see one change, not a stream.

## Stay on vue-draggable if

- The app is Vue 2 (Vue DnD Kit is Vue 3 only).
- It leans on SortableJS internals — plugins, custom `**onMove**` DOM tricks — that have no equivalent here.
- Everything already works and the drag is not the product.

For everything else — sortable lists, kanbans, trees, multi-drag, drop zones — the guides and the [**104 examples**](https://vue-dnd-kit.dev/de/docs/examples) are the fastest way in. Coming from Vue DnD Kit v2 instead? See [**migrating from v2**](https://vue-dnd-kit.dev/de/docs/getting-started/migrating-from-v2).

```json
{"@context":"https://schema.org","@graph":[{"@id":"https://vue-dnd-kit.dev/de#website","@type":"WebSite","description":"Drag and drop for Vue 3: sortable lists, kanban boards, trees, multi-drag, animations and accessibility out of the box.","inLanguage":"de-DE","name":"Vue DnD Kit","url":"https://vue-dnd-kit.dev/de","translationOfWork":{"@id":"https://vue-dnd-kit.dev/#website"}},{"@id":"https://vue-dnd-kit.dev/de/docs/guides/migrating-from-vue-draggable#webpage","@type":"WebPage","description":"From the SortableJS wrapper to Vue DnD Kit — v-model lists, groups, handles, clone and events, mapped one to one, and what works differently on purpose.","name":"Migrating from vue-draggable","url":"https://vue-dnd-kit.dev/de/docs/guides/migrating-from-vue-draggable","isPartOf":{"@id":"https://vue-dnd-kit.dev/de#website"},"potentialAction":[{"@type":"ReadAction","target":["https://vue-dnd-kit.dev/de/docs/guides/migrating-from-vue-draggable"]}]}]}
```

## Sitemap

See the full [sitemap](https://vue-dnd-kit.dev/sitemap.md) for all pages.
