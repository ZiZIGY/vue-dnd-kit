---
title: "makeDragArea"
description: "Regras para os arrastes que começam dentro de um elemento — um eixo, limites, uma grade, rolagem automática, ativação — sob um único provider para o app inteiro."
canonical_url: "https://vue-dnd-kit.dev/pt/docs/api/make-drag-area"
---

> Index of every page on this site: [llms.txt](https://vue-dnd-kit.dev/llms.txt)

<api-signature name="makeDragArea">



</api-signature>

```ts
const board = useTemplateRef<HTMLElement>('board');
makeDragArea(board, { restrictToArea: true, modifiers: [snapToGrid(24)] });
```

As áreas internas herdam `disabled`; todas as outras regras vêm da área mais próxima. Veja
[Eixos, limites e grades](https://vue-dnd-kit.dev/docs/guides/constraints).

Os chips dentro da área seguem as regras dela; o que está fora é arrastado livremente.

<example height="36rem" hint="Troque as regras da área, depois arraste um chip dentro dela" name="api-drag-area">



</example>

## Opções

<api-table name="DragAreaOptions">



</api-table>

## Retorno

<api-table name="DragAreaReturn">



</api-table>

## Sitemap

See the full [sitemap](https://vue-dnd-kit.dev/sitemap.md) for all pages.
