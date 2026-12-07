<script setup lang="ts">
// An Open Graph image for every page: the VueDnDKit template renders the page's
// own title and description, localized per prerendered route. The `.satori`
// suffix is the bundled renderer — the takumi one isn't shipped for this host.
defineOgImage('VueDnDKit');
</script>

<template>
  <SiteShell>
    <NuxtLayout>
      <NuxtPage />
    </NuxtLayout>
  </SiteShell>
</template>
