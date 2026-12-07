<script setup>
defineProps({
  colorMode: { type: String, required: false, default: 'dark' },
  title: { type: String, required: false, default: 'Vue DnD Kit' },
  description: { type: String, required: false, default: '' },
  siteName: { type: String, required: false, default: 'vue-dnd-kit.dev' },
  logo: { type: String, required: false, default: 'https://vue-dnd-kit.dev/logo.png' },
});
</script>

<template>
  <div
    class="w-full h-full flex flex-col justify-between bg-neutral-950 text-white"
    style="padding: 64px;"
  >
    <div class="flex items-center gap-4">
      <img :src="logo" alt="" style="width: 44px; height: 44px;">
      <span style="font-size: 28px; font-weight: 600;">{{ siteName }}</span>
    </div>

    <div class="flex flex-col" style="gap: 24px;">
      <h1 style="font-size: 76px; font-weight: 700; line-height: 1.1; margin: 0;">
        {{ title }}
      </h1>
      <p
        v-if="description"
        style="font-size: 30px; line-height: 1.4; color: #a1a1aa; margin: 0;"
      >
        {{ description }}
      </p>
    </div>

    <div style="height: 6px; width: 160px; background: #42b883; border-radius: 3px;" />
  </div>
</template>
