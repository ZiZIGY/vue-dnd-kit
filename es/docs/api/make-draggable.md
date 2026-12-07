---
title: "makeDraggable"
description: "Hace que un elemento se pueda arrastrar — arrastre libre, o hacia los destinos de drop que lo aceptan."
canonical_url: "https://vue-dnd-kit.dev/es/docs/api/make-draggable"
---

> Index of every page on this site: [llms.txt](https://vue-dnd-kit.dev/llms.txt)

<api-signature name="makeDraggable">



</api-signature>

```ts
const el = useTemplateRef<HTMLElement>('el');
const { isDragging } = makeDraggable(el, { id: 'card', type: 'card', data: { title } });
```

Consulta [Arrastrar y soltar](https://vue-dnd-kit.dev/docs/guides/drag-and-drop). Los ítems ordenables también son
elementos arrastrables: [`makeSortableItem`](https://vue-dnd-kit.dev/docs/api/make-sortable-item) acepta las mismas
opciones y alguna más.

<example height="22rem" hint="Arrastra cada tarjeta. Suéltala y volverá a su sitio" name="draggable">



</example>

## Opciones

<api-table name="DraggableOptions">



</api-table>

## Valor devuelto

<api-table name="DraggableReturn">



</api-table>

## Fuera de la página

Lo que lleva un arrastre `native` fuera de la página. Consulta [archivos y otras apps](https://vue-dnd-kit.dev/docs/guides/native#out-of-the-page).

<api-table name="NativeDragOptions">



</api-table>

## Sitemap

See the full [sitemap](https://vue-dnd-kit.dev/sitemap.md) for all pages.
