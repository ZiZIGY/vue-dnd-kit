---
title: "makeDragArea"
description: "Правила для драгов, которые начинаются внутри элемента, — ось, границы, сетка, автоскролл, активация — при одном провайдере на всё приложение."
canonical_url: "https://vue-dnd-kit.dev/ru/docs/api/make-drag-area"
---

> Index of every page on this site: [llms.txt](https://vue-dnd-kit.dev/llms.txt)

<api-signature name="makeDragArea">



</api-signature>

```ts
const board = useTemplateRef<HTMLElement>('board');
makeDragArea(board, { restrictToArea: true, modifiers: [snapToGrid(24)] });
```

Внутренние области наследуют `disabled`; каждое другое правило берётся из ближайшей области. См.
[оси, границы и сетки](https://vue-dnd-kit.dev/docs/guides/constraints).

Чипы внутри области следуют её правилам; тот, что снаружи, перетаскивается свободно.

<example height="36rem" hint="Переключите правила области, затем перетащите чип внутри неё" name="api-drag-area">



</example>

## Опции

<api-table name="DragAreaOptions">



</api-table>

## Возвращает

<api-table name="DragAreaReturn">



</api-table>

## Sitemap

See the full [sitemap](https://vue-dnd-kit.dev/sitemap.md) for all pages.
