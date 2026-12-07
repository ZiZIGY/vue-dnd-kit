---
title: "Migrating from SortableJS · Vue DnD Kit"
description: "From the SortableJS DOM mutator to Vue DnD Kit — groups, handles, ghostClass, onEnd and the store option, mapped one to one, for Vue 3 apps outgrowing manual DOM syncing."
canonical_url: "https://vue-dnd-kit.dev/de/docs/guides/migrating-from-sortablejs"
meta:
  "og:description": "From the SortableJS DOM mutator to Vue DnD Kit — groups, handles, ghostClass, onEnd and the store option, mapped one to one, for Vue 3 apps outgrowing manual DOM syncing."
  "og:image": "https://vue-dnd-kit.dev/_og/s/o_a33aca56f6f62693.png"
  "og:image:height": "600"
  "og:image:type": image/png
  "og:image:width": "1200"
  "og:title": "Migrating from SortableJS · Vue DnD Kit"
  "twitter:image": "https://vue-dnd-kit.dev/_og/s/o_a33aca56f6f62693.png"
---

> Index of every page on this site: [llms.txt](https://vue-dnd-kit.dev/llms.txt)

Dokumentation/Leitfäden

# Migrating from SortableJS

From the SortableJS DOM mutator to Vue DnD Kit — groups, handles, ghostClass, onEnd and the store option, mapped one to one, for Vue 3 apps outgrowing manual DOM syncing.

[Diese Seite bearbeiten](https://github.com/ZiZIGY/vue-dnd-kit/edit/master/docs/content/en/2.guides/19.migrating-from-sortablejs.md)

Diese Seite ist noch nicht übersetzt. Du liest das englische Original.

[**SortableJS**](https://sortablejs.github.io/Sortable/) rearranges DOM nodes and leaves the state sync to you: on `**onEnd**` you read `**oldIndex**`/`**newIndex**` and patch your array by hand (or fight the framework reconciler, in Vue, when it re-renders over the moved nodes). Vue DnD Kit is the other way around: your array is the source of truth, the library reorders a draft of it while you drag, and writes the result on drop — no DOM syncing anywhere. This page maps the two onto each other.

## The same list, both ways

before — SortableJS

```
new Sortable(listEl, {
  animation: 150,
  onEnd({ oldIndex, newIndex }) {
    const [moved] = tasks.splice(oldIndex, 1);
    tasks.splice(newIndex, 0, moved);
  },
});
```

after — Vue DnD Kit

```
<script setup lang="ts">
import { useTemplateRef } from 'vue';
import { makeSortableList, makeSortableItem } from '@vue-dnd-kit/core';

const tasks = ref([{ id: 1, title: 'Write the invite' }, { id: 2, title: 'Send it' }]);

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

The `**onEnd**` bookkeeping — and the whole class of "Vue re-rendered and undid my DOM move" bugs — disappears: the drop writes the array, and the template follows.

## Options, one to one

| **SortableJS** | **Vue DnD Kit** |
| --- | --- |
| `**group: 'name'**` | `**group: 'name'**` on the list. Same name, items move between the lists. |
| `**group: { name, pull, put }**` | `**group: { name, pull, put }**` — same shape, plus `**pull: 'clone'**` for palettes. See [**lists that share items**](https://vue-dnd-kit.dev/de/docs/guides/shared-lists). |
| `**handle: '.grip'**` | `**handle: '.grip'**` on the item. Same selector; the handle also gets keyboard focus and the drag attributes. |
| `**ghostClass**` | The dragged row stays in the list as its landing slot, marked with `**data-dnd-placeholder**`. Style that attribute. See [**styling**](https://vue-dnd-kit.dev/de/docs/guides/styling). |
| `**dragClass**` | The floating preview is the overlay: `**[data-dnd-overlay]**` in CSS, or the [`**DragPreview**`](https://vue-dnd-kit.dev/de/docs/api/drag-preview) component. |
| `**animation: 150**` | Nothing. Rows slide while you drag and land on drop — animated by default. |
| `**onEnd({ oldIndex, newIndex, from, to })**` | The list's `**onDrop**`: `**e.from.index**` and `**e.to.index**` the indices, `**e.from.list**` and `**e.to.list**` the list ids, `**e.result**` the whole new array. See [**events**](https://vue-dnd-kit.dev/de/docs/api/events). |
| `**store: { get, set }**` | Nothing to persist: pass the array as `**items**` and the drop writes it. Server or Pinia? Pass a getter, call `**e.preventDefault()**` and apply `**e.result**` yourself. |
| `**filter: '.no-drag'**` (don't drag these) | `**disabled**` on the item, or a `**handle**` so only part of the row drags. Note: `**filter**` in Vue DnD Kit means showing a subset of the items — see below. |
| `**draggable: '>li'**` (what counts as an item) | There is no selector: the rows are components that call `**makeSortableItem**`. Whatever renders one, registers one. |
| `**sort: false**` | `**sort: false**` on the list — same meaning: items leave but don't reorder inside. |
| `**swap**` (the swap plugin) | `**behavior: 'swap'**` on the list: the dragged item trades places with the one under it. See [**sortable lists**](https://vue-dnd-kit.dev/de/docs/guides/sortable-lists#swap-instead-of-shift). |
| `**invertSwap**`, `**swapThreshold**` | The insertion point instead: `**placeholder: 'indicator'**` keeps the list still and draws a line (you style it) where the drop lands. |
| `**fallbackTolerance**`, `**forceFallback**`, `**fallbackOnBody**` | Nothing. Pointer, touch and keyboard input — and the preview — are handled natively; no fallback mode. |
| The paid MultiDrag plugin | Built in: bind `**selected**` on the items, drag the selection together. See [**multi-drag**](https://vue-dnd-kit.dev/de/docs/guides/multi-drag). |

## What differs on purpose

- **`**filter**`** means something else.**** In SortableJS, `**filter**` excludes elements from dragging. In Vue DnD Kit, `**filter**` on a list shows a subset of the items and sorts among those (a search box over a list). To keep an element from dragging, set `**disabled**` on the item or drag by a [**handle**](https://vue-dnd-kit.dev/de/docs/guides/sortable-lists#handles).
- ****No DOM mutation, ever.**** SortableJS moves nodes and expects you to mirror it into state. Vue DnD Kit drives everything from the draft → write-on-drop data flow: undo is a swap back, watchers and computed lists fire once per drop.
- ****State is data, not classes.**** `**ghostClass**`/ `**dragClass**`/ `**chosenClass**` become refs ( `**isPlaceholder**`, `**isDragging**`, `**isOver**`, `**indicator**`) plus `**data-***` attributes, so styling and logic read the same source.
- ****Accessibility is not a plugin.**** Full keyboard operation and screen reader announcements ship in the core, no `**a11y**` add-on to configure. See [**accessibility**](https://vue-dnd-kit.dev/de/docs/guides/accessibility).

## When to stay on SortableJS

- The app isn't Vue — SortableJS is framework-agnostic; Vue DnD Kit is Vue 3 only.
- Lists live inside legacy jQuery-style code that already relies on DOM moves.
- A tiny static page where one `**<script>**` tag beats a build step.

Inside a Vue 3 app, though, every SortableJS integration is a manual state-sync layer you maintain yourself — that layer is the library here. Coming from the Vue wrapper instead? See [**migrating from vue-draggable**](https://vue-dnd-kit.dev/de/docs/guides/migrating-from-vue-draggable); coming from Vue DnD Kit v2, see [**migrating from v2**](https://vue-dnd-kit.dev/de/docs/getting-started/migrating-from-v2).

```json
{"@context":"https://schema.org","@graph":[{"@id":"https://vue-dnd-kit.dev/de#website","@type":"WebSite","description":"Drag and drop for Vue 3: sortable lists, kanban boards, trees, multi-drag, animations and accessibility out of the box.","inLanguage":"de-DE","name":"Vue DnD Kit","url":"https://vue-dnd-kit.dev/de","translationOfWork":{"@id":"https://vue-dnd-kit.dev/#website"}},{"@id":"https://vue-dnd-kit.dev/de/docs/guides/migrating-from-sortablejs#webpage","@type":"WebPage","description":"From the SortableJS DOM mutator to Vue DnD Kit — groups, handles, ghostClass, onEnd and the store option, mapped one to one, for Vue 3 apps outgrowing manual DOM syncing.","name":"Migrating from SortableJS","url":"https://vue-dnd-kit.dev/de/docs/guides/migrating-from-sortablejs","isPartOf":{"@id":"https://vue-dnd-kit.dev/de#website"},"potentialAction":[{"@type":"ReadAction","target":["https://vue-dnd-kit.dev/de/docs/guides/migrating-from-sortablejs"]}]}]}
```

## Sitemap

See the full [sitemap](https://vue-dnd-kit.dev/sitemap.md) for all pages.
