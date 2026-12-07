---
title: "useDnD и мониторы"
description: "Состояние драга и его события в любом месте под провайдером — и сам провайдер, переданный другому Vue-приложению."
canonical_url: "https://vue-dnd-kit.dev/ru/docs/api/use-dnd"
---

> Index of every page on this site: [llms.txt](https://vue-dnd-kit.dev/llms.txt)

<example height="32rem" hint="Выделите токены, зажмите токен c, перетащите над заблокированной площадкой" name="api-use-dnd">



</example>

## useDnD

<api-signature name="useDnD">



</api-signature>

```ts
const { status, active, over, selection, cancel } = useDnD();
const dragging = computed(() => status.value === 'dragging');
```

Состояние драга провайдера, реактивное. `active` и `over` очищаются, как только бросок решён,
пока оверлей ещё приземляется. `addWindow(popup)` позволяет провайдеру работать в другом окне
приложения (см. [руководство по провайдеру](https://vue-dnd-kit.dev/docs/guides/provider#other-windows-of-the-app)).

<api-table name="DnDState">



</api-table>

### Выделение

<api-table name="DnDSelection">



</api-table>

## useDnDMonitor

<api-signature name="useDnDMonitor">



</api-signature>

```ts
useDnDMonitor({
  onDragEnd: (e) => (e.dropped ? save(e) : undefined),
  onBeforeDrop: async (e) => ((await confirm()) ? 'accept' : 'reject'),
});
```

Ваши мониторы спрашиваются о броске (`onBeforeDrop`) раньше цели. Данные событий — на
[странице событий](https://vue-dnd-kit.dev/docs/api/events).

<api-table name="DnDMonitor">



</api-table>

<api-table name="KeyboardMoveContext">



</api-table>

## useDnDContext и provideDnDContext

<api-signature name="useDnDContext">



</api-signature>

<api-signature name="provideDnDContext">



</api-signature>

```ts
// In a component under the provider:
const context = useDnDContext();
// A second Vue app (a widget mounted in a shadow root) joins the same drag:
const widget = createApp(Widget);
provideDnDContext(widget, context);
```

<api-table name="DnDContext">



</api-table>

## Sitemap

See the full [sitemap](https://vue-dnd-kit.dev/sitemap.md) for all pages.
