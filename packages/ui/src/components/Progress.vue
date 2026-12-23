<script setup>
import { computed } from "vue";
import { ProgressIndicator, ProgressRoot } from "reka-ui";

// Determinate progress bar. Accent indirection mirrors Button: a non-null
// accent maps the named accent onto the --rc-a-* slots at runtime.
const props = defineProps({
  modelValue: { type: Number, default: 0 },
  max: { type: Number, default: 100 },
  label: { type: String, default: null },
  accent: { type: String, default: null }, // null | success | warn | danger
});

const accentVars = computed(() => {
  if (!props.accent || props.accent === "brand") return null;
  const a = props.accent;
  return {
    "--rc-a-solid": `var(--rc-${a}-solid)`,
  };
});

const percent = computed(() => {
  const max = props.max || 100;
  const value = Math.min(Math.max(props.modelValue, 0), max);
  return Math.round((value / max) * 100);
});

const indicatorStyle = computed(() => ({
  transform: `translateX(-${100 - percent.value}%)`,
}));
</script>

<template>
  <div class="rc-progress-wrap">
    <div v-if="props.label" class="rc-progress__head">
      <span class="rc-progress__name">{{ props.label }}</span>
      <span class="rc-progress__value">{{ percent }}%</span>
    </div>
    <ProgressRoot
      class="rc-progress"
      :style="accentVars"
      :model-value="props.modelValue"
      :max="props.max"
    >
      <ProgressIndicator class="rc-progress__indicator" :style="indicatorStyle" />
    </ProgressRoot>
  </div>
</template>
