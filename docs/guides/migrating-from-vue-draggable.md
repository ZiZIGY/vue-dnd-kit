---
title: "Migrating from vue-draggable"
description: "From the SortableJS wrapper to Vue DnD Kit — v-model lists, groups, handles, clone and events, mapped one to one, and what works differently on purpose."
canonical_url: "https://vue-dnd-kit.dev/docs/guides/migrating-from-vue-draggable"
---

> Index of every page on this site: [llms.txt](https://vue-dnd-kit.dev/llms.txt)

[vue-draggable](https://github.com/SortableJS/vue.draggable.next) wraps
[SortableJS](https://sortablejs.github.io/Sortable/) as a component: you pass it an array
with `v-model`, it mutates the DOM and emits the change. Vue DnD Kit is a set of
composables: you keep your markup, hand element refs to the library, and it reorders a
draft of your array while the real one updates on drop.

This page maps the two onto each other.

## The same list, both ways

A `v-model` list becomes two composables: one for the list, one per row. The provider
must wrap the app (or the part of it that drags).

```vue [Tasks.vue — before]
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

```vue [Tasks.vue — after]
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

```vue [TaskRow.vue]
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

<table>
<thead>
  <tr>
    <th>
      vue-draggable
    </th>
    
    <th>
      Vue DnD Kit
    </th>
  </tr>
</thead>

<tbody>
  <tr>
    <td>
      <code>
        v-model
      </code>
      
       / <code>
        :list
      </code>
    </td>
    
    <td>
      The <code>
        items
      </code>
      
       ref passed to <code>
        makeSortableList
      </code>
      
      . The library writes the new order into it on drop. Read-only source? Pass a getter and apply <code>
        e.result
      </code>
      
       in <code>
        onDrop
      </code>
      
      , see <a href="/docs/guides/shared-lists#controlled-lists">
        controlled lists
      </a>
      
      .
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        item-key="id"
      </code>
    </td>
    
    <td>
      Nothing to declare: the key is <code>
        item.id
      </code>
      
       by default. Other keys: <code>
        getKey
      </code>
      
       on the list, <code>
        :key
      </code>
      
       on the row.
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        group="name"
      </code>
    </td>
    
    <td>
      <code>
        group: 'name'
      </code>
      
       on the list. Same name, items move between the lists.
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        :group="{ name, pull, put }"
      </code>
    </td>
    
    <td>
      <code>
        group: { name, pull, put }
      </code>
      
       — same shape, plus <code>
        pull: 'clone'
      </code>
      
       for palettes.
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        handle=".grip"
      </code>
    </td>
    
    <td>
      <code>
        handle: '.grip'
      </code>
      
       on the item. Same selector, and the handle gets keyboard focus and drag attributes for free.
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        ghost-class
      </code>
    </td>
    
    <td>
      The dragged row stays in the list as its landing slot, marked with <code>
        data-dnd-placeholder
      </code>
      
      . Style that attribute, see <a href="/docs/guides/styling">
        styling
      </a>
      
      .
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        drag-class
      </code>
    </td>
    
    <td>
      The floating preview is the overlay: <code>
        [data-dnd-overlay]
      </code>
      
       in CSS, or the <a href="/docs/api/drag-preview">
        <code>
          DragPreview
        </code>
      </a>
      
       component for a custom one.
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        animation: 200
      </code>
    </td>
    
    <td>
      Nothing. Rows slide while you drag and land on drop — animated by default, no option.
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        :sort="false"
      </code>
    </td>
    
    <td>
      <code>
        sort: false
      </code>
      
       on the list. Same meaning: items leave but don't reorder inside.
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        :disabled
      </code>
    </td>
    
    <td>
      <code>
        disabled
      </code>
      
       on the list or the item, as a getter or ref.
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        :move="fn"
      </code>
      
       / <code>
        onMove
      </code>
    </td>
    
    <td>
      <code>
        group.put
      </code>
      
       — a function <code>
        (context) => boolean
      </code>
      
       deciding what a list takes, plus <code>
        onDrop
      </code>
      
       with <code>
        e.from
      </code>
      
      /<code>
        e.to
      </code>
      
       for the rest.
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        @start
      </code>
      
      , <code>
        @end
      </code>
    </td>
    
    <td>
      Provider events <code>
        onDragStart
      </code>
      
       / <code>
        onDragEnd
      </code>
      
      , and the list's <code>
        onDrop
      </code>
      
      . In <code>
        onDrop
      </code>
      
      , <code>
        e.result
      </code>
      
       holds the whole new array, <code>
        e.from
      </code>
      
       and <code>
        e.to
      </code>
      
       the indices and lists. See <a href="/docs/api/events">
        events
      </a>
      
      .
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        :clone
      </code>
      
       with <code>
        group.pull: 'clone'
      </code>
    </td>
    
    <td>
      <code>
        group: { name, pull: 'clone', put: false }
      </code>
      
       on the source list — the palette pattern, see <a href="/docs/guides/shared-lists">
        lists that share items
      </a>
      
      .
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        fallback
      </code>
      
       options, a11y hacks
    </td>
    
    <td>
      Nothing. Pointer, touch and full keyboard operation with screen reader announcements are built in, see <a href="/docs/guides/accessibility">
        accessibility
      </a>
      
      .
    </td>
  </tr>
</tbody>
</table>

## Clone and shared groups

Groups keep their shape. A kanban that pulls copies from a palette keeps the same rules:

```ts [Palette.vue]
makeSortableList(palette, {
  items: blocks,
  group: { name: 'canvas', pull: 'clone', put: false },
  sort: false,             // the palette itself never reorders
});
```

```ts [Canvas.vue]
makeSortableList(canvas, { items: shapes, group: 'canvas' });
```

## What differs on purpose

- **filter means something else.** In SortableJS, `filter` excludes elements from
dragging. In Vue DnD Kit, `filter` on a list shows a subset of the items and sorts among
those (a search box over a list). To keep an element from dragging, make it a
[handle](https://vue-dnd-kit.dev/docs/guides/sortable-lists#handles) or set `disabled` on the item.
- **No DOM mutation.** vue-draggable moves nodes and relies on Vue patching around it.
Vue DnD Kit never touches your DOM: the draft drives `v-for`, the drop writes your ref —
one-way, like everything else in Vue.
- **State is data, not classes.** `ghost-class`, `chosen-class`, `drag-class` become refs
(`isPlaceholder`, `isDragging`, `indicator`) and `data-*` attributes, so styling and
logic read the same source.
- **The array updates on drop, not during the drag.** The preview shows the new order live
through the draft; `tasks` itself changes once, when the drop lands. Undo histories,
watchers and computed columns see one change, not a stream.

## Stay on vue-draggable if

- The app is Vue 2 (Vue DnD Kit is Vue 3 only).
- It leans on SortableJS internals — plugins, custom `onMove` DOM tricks — that have no
equivalent here.
- Everything already works and the drag is not the product.

For everything else — sortable lists, kanbans, trees, multi-drag, drop zones — the guides
and the [104 examples](https://vue-dnd-kit.dev/docs/examples) are the fastest way in. Coming from Vue DnD Kit v2
instead? See [migrating from v2](https://vue-dnd-kit.dev/docs/getting-started/migrating-from-v2).

## Sitemap

See the full [sitemap](https://vue-dnd-kit.dev/sitemap.md) for all pages.
