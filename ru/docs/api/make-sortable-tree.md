---
title: "makeSortableTree"
description: "Делает контейнер сортируемым деревом, отрисованным плоско с глубинами, — вложение сдвигом вбок или наведением на узел."
canonical_url: "https://vue-dnd-kit.dev/ru/docs/api/make-sortable-tree"
---

> Index of every page on this site: [llms.txt](https://vue-dnd-kit.dev/llms.txt)

<api-signature name="makeSortableTree">



</api-signature>

```ts
const root = useTemplateRef<HTMLElement>('root');
const { items } = makeSortableTree(root, { items: files, indentation: 20, collapsed });
```

Каждая строка вызывает [`makeSortableItem`](https://vue-dnd-kit.dev/docs/api/make-sortable-item) с `id: () => node.key`.
См. [деревья](https://vue-dnd-kit.dev/docs/guides/trees).

<example height="26rem" hint="Переключите опцию, затем перетащите строку вбок" name="api-tree-options">



</example>

## Опции

<api-table name="SortableTreeOptions">



</api-table>

## Возвращает

<api-table name="SortableTreeReturn">



</api-table>

## Плоские узлы

<api-table name="FlatNode">



</api-table>

## Проекция

<api-table name="TreeProjection">



</api-table>

<api-table name="TreeNesting">



</api-table>

## Событие броска

<api-table name="SortableTreeDropEvent">



</api-table>

## Sitemap

See the full [sitemap](https://vue-dnd-kit.dev/sitemap.md) for all pages.
