---
title: "makeSortableTree"
description: "Convierte un contenedor en un árbol ordenable, renderizado en plano con profundidades — anidamiento arrastrando hacia un lado o pasando sobre un nodo."
canonical_url: "https://vue-dnd-kit.dev/es/docs/api/make-sortable-tree"
---

> Index of every page on this site: [llms.txt](https://vue-dnd-kit.dev/llms.txt)

<api-signature name="makeSortableTree">



</api-signature>

```ts
const root = useTemplateRef<HTMLElement>('root');
const { items } = makeSortableTree(root, { items: files, indentation: 20, collapsed });
```

Cada fila llama a [`makeSortableItem`](https://vue-dnd-kit.dev/docs/api/make-sortable-item) con `id: () => node.key`.
Consulta [Árboles](https://vue-dnd-kit.dev/docs/guides/trees).

<example height="26rem" hint="Cambia una opción y luego arrastra una fila hacia un lado" name="api-tree-options">



</example>

## Opciones

<api-table name="SortableTreeOptions">



</api-table>

## Valor devuelto

<api-table name="SortableTreeReturn">



</api-table>

## Nodos planos

<api-table name="FlatNode">



</api-table>

## Proyección

<api-table name="TreeProjection">



</api-table>

<api-table name="TreeNesting">



</api-table>

## El evento de drop

<api-table name="SortableTreeDropEvent">



</api-table>

## Sitemap

See the full [sitemap](https://vue-dnd-kit.dev/sitemap.md) for all pages.
