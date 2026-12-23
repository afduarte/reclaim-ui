<script setup>
defineProps({
  selected: { type: Boolean, default: false },
  disabled: { type: Boolean, default: false },
  loading: { type: Boolean, default: false },
});
// Like Button, clicks fall through to the native button element.
</script>

<template>
  <button
    type="button"
    class="rc-card-button"
    :class="{ 'rc-card-button--selected': selected }"
    :disabled="disabled || loading"
    :aria-pressed="selected || undefined"
    :aria-busy="loading || undefined"
    :data-loading="loading || undefined"
  >
    <span
      v-if="loading"
      aria-hidden="true"
      class="inline-block size-3 animate-spin rounded-full border-2 border-current border-t-transparent"
    />
    <span class="rc-card-button__content"><slot /></span>
  </button>
</template>
