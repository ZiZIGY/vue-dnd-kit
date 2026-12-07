---
title: "makeSortableTree"
description: "Makes a container a sortable tree, rendered flat with depths — nesting by a sideways drag or by hovering a node."
canonical_url: "https://vue-dnd-kit.dev/docs/api/make-sortable-tree"
---

> Index of every page on this site: [llms.txt](https://vue-dnd-kit.dev/llms.txt)

<api-signature name="makeSortableTree">



</api-signature>

```ts
const root = useTemplateRef<HTMLElement>('root');
const { items } = makeSortableTree(root, { items: files, indentation: 20, collapsed });
```

Each row calls [`makeSortableItem`](https://vue-dnd-kit.dev/docs/api/make-sortable-item) with `id: () => node.key`.
See [Trees](https://vue-dnd-kit.dev/docs/guides/trees).

<example height="26rem" hint="Switch an option, then drag a row sideways" name="api-tree-options">



</example>

## Options

<api-table name="SortableTreeOptions">



</api-table>

## Returns

<api-table name="SortableTreeReturn">



</api-table>

## Flat nodes

<api-table name="FlatNode">



</api-table>

## Projection

<api-table name="TreeProjection">



</api-table>

<api-table name="TreeNesting">



</api-table>

## The drop event

<api-table name="SortableTreeDropEvent">



</api-table>

## Sitemap

See the full [sitemap](https://vue-dnd-kit.dev/sitemap.md) for all pages.
