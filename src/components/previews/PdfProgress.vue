<template>
  <div class="unselectable">
    <div
      class="progress-wrapper"
      @mouseenter="isPageNumberVisible = true"
      @mouseleave="isPageNumberVisible = false"
      @touchstart="isPageNumberVisible = true"
      @touchend="isPageNumberVisible = false"
      @touchcancel="isPageNumberVisible = false"
    >
      <progress
        ref="progress"
        :value="currentPage"
        :max="totalPages"
        min="1"
        @click="onProgressClicked"
        @mousedown="startProgressDrag"
        @touchstart="startProgressDrag"
      ></progress>

      <span
        v-for="page in totalPages"
        :key="`page-${page}`"
        class="page-mark"
        :class="{ 'current-page': page === currentPage }"
        :style="{
          left: getPagePosition(page) + 'px',
          width: Math.max(pageSize - 1, 3) + 'px'
        }"
        @mousedown.stop
        @click.stop="onPageClick(page)"
      >
      </span>

      <span
        v-for="(annotation, index) in annotations"
        :key="`annotation-${index}`"
        class="annotation-mark"
        :style="{
          left: getAnnotationPosition(annotation) + 'px',
          width: Math.max(pageSize - 1, 5) + 'px'
        }"
        @mousedown.stop
        @click.stop="onPageClick(getAnnotationPage(annotation))"
      >
      </span>

      <span
        v-for="(annotation, index) in comparisonAnnotations"
        :key="`annotation-comparison-${index}`"
        class="annotation-mark comparison-mark"
        :style="{
          left: getAnnotationPosition(annotation) + 'px',
          width: Math.max(pageSize - 1, 5) + 'px'
        }"
        @mousedown.stop
        @click.stop="onPageClick(getAnnotationPage(annotation))"
      >
      </span>
    </div>

    <div class="page-number-rail">
      <span
        class="page-number"
        :style="pageNumberStyle"
        v-show="isPageNumberVisible && hoverPage > 0 && !progressDragging"
      >
        {{ $t('preview.page') }} {{ hoverPage }}
        <span
          class="page-preview"
          :style="getPagePreviewStyle(hoverPage)"
          v-if="previewId && !isThumbnailLoading"
        ></span>
        <spinner class="mt2" v-else-if="isThumbnailLoading" />
      </span>
    </div>
  </div>
</template>

<script>
import { domMixin } from '@/components/mixins/dom'

import Spinner from '@/components/widgets/Spinner.vue'

export default {
  name: 'pdf-progress',

  mixins: [domMixin],

  components: {
    Spinner
  },

  props: {
    annotations: {
      default: () => [],
      type: Array
    },
    comparisonAnnotations: {
      default: () => [],
      type: Array
    },
    currentPage: {
      default: 1,
      type: Number
    },
    totalPages: {
      default: 1,
      type: Number
    },
    isFullScreen: {
      default: false,
      type: Boolean
    },
    previewId: {
      default: '',
      type: String
    }
  },

  emits: ['page-changed', 'start-scrub', 'end-scrub'],

  data() {
    return {
      pageNumberLeftPosition: 0,
      isPageNumberVisible: false,
      isThumbnailLoading: false,
      hoverPage: 0,
      progressDragging: false,
      width: 0,
      domEvents: [
        ['mousemove', this.doProgressDrag],
        ['touchmove', this.doProgressDrag],
        ['mouseup', this.stopProgressDrag],
        ['mouseleave', this.stopProgressDrag],
        ['touchend', this.stopProgressDrag],
        ['touchcancel', this.stopProgressDrag],
        ['resize', this.resetScheduleSize]
      ]
    }
  },

  mounted() {
    this.addEvents(this.domEvents)
    new ResizeObserver(this.onWindowResize).observe(this.progress)
    const progressCoordinates = this.progress.getBoundingClientRect()
    this.width = progressCoordinates.width
    setTimeout(() => {
      this.width = progressCoordinates.width
    })
  },

  beforeUnmount() {
    this.removeEvents(this.domEvents)
  },

  computed: {
    pageSize() {
      return this.totalPages > 0 ? this.width / this.totalPages : 0
    },

    pageNumberStyle() {
      const height = 60
      const width = 120
      const left = Math.min(
        Math.max(this.pageNumberLeftPosition - width / 2, 0),
        this.width - width - 10
      )
      const top = `-${height + 30}px`

      return {
        height: `${height}px`,
        width: `${width}px`,
        top,
        left: `${left}px`
      }
    },

    progress() {
      return this.$refs.progress
    }
  },

  methods: {
    onWindowResize() {
      if (this.progress) {
        const progressCoordinates = this.progress.getBoundingClientRect()
        this.width = progressCoordinates.width
      }
    },

    getPagePosition(page) {
      if (this.totalPages === 0) return 0
      return (page - 1) * this.pageSize
    },

    getAnnotationPosition(annotation) {
      const page = this.getAnnotationPage(annotation)
      return this.getPagePosition(page)
    },

    getAnnotationPage(annotation) {
      // Use time as page number (frame is backup for legacy data)
      return Number(annotation.time) || Number(annotation.frame) || 1
    },

    updateProgressBar(page) {
      if (this.progress) {
        this.progress.value = page
      }
    },

    startProgressDrag(event) {
      this.progressDragging = true
      this.$emit('start-scrub')
    },

    stopProgressDrag(event) {
      this.progressDragging = false
      this.$emit('end-scrub')
    },

    doProgressDrag(event) {
      if (this.progressDragging || this.isPageNumberVisible) {
        const { page, position } = this._getMousePage(event)
        this.hoverPage = page
        this.pageNumberLeftPosition = position
        if (this.progressDragging && page !== this.currentPage) {
          this.$emit('page-changed', page)
        }
      }
    },

    onProgressClicked(event) {
      const { page } = this._getMousePage(event)
      if (page > 0 && page <= this.totalPages) {
        this.$emit('page-changed', page)
      }
    },

    onPageClick(page) {
      if (page > 0 && page <= this.totalPages) {
        this.$emit('page-changed', page)
      }
    },

    _getMousePage(event) {
      let left = this.progress.getBoundingClientRect().left
      if (
        left === 0 &&
        !this.isFullScreen &&
        this.progress.parentElement?.offsetParent
      ) {
        left = this.progress.parentElement.offsetParent.offsetLeft
      }
      let position = this.getClientX(event) - left
      if (position > this.width) position = this.width - 1
      if (position < 0) position = 0

      const page = Math.min(
        Math.max(Math.ceil((position / this.width) * this.totalPages), 1),
        this.totalPages
      )
      return { page, position }
    },

    getPagePreviewStyle(page) {
      if (!page || !this.previewId) return {}
      // PDF thumbnails could be added here if the backend supports them
      return {
        display: 'none'
      }
    }
  },

  watch: {
    totalPages() {
      const progressCoordinates = this.progress.getBoundingClientRect()
      this.width = progressCoordinates.width
      this.updateProgressBar(this.currentPage)
    },

    currentPage(newPage) {
      this.updateProgressBar(newPage)
    }
  }
}
</script>

<style lang="scss" scoped>
.page-mark {
  background: rgba(255, 255, 255, 0.1);
  border-right: 1px solid rgba(255, 255, 255, 0.2);
  cursor: pointer;
  display: inline-block;
  height: 28px;
  position: absolute;
  top: 0;

  &.current-page {
    background: rgba(67, 181, 129, 0.3);
  }

  &:hover {
    background: rgba(255, 255, 255, 0.2);
  }
}

.annotation-mark {
  background: #ee2750;
  border-radius: 2px;
  cursor: pointer;
  display: inline-block;
  height: 20px;
  position: absolute;
  top: 4px;

  &.comparison-mark {
    opacity: 0.5;
  }
}

.progress-wrapper {
  background-repeat: repeat-x;
  background: $grey;
  background-image: url('../../assets/background/player-timeslider.png');
  border: 0;
  cursor: pointer;
  flex-shrink: 0;
  margin: 0;
  height: 28px;
  padding: 0;
  position: relative;
  width: 100%;
}

progress::-moz-progress-bar {
  background-color: #43b581;
  opacity: 0.6;
}

progress::-webkit-progress-value {
  background-color: #43b581;
  opacity: 0.6;
}

progress[value]::-webkit-progress-bar,
progress {
  background-color: transparent;
  border: 0;
  border-top: 1px solid $dark-grey-light;
  border-bottom: 1px solid $dark-grey-light;
  border-radius: 0;
  display: block;
  height: 100%;
  margin: 0;
  padding: 0;
  width: 100%;
}

.page-number {
  background: $black;
  border-radius: 5px;
  color: $white;
  position: absolute;
  padding: 0.5em;
  text-align: center;
  top: -300px;
  width: 120px;
  z-index: 800;
  display: flex;
  flex-direction: column;
  font-size: 0.9em;
}

.page-number-rail {
  position: relative;
}

.page-preview {
  display: inline-block;
  background-repeat: no-repeat;
  height: 80px;
  margin-top: 0.5em;
}
</style>
