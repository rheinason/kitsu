<template>
  <div class="pdf-page-nav flexrow">
    <button-simple
      class="page-button"
      icon="left"
      :disabled="currentPage <= 1"
      :title="$t('playlists.actions.pdf_previous_page')"
      @click="$emit('previous')"
    />
    <span class="page-indicator"> {{ currentPage }} / {{ totalPages }} </span>
    <button-simple
      class="page-button"
      icon="right"
      :disabled="currentPage >= totalPages"
      :title="$t('playlists.actions.pdf_next_page')"
      @click="$emit('next')"
    />
  </div>
</template>

<script>
import ButtonSimple from '@/components/widgets/ButtonSimple.vue'

export default {
  name: 'pdf-page-nav',

  components: {
    ButtonSimple
  },

  props: {
    currentPage: {
      type: Number,
      default: 1
    },
    totalPages: {
      type: Number,
      default: 1
    }
  },

  emits: ['previous', 'next']
}
</script>

<style lang="scss" scoped>
.pdf-page-nav {
  display: flex;
  align-items: center;
  gap: 0.5em;
}

.page-indicator {
  font-size: 0.9em;
  color: $light-grey-light;
  min-width: 60px;
  text-align: center;
}

.page-button {
  padding: 0.25em 0.5em;
}
</style>
