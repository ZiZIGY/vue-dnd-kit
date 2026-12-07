---
title: "makeSortableTree"
description: "Fait d'un conteneur un arbre triable, rendu à plat avec des profondeurs — imbrication en glissant de côté ou en survolant un nœud."
canonical_url: "https://vue-dnd-kit.dev/fr/docs/api/make-sortable-tree"
---

> Index of every page on this site: [llms.txt](https://vue-dnd-kit.dev/llms.txt)

<api-signature name="makeSortableTree">



</api-signature>

```ts
const root = useTemplateRef<HTMLElement>('root');
const { items } = makeSortableTree(root, { items: files, indentation: 20, collapsed });
```

Chaque ligne appelle [`makeSortableItem`](https://vue-dnd-kit.dev/docs/api/make-sortable-item) avec `id: () => node.key`.
Voir [Arbres](https://vue-dnd-kit.dev/docs/guides/trees).

<example height="26rem" hint="Changez une option, puis faites glisser une ligne de côté" name="api-tree-options">



</example>

## Options

<api-table name="SortableTreeOptions">



</api-table>

## Valeur de retour

<api-table name="SortableTreeReturn">



</api-table>

## Nœuds plats

<api-table name="FlatNode">



</api-table>

## Projection

<api-table name="TreeProjection">



</api-table>

<api-table name="TreeNesting">



</api-table>

## L'événement de dépôt

<api-table name="SortableTreeDropEvent">



</api-table>

## Sitemap

See the full [sitemap](https://vue-dnd-kit.dev/sitemap.md) for all pages.
