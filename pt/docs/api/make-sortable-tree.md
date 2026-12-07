---
title: "makeSortableTree"
description: "Torna um contêiner uma árvore ordenável, renderizada de forma plana com profundidades — aninhamento arrastando para o lado ou pairando sobre um nó."
canonical_url: "https://vue-dnd-kit.dev/pt/docs/api/make-sortable-tree"
---

> Index of every page on this site: [llms.txt](https://vue-dnd-kit.dev/llms.txt)

<api-signature name="makeSortableTree">



</api-signature>

```ts
const root = useTemplateRef<HTMLElement>('root');
const { items } = makeSortableTree(root, { items: files, indentation: 20, collapsed });
```

Cada linha chama [`makeSortableItem`](https://vue-dnd-kit.dev/docs/api/make-sortable-item) com `id: () => node.key`.
Veja [Árvores](https://vue-dnd-kit.dev/docs/guides/trees).

<example height="26rem" hint="Troque uma opção, depois arraste uma linha para o lado" name="api-tree-options">



</example>

## Opções

<api-table name="SortableTreeOptions">



</api-table>

## Retorno

<api-table name="SortableTreeReturn">



</api-table>

## Nós planos

<api-table name="FlatNode">



</api-table>

## Projeção

<api-table name="TreeProjection">



</api-table>

<api-table name="TreeNesting">



</api-table>

## O evento de drop

<api-table name="SortableTreeDropEvent">



</api-table>

## Sitemap

See the full [sitemap](https://vue-dnd-kit.dev/sitemap.md) for all pages.
