---
title: "DragPreview и пропсы оверлея"
description: "Клон перетаскиваемого элемента для своих оверлеев, которые сами раскладывают несколько элементов, — и пропсы, которые получают компоненты оверлея."
canonical_url: "https://vue-dnd-kit.dev/ru/docs/api/drag-preview"
---

> Index of every page on this site: [llms.txt](https://vue-dnd-kit.dev/llms.txt)

<example height="29rem" hint="Выделите плитки, перетащите одну из них. Alt копирует" name="api-drag-preview">



</example>

## DragPreview

<api-signature name="DragPreview">



</api-signature>

```vue [StackOverlay.vue]
<script setup lang="ts">
import { DragPreview, type DragItem } from '@vue-dnd-kit/core';

defineProps<{ items: DragItem[] }>();
</script>

<template>
  <div class="stack">
    <DragPreview v-for="item in items.slice(0, 3)" :id="item.id" :key="item.id" />
  </div>
</template>
```

Клоны снимаются в момент захвата: со взятого элемента и с соседних с ним в порядке броска,
столько, сколько задаёт `overlayPreviews` провайдера (по умолчанию 5). Для любого другого
элемента `DragPreview` рендерит свой слот по умолчанию или ничего. При броске каждое превью
летит на свой элемент; при броске в зону (папку, корзину) превью уходят в неё одно за другим. См.
[руководство по оверлею](https://vue-dnd-kit.dev/docs/guides/overlay).

<api-table name="DragPreviewProps">



</api-table>

## Пропсы оверлея

Что получают компонент оверлея (опция `overlay` у перетаскиваемых элементов, элементов
сортируемых списков, списков и деревьев) и слот `#overlay` провайдера.

<api-table name="OverlaySlotProps">



</api-table>

<api-table name="OverlayProps">



</api-table>

<api-table name="DropDestination">



</api-table>

## Sitemap

See the full [sitemap](https://vue-dnd-kit.dev/sitemap.md) for all pages.
