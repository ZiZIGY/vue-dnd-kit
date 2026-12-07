---
title: "makeSortableItem"
description: "Registra una fila de una lista o de un árbol ordenable — se arrastra, hace sitio y aterriza en su hueco."
canonical_url: "https://vue-dnd-kit.dev/es/docs/api/make-sortable-item"
---

> Index of every page on this site: [llms.txt](https://vue-dnd-kit.dev/llms.txt)

<api-signature name="makeSortableItem">



</api-signature>

```ts
const el = useTemplateRef<HTMLElement>('el');
const { isPlaceholder, index } = makeSortableItem(el, { item: () => props.task, handle: '.grip' });
```

Consulta [Listas ordenables](https://vue-dnd-kit.dev/docs/guides/sortable-lists).

<example height="24rem" hint="Arrastra una fila por su asa: la casilla sigue funcionando" name="todo-list">



</example>

## Opciones

<api-table name="SortableItemOptions">



</api-table>

## Valor devuelto

<api-table name="SortableItemReturn">



</api-table>

## Sitemap

See the full [sitemap](https://vue-dnd-kit.dev/sitemap.md) for all pages.
