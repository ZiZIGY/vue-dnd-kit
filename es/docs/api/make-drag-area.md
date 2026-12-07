---
title: "makeDragArea"
description: "Reglas para los arrastres que empiezan dentro de un elemento — un eje, límites, una cuadrícula, desplazamiento automático, activación — bajo un único provider para toda la app."
canonical_url: "https://vue-dnd-kit.dev/es/docs/api/make-drag-area"
---

> Index of every page on this site: [llms.txt](https://vue-dnd-kit.dev/llms.txt)

<api-signature name="makeDragArea">



</api-signature>

```ts
const board = useTemplateRef<HTMLElement>('board');
makeDragArea(board, { restrictToArea: true, modifiers: [snapToGrid(24)] });
```

Las áreas interiores heredan `disabled`; todas las demás reglas vienen del área más cercana.
Consulta [Ejes, límites y cuadrículas](https://vue-dnd-kit.dev/docs/guides/constraints).

Las fichas dentro del área siguen sus reglas; la que está fuera se arrastra libremente.

<example height="36rem" hint="Cambia las reglas del área y luego arrastra una ficha dentro de ella" name="api-drag-area">



</example>

## Opciones

<api-table name="DragAreaOptions">



</api-table>

## Valor devuelto

<api-table name="DragAreaReturn">



</api-table>

## Sitemap

See the full [sitemap](https://vue-dnd-kit.dev/sitemap.md) for all pages.
