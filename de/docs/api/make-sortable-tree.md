---
title: "makeSortableTree"
description: "Macht einen Container zu einem sortierbaren Baum, flach gerendert mit Tiefen – Verschachtelung durch Ziehen zur Seite oder durch Hovern über einem Knoten."
canonical_url: "https://vue-dnd-kit.dev/de/docs/api/make-sortable-tree"
---

> Index of every page on this site: [llms.txt](https://vue-dnd-kit.dev/llms.txt)

<api-signature name="makeSortableTree">



</api-signature>

```ts
const root = useTemplateRef<HTMLElement>('root');
const { items } = makeSortableTree(root, { items: files, indentation: 20, collapsed });
```

Jede Zeile ruft [`makeSortableItem`](https://vue-dnd-kit.dev/docs/api/make-sortable-item) mit `id: () => node.key` auf.
Siehe [Bäume](https://vue-dnd-kit.dev/docs/guides/trees).

<example height="26rem" hint="Schalte eine Option um, dann ziehe eine Zeile seitwärts" name="api-tree-options">



</example>

## Optionen

<api-table name="SortableTreeOptions">



</api-table>

## Rückgabe

<api-table name="SortableTreeReturn">



</api-table>

## Flache Knoten

<api-table name="FlatNode">



</api-table>

## Projektion

<api-table name="TreeProjection">



</api-table>

<api-table name="TreeNesting">



</api-table>

## Das Drop-Event

<api-table name="SortableTreeDropEvent">



</api-table>

## Sitemap

See the full [sitemap](https://vue-dnd-kit.dev/sitemap.md) for all pages.
