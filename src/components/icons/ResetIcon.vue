<script setup lang="ts">
withDefaults(
  defineProps<{
    size?: number | string
    color?: string
    strokeWidth?: number
  }>(),
  {
    size: 24,
    color: 'currentColor',
    strokeWidth: 1.8,
  },
)
</script>

<template>
  <svg
    :width="size"
    :height="size"
    viewBox="0 0 24 24"
    fill="none"
    xmlns="http://www.w3.org/2000/svg"
    :style="{ color }"
    aria-hidden="true"
  >
    <!-- okrąg -->
    <circle cx="12" cy="12" r="8" :stroke="color" :stroke-width="strokeWidth" />

    <!-- krzyżyk (X) -->
    <path d="M9.5 9.5L14.5 14.5" :stroke="color" :stroke-width="strokeWidth" stroke-linecap="round" />
    <path d="M14.5 9.5L9.5 14.5" :stroke="color" :stroke-width="strokeWidth" stroke-linecap="round" />
  </svg>
</template>
