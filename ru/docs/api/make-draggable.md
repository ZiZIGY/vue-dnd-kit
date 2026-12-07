---
title: "makeDraggable"
description: "Делает элемент перетаскиваемым — свободно или в цели, которые его принимают."
canonical_url: "https://vue-dnd-kit.dev/ru/docs/api/make-draggable"
---

> Index of every page on this site: [llms.txt](https://vue-dnd-kit.dev/llms.txt)

<api-signature name="makeDraggable">



</api-signature>

```ts
const el = useTemplateRef<HTMLElement>('el');
const { isDragging } = makeDraggable(el, { id: 'card', type: 'card', data: { title } });
```

См. [drag and drop](https://vue-dnd-kit.dev/docs/guides/drag-and-drop). Элементы сортируемых списков — тоже
перетаскиваемые элементы: [`makeSortableItem`](https://vue-dnd-kit.dev/docs/api/make-sortable-item) принимает те же
опции и не только.

<example height="22rem" hint="Перетащите каждую карточку. Отпустите — и она вернётся на место" name="draggable">



</example>

## Опции

<api-table name="DraggableOptions">



</api-table>

## Возвращает

<api-table name="DraggableReturn">



</api-table>

## За пределы страницы

Что драг `native` несёт за пределы страницы. См. [файлы и другие приложения](https://vue-dnd-kit.dev/docs/guides/native#out-of-the-page).

<api-table name="NativeDragOptions">



</api-table>

## Sitemap

See the full [sitemap](https://vue-dnd-kit.dev/sitemap.md) for all pages.
