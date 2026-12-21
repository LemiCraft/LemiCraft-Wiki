<script setup lang="ts">
defineProps<{ label: string }>()
</script>

<template>
  <details class="connection-detail">
    <summary class="connection-detail-summary">
      <span>{{ label }}</span>
      <UIcon name="i-lucide-chevron-down" class="connection-detail-icon" aria-hidden="true" />
    </summary>
    <div class="connection-detail-body">
      <slot />
    </div>
  </details>
</template>

<style scoped>
.connection-detail {
  margin-block: 0.75rem;
  border: 1px solid var(--ui-border);
  border-radius: 0.875rem;
  background: var(--ui-bg-elevated);
}

.connection-detail-summary {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  min-height: 44px;
  padding: 0.75rem 1rem;
  border-radius: inherit;
  font-weight: 600;
  cursor: pointer;
  list-style: none;
}

.connection-detail-summary::-webkit-details-marker {
  display: none;
}

.connection-detail-summary:focus-visible {
  outline: 2px solid var(--ui-text);
  outline-offset: -2px;
}

.connection-detail-icon {
  flex: none;
}

.connection-detail[open] .connection-detail-icon {
  transform: rotate(180deg);
}

.connection-detail-body {
  padding: 0 1rem 1rem;
}

.connection-detail-body :deep(> :first-child) {
  margin-block-start: 0.5rem;
}
</style>
