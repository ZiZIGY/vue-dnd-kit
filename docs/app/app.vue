<script setup lang="ts">
// An Open Graph image for every page: the default template renders the page's
// own title and description, localized per prerendered route.
defineOgImage();
</script>

<template>
  <SiteShell>
    <NuxtLayout>
      <NuxtPage />
    </NuxtLayout>
  </SiteShell>
</template>
