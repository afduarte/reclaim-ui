<script setup>
import {
  DialogClose,
  DialogContent,
  DialogDescription,
  DialogOverlay,
  DialogPortal,
  DialogRoot,
  DialogTitle,
} from "reka-ui";

// Modal dialog primitive. Pass `open` for a controlled dialog or leave it
// undefined for an uncontrolled one. The default slot is the body; the
// `footer` slot is for action buttons (right-aligned).
const props = defineProps({
  open: { type: Boolean, default: undefined },
  title: { type: String, default: null },
  description: { type: String, default: null },
});
const emit = defineEmits(["update:open"]);
</script>

<template>
  <DialogRoot :open="props.open" @update:open="emit('update:open', $event)">
    <DialogPortal>
      <DialogOverlay class="rc-dialog-overlay" />
      <DialogContent class="rc-dialog">
        <DialogTitle v-if="props.title" class="rc-dialog__title">{{ props.title }}</DialogTitle>
        <DialogDescription v-if="props.description" class="rc-dialog__desc">
          {{ props.description }}
        </DialogDescription>
        <slot />
        <div v-if="$slots.footer" class="rc-dialog__actions">
          <slot name="footer" />
        </div>
        <DialogClose class="rc-dialog__close" aria-label="Close">
          <svg width="12" height="12" viewBox="0 0 24 24" fill="none" aria-hidden="true">
            <path d="M18 6 6 18M6 6l12 12" stroke="currentColor" stroke-width="2" />
          </svg>
        </DialogClose>
      </DialogContent>
    </DialogPortal>
  </DialogRoot>
</template>
