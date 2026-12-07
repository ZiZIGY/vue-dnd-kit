---
title: "makeSortableItem"
description: "Registriert eine Zeile einer sortierbaren Liste oder eines Baums – sie lässt sich ziehen, macht Platz und landet in ihrem Slot."
canonical_url: "https://vue-dnd-kit.dev/de/docs/api/make-sortable-item"
---

> Index of every page on this site: [llms.txt](https://vue-dnd-kit.dev/llms.txt)

<api-signature name="makeSortableItem">



</api-signature>

```ts
const el = useTemplateRef<HTMLElement>('el');
const { isPlaceholder, index } = makeSortableItem(el, { item: () => props.task, handle: '.grip' });
```

Siehe [Sortierbare Listen](https://vue-dnd-kit.dev/docs/guides/sortable-lists).

<example height="24rem" hint="Ziehe eine Zeile an ihrem Griff: Die Checkbox funktioniert weiterhin" name="todo-list">



</example>

## Optionen

<api-table name="SortableItemOptions">



</api-table>

## Rückgabe

<api-table name="SortableItemReturn">



</api-table>

## Sitemap

See the full [sitemap](https://vue-dnd-kit.dev/sitemap.md) for all pages.
