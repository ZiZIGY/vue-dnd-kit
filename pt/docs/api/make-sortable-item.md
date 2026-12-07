---
title: "makeSortableItem"
description: "Registra uma linha de uma lista ou árvore ordenável — ela é arrastada, abre espaço e pousa na sua posição."
canonical_url: "https://vue-dnd-kit.dev/pt/docs/api/make-sortable-item"
---

> Index of every page on this site: [llms.txt](https://vue-dnd-kit.dev/llms.txt)

<api-signature name="makeSortableItem">



</api-signature>

```ts
const el = useTemplateRef<HTMLElement>('el');
const { isPlaceholder, index } = makeSortableItem(el, { item: () => props.task, handle: '.grip' });
```

Veja [Listas ordenáveis](https://vue-dnd-kit.dev/docs/guides/sortable-lists).

<example height="24rem" hint="Arraste uma linha pela alça: o checkbox continua funcionando" name="todo-list">



</example>

## Opções

<api-table name="SortableItemOptions">



</api-table>

## Retorno

<api-table name="SortableItemReturn">



</api-table>

## Sitemap

See the full [sitemap](https://vue-dnd-kit.dev/sitemap.md) for all pages.
