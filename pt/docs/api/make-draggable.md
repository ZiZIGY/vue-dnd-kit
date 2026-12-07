---
title: "makeDraggable"
description: "Torna um elemento arrastável — arraste livre, ou para dentro dos alvos de drop que o aceitam."
canonical_url: "https://vue-dnd-kit.dev/pt/docs/api/make-draggable"
---

> Index of every page on this site: [llms.txt](https://vue-dnd-kit.dev/llms.txt)

<api-signature name="makeDraggable">



</api-signature>

```ts
const el = useTemplateRef<HTMLElement>('el');
const { isDragging } = makeDraggable(el, { id: 'card', type: 'card', data: { title } });
```

Veja [Arrastar e soltar](https://vue-dnd-kit.dev/docs/guides/drag-and-drop). Os itens ordenáveis também são draggables:
[`makeSortableItem`](https://vue-dnd-kit.dev/docs/api/make-sortable-item) aceita as mesmas opções e outras mais.

<example height="22rem" hint="Arraste cada card. Solte, e ele volta ao lugar" name="draggable">



</example>

## Opções

<api-table name="DraggableOptions">



</api-table>

## Retorno

<api-table name="DraggableReturn">



</api-table>

## Para fora da página

O que um arraste `native` leva para fora da página. Veja
[arquivos e outros apps](https://vue-dnd-kit.dev/docs/guides/native#out-of-the-page).

<api-table name="NativeDragOptions">



</api-table>

## Sitemap

See the full [sitemap](https://vue-dnd-kit.dev/sitemap.md) for all pages.
