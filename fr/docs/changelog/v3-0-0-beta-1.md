---
title: "3.0.0-beta.1 · Vue DnD Kit"
description: "The first beta of v3, released on October 30, 2026. A rewrite with sortable lists and trees built in."
canonical_url: "https://vue-dnd-kit.dev/fr/docs/changelog/v3-0-0-beta-1"
meta:
  "og:description": "The first beta of v3, released on October 30, 2026. A rewrite with sortable lists and trees built in."
  "og:image": "https://vue-dnd-kit.dev/_og/s/o_0a459529af4bb634.png"
  "og:image:height": "600"
  "og:image:type": image/png
  "og:image:width": "1200"
  "og:title": "3.0.0-beta.1 · Vue DnD Kit"
  "twitter:image": "https://vue-dnd-kit.dev/_og/s/o_0a459529af4bb634.png"
---

> Index of every page on this site: [llms.txt](https://vue-dnd-kit.dev/llms.txt)

Documentation/Changelog

# 3.0.0-beta.1

The first beta of v3, released on October 30, 2026. A rewrite with sortable lists and trees built in.

[Modifier cette page](https://github.com/ZiZIGY/vue-dnd-kit/edit/master/docs/content/en/5.changelog/999.v3-0-0-beta-1.md)

v3 is a rewrite. One package, `**@vue-dnd-kit/core**`, does drag and drop, sortable lists and trees; `**@vue-dnd-kit/actions**` scripts drags from code, `**@vue-dnd-kit/devtools**` adds a tab to the Vue DevTools, and `**@vue-dnd-kit/nuxt**` sets it up in Nuxt.

Live Move stops between days; the chips below name the other gestures X ---- · Y ----

Chargement de la démo…

```
<script setup lang="ts">
import { DnDProvider } from '@vue-dnd-kit/core';
import Trip from './Trip.vue';
</script>

<template>
  <DnDProvider>
    <Trip />
  </DnDProvider>
</template>
```

## What it brings

- ****Sortable lists, grids and trees****, built in: you render a draft of your array that reorders while you drag, and the drop writes the new order into your ref (or hands you `**e.result**`).
- ****Lists that share items****: groups, copies, swaps, rules for what goes where.
- ****Multi-drag**** with your own selection, and a rubber band ( `**makeSelectionArea**`).
- ****Drop zones**** with accept rules, and drops you confirm, refuse or apply yourself ( `**onBeforeDrop**`).
- ****Animations by default****: items slide, the drop lands on its slot, a cancel flies back.
- ****The keyboard and screen readers****: drags by slots, announcements, ARIA attributes.
- ****Areas**** ( `**makeDragArea**`): an axis, bounds, a grid, auto-scroll or a longer press for a part of the page, under one provider.
- ****Virtual lists****, ****sensors**** of your own, and ****DevTools****.

Start with the [**introduction**](https://vue-dnd-kit.dev/fr/docs/getting-started/introduction). Coming from v2, see [**migrating from v2**](https://vue-dnd-kit.dev/fr/docs/getting-started/migrating-from-v2).

```json
{"@context":"https://schema.org","@graph":[{"@id":"https://vue-dnd-kit.dev/fr#website","@type":"WebSite","description":"Drag and drop for Vue 3: sortable lists, kanban boards, trees, multi-drag, animations and accessibility out of the box.","inLanguage":"fr-FR","name":"Vue DnD Kit","url":"https://vue-dnd-kit.dev/fr","translationOfWork":{"@id":"https://vue-dnd-kit.dev/#website"}},{"@id":"https://vue-dnd-kit.dev/fr/docs/changelog/v3-0-0-beta-1#webpage","@type":"WebPage","description":"The first beta of v3, released on October 30, 2026. A rewrite with sortable lists and trees built in.","name":"3.0.0-beta.1","url":"https://vue-dnd-kit.dev/fr/docs/changelog/v3-0-0-beta-1","isPartOf":{"@id":"https://vue-dnd-kit.dev/fr#website"},"potentialAction":[{"@type":"ReadAction","target":["https://vue-dnd-kit.dev/fr/docs/changelog/v3-0-0-beta-1"]}]}]}
```

## Sitemap

See the full [sitemap](https://vue-dnd-kit.dev/sitemap.md) for all pages.
