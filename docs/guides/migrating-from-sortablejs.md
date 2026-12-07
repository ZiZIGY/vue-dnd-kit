---
title: "Migrating from SortableJS"
description: "From the SortableJS DOM mutator to Vue DnD Kit — groups, handles, ghostClass, onEnd and the store option, mapped one to one, for Vue 3 apps outgrowing manual DOM syncing."
canonical_url: "https://vue-dnd-kit.dev/docs/guides/migrating-from-sortablejs"
---

> Index of every page on this site: [llms.txt](https://vue-dnd-kit.dev/llms.txt)

[SortableJS](https://sortablejs.github.io/Sortable/) rearranges DOM nodes and leaves the
state sync to you: on `onEnd` you read `oldIndex`/`newIndex` and patch your array by hand
(or fight the framework reconciler, in Vue, when it re-renders over the moved nodes).
Vue DnD Kit is the other way around: your array is the source of truth, the library
reorders a draft of it while you drag, and writes the result on drop — no DOM syncing
anywhere. This page maps the two onto each other.

## The same list, both ways

```js [before — SortableJS]
new Sortable(listEl, {
  animation: 150,
  onEnd({ oldIndex, newIndex }) {
    const [moved] = tasks.splice(oldIndex, 1);
    tasks.splice(newIndex, 0, moved);
  },
});
```

```vue [after — Vue DnD Kit]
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

The `onEnd` bookkeeping — and the whole class of "Vue re-rendered and undid my DOM
move" bugs — disappears: the drop writes the array, and the template follows.

## Options, one to one

<table>
<thead>
  <tr>
    <th>
      SortableJS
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
        group: 'name'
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
        group: { name, pull, put }
      </code>
    </td>
    
    <td>
      <code>
        group: { name, pull, put }
      </code>
      
       — same shape, plus <code>
        pull: 'clone'
      </code>
      
       for palettes. See <a href="/docs/guides/shared-lists">
        lists that share items
      </a>
      
      .
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        handle: '.grip'
      </code>
    </td>
    
    <td>
      <code>
        handle: '.grip'
      </code>
      
       on the item. Same selector; the handle also gets keyboard focus and the drag attributes.
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        ghostClass
      </code>
    </td>
    
    <td>
      The dragged row stays in the list as its landing slot, marked with <code>
        data-dnd-placeholder
      </code>
      
      . Style that attribute. See <a href="/docs/guides/styling">
        styling
      </a>
      
      .
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        dragClass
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
      
       component.
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        animation: 150
      </code>
    </td>
    
    <td>
      Nothing. Rows slide while you drag and land on drop — animated by default.
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        onEnd({ oldIndex, newIndex, from, to })
      </code>
    </td>
    
    <td>
      The list's <code>
        onDrop
      </code>
      
      : <code>
        e.from.index
      </code>
      
       and <code>
        e.to.index
      </code>
      
       the indices, <code>
        e.from.list
      </code>
      
       and <code>
        e.to.list
      </code>
      
       the list ids, <code>
        e.result
      </code>
      
       the whole new array. See <a href="/docs/api/events">
        events
      </a>
      
      .
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        store: { get, set }
      </code>
    </td>
    
    <td>
      Nothing to persist: pass the array as <code>
        items
      </code>
      
       and the drop writes it. Server or Pinia? Pass a getter, call <code>
        e.preventDefault()
      </code>
      
       and apply <code>
        e.result
      </code>
      
       yourself.
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        filter: '.no-drag'
      </code>
      
       (don't drag these)
    </td>
    
    <td>
      <code>
        disabled
      </code>
      
       on the item, or a <code>
        handle
      </code>
      
       so only part of the row drags. Note: <code>
        filter
      </code>
      
       in Vue DnD Kit means showing a subset of the items — see below.
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        draggable: '>li'
      </code>
      
       (what counts as an item)
    </td>
    
    <td>
      There is no selector: the rows are components that call <code>
        makeSortableItem
      </code>
      
      . Whatever renders one, registers one.
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        sort: false
      </code>
    </td>
    
    <td>
      <code>
        sort: false
      </code>
      
       on the list — same meaning: items leave but don't reorder inside.
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        swap
      </code>
      
       (the swap plugin)
    </td>
    
    <td>
      <code>
        behavior: 'swap'
      </code>
      
       on the list: the dragged item trades places with the one under it. See <a href="/docs/guides/sortable-lists#swap-instead-of-shift">
        sortable lists
      </a>
      
      .
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        invertSwap
      </code>
      
      , <code>
        swapThreshold
      </code>
    </td>
    
    <td>
      The insertion point instead: <code>
        placeholder: 'indicator'
      </code>
      
       keeps the list still and draws a line (you style it) where the drop lands.
    </td>
  </tr>
  
  <tr>
    <td>
      <code>
        fallbackTolerance
      </code>
      
      , <code>
        forceFallback
      </code>
      
      , <code>
        fallbackOnBody
      </code>
    </td>
    
    <td>
      Nothing. Pointer, touch and keyboard input — and the preview — are handled natively; no fallback mode.
    </td>
  </tr>
  
  <tr>
    <td>
      The paid MultiDrag plugin
    </td>
    
    <td>
      Built in: bind <code>
        selected
      </code>
      
       on the items, drag the selection together. See <a href="/docs/guides/multi-drag">
        multi-drag
      </a>
      
      .
    </td>
  </tr>
</tbody>
</table>

## What differs on purpose

- **filter means something else.** In SortableJS, `filter` excludes elements from
dragging. In Vue DnD Kit, `filter` on a list shows a subset of the items and sorts among
those (a search box over a list). To keep an element from dragging, set `disabled` on
the item or drag by a [handle](https://vue-dnd-kit.dev/docs/guides/sortable-lists#handles).
- **No DOM mutation, ever.** SortableJS moves nodes and expects you to mirror it into
state. Vue DnD Kit drives everything from the draft → write-on-drop data flow: undo is a
swap back, watchers and computed lists fire once per drop.
- **State is data, not classes.** `ghostClass`/`dragClass`/`chosenClass` become refs
(`isPlaceholder`, `isDragging`, `isOver`, `indicator`) plus `data-*` attributes, so
styling and logic read the same source.
- **Accessibility is not a plugin.** Full keyboard operation and screen reader
announcements ship in the core, no `a11y` add-on to configure. See
[accessibility](https://vue-dnd-kit.dev/docs/guides/accessibility).

## When to stay on SortableJS

- The app isn't Vue — SortableJS is framework-agnostic; Vue DnD Kit is Vue 3 only.
- Lists live inside legacy jQuery-style code that already relies on DOM moves.
- A tiny static page where one `<script>` tag beats a build step.

Inside a Vue 3 app, though, every SortableJS integration is a manual state-sync layer
you maintain yourself — that layer is the library here. Coming from the Vue wrapper
instead? See [migrating from vue-draggable](https://vue-dnd-kit.dev/docs/guides/migrating-from-vue-draggable);
coming from Vue DnD Kit v2, see [migrating from v2](https://vue-dnd-kit.dev/docs/getting-started/migrating-from-v2).

## Sitemap

See the full [sitemap](https://vue-dnd-kit.dev/sitemap.md) for all pages.
